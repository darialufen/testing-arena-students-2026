1. parse_time 
- Normalfall testen 
- Grenzwert testen (23:59/ 00:00)
- ungültige Uhrzeiten testen 
- anstatt 2 nummern einen string
- nullen weglassen 

2. parse_measurement
- Normalfall testen
- Spezialfall (bsp. 00:00 oder negative Temp)
- ungültige Eingaben 
- korrekter Output 3 Elemente mit ; getrennt 

3. filter_by_temperature
- Normalfall
- grenzwerte
- leere liste 
- doppelte messung 
- negative Messung 

4. average_temperature
- Normalfall
- nur ein wert
- stadtnamen typo (gros bzw klein)
- leere Liste
- Value error 
- Testwerte unverändert

5. hottest_measurements
- Normalfall
- einzelne messung 
- zwei höchstetemperaturen 
- leere Liste
- Testwerte unverändert

