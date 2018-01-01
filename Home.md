#define humanHotSensor 4//定义人体传感器接D4
#define LED 6//led灯接D6
#define buzzer 2//蜂鸣器接D2
#define PIN_NUM 2 //允许接的led灯的个数
#include <U8glib.h>//关于oled屏幕引用函数的声明
#include <Adafruit_NeoPixel.h> //引用此文件
Adafruit_NeoPixel strip = Adafruit_NeoPixel(PIN_NUM, LED, NEO_GRB + NEO_KHZ800);  
//int sb=0;                 //定义一个整形常量sb（名字不重要啦）
U8GLIB_SSD1306_128X64 u8g(U8G_I2C_OPT_NONE);      //说明oled型号
#define ziti1 u8g.setFont(u8g_font_7x13)    //给这个字体取个新的名字


void setup() 
  Serial.begin(9600);  //设置串口通讯波特率
  //pinMode(PIN_KEY, INPUT);//设置按键输入状态
  strip.show(); //初始化LED为关的状态
  pinMode(buzzer,OUTPUT); 
}


void loop(){
  u8g.firstPage();
 do {u8g.setPrintPos(10, 40);
     u8g.print("Please get away!");
    pinMode(buzzer,OUTPUT); 
     }while( u8g.nextPage() );
}1. 