Wanneer je de ESP01 in een voetje hebt gemonteerd, is programmeren gemakkelijk: 
* Haal de ESP01 uit het voetje, 
* Stop hem in de ESP01 adapter, 
* Plaats een jumper tussen GND en D0
* Plaats de ESP01 adapter in een USB-poort van je computer
* Check het compoortnummer van de ESP01 adapter met Apparaatbeheer (bijv. COM7)
* Start de Arduino software
* Stel Arduino in op generic ESP8266 en het juiste poortnummer
* Laad ESP01WifiManager.ino
* Schets-> Upload

Indien je de ESP01 hebt vastgesoldeerd op de Alternatieve Besturingsprint, gaat programmeren als volgt.
Benodigdheden:
* twee jumpers (of twee korte kabeltjes female-female)
* drie kabeltjes male-female
* een usb kabel die past op de ESP01-adapter
![Programmeren van de ESP01 in circuit](https://github.com/CharlesVanDen/Woordklok/blob/master/img/prg_esp_in_circuit.jpg)
Stappen:
* Schakel de voeding van de klok uit
* Plaats een jumper over de aansluitingen GND en RESET van JP2 (roze in de afbeelding)
* Plaats een jumper over de aansluitingen D0 en G van SV1 (roze in de afbeelding)
* Verbind aansluiting G van SV1 met GND van de ESP01 adapter (zwart in de afbeelding)
* Verbind aansluiting Rx van SV1 met RXD van de ESP01 adapter (rood in de afbeelding)
* Verbind aansluiting Tx van SV1 met TXD van de ESP01 adapter (blauw in de afbeelding)
* Schakel de voeding van de klok in
* Verbind de ESP01 adapter met je computer d.m.v. een USB kabel
* Check het compoortnummer van de ESP01 adapter met Apparaatbeheer (bijv. COM7)
* Start de Arduino software
* Stel Arduino in op generic ESP8266 en het juiste poortnummer
* Laad ESP01WifiManager.ino
* Schets-> Upload
* Schakel de voeding van de klok uit
* Verwijder de jumpers en de kabeltjes
* Schakel de klok weer in


