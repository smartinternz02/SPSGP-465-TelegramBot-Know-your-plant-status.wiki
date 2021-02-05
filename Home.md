Welcome to the SPSGP-465-TelegramBot-Know-your-plant-status wiki!

Source code of the project.


define BLYNK_PRINT Serial
#include <BlynkSimpleEsp8266.h>
char auth[] = "XXXXXXXXXXXXXXXX"; //Auth Blynk
char ssid[] = "XXXXXXXXXXXXXXXX"; //SSID WiFi
char pass[] = "XXXXXXXXXXXXXXXX"; //Pass WiFi
BlynkTimer timer;

#include "DHT.h"
#define DHTPIN 4 //Deklarasi pin DHT11 = 4 (D2)
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

int relay = 5; //Deklarasi pin relay = 5 (D1)
float persen;

void setup() {
  Blynk.begin(auth, ssid, pass);
  dht.begin();
 pinMode (relay, OUTPUT);
  timer.setInterval(1000L, analogSense);
  timer.setInterval(1000L, th);
}

void loop() {
  Blynk.run();
  timer.run();
}
void analogSense(){ //Sensor Kelembaban Tanah
  float s1 = analogRead(A0);
  persen=((1024-s1)/1024)*100; 
  Blynk.virtualWrite(V7, persen);
  if(persen<=60){ //Jika Kelembaban Air <= 40, maka Pompa ON
    relayON();
  }
  else if(persen>60){ //Jika Kelembaban Air > 40, maka Pompa Off
        relayOFF();
  }
}
void th(){ //Suhu dan Kelembaban (DHT11)
  float h = dht.readHumidity();
  float t = dht.readTemperature();
  Blynk.virtualWrite(V5, h);
  Blynk.virtualWrite(V6, t);
}
void relayON(){
  digitalWrite(relay, LOW);
  WidgetLED relay(V8);
  relay.on();
}
void relayOFF(){
  digitalWrite(relay, HIGH);
  WidgetLED relay(V8);
  relay.off();
}