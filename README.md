# NIRAL-HACKATHON-EV-BATTERY-THERMAL-ANOMALY-DETECTION
Real time EV battery temperature monitoring and anomaly detection using ESP32 and Wokwi
#include <OneWire.h>
#include <DallasTemperature.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <SPI.h>
#include <SD.h>
#include <math.h>

// ---------- PIN CONNECTIONS ----------

#define SENSOR1 4
#define SENSOR2 5

#define RED_LED 18
#define GREEN_LED 19
#define BUZZER 23
#define FAN_PIN 26

#define SDA_PIN 21
#define SCL_PIN 22

// MicroSD SPI pins
#define SD_CS   27
#define SD_SCK  14
#define SD_MISO 32
#define SD_MOSI 33

// ---------- SENSOR SETUP ----------

OneWire wire1(SENSOR1);
OneWire wire2(SENSOR2);

DallasTemperature cell1(&wire1);
DallasTemperature cell2(&wire2);

// 20x4 LCD
LiquidCrystal_I2C lcd(0x27, 20, 4);

// ---------- TEMPERATURE LIMITS ----------

const float TEMP_LIMIT = 45.0;
const float DIFF_LIMIT = 15.0;

const float FAN_ON_TEMP = 40.0;
const float FAN_OFF_TEMP = 37.0;

// ---------- VARIABLES ----------

bool fanOn = false;
bool abnormal = false;
bool sdReady = false;

unsigned long lastLogTime = 0;
const unsigned long LOG_INTERVAL = 5000;

// ---------- LCD FUNCTION ----------

void updateLCD(float t1, float t2) {

  lcd.setCursor(0, 0);
  lcd.print("EV BATTERY MONITOR ");

  lcd.setCursor(0, 1);
  lcd.print("Cell 1: ");
  lcd.print(t1, 1);
  lcd.print((char)223);
  lcd.print("C       ");

  lcd.setCursor(0, 2);
  lcd.print("Cell 2: ");
  lcd.print(t2, 1);
  lcd.print((char)223);
  lcd.print("C       ");

  lcd.setCursor(0, 3);
  lcd.print("COOLING FAN: ");
  lcd.print(fanOn ? "ON " : "OFF");
  lcd.print("     ");
}

// ---------- MICROSD LOGGING ----------

void logData(float t1, float t2, float difference) {

  if (!sdReady) {
    Serial.println("SD CARD NOT READY");
    return;
  }

  File file = SD.open("/battery_log.csv", FILE_APPEND);

  if (file) {

    file.print(millis());
    file.print(",");
    file.print(t1, 2);
    file.print(",");
    file.print(t2, 2);
    file.print(",");
    file.print(difference, 2);
    file.print(",");
    file.print(abnormal ? "ALERT" : "NORMAL");
    file.print(",");
    file.println(fanOn ? "ON" : "OFF");

    file.close();

    Serial.println("DATA SAVED TO SD CARD");
  }
  else {
    Serial.println("ERROR OPENING LOG FILE");
  }
}

// ---------- SETUP ----------

void setup() {

  Serial.begin(115200);

  pinMode(RED_LED, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(BUZZER, OUTPUT);
  pinMode(FAN_PIN, OUTPUT);

  digitalWrite(RED_LED, LOW);
  digitalWrite(GREEN_LED, LOW);
  digitalWrite(BUZZER, LOW);
  digitalWrite(FAN_PIN, LOW);

  // Initialize temperature sensors
  cell1.begin();
  cell2.begin();

  // Initialize LCD
  Wire.begin(SDA_PIN, SCL_PIN);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("EV BATTERY MONITOR");
  lcd.setCursor(0, 1);
  lcd.print("Initializing...");
  delay(1500);

  // ---------- MICROSD INITIALIZATION ----------

  Serial.println("Initializing SD card...");

  SPI.begin(SD_SCK, SD_MISO, SD_MOSI, SD_CS);

  if (!SD.begin(SD_CS, SPI, 4000000)) {

    sdReady = false;

    Serial.println("SD CARD INITIALIZATION FAILED");

  }
  else {

    sdReady = true;

    Serial.println("SD CARD READY");

    Serial.print("SD Card Size: ");
    Serial.print(SD.cardSize() / (1024 * 1024));
    Serial.println(" MB");

    if (!SD.exists("/battery_log.csv")) {

      File file = SD.open("/battery_log.csv", FILE_WRITE);

      if (file) {
        file.println("Time_ms,Cell1_C,Cell2_C,Difference_C,Status,Fan");
        file.close();

        Serial.println("CSV FILE CREATED");
      }
      else {
        Serial.println("CSV FILE CREATION FAILED");
      }
    }
  }

  lcd.clear();

  if (sdReady) {
    lcd.setCursor(0, 0);
    lcd.print("SD CARD: READY");
  }
  else {
    lcd.setCursor(0, 0);
    lcd.print("SD CARD: NOT READY");
  }

  delay(1500);
  lcd.clear();

  Serial.println("BATTERY MONITOR STARTED");
}

// ---------- MAIN LOOP ----------

void loop() {

  // Read temperature sensors
  cell1.requestTemperatures();
  cell2.requestTemperatures();

  float t1 = cell1.getTempCByIndex(0);
  float t2 = cell2.getTempCByIndex(0);

  // Check sensor errors
  if (t1 == DEVICE_DISCONNECTED_C ||
      t2 == DEVICE_DISCONNECTED_C ||
      isnan(t1) || isnan(t2)) {

    Serial.println("TEMPERATURE SENSOR ERROR");

    digitalWrite(RED_LED, HIGH);
    digitalWrite(GREEN_LED, LOW);
    digitalWrite(BUZZER, HIGH);
    digitalWrite(FAN_PIN, HIGH);

    lcd.setCursor(0, 0);
    lcd.print("SENSOR ERROR        ");

    lcd.setCursor(0, 1);
    lcd.print("CHECK CONNECTIONS   ");

    lcd.setCursor(0, 2);
    lcd.print("SYSTEM ALERT        ");

    lcd.setCursor(0, 3);
    lcd.print("                    ");

    delay(1000);
    return;
  }

  // Calculate temperature difference
  float difference = fabs(t1 - t2);

  float highestTemp = fmax(t1, t2);

  // ---------- COOLING CONTROL ----------

  if (highestTemp >= FAN_ON_TEMP) {
    fanOn = true;
  }
  else if (highestTemp <= FAN_OFF_TEMP) {
    fanOn = false;
  }

  // Fan indicator LED
  digitalWrite(FAN_PIN, fanOn ? HIGH : LOW);

  // ---------- THERMAL ANOMALY DETECTION ----------

  abnormal = (highestTemp >= TEMP_LIMIT ||
              difference >= DIFF_LIMIT);

  if (abnormal) {

    digitalWrite(RED_LED, HIGH);
    digitalWrite(GREEN_LED, LOW);
    digitalWrite(BUZZER, HIGH);

    Serial.println("!!! THERMAL ALERT !!!");

  }
  else {

    digitalWrite(RED_LED, LOW);
    digitalWrite(GREEN_LED, HIGH);
    digitalWrite(BUZZER, LOW);

    Serial.println("BATTERY STATUS: NORMAL");
  }

  // ---------- LCD UPDATE ----------

  updateLCD(t1, t2);

  // ---------- SERIAL MONITOR ----------

  Serial.print("Cell 1: ");
  Serial.print(t1);
  Serial.print(" C | Cell 2: ");
  Serial.print(t2);
  Serial.print(" C | Difference: ");
  Serial.print(difference);
  Serial.print(" C | Fan: ");
  Serial.println(fanOn ? "ON" : "OFF");

  // ---------- DATA LOGGING ----------

  if (millis() - lastLogTime >= LOG_INTERVAL) {

    logData(t1, t2, difference);

    lastLogTime = millis();
  }

  delay(1000);
}
