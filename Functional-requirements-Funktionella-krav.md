## Functional requirements

### Time display
1. The system shall display the current time in 24-format.
2. The system shall display the current time in hours and minutes, specifically HH:MM.
3. The system shall display a colon between the hours and minutes.
4. The system shall adjust the brightness of the time displayed depending on how bright or dark the room is.

### Time setting
5. The user shall be able to enter _Time setting mode_ by pressing and holding the _Snooze_ button for 2 seconds.
6. In _Time setting mode_, the sytem shall display the currently set time with blinking digits.
7. In _Time setting mode_, the user shall be able to increment the hour using the _Hour_ button.
8. In _Time setting mode_, the user shall be able to increment the minute using the _Minute_ button.
9. The user shall be able to exit _Time setting mode_ y pressing and holding the _Snooze_ button until the blinking stops.

### Alarm time setting
10. The user shall be able to enter _Alarm time setting mode_ by pressing and holding the _Alarm on/off_ button for 2 seconds.
11. In _Alarm time setting mode_, the system shall display the currently set alarm time with blinking digits.
12. In _Alarm time setting mode_, the user shall be able to increment the alarm hour using the _Hour_ button.
13. In _Alarm time setting mode_, the user shall able to increment the alarm minute using the _Minute_ button.
14. The user shall be able to exit the _Alarm time setting mode_ by pressing and holding the _Alarm on/off_button for 2 seconds until the blinking stops, and the current time is displayed.

## Alarm activation/deactivation
15. The user shall be able to toogle the alarm state (on/off) by pressing the _Alarm on/off_ once.
16. The system shall visually indicate the alarm state(on/off) through the static(on) or ticking(off) colon between hours and minutes.

### Alarm functionalities
17. When the set alarm time is reached, the system triggers the alarm.
18. When the alarm is triggered, the lights shall gradually increase in brightness, and the sound shall start.
19. The lamps shall adjust the light temperature and brightness depending on how bright the room is.
20. The alarm shall automatically snooze after 5 minutes if  no user interaction occurs.
21. When the alarm is in snooze mode, the sound shall stop while the lights remain on.
22. The user shall be able to turn off the alarm until the next day by press the _Alarm on/off_ button during the alarm.
23. When the alarm is turned off, the lights shall turn off and the sound shall stop.

---

## Funktionella krav

### Tidsvisning
1. Sytemet ska visa aktuell tid i 24-timmarsformat.
2. System ska visa aktuell tid i timmar och minuter, specifikt HH:MM.
3. Systemet ska visa ett kolon mellan timmarna och minuterna.
4. Systemet ska justera ljusstyrkan på den visade tiden beroende på hur ljust eller mörkt rummet är.

### Tidsinställning
5. Användaren ska kunna gå in i _Tidsinställningsläget_ genpm att trycka och hålla in _Snooze_-knappen i 2 sekunder.
6. I _Tidsinställnignsläget_ ska system visa den inställda tiden med blinkande siffror.
7. I _Tidsinställningsläget_ ska användaren kunna öka timmen med _Tim_-knappen.
8. I _Tidsinställningsläget_ ska användaren kunna öka minuten med _Minut_-knappen.
9. Användaren ska kunna gå ur _Tidsinställnignsläget_ genom att trycka och hålla in _Snooze_-knappen tills blinkande slutar.

### Larmtidsinställning
10. Användaren ska kunna gå in i **`{Larmtidsinställningsläget}`** genom att trycka och hålla in **`[Larm på/av]`** knappen i 3 sekunder.
11. I **`{Larmtidsinställningsläget}`** ska systemet visa den aktuella larmtiden med blinkande siffror, där timmar visas först.
12. I **`{Larmtidsinställningsläget}`** ska användaren kunna justera larmtimmarna medan timsiffrorna blinkar:
   * Öka timmarna med **`[Tim/+]`** knappen.
   * Minska timmarna med **`[Minut/-]`** knappen.
13. I **`{Larmtidsinställningsläget}`** ska användaren kunna bekräfta timinställningen och gå vidare till minutinställningen genom att trycka på **`[Larm på/av]`** knappen.
14. I **`{Larmtidsinställningsläget}`** ska användaren kunna justera larmminuterna medan minutsiffrorna blinkar:
   * Öka minuterna med **`[Tim/+]`** knappen.
   * Minska minuterna med **`[Minut/-]`** knappen.
15. Användaren ska kunna spara larmtiden och lämna **`{Larmtidsinställningsläget}`** genom att trycka på **`[Larm på/av]`** knappen, varpå siffrorna slutar blinka och den aktuella tiden visas.

### Larmaktivering/avaktivering
16. Användaren ska kunna växla larmet tillstånd(på/av) genom att trycka på _Larm på/av_-knappen en gång.
17. Systemet ska visuellt indikera larmets tillstånd(på/av) genom att kolonet mellan timme och minut är statiskt(på) eller tickande(av).

### Larmfunktioner
18. När den inställda larmtiden nås, kommer systemet att utlösa larmet.
19. När larmet utlöses ska lamporna gradvis öka i ljusstyrka och ljudet ska starta.
20. Lamporna ska justera ljustemperatur och ljusstyrka beroende på hur ljust det är i rummet.
21. Larmet ska automatiskt snooza efter 5 mintuer om ingen användarinteraktion sker.
22. När larmet är i snoozeläge ska ljuset sluta medan lamporna förbli tända.
23. Användaren ska kunna stänga av larmet till nästa dag genom att trycka på _Larm på/av_-knappen när larmet körs.
24. När larmet stängs av ska lamporna stängas av och ljudet ska sluta. 
