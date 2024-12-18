#include <Adafruit_GFX.h>

#include <Adafruit ST7735.h>

#include <SPI.h>

#define TFT_CS 10

#define TFT_RST 9

#define TFT_DC 8

Adafruit_ST7735 tft = Adafruit_ST7735(TFT_CS, TFT_DC, TFT_RST);

#define TFT_SCLK 13

#define TFT_MOSI 11

void setup(void) {

Serial.begin(9600);

Serial.print("Hello! ST7735 TFT Test");

tft.initR(INITR_144GREENTAB);

Serial.println("Initialized");

tft.fillScreen(ST7735_BLACK);

tft.setCursor(20, 55);

tft.setTextColor(ST7735_WHITE, ST7735_BLUE);

tft.setTextSize(1);

tft.setTextWrap(true);

tft.print("SUCHIN CHINSRI");

delay(5000);

}

void loop() {

tft.invertDisplay(true);

delay(500);

tft.invertDisplay(false);

delay(500);
}