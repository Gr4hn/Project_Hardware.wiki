## Functional requirements

### Time display
1. The system shall display the current time in 24-hour format.
2. The system shall display the current time in hours and minutes, specifically HH:MM.
3. The system shall display a colon between the hours and minutes.
4. The system shall adjust the brightness of the displayed time depending on how bright or dark the room is.

### Time setting
5. The user shall be able to enter **`{Time setting mode}`** by pressing and holding the **`[Snooze]`** button for 2 seconds.
6. In **`{Time setting mode}`**, the system shall display the set time with blinking digits.
7. In **`{Time setting mode}`**, the user shall be able to increase the hour using the **`[Hour/+]`** button.
8. In **`{Time setting mode}`**, the user shall be able to increase the minute using the **`[Minute/-]`** button.
9. The user shall be able to exit **`{Time setting mode}`** by pressing and holding the **`[Snooze]`** button until the blinking stops.

### Alarm time setting
10. The user shall be able to enter **`{Alarm time setting mode}`** by pressing and holding the **`[Alarm on/off]`** button for 3 seconds.
11. In **`{Alarm time setting mode}`**, the system shall display the current alarm time with blinking digits, starting with the hour.
12. In **`{Alarm time setting mode}`**, the user shall be able to adjust the alarm hours while the hour digits are blinking:
    * Increase the hours using the **`[Hour/+]`** button.
    * Decrease the hours using the **`[Minute/-]`** button.
13. In **`{Alarm time setting mode}`**, the user shall be able to confirm the hour setting and move to minute setting by pressing the **`[Alarm on/off]`** button.
14. In **`{Alarm time setting mode}`**, the user shall be able to adjust the alarm minutes while the minute digits are blinking:
    * Increase the minutes using the **`[Hour/+]`** button.
    * Decrease the minutes using the **`[Minute/-]`** button.
15. The user shall be able to save the alarm time and exit **`{Alarm time setting mode}`** by pressing the **`[Alarm on/off]`** button, after which the digits stop blinking and the current time is displayed.

### Alarm activation/deactivation
16. The user shall be able to toggle the alarm state (on/off) by pressing the **`[Alarm on/off]`** button once.
17. The system shall visually indicate the alarm state (on/off) by displaying a static colon (on) or a blinking colon (off) between the hours and minutes.

### Alarm functionalities
18. When the set alarm time is reached, the system shall trigger the alarm.
19. When the alarm is triggered, the lights shall gradually increase in brightness and the sound shall start.
20. The lights shall adjust the light temperature and brightness depending on how bright the room is.
21. The alarm shall automatically enter snooze mode after 5 minutes if no user interaction occurs.
22. When the alarm is in snooze mode, the sound shall stop while the lights remain on.
23. The user shall be able to turn off the alarm until the next day by pressing the **`[Alarm on/off]`** button while the alarm is active.
24. When the alarm is turned off, the lights shall turn off and the sound shall stop.

---

## Funktionella krav

### Tidsvisning
1. Sytemet ska visa aktuell tid i 24-timmarsformat.
2. System ska visa aktuell tid i timmar och minuter, specifikt HH:MM.
3. Systemet ska visa ett kolon mellan timmarna och minuterna.
4. Systemet ska justera ljusstyrkan på den visade tiden beroende på hur ljust eller mörkt rummet är.

### Tidsinställning
5. Användaren ska kunna gå in i **`{Tidsinställnignsläget}`** genpm att trycka och hålla in **`[Snooze]`** knappen i 2 sekunder.
6. I **`{Tidsinställnignsläget}`** ska system visa den inställda tiden med blinkande siffror.
7. I **`{Tidsinställnignsläget}`** ska användaren kunna öka timmen med **`[Tim]`** knappen.
8. I **`{Tidsinställnignsläget}`** ska användaren kunna öka minuten med **`[Minut]`** knappen.
9. Användaren ska kunna gå ur **`{Tidsinställnignsläget}`** genom att trycka och hålla in **`[Snooze]`** knappen tills blinkande slutar.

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
16. Användaren ska kunna växla larmet tillstånd(på/av) genom att trycka på **`[Larm på/av]`** knappen en gång.
17. Systemet ska visuellt indikera larmets tillstånd(på/av) genom att kolonet mellan timme och minut är statiskt(på) eller tickande(av).

### Larmfunktioner
18. När den inställda larmtiden nås, kommer systemet att utlösa larmet.
19. När larmet utlöses ska lamporna gradvis öka i ljusstyrka och ljudet ska starta.
20. Lamporna ska justera ljustemperatur och ljusstyrka beroende på hur ljust det är i rummet.
21. Larmet ska automatiskt snooza efter 5 mintuer om ingen användarinteraktion sker.
22. När larmet är i snoozeläge ska ljuset sluta medan lamporna förbli tända.
23. Användaren ska kunna stänga av larmet till nästa dag genom att trycka på **`[Larm på/av]`** knappen när larmet körs.
24. När larmet stängs av ska lamporna stängas av och ljudet ska sluta. 
