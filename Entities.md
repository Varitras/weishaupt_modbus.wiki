# Entities

Every entity the integration can create, with the register or web-interface
value behind it. A heat pump entry with all five heating circuits switched on
creates 215 entities, 22 of them per heating circuit; its web
interface entry, on a WBB with the modulation switched off, adds 54. The tables below are generated from a
full setup of the integration, so they match the code they were built
from. Switched on in its options, the modulation adds the choice
*Hot water modulation* (*Wärmepumpe › Modulation*); an Evoblock's other
values are listed under [Web Interface](Web-Interface#what-it-reads).

## Which entities your heat pump gets

- **Heating circuits 2 to 5** only when switched on in the setup or under
  *Reconfigure* (see [[Installation and Setup]]). Circuit 1 is always there.
  A circuit's registers can answer even where the controller has
  no such circuit (circuits 2-4 on the WBB), with factory values,
  so the integration compares your choice with the
  controller's own setup and raises a repair notice where they differ.
- **Electrical power (33126)** only where the firmware serves the register,
  decided at the first poll after the integration starts.
- **Heating power** (the estimated heat output) is calculated from the power
  map you picked; it reads unknown when the map cannot be loaded (see
  [[How Data Updates]]).
- **Limit, bivalence and DHW bivalence temperature of the 2nd heat source**
  sit at 44104-44106 on a WBB or an Evoblock, as in the table, with the EP1/EP2
  configuration at 44102/44103. Some pumps (seen on a WWP LS) keep them at
  44102-44104, refuse 44105/44106 and have no EP1/EP2. The integration checks
  this each time it loads and reads and writes the right registers; there is
  no setting for it. On such a pump the two EP1/EP2 entities are not created.
  If the answers fit neither layout, the setup is retried. If all five
  registers are refused, these five entities are left out until a later load
  finds a layout.
- Any other register range the controller refuses keeps its entities, which
  read unavailable; only a refused system range (30001-30006) counts as a
  connection failure.
- **Web interface** entities exist only with a web interface entry (see
  [[Web Interface]]). They are listed as a WBB has them; the same page says
  what differs on an Evoblock.

Entities marked *disabled by default* are created but disabled; enable them
on the device page under the disabled entities. Two such registers
are in no Weishaupt data-point list: 31106 (per circuit) repeats
the circuit's operating mode, and 36801 has no known meaning and reads 0 on
the project's WBB. The yearly energies (36104 and the other `… Jahr` rows)
and the annual performance factor are disabled by default too: they read 0
on every controller seen so far (see [[How Data Updates]]).

## Reading the tables

- **Entity** is the name Home Assistant shows in English and, below in
  italics, in German. The entity ID follows from the device and the English name, for
  example `sensor.wh_system_outside_temperature`; a further heat pump's device
  postfix becomes part of it.
- **Register** is the Modbus address as Weishaupt's data-point list writes it:
  `3xxxx` input registers, `4xxxx` holding registers. Rows without a register
  are calculated or count something. The full register reference is in
  [[Modbus Register Reference (EN)|Modbus-Register-Reference-(EN)]].
- **Type, values, notes** names the type where it is not a plain sensor.
  *sensor (setting, read only)* is a register the controller would accept
  writes to, shown read only to spare its EEPROM.
- The values give the range and step the integration accepts for a number
  (where checked, the grid of the controller's own menu) and a select's
  options. The controller may allow less at the
  moment, for example *Automatic* and *Cooling* only with cooling enabled.
- **Switch** rows belong to a setpoint the controller can switch off: the
  number reads unknown while the setpoint is off, the switch turns it off and
  on again and restores the value it held.

## System

| Register | Entity | Unit | Type, values, notes |
|---|---|---|---|
| - | EEPROM writes (today)<br>*EEPROM-Schreibzugriffe (heute)* | - | diagnostic |
| - | EEPROM writes (total)<br>*EEPROM-Schreibzugriffe (gesamt)* | - | diagnostic |
| 30001 | Outside temperature<br>*Aussentemperatur* | °C |  |
| 30002 | Air intake temperature<br>*Luftansaugtemperatur* | °C |  |
| 30003 | Error<br>*Fehler* | - |  |
| 30004 | Warning<br>*Warnung* | - |  |
| 30005 | No error<br>*Fehlerfrei* | - |  |
| 30006 | Operation indicator<br>*Betriebsanzeige* | - |  |
| 40001 | System operation mode<br>*Systembetriebsart* | - | select; Automatic, Heating, Cooling, Summer, Standby, 2nd heat source |
| 40002 | PV setpoint<br>*Sollwert PV* | W | number; 0 to 65535, step 1 |

## Heat pump

| Register | Entity | Unit | Type, values, notes |
|---|---|---|---|
| - | Spread<br>*Spreizung* | °C | sensor (calculated) |
| - | Heating power<br>*Wärmeleistung* | W | sensor (calculated) |
| 33101 | Operation<br>*Betrieb* | - |  |
| 33102 | Error message<br>*Störmeldung* | - |  |
| 33103 | Power request<br>*Leistungsanforderung* | % |  |
| 33104 | Feed temperature<br>*Vorlauftemperatur* | °C |  |
| 33105 | Return flow temperature<br>*Rücklauftemperatur* | °C |  |
| 33106 | Evaporation temperature<br>*Verdampfungstemperatur* | °C |  |
| 33107 | Compressor suction gas temp<br>*Verdichtersauggastemp* | °C |  |
| 33108 | Hydraulic separator temperature<br>*Weichentemperatur* | °C |  |
| 33109 | Request(feed regenerative)<br>*Anforderung(Vorlauf regenerativ)* | °C |  |
| 33110 | Buffer temperature<br>*Puffertemperatur* | °C |  |
| 33111 | Outlet flow temperature (B7)<br>*Vorlauftemperatur Austritt (B7)* | °C |  |
| 33126 | Electrical power<br>*Elektrische Leistung* | W |  |
| 43101 | Configuration<br>*Konfiguration* | - | sensor (setting, read only); diagnostic |
| 43102 | Silent mode<br>*Ruhemodus* | - | sensor (setting, read only); diagnostic |
| 43103 | Pump operation mode<br>*Pumpe Einschaltart* | - | sensor (setting, read only); diagnostic |
| 43104 | Setpoint pump power Heating<br>*Sollwert Pumpe Leistung Heizen* | % | sensor (setting, read only); diagnostic |
| 43105 | Setpoint pump power Cooling<br>*Sollwert Pumpe Leistung Kühlen* | % | sensor (setting, read only); diagnostic |
| 43106 | Setpoint pump power Hot water<br>*Sollwert Pumpe Leistung Warmwasser* | % | sensor (setting, read only); diagnostic |
| 43107 | Setpoint pump power defrost<br>*Sollwert Pumpe Leistung Abtaubetrieb* | % | sensor (setting, read only); diagnostic |
| 43108 | Setpoint volume flow Heating<br>*Sollwert Volumenstrom Heizen* | m³/h | sensor (setting, read only); diagnostic |
| 43109 | Setpoint volume flow Cooling<br>*Sollwert Volumenstrom Kühlen* | m³/h | sensor (setting, read only); diagnostic |
| 43110 | Setpoint volume flow Hot water<br>*Sollwert Volumenstrom Warmwasser* | m³/h | sensor (setting, read only); diagnostic |

## Hot water

| Register | Entity | Unit | Type, values, notes |
|---|---|---|---|
| 32101 | Hot water setpoint temperature<br>*Warmwassersolltemperatur* | °C |  |
| 32102 | Hot water temperature<br>*Warmwassertemperatur* | °C |  |
| 42101 | HW_Configuration<br>*WW_Konfiguration* | - | sensor (setting, read only); diagnostic |
| 42102 | Hot water Push<br>*Warmwasser Push* | - | select; off, 5 min, 10 min, … (49 in all) …, 230 min, 235 min, 240 min |
| 42103 | Hot water normal<br>*Warmwasser Normal* | °C | number; 20 to 80, step 0.5; at least Hot water lowering |
| 42104 | Hot water lowering<br>*Warmwasser Absenk* | °C | number; 10 to 80, step 0.5; at most Hot water normal |
| 42105 | SG Ready increase<br>*SG Ready Anhebung* | °C | number; 0 to 30, step 0.5 |
| 42105 | SG Ready increase active<br>*SG Ready Anhebung aktiv* | - | switch; switches the setpoint off and on |

## Heating circuit 1 (2 to 5 alike)

Circuits 2 to 5 have the same entities on the devices *WH Heating circuit2* to *WH Heating circuit5*, each register 100 above the one of the circuit before (41103 → 41203 → 41303 …), the names carrying the circuit's number (*Room temperature 2*, *Raumtemperatur 2*; the unnamed register as *Adr. 31206*).

| Register | Entity | Unit | Type, values, notes |
|---|---|---|---|
| 31101 | Room setpoint temperature<br>*Raumsolltemperatur* | °C |  |
| 31102 | Room temperature<br>*Raumtemperatur* | °C |  |
| 31103 | Room humidity<br>*Raumfeuchte* | % |  |
| 31104 | Heat circuit feed setpoint temperature<br>*HZ_Vorlaufsolltemperatur* | °C |  |
| 31105 | Heat circuit feed temperature<br>*HZ_Vorlauftemperatur* | °C |  |
| 31106 | Adr. 31106 | - | disabled by default, diagnostic |
| 41101 | Heating circuit configuration<br>*HZ_Konfiguration* | - | sensor (setting, read only); diagnostic |
| 41102 | Request type<br>*Anforderung Typ* | - | select; off, weather-guided, Room control, constant |
| 41103 | Operation mode<br>*Betriebsart* | - | select; Automatic, Comfort, Normal, Lowering mode, Standby |
| 41104 | Pause / Party | - | select; Pause 12.0h, Pause 11.5h, Pause 11.0h, … (49 in all) …, Party 11.0h, Party 11.5h, Party 12.0h |
| 41105 | Room setpoint temperature comfort<br>*Raumsolltemperatur Komfort* | °C | number; 16 to 28, step 0.5; at least Room setpoint temperature normal |
| 41106 | Room setpoint temperature normal<br>*Raumsolltemperatur Normal* | °C | number; 16 to 28, step 0.5; at least Room setpoint temperature lowering, at most Room setpoint temperature comfort |
| 41107 | Room setpoint temperature lowering<br>*Raumsolltemperatur Absenk* | °C | number; 16 to 28, step 0.5; at most Room setpoint temperature normal |
| 41108 | Heating curve<br>*Heizkennlinie* | - | number; 0.05 to 1.5, step 0.05 |
| 41109 | Summer winter changeover<br>*Sommer Winter Umschaltung* | °C | number; 3 to 30, step 0.5 |
| 41109 | Summer winter changeover active<br>*Sommer Winter Umschaltung aktiv* | - | switch; switches the setpoint off and on |
| 41110 | Heating constant temperature<br>*Heizen Konstanttemperatur* | °C | number; 7 to 66, step 0.5 |
| 41110 | Heating constant temperature active<br>*Heizen Konstanttemperatur aktiv* | - | switch; switches the setpoint off and on |
| 41111 | Heating constant temp. lowering<br>*Heizen Konstanttemp Absenk* | °C | number; 7 to 66, step 0.5 |
| 41111 | Heating constant temp. lowering active<br>*Heizen Konstanttemp Absenk aktiv* | - | switch; switches the setpoint off and on |
| 41112 | Cooling constant temperature<br>*Kühlen Konstanttemperatur* | °C | number; 7 to 30, step 0.5 |
| 41112 | Cooling constant temperature active<br>*Kühlen Konstanttemperatur aktiv* | - | switch; switches the setpoint off and on |

## 2nd heat source

| Register | Entity | Unit | Type, values, notes |
|---|---|---|---|
| 34101 | Status 2nd heat source<br>*Status 2. WEZ* | - |  |
| 34102 | Operation hours 2nd heat source<br>*Betriebsstunden 2. WEZ* | h |  |
| 34103 | Switching cycles 2nd heat source<br>*Schaltspiele 2. WEZ* | - |  |
| 34104 | Status E-Heater 1<br>*Status E-Heizung 1* | - |  |
| 34105 | Status E-Heater 2<br>*Status E-Heizung 2* | - |  |
| 34106 | Operation hours E1<br>*Betriebsstunden E1* | h |  |
| 34107 | Operation hours E2<br>*Betriebsstunden E2* | h |  |
| 44101 | W2_Configuration<br>*W2_Konfiguration* | - | sensor (setting, read only); diagnostic |
| 44102 | Configuration EP1<br>*Konfiguration EP1* | - | sensor (setting, read only); diagnostic |
| 44103 | Configuration EP2<br>*Konfiguration EP2* | - | sensor (setting, read only); diagnostic |
| 44104 | Limit temperature<br>*Grenztemperatur* | °C | number; -25 to 40, step 0.5 |
| 44104 | Limit temperature active<br>*Grenztemperatur aktiv* | - | switch; switches the setpoint off and on |
| 44105 | Bivalence temperature<br>*Bivalenztemperatur* | °C | number; -20 to 40, step 0.5 |
| 44106 | Bivalence temperature HW<br>*Bivalenztemperatur WW* | °C | number; -20 to 40, step 0.5 |

## Statistics

| Register | Entity | Unit | Type, values, notes |
|---|---|---|---|
| - | Annual performance factor<br>*Jahresarbeitszahl* | - | sensor (calculated); disabled by default |
| - | Monthly performance factor<br>*Monatsarbeitszahl* | - | sensor (calculated) |
| - | Daily performance factor yesterday<br>*Tagesarbeitszahl gestern* | - | sensor (calculated) |
| - | Daily performance factor today<br>*Tagesarbeitszahl heute* | - | sensor (calculated) |
| 36101 | Total energy today<br>*Gesamt Energie heute* | kWh |  |
| 36102 | Total energy yesterday<br>*Gesamt Energie gestern* | kWh |  |
| 36103 | Total energy month<br>*Gesamt Energie Monat* | kWh |  |
| 36104 | Total energy year<br>*Gesamt Energie Jahr* | kWh | disabled by default |
| 36201 | Heating energy today<br>*Heizen Energie heute* | kWh |  |
| 36202 | Heating energy yesterday<br>*Heizen Energie gestern* | kWh |  |
| 36203 | Heating energy month<br>*Heizen Energie Monat* | kWh |  |
| 36204 | Heating energy year<br>*Heizen Energie Jahr* | kWh | disabled by default |
| 36301 | Hot water energy today<br>*Warmwasser Energie heute* | kWh |  |
| 36302 | Hot water energy yesterday<br>*Warmwasser Energie gestern* | kWh |  |
| 36303 | Hot water energy month<br>*Warmwasser Energie Monat* | kWh |  |
| 36304 | Hot water energy year<br>*Warmwasser Energie Jahr* | kWh | disabled by default |
| 36401 | Cooling energy today<br>*Kühlen Energie heute* | kWh |  |
| 36402 | Cooling energy yesterday<br>*Kühlen Energie gestern* | kWh |  |
| 36403 | Cooling energy month<br>*Kühlen Energie Monat* | kWh |  |
| 36404 | Cooling energy year<br>*Kühlen Energie Jahr* | kWh | disabled by default |
| 36501 | Defrost energy today<br>*Abtauen Energie heute* | kWh |  |
| 36502 | Defrost energy yesterday<br>*Abtauen Energie gestern* | kWh |  |
| 36503 | Defrost energy month<br>*Abtauen Energie Monat* | kWh |  |
| 36504 | Defrost energy year<br>*Abtauen Energie Jahr* | kWh | disabled by default |
| 36601 | Total energy II today<br>*Gesamt Energie II heute* | kWh |  |
| 36602 | Total energy II yesterday<br>*Gesamt Energie II gestern* | kWh |  |
| 36603 | Total energy II month<br>*Gesamt Energie II Monat* | kWh |  |
| 36604 | Total energy II year<br>*Gesamt Energie II Jahr* | kWh | disabled by default |
| 36701 | Electr. energy today<br>*Elektr. Energie heute* | kWh |  |
| 36702 | Electr. energy yesterday<br>*Elektr. Energie gestern* | kWh |  |
| 36703 | Electr. energy month<br>*Elektr. Energie Monat* | kWh |  |
| 36704 | Electr. energy year<br>*Elektr. Energie Jahr* | kWh | disabled by default |
| 36801 | Adr. 36801 | - | disabled by default, diagnostic |

## Input/output

| Register | Entity | Unit | Type, values, notes |
|---|---|---|---|
| 35101 | SG-Ready 1 | - |  |
| 35102 | SG-Ready 2 | - |  |
| 35103 | Input H1.2<br>*Eingang H1.2* | - |  |
| 35104 | Input H1.3<br>*Eingang H1.3* | - |  |
| 35105 | Input H1.4<br>*Eingang H1.4* | - |  |
| 35106 | Input H1.5<br>*Eingang H1.5* | - |  |
| 35107 | Input DE1<br>*Eingang DE1* | - |  |
| 35108 | Input DE2<br>*Eingang DE2* | - |  |
| 45101 | Conf. Input SGR1<br>*Konf. Eingang SGR1* | - | sensor (setting, read only); diagnostic |
| 45102 | Conf. Input SGR2<br>*Konf. Eingang SGR2* | - | sensor (setting, read only); diagnostic |
| 45103 | Conf. Input H1.2<br>*Konf. Eingang H1.2* | - | sensor (setting, read only); diagnostic |
| 45104 | Conf. Input H1.3<br>*Konf. Eingang H1.3* | - | sensor (setting, read only); diagnostic |
| 45105 | Conf. Input H1.4<br>*Konf. Eingang H1.4* | - | sensor (setting, read only); diagnostic |
| 45106 | Conf. Input H1.5<br>*Konf. Eingang H1.5* | - | sensor (setting, read only); diagnostic |
| 45107 | Conf. Input DE1<br>*Konf. Eingang DE1* | - | sensor (setting, read only); diagnostic |
| 45108 | Conf. Input DE2<br>*Konf. Eingang DE2* | - | sensor (setting, read only); diagnostic |

## Web interface

On the device *WH Web interface* of the web interface's entry. A value is found by its title on the page, in German or, set below in italics, in English.

### Info › Wärmepumpe

| Title on the page | Entity | Unit | Type, values, notes |
|---|---|---|---|
| Außengerät Variante<br>*variant* | Outdoor unit variant<br>*Außengerät Variante* | - | diagnostic |
| Betriebsstd. Verdichter<br>*operating hours compresso* | Compressor operating hours<br>*Betriebsstunden Verdichter* | h |  |
| Drehzahl Pumpe M1<br>*pump speed* | Pump M1 speed<br>*Drehzahl Pumpe M1* | % |  |
| Druckgastemperatur<br>*PR GAS TEMP* | Discharge gas temperature<br>*Druckgastemperatur* | °C |  |
| EVI Sauggastemperatur<br>*EVI SUC G T* | EVI suction gas temperature<br>*EVI-Sauggastemperatur* | °C |  |
| Expansionsventil AG Eintr<br>*INLET TEMP* | Outdoor unit expansion valve inlet<br>*Expansionsventil Außengerät Eintritt* | °C |  |
| Hochdruck<br>*HIGH PRESS* | High pressure<br>*Hochdruck* | bar |  |
| Ist Leistung<br>*power actual* | Actual output<br>*Ist-Leistung* | kW |  |
| Kondensationstemperatur<br>*CONDENS TEMP* | Condensing temperature<br>*Kondensationstemperatur* | °C |  |
| Kältemittel IG Austritt<br>*COOLA OUTLET* | Indoor unit refrigerant outlet<br>*Kältemittel Innengerät Austritt* | °C |  |
| Mitteldruck<br>*AVER PRESS* | Intermediate pressure<br>*Mitteldruck* | bar |  |
| Niederdruck<br>*LOW PRESS* | Low pressure<br>*Niederdruck* | bar |  |
| Schaltdifferenz dynamisch<br>*dynamic switching* | Dynamic switching difference<br>*Schaltdifferenz dynamisch* | K |  |
| Schaltspiele Abtauen<br>*switching defrost* | Defrost cycles<br>*Schaltspiele Abtauen* | - |  |
| Schaltspiele Verdichter<br>*switchings compressor* | Compressor starts<br>*Schaltspiele Verdichter* | - |  |
| Soll Leistung<br>*power set* | Target output<br>*Soll-Leistung* | kW |  |
| Solltemperatur<br>*setpoint* | Heat pump setpoint temperature<br>*Solltemperatur Wärmepumpe* | °C |  |
| Stellung Umschaltventil<br>*change valve* | Diverter valve position<br>*Stellung Umschaltventil* | - |  |
| Sättigungstemperatur EVI<br>*SATURAT TEMP* | EVI saturation temperature<br>*Sättigungstemperatur EVI* | °C |  |
| Verdichter<br>*compressor* | Compressor speed<br>*Drehzahl Verdichter* | rpm |  |
| Version WWP-EC WBB<br>*version WWP-EC WBB* | WWP-EC WBB version<br>*Version WWP-EC WBB* | - | diagnostic |
| Version WWP-SG | WWP-SG version<br>*Version WWP-SG* | - | diagnostic |
| Volumenstrom<br>*volume flow* | Flow rate<br>*Volumenstrom* | m³/h |  |
| Wärmetauscher AG Austrit<br>*OUTLET TEMP* | Outdoor unit heat exchanger outlet<br>*Wärmetauscher Außengerät Austritt* | °C |  |
| Öffnungsgrad EVI<br>*DEG OP EVI* | EVI valve opening<br>*Öffnungsgrad EVI* | % |  |
| Öffnungsgrad EXV Heizen<br>*DEG OP EXV H* | EXV opening heating<br>*Öffnungsgrad EXV Heizen* | % |  |
| Öffnungsgrad EXV Kühlen<br>*DEGOPEXVCOOL* | EXV opening cooling<br>*Öffnungsgrad EXV Kühlen* | % |  |
| Ölsumpftemperatur<br>*OIL SUMP T* | Oil sump temperature<br>*Ölsumpftemperatur* | °C |  |
| Überhitzung EVI<br>*EXCESS H EVI* | Superheat EVI<br>*Überhitzung EVI* | K |  |
| Überhitzung Heizen<br>*EXCESS HEAT* | Superheat heating<br>*Überhitzung Heizen* | K |  |
| Überhitzung Verdichter<br>*EXCESS H COM* | Superheat compressor<br>*Überhitzung Verdichter* | K |  |

### Info › Statistik

| Title on the page | Entity | Unit | Type, values, notes |
|---|---|---|---|
| JAZ Jahr<br>*COP YEAR* | Annual performance factor<br>*Jahresarbeitszahl* | - |  |
| JAZ gesamt<br>*JAZ* | Total performance factor<br>*Arbeitszahl gesamt* | - |  |
| elektrische Energie Jahr<br>*ELECTRICAL ENERGY YEAR* | Electr. energy year<br>*Elektr. Energie Jahr* | kWh |  |
| elektrische Energie Monat<br>*ELECTRICAL ENERGY MONTH* | Electr. energy month<br>*Elektr. Energie Monat* | kWh |  |
| elektrische Energie Tag<br>*ELECTRICAL ENERGY DAY* | Electr. energy today<br>*Elektr. Energie heute* | kWh |  |
| th. Energie Heizen Jahr<br>*heat consuption year* | Heating energy year<br>*Heizen Energie Jahr* | kWh |  |
| th. Energie Heizen Monat<br>*heat consuption month* | Heating energy month<br>*Heizen Energie Monat* | kWh |  |
| th. Energie Heizen Tag<br>*heat consuption day* | Heating energy today<br>*Heizen Energie heute* | kWh |  |
| th. Energie WW Jahr<br>*hot water consuption year* | Hot water energy year<br>*Warmwasser Energie Jahr* | kWh |  |
| th. Energie WW Monat<br>*hot water consuption mont* | Hot water energy month<br>*Warmwasser Energie Monat* | kWh |  |
| th. Energie WW Tag<br>*hot water consuption day* | Hot water energy today<br>*Warmwasser Energie heute* | kWh |  |
| th. Energie gesamt Jahr<br>*consuption year* | Total energy year<br>*Gesamt Energie Jahr* | kWh |  |
| th. Energie gesamt Monat<br>*consuption months* | Total energy month<br>*Gesamt Energie Monat* | kWh |  |
| th. Energie gesamt Tag<br>*consuption day* | Total energy today<br>*Gesamt Energie heute* | kWh |  |

### Wärmepumpe › Heizen

| Title on the page | Entity | Unit | Type, values, notes |
|---|---|---|---|
| Leistungsbegrenzung<br>*output limit* | Heating power limit<br>*Leistungsbegrenzung Heizen* | % | number; 10 to 100, step 1; configuration |
| Schaltdifferenz<br>*switching difference* | Heating switching difference<br>*Schaltdifferenz Heizen* | K | diagnostic |

### About the polling and the settings written

| Entity | Unit | Type, values, notes |
|---|---|---|
| Answer time<br>*Antwortzeit* | s | diagnostic |
| Failed reads<br>*Fehlgeschlagene Abrufe* | - | diagnostic |
| Incomplete pages<br>*Unvollständige Seiten* | - | diagnostic |
| Logins<br>*Anmeldungen* | - | diagnostic |
| Requests<br>*Anfragen* | - | diagnostic |
| Settings written (today)<br>*Geschriebene Einstellungen (heute)* | - | diagnostic |
| Settings written (total)<br>*Geschriebene Einstellungen (gesamt)* | - | diagnostic |
