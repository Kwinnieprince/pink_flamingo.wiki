* First, we need to connect the ESP8266 module to wifi

```C++
// Library for wifi
#include <ESP8266WiFi.h>

// Variables for wifi
const char* ssid = "Your-SSID-here";
const char* password= "Your-password-here";

void setup() {
    Serial.begin(9600);

    connectWifi();
}

void loop() { 
}

void connectWifi(){
    delay(10);

    Serial.println();
    Serial.print("Connecting to ");
    Serial.println(ssid);

    WiFi.mode(WIFI_STA);
    WiFi.begin(ssid, password);

    while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
    }

    Serial.println("");
    Serial.print("wifi connected with IP adress: ");
    Serial.println(WiFi.localIP());
}
```

* If we are connected succesfully to the wifi, we can set up the MQTT service

> We are going to connect the service to the IBM cloud later in this manual.

``` C++
    // MQTT Library
    #include <PubSubClient.h>

    //Variables for MQTT
    #define MQTT_HOST "Your-host-here"
    #define MQTT_PORT 1883
    #define MQTT_DEVICEID "Your-device-ID-here"
    #define MQTT_USER "use-token-auth"
    #define MQTT_TOKEN "Your-token here"

    // you can choose other topics if you dont't want to use the IBM cloud
    #define MQTT_TOPIC "iot-2/evt/status/fmt/json"

    // you can choose other topics if you dont't want to use the IBM cloud
    #define MQTT_TOPIC_DISPLAY "iot-2/cmd/status/fmt/json"

    WiFiClient espClient;
    PubSubClient client(espClient);

    void setup() {
    Serial.begin(9600);

    //For connecting wifi
    connectWifi();

    //For connecting the MQTT service
    client.setServer(MQTT_HOST, MQTT_PORT);
}

void loop() {  
    //Mqtt loop
    mqttloop();
    Serial.println();
    delay(5000);
}

void mqttloop() {

    if (!client.connected()) {
        reconnect();
    }

    client.loop();

    sensors_event_t event;

    //These methods will be added later in this guide when we read the code of the sensors
    // float temp =  getTemperature(event);
    // float humidity = getHumidity(event);
    // String moisture = getMoisture();
    // boolean light = getLight();
    //handleEvents(temp, humidity, moisture, light);

    //This will be the payload that will be sent with MQTT
    String payload = "{\"data\":{\"temp\": " + String(temp,2) + ", \"air\": " + String(humidity,1) + ", \"earth\" : \"" +  moisture + "\" , \"light\" : " + light + "}}"; 


    if (client.publish(MQTT_TOPIC, (char*) payload.c_str())) {
        Serial.println(payload);
    }else
    {
        Serial.println("publish failed");
    }

    delay(500);

}

void reconnect() {
  // Loop until we're reconnected
  while (!client.connected()) {
    Serial.print("Attempting MQTT connection...");

    if (client.connect(MQTT_DEVICEID, MQTT_USER, MQTT_TOKEN)) {
      Serial.println("connected");
      client.subscribe(MQTT_TOPIC_DISPLAY );
    } else {
      Serial.print("failed, rc=");
      Serial.print(client.state());
      Serial.println(" try again in 2 seconds");
      delay(2000);
    }
  }
}
```

* Once the MQTT connection is set up, we can start reading the values of the different sensors.
    * We will start by connecting the humidity sensor
    * If the sensor gives a value between:
        * 0-300 &rarr; then the soil is dry
        * 300-750 &rarr; then the soil is moisturized
        * 750 - ... &rarr; then the plant is in water or has too much water
    * When the connector is connected, we can connect the other sensors

> We chose to use the light sensor on a digital port, this means that the sensor can only say if there is light or not (0, 1). The soil-humidity sensor is connected to the serial port. This means that we can read  multiple values than 0 and 1.

``` C++
  // Libraries for temp and humidity
  #include <DHT.h>
  #include <DHT_U.h>

// Variables for misture sensor
const short MOISTURE_THRESHOLD = 10;
const short DRY_SOIL   = 300 + MOISTURE_THRESHOLD;
const short HUMID_SOIL = 750 + MOISTURE_THRESHOLD;

DHT_Unified dht(DHTPIN, DHTTYPE);

#define LightPIN 4
#define LAMP 0
#define WATERKRAAN 2

void setup() {
    Serial.begin(9600);
    pinMode(LightPIN, INPUT);
    pinMode(LAMP, OUTPUT);
    pinMode(WATERKRAAN, OUTPUT);

    dht.begin();
    connectWifi();

    client.setServer(MQTT_HOST, MQTT_PORT);
}

//The loop for MQTT
void loop() {  
  //Mqtt loop
    mqttloop();
    Serial.println();
    delay(5000);
}


float getTemperature(sensors_event_t event) {
    dht.temperature().getEvent(&event);

    return event.temperature;
}


float getHumidity(sensors_event_t event) {
    dht.humidity().getEvent(&event);

    return event.relative_humidity;
}

String getMoisture() {
    int moisture = analogRead(A0);
    moisture     = map(moisture, 0, 1023, 1023, 0);

    if (moisture <= DRY_SOIL) {
        return "Dry soil";
    } else if (moisture <= HUMID_SOIL) {
        return "Humid soil";
    } else {
        return "In Water";
    }
}

boolean getLight() {
   return !digitalRead(LightPIN);
}

//To handle the events of the sensor
void handleEvents(float temp, float humidity, String moisture, boolean light) {
  reactToLight(light);
}

//Used to react to the light
void reactToLight(boolean light) {
  if(!light) {
    digitalWrite(LAMP, HIGH);
    Serial.println("It's dark so i turn on the light");
  }

  else {
    digitalWrite(LAMP, LOW);
    Serial.println("No light needed to i turn off the light");
  }
}

//The MQTT loop with added sensors
void mqttloop() {

    if (!client.connected()) {
        reconnect();
    }

    client.loop();

    sensors_event_t event;

    float temp =  getTemperature(event);
    float humidity = getHumidity(event);
    String moisture = getMoisture();
    boolean light = getLight();

    handleEvents(temp, humidity, moisture, light);

    String payload = "{\"data\":{\"temp\": " + String(temp,2) + ", \"air\": " + String(humidity,1) + ", \"earth\" : \"" +  moisture + "\" , \"light\" : " + light + "}}";


    if (client.publish(MQTT_TOPIC, (char*) payload.c_str())) {
        Serial.println(payload);
    }else
    {
        Serial.println("publish failed");
    }

    delay(500);

}

```

### More information about the sensors

* Light sensor
  * Can be used with an digital input or analog input. Of you use the digital one, then the sensor can detect if there is ligt (puts out a 0) or when there is no light (puts out a 1).
  * If you use the sensor to monitor lumen, then you will need to use the serial port on the ESP module. The ESP has just one serial port so you will need to choose what you want to use.

* Soil humidity sensor
  * the soil humidity sensor can also be used with an analog or digital input. If you use it dititally, then it detects if there is water (Yes or no)
  * If you use it serially, you can monitor multiple values. See abobe for more information

* DHT11 Temperature and humidity sensor
  * The sensor can read the humidity and temperature and can be used with a digital input. You will need to use a library for this

  ```C++
    #include <DHT.h>
    #include <DHT_U.h>
  ```

* PIR sensor (motion sensor)
  * This sensor can be used to detect motion of living creatures that are warm (the sensor uses infrared to detect warmth) and has 2 knobs that you can set up
  <img src="https://github.com/Kwinnieprince/pink_flamingo/blob/master/pictures/pir%20sensor.jpg" alt="earth sensor" width="300">
