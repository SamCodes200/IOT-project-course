---
title: IOT PROJECT 25ST

---

**IOT Weather station alerter**

Samuel Andersson /sa225hh


This is a IOT weather station that collects and tracks meterology metrics (temperature and humidity), with the purpose of evaluating enviromental hostility and give safeguard advice, if needed. The system collects both current weather data from the connected sensor, aswell as future projection data.

The system consists of a microcontroller responsible for collecting data from the enviromental sensor and the weather projection API, perfoming data processing on the data and finally transmitting it to a data visualization platform known as datacake, where the data gets visualized for the end user.

Setup time is circa 2-4 hours depending on experience with working with software and hardware combined.

**Objective**

The Purpose of the project is to help people who whants to visit a certain aera to be informed of potenial risks/uncomfortability in the outside enviroment and from there to take the necessary precautions, adviced from the system (The idea is to have multiple units scattered all over world). I chose this project as i wanted to produce something with real applicability and i though it would be an interesting use case for the DHT-11 sensor, where the system could potenially be used in locations where the climate shifts drastically. There gets regions where this happen daily for example desert regions and most coastal aeras.

**Material**

| Component| Source | Price | Quantity |
|----------|----------|----------|----------|
| Raspberry Pi Pico W |https://www.electrokit.com/raspberry-pi-pico-wh | 99 SEK|1
| DHT-11 Digital temperature and humidity sensor|https://www.electrokit.com/digital-temperatur-och-fuktsensor-dht11 | 49 SEK|1


The project also requires additional support components, necessary for assembling and powering the final circuit connection:

 Component| Source | Price | Quantity |
|----------|----------|----------|----------|
| jumper wires M/M |https://www.electrokit.com/labbsladd-20-pin-15cm-hane/hane| 52 SEK |1
|breadboard (or alternatively a soldering kit for permanent assembly)| https://www.electrokit.com/kopplingsdack-840-anslutningar| 69 SEK|1
| USB-A to micro USB cable (or alternatively a batterypack for portability) |https://www.electrokit.com/usb-kabel-a-hane-micro-b-hane-30cm| 24 SEK| 1

Tot: 293 SEK

**microcontroller**

A microcontroller is an integrated circuit consisting off a processor, memory units, and input/output pins, designed for reading sensors and external inputs and controlling actuators, with the objective often being to repeat a specfic task. The objective of the Raspberry pi pico microcontroller for this task is to receive data, process it and transmit it to the data Visualization platform.


<img src="https://www.electrokit.com/resource/u1sX/ZiO/SY9XBn9fhkb/product/41019/41019114/PICO-WH-HERO.webp"  width="300" height = "300">

**DHT11**

The DHT11 is a low cost temperature and humidity sensor, using a thermistor to detect changes in the enviroment. 
<img src="https://www.electrokit.com/upload/product/41015/41015728/41015728.jpg"  width="300" height = "300">


**Jumper wire**

A jumper wire consists a conducting material, usually copper that allows electricity to flow between components, allowing them to communicate using high and low voltage "signals" (0/1, OFF/ON).

<img src="https://www.electrokit.com/upload/product/41012/41012909/41012909.jpg"  width="300" height = "300">

**breadboard**

A breadboard is a circuit base used to fabricate prototypes of electric circuits without needing soldering.

<img src="https://www.electrokit.com/upload/product/10160/10160840/10160840.jpg"  width="300" height = "300">

**USB A to MicroUSB**

<img src="https://www.electrokit.com/upload/quick/36/bf/5f05_41016314.jpg"  width="200" height = "250">

Universal serial bus is a standard interface for connecting computer peripheals and is used for data transfer and power delivery.
**Computer setup**

 to program the rasberry pi pico requires two tools
*  Thonny IDE
*  Micropython firmware

To start, download the Thonny IDE from the website and select the version corresponding to your operating system and run the installer: https://thonny.org/

next, download the Micropython firmware from the Micropython website (more specifically the RPI_PICO_W.uf2 file ):
https://micropython.org/download/RPI_PICO_W/

Plug in the micro usb cable to the pico. Simultaneously ,plug in the USB A end  of the cable to your computer and Hold down the BOOTSEL button on the pico (The physical button on the card). This prompts the RPI pico to enter flash firmware mode. Drag and drop the uf2 file and wait for the pico to eject. 

Now open thonny again. From the menu click open tools,options,interpeter and select the interpeter: Micropython (rasberry pi pico)

Simply write the code and go to file, save on pico.


**Putting everything together**

The circuit diagram below showcases the necessary connections and the correct pins to connect to, to make the circuit functional.

The red cable is connected to a 3v power pin, for powering the sensor (pin nr 36). The black cable is connected to a ground pin to prevent short circuit (pin nr 38). The yellow cable is connected to a GPIO pin (input output pin), used for transmitting data from the sensor to the microcontroller (pin nr 20). 

![Screenshot 2025-07-04 at 20.13.58](https://hackmd.io/_uploads/B1HY9cSHgx.png)
This is only a prototype setup. A production setup would additionally require soldering, casing etc. 

(I used the DHT22 sensors as the DHT11 sensor is currently missing,  however this doesnt affect the circuit scheme as both sensors have the same connection scheme)


**The code**
 (Code for the data tranmission is available under transmitting the data section)
```python

import dht
import _thread
from machine import Pin
import math
import time
import requests
import network
import socket

DHT11pin = Pin(15)
sensor = dht.DHT11(DHT11pin)
ssid = ""
password =""
class IOTWeatherStation:
    def __init__(self): # Constructor, holds all fields, for easy reference in main loop
        self.temperature = None
        self.humidity = None
        self.Fahrenheit = None
        self.descriptions = None
        self.heatindex = None
        self.dewpoint = None
        self.humidityforecast = None
        self.temperatureforecast = None
        self.descriptionforecast  = None
        self.dewpointforecast = None
        

    def connectttointernet(self):#Creates a wireless access point object
        wlan = network.WLAN(network.STA_IF) #Station interface (STA_IF) = act as client
        wlan.active(True) # activates wifi interface on card
        wlan.connect(ssid, password)
        while wlan.isconnected() == False:
            print('Waiting for connection...')
            time.sleep(1)
    #function sources: https://mpython.readthedocs.io/en/v2.2.1/library/micropython/network.html
    

```
After the weather station has been instantiated and the microcontroller has established a wifi connection via the network libary, the main loop starts and will run infinitely, as long as the pico has power:

1. Read temperature and humidity values from the DHT-11 sensor, aswell as the future value projections: I used the openweather map API to access this data and its fetched using the request libary, wich streamlines and simplifes http requests. The dht libary is used to read the sensor.

```python

def readdata(self):
        sensor.measure()
        self.temperature = sensor.temperature()
        self.humidity = sensor.humidity()
        self.Fahrenheit = (self.temperature * 1.8) + 32
        print("Temperature:", self.temperature,"Temperature (Fahrenheit):", self.Fahrenheit, "Humidity:", self.humidity)
        return self.temperature, self.humidity
#function sources:https://docs.micropython.org/en/latest/esp8266/tutorial/dht.html

def fetchforecast(self):
        
        key = "API-KEY"
        lat = lat #hardcoded lat and lon
        lon = lon
        url = f"http://api.openweathermap.org/data/2.5/forecast?lat={lat}&lon={lon}&appid={key}&units=metric"
        data = (requests.get(url)).json() #sends a http GET request to the server specified by the url to retrieve data
        #json() converts json object to a python datastructure ( often a dictonary )
        forecast = data["list"][0] # retrieve projections 3 hour from now to see weather development
        
        self.humidityforecast= forecast['main']['humidity']
        self.temperatureforecast = forecast['main']['temp']
        return self.temperatureforecast, self.humidityforecast
#function sources:
#https://openweathermap.org/forecast5
#https://www.instructables.com/Get-      Weather-Data-Using-Python-and-Openweather-API/
#https://www.dataquest.io/blog/api-in-python/
       
```
2 Evaluate the environment in regard to human comfort from the collected sensor values: This is evaluated using metrics as dewpoint and from collected information about different temperature and humidty combinations.

```python
  def enviroment(self,temperature,humidity):
        combinations = {
            
        "cold dry": "Hostile environment, requires protective winter gear️ and moisturizer to avoid skin cracks.",
        "cold normal":"Unpleasant environment, requires protective winter gear.",
        "cold humid": "Hostile environment, requires protective and moisture proof winter gear.",
        "cold very humid": "Hostile environment, high humidity with cold increases risk of dampness and discomfort, requring winter gear.",

        "cool dry": "Pleasant environment, layered outerwear with light garments advised for outdoor comfort.",
        "cool normal": "Pleasant environment, breathable light layered clothing is advised.",
        "cool humid": " Unpleasant environment, use light moisture-resistant outerwear with layering.",
        "cool very humid": "Unpleasant environment, use waterproof outerwear with layering.",

        "comfortable dry": "Pleasant environment, ideal for outdoor activities wear breathable clothing, stay hydrated.",
        "comfortable normal": "Pleasant environment, ideal for outdoor activities no precautions needed.",
        "comfortable humid": " Unpleasant environment, wear loose-fitting breathable fabrics to avoid sticking.",
        "comfortable very humid": "Unpleasant environment, wear loose-fitting breathable fabrics to avoid sticking.",

        "hot dry": "Hostile environment, avoid prolonged sun exposure, apply sunscreen and stay hydrated.",
        "hot normal": "Hostile conditions, avoid prolonged sun exposure, apply sunscreen and stay hydrated.",
        "hot humid": "Hostile conditions high risk of heat stress, wear lightweight clothes and stay hydrated.",
        "hot very humid": "Hostile environment, extremely hot and humid Sauna-like conditions avoid outdoor activity."
        
        }
        Tempdesc = ""
         #All possible  weather combinations are made up of these ranges
        if temperature < 10:
            Tempdesc = "cold"
        elif temperature < 20:
            Tempdesc = "cool"
        elif temperature < 27:
            Tempdesc = "comfortable"
        else:
           Tempdesc = "hot"
           
        Humdesc =""
        if humidity < 30:
            Humdesc ="dry"
        elif humidity < 60:
            Humdesc ="normal"
        elif humidity < 80:
            Humdesc ="humid"
        else:
            Humdesc = "very humid"
        finaldesc = Tempdesc + " " + Humdesc
        descriptions = combinations[finaldesc]  #Simple logic built on dictionary key value pairs,
        return descriptions
   #function sources: https://en.wikipedia.org/wiki/Thermal_comfort
   #https://www.maplesoft.com/products/maple/app_gallery/pdf/Condition_Air_into_the_Human_Comfort_Zone.pdf
   #https://en.wikipedia.org/wiki/Humidity#:~:text=Affected%20people%20will%20often%20hyperventilate,is%20generally%2030%E2%80%9360%25.
    
        
   def dew_point(self,temperature,humidity): #Meassuring how comfortable the air around is percieved, greatly linked to human comfort
        b = 17.6
        c = 243
        gamma = math.log(humidity / 100) + (b *temperature) / (c + temperature)
        dewpoint = (c * gamma) / (b - gamma)
        Humdesc = ""
        if  dewpoint < 10:
            Humdesc ="dry air, might feel uncomfortable"
        elif dewpoint < 16:
            Humdesc ="normal comfort level"
        elif dewpoint < 20:
            Humdesc ="humid, air might feel sticky and uncomfortable"
        else:
            Humdesc = "very humid, air might feel stuffy and uncomfortable"   
        dewpoint =  Humdesc + " (Dewpoint value:" + str(dewpoint) + "°C)"
        return dewpoint
   #function sources: #https://en.wikipedia.org/wiki/Dew_point#Calculating_the_dew_point
```
3.Send the data to the data cake servers.
```python
     
IWS = IOTWeatherStation()
IWS.connectttointernet()

while True:
    temperature, humidity = IWS.readdata()
    temperatureforecast, humidityforecast = IWS.fetchforecast()
    IWS.descriptions = IWS.enviroment(temperature, humidity)
    IWS.descriptionforecast = IWS.enviroment(temperatureforecast, humidityforecast)
    IWS.dewpoint = IWS.dew_point(temperature, humidity)
    IWS.dewpointforecast = IWS.dew_point(temperatureforecast, humidityforecast)
   
    IWS.senddata()
    time.sleep(600) #Sending data every 10 mins
        
   

```

**Platform**

The platform i have chosen is datacake, wich is a cloud based IOT platform made specifically for ease of use. It features a built in dashboard builder, real time data handler and has some degree of data retention wich made it suitable for the projects requirements. I also have experience from previuous courses with working with datacake, and found it to be a quite streamlined experience, wich made it the obvious choice. In my prototype setup, i used the free cloud based variant wich allowed up to 5 units. for future scalaiblity a premium might be needed.

**Transmitting the data / connectivity**
The data is transmitted wirelessly via WIFI, using http post requests via TCP. HTTP requests are once again handled via the imported requests libary. The data is formatted as a json object due it being the standard format for sending data via HTTP. 
```python=

def senddata(self):
        Sensordata = {  #JSON object standard format for sending and retreving data
        "serial": "PY01",
        "temperature": self.temperature,
        "humidity": self.humidity,
        "descriptions":self.descriptions,
        "dewpoint": self.dewpoint,
        "humidityforecast": self.humidityforecast,
        "temperatureforecast":self.temperatureforecast,
        "descriptionforecast":self.descriptionforecast,
        "dewpointforecast": self.dewpointforecast
        }
        
        r = requests.post(url="API-key",json =Sensordata) # sends a http post requested to the server specifed by the URL
        print(r.text)
        r.close() 
#function sources:https://youtu.be/Fn0twANBt6E?si=PAoNr8nyS49_M3-9
```
The request are then recieved at endpoints at the datacake server. The data is extracted using a http payload decoder method. The decoder decodes the http payload and assigns it to preconfigured fields.


```javascript
function Decoder(request) {
    // First, parse the request body into a JSON object to process it
    var payload = JSON.parse(request.body);

    // Extract the serial number from the incoming data
    var serialNumber = payload.serial;

    return [
        {
            device: serialNumber, 
            field: "TEMPERATURE",
            value: payload.temperature
        }
    //repeats for all field values...
    ];
}

```
Fields are created simply by specifing name, type and identifer. The identifer is what the decoder assings to:
![Screenshot 2025-07-05 at 13.59.29](https://hackmd.io/_uploads/ryd-VcIHle.png)

**Presenting the data**

The dashboard is constructed via Datacake. The dashboard consists of the current and future temperature and humidity values, as well as the air comfort level and general enviromental comfort level with precautions.

Data is saved instantaneously each time a request is sent and for the free plan retained for a week in the internal datacake database, wich is more then enough for the projects requirements.
![Screenshot 2025-07-07 at 20.28.18](https://hackmd.io/_uploads/HkZZf5KSlg.png)


*As seen, weather can shift quite quickly*

**Finalizing the design**

The result is successful, but much more scaled down then what I originally planned. In order to make the project truly useful, it would require additional components to make it resistant to outside conditions. This would for example include a water and windresistant case, a batterybox for power supply etc. For a production model i would also switch from WIFI to LORA WAN for increased range as the system only sends small packages. Overall im pleased with the results, but i would like to expand the project in the future (upscaling,adding more sensors etc).

![4E18FEEC-BF0E-46EF-94C8-3343636307E6](https://hackmd.io/_uploads/S1rJW86Bxx.jpg)

**Project Sources**

(All sources used to develop the code is found under each specfic function)

Microcontroller information:https://en.wikipedia.org/wiki/Microcontroller
https://www.techtarget.com/iotagenda/definition/microcontroller

Jumper wire information:https://en.wikipedia.org/wiki/Electrical_wiring#

Breadboard information:https://en.wikipedia.org/wiki/Breadboard

USB cable information:https://en.wikipedia.org/wiki/USB

DHT-11 wiring: Previous course experience


