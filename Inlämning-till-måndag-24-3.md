Inlämning till måndag 24/3

## Kravspecifikation:
* Den kravspecifikation ni fick verifierad onsdag 12/3, renskriven:
* Projektplan
* Funktionella krav
## Dokumentation av ert system:
### Användarmanuall

### Read the time
1. Numbers will display current set time in 24-hour format
> The colon will tick if the alarm is set to off

> The colon will be static if the alarm is set to on

### Set the time
1. Press and hold the _Snooze_ button for 2 seconds
2. When blinking and showing current set time: Press the _Hour_ button to change current hour, press the _Minute_ button to change current minute
3. Press and hold the _Snooze_ button until the blinking stops

### Activate the alarm
1. Click the _alarm_-button once# 
> The colon will tick if the alarm is set to off

> The colon will be static if the alarm is set to on

### Deactivate the alarm
1. Click the _alarm_-button once
> The colon will tick if the alarm is set to off

> The colon will be static if the alarm is set to on

### Change alarm time
1. Hold down the _Alarm on/off_ for 2 seconds
2. When blinking and showing current set alarm: Press the _Hour_ button to change current hour, press the _Minute_ button to change current minute
3. Hold down the _Alarm on/off_-button again for 2 seconds until the blinking stops and the alarm is displaying current time again

#### **Won't work if we use a slideswitch**

### When the alarm goes off, choose one of below choices
* Wait for the program to finish, automatically snoozes after 5 minutes 
* Click the _alarm_-button, deactivates the alarm until the next day


### Deluxe model only
* You can also use the snooze button to skip straight to the dimming phase
* Use the remote to control your device
* Use the numpad to control your device

### Kretsschema
## Rapport:
### Genomförande & process

* #### Eric: Display & Buttonmapping

* #### Jennifer: Lights, Väckningsprogram

* #### Evie: Ambient light sensor, larminställningar

* #### Sigridur: Real-time clock, Klocka

### 14/3:

Vi började med att välja vad vi ville och därefter vad som behövdes göras. Efter vi hade specificerat vad som behövdes insåg vi att vi behövde dela in oss i olika ansvarsområden och läsa på om hur enskilda komponenter används rent praktiskt. Vi har delat våra källor med varandra på en gemensam sida för hjälpande syfte samt dokumentation. 


Arbetet kring detta har skett mestadels enskilt/på egen hand men under våra möten har vi hjälpt varandra om vi har fastnat. Under dessa möten har vi även visat hur långt vi har kommit. 

Framöver kommer vi behöva försöka sammanfoga det arbete som har skett på egen hand för att kunna ta fram en fungerande produkt som utför det vi vill att den ska göra. Vi kommer behöva sitta mer i grupp där alla tar fram sin del som de arbetat med för att därefter sammanfoga en del i taget för att i slutändan få en fungerande produkt.

* Fullständigt kod-repo
* Erfarenheter

### 21/3

Vi har gjort en presentation inför redovisningen där vi kommer visa komponenter som vi har använt, vårt diagram samt en demo av produkten. Vi har haft problem med vår RTC DS1307 som kopplade ifrån sig från I2C-bussen, därav har vi valt att använda oss av en RTC DS1302:a istället - Vilket ledde till förbättrad stabilitet kring visning av tid samt hantering av knappar. 
Vi har även tagit fram en soluppväcknings-kod som ska sammanfogas med resterande kod för att få en MVP.
Under tiden har vi tillfört ny dokumentation kring våra komponenter samt även uppdaterat nuvarande dokumentation efter ändrade omständigheter.


