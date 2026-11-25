# Firmware-Changelog

## 23.11.2026

- Konfigurationsfelder für die zuletzt geschriebene Map (ID und Schreibdatum) hinzugefügt und in TunerStudio ausgeblendet. Die schreibgeschützten Felder aus dem OTP-Speicher um OpenBLT-Version, Herstellerkennung und Datum der Erstprogrammierung erweitert und das Programmier-Skript `bin/make_hw_rev_otp.py` entsprechend angepasst (DP-33).
- Beim Leerlauf-Autotune wird die Gasgriffposition während der Messung virtuell auf 0 % gesetzt. Der Parameter `atIdleBaseMaxTgs` ist dadurch entfallen.
- Eine Korrektur aus dem rusEFI-Fork übernommen: Der Übergang der Leerlaufstellerposition vom Start- auf den Laufwert (IAC-Taper) wird nun ab dem Ende des Startvorgangs gezählt.

## 19.11.2026

- Die Fehlerbits `hasFirmwareError` und `hasConfigError` als Ausgabekanäle für die App hinzugefügt. Sie melden nur Fehler, die ausschließlich ein Neustart behebt (DP-17, DP-21). Eine Änderung von `useWidebandSensor` fordert nun einen Neustart an (DP-17).
- Die per CAN an den Tacho übertragene Drehzahl über einen einstellbaren Filter geglättet (`canRpmFilterAlpha`, Standardwert 0,2). Bei stehendem Motor fällt der Wert sofort auf null; die Regelpfade verwenden weiterhin die ungefilterte Drehzahl (DP-32).
- Die Behandlung der schreibgeschützten ID-Felder korrigiert: Sie werden nur noch beim Booten, beim Zurücksetzen auf Standardwerte und beim Burn gesetzt, damit die Rücklese-Prüfung der Web-App gelingt.

## 18.11.2026

- Die Hardware-Revision aus dem OTP-Speicher als schreibgeschütztes Feld hinzugefügt. Ohne gültigen OTP-Block wird `UNPROGRAMMED` bzw. `INVALID` angezeigt. Für die Programmierung in der Fertigung das Skript `bin/make_hw_rev_otp.py` hinzugefügt.
- Den TunerStudio-Befehl „Hard Reset“ hinzugefügt: Er startet das Steuergerät möglichst wie nach einer Stromtrennung neu und löscht dabei Backup-Domain und RTC, Backup-SRAM, Reset-Flags und OpenBLT-Parameter.
- Die Feldlängen der ID-Anzeige in TunerStudio korrigiert.
- CI: Die Berechtigungen des Workflows korrigiert.

## 17.11.2026

- Eigene Live-Daten eingeführt: Die Autotune-Statusbits sowie die Anzeigen für Kühlmittellüfter, Chassis-Lüfter, Kühlmittelpumpe und Tankentlüftungsventil (CFC/CCFC/CPC/PRGSEL) laufen nun als TunerStudio-Ausgabekanäle statt über die persistente Konfiguration. Die Autotune-Dialoge um passende Anzeigen ergänzt.
- Eine nur im RAM liegende TunerStudio-Seite 4 für die Autotune-Ergebnistabellen hinzugefügt (schreibgeschützt, analog zu LTFT). Dafür wurde der rusEFI-Fork um eine vierte Konfigurationsseite erweitert.
- Die Hardware-ID (96-Bit-UID des STM32) als schreibgeschütztes Feld unter den Fahrzeuginformationen hinzugefügt.
- Beim Einschalten des Tempomaten wird im rusEFI-Fork kein PID-Offset mehr aufgeschaltet.
- CI: Generierte Dateien werden nur noch auf `touring` gepusht.

## 16.11.2026

- Für das Wiederaufnehmen und Erhöhen der Tempomat-Sollgeschwindigkeit eine einstellbare Rampe hinzugefügt (`cruiseSetpointRampRate`), damit die Drosselklappe nicht schlagartig öffnet.
- Den Tempomat-PID-Regler im rusEFI-Fork verbessert: Die Reglergrenzen korrigiert und die Regelung bei der Übernahme nicht mehr bei null starten lassen. Das Tempomat-Menü in TunerStudio korrigiert.
- Die Board-Einstellungen an den Imperial-Modus angepasst: Geschwindigkeitswerte werden je nach Anzeigeeinstellung in km/h oder mph dargestellt.
- Die MAP-Anzeige korrigiert, die zuvor Temperaturen statt Drücken anzeigte.

## 11.11.2026

- Die Drosselklappen-Tabellen der Fahrmodi (Road, Rain, Sport, Track) um eine Nachkommastelle genauer gemacht.

## 21.10.2026

- Die Nachlaufsteuerung des Kühlmittellüfters überarbeitet: Abschalttemperatur und maximale Nachlaufzeit gelten nur noch bei ausgeschalteter Zündung. Solange der Motor läuft oder der Lüfter bei stehendem Motor laufen darf, gilt die normale Geschwindigkeits- und Temperaturhysterese. Ein- und Ausschaltbedingung verwenden nun dasselbe Nachlauffenster und widersprechen sich dadurch nicht mehr.
- Eine Änderung aus dem rusEFI-Fork übernommen: Die Kraftstoffberechnung beim Start zählt die Umdrehungen ab der Phasensynchronisation, da vor dem eigentlichen Start teilweise bereits einige Umdrehungen ablaufen.

## 20.10.2026

- Beim Leerlauf-Autotune die Abbruchbedingung bei Erreichen der maximalen Kühlmitteltemperatur und die Startbedingung zum IAC-Taper entfernt. Werden die Laufbedingungen verletzt, wird die Sitzung verworfen und die Tabelle ohne Burn auf den Stand vor dem Start zurückgesetzt. Die Starttemperatur einer Leerlauf-Autotune-Sitzung wird nun dauerhaft gespeichert.
- Beim Burn übernehmen alle Einträge oberhalb des höchsten Stützpunkts unter `atIdleBaseMaxCLT` dessen Wert. Bisher wurde der Stützpunkt verwendet, der 100 °C am nächsten liegt.

## 16.10.2026

- Die Kurzzeit-Lambdaregelung (STFT) abhängig von `useWidebandSensor` geschaltet: aktiv mit Breitbandsonde, deaktiviert ohne.

## 15.10.2026

- Die Breitband-Einstellung in die Fahrzeuginformationen verschoben. Ohne Breitbandsonde werden die Heizungen der Schmalbandsonden an D15/D14 angesteuert, mit Breitbandsonde bleiben sie deaktiviert. Der zweite CAN-Breitbandeingang ist nun deaktiviert.
- Eine einstellbare Schwelle für die Tempomatunterbrechung durch die Fußbremse hinzugefügt (`ccFootBrakeDisengageThreshold`, Standardwert 50 auf dem Rohwert aus CAN-Frame `0x324`), damit Vibrationen am Bremspedal den Tempomaten nicht abschalten.
- Die Seitenständer-Meldung erscheint wieder im Display, wenn ein Gang eingelegt ist.

## 14.10.2026

- Seitenständerschalter und Tankentlüftungsventil als verbaute Ausstattung konfigurierbar gemacht. Ohne Seitenständerschalter wird der Ständer nie als ausgeklappt gemeldet, ohne Tankentlüftungsventil bleibt dessen Ansteuerung aus.

## 13.10.2026

- Das Speichern des Autotunes beim Abschalten verbessert: Steht bereits ein Schreibvorgang an, wird kein zusätzlicher Burn angefordert.
- Einen Befehl hinzugefügt, der die Lüfterübersteuerung per Gasgriff für fünf Sekunden sperrt, damit sie während der Gasgriffkalibrierung nicht auslöst.
- Das Abschalten des Kühlmittellüfters während des Leerlauf-Autotunes wurde am selben Tag wieder zurückgenommen.

## 12.10.2026

- Das Konfigurationsbit `useWidebandSensor` hinzugefügt: Es schaltet zwischen CAN-Breitbandsonde (rusEFI-Wideband an CAN1) und Schmalbandsonden an PA7/PA6 um. Standardmäßig ist die Breitbandsonde ausgewählt.

## 08.10.2026

- Ein Leerlauf-Autotune hinzugefügt: Es lernt die Leerlaufstellerposition über der Kühlmitteltemperatur aus der geschlossenen Leerlaufregelung, mit wählbarer Änderungsträgheit, Änderungsgrenzen, automatischem Übernehmen und Brennen, TunerStudio-Befehlen und eigenem Menü.
- Beim Burn erhalten die Einträge oberhalb von etwa 100 °C den Wert des 100-°C-Stützpunkts, alle Zellen werden um 0,5 % angehoben, und das Kennfeld für die Leerlaufstellerposition im Schubbetrieb wird daraus abgeleitet.

## 05.10.2026

- Eine Race Condition beim Abschalten behoben: Solange ein Konfigurationsschreibvorgang aussteht, bleibt das Steuergerät per CAN wach, und das Autotune fordert keinen weiteren Burn an.

## 30.09.2026

- Ein beim Einschalten bereits gedrückter Tempomatschalter wird nicht mehr als Betätigung gewertet. Für die Annahme muss zusätzlich der Motor laufen; die Mindestlaufzeit wurde von zehn auf fünf Sekunden verkürzt.

## 28.09.2026

- Die Synchronisations-Lückenverhältnisse für den Bosch-Quick-Start-Nockenwellengeber erweitert, da die Drehzahlschwankungen des V2 beim Starten die Verhältnisse knapp aus dem Standardtoleranzbereich schieben.

## 24.09.2026

- Die Autotune-Standardwerte angepasst: Automatisches Übernehmen und Brennen sind standardmäßig aktiv, das Übernahmeintervall beträgt fünf Sekunden und die Totbänder wurden verkleinert.
- Eine automatische Wahl der Zelländerungsträgheit hinzugefügt: „Normal“ mit Breitbandsonde, „Hoch“ mit Schmalbandsonden.

## 23.09.2026

- Über den Merge von PR #13 ein internes VE-Autotune für vorderen und hinteren Zylinder hinzugefügt. Messwerte werden um die einstellbare Lambda-Laufzeit (Kennfeld über Drehzahl und Last) verzögert ausgewertet, bilinear auf die umliegenden Zellen verteilt und gewichtet gemittelt. Einstellbar sind Lernbedingungen, fünf Stufen der Zelländerungsträgheit, maximale absolute und prozentuale Änderung, automatisches Übernehmen in den RAM und automatisches Brennen beim Abschalten. Ohne Breitbandsonde werden während der Sitzung das Lambda-Ziel auf 14,6/14,7 gesetzt und die Zündung um 4° zurückgenommen; danach wird beides wiederhergestellt. Dazu gehören TunerStudio-Befehle, ein Autotune-Menü im Setup und temporäre Tabellen für den Datenaustausch mit der App.
- Den USB-Herstellernamen auf Don Performance GmbH gesetzt.

## 31.08.2026

- Die erweiterte automatische Dekompression (ACR) um Bosch-Quick-Start-Kompatibilität ergänzt: Bei ausgewähltem Bosch Quick Start wird der Nockenwellen-Synchronisationszähler verwendet, bei anderen Modi weiterhin der MAP-Synchronisationszähler.

## 24.08.2026

- VE-Analyse für den vorderen Zylinder verwendet nun die STFT-Korrektur der zugehörigen Bank 2 statt der des hinteren Zylinders.

## 10.08.2026

- Die Einstellungen für Kühlung, Tankentlüftung, Motorbremse und Vmax in das TunerStudio-Setup-Menü verschoben und dort Live-Informationen zum Fahrmodus ergänzt.
- TunerStudio-Eingabegrenzen angepasst: VE-Kennfeldwerte auf 0–200 %, temperaturabhängige Leerlauf-Sollwerte auf 600–2.000 U/min und Gemisch-Zielwerte bei AFR-Anzeige auf 9–16.
- Lua-Skripting, Lua-Lookup, WLAN und Getriebesteuerung deaktiviert.
- Die eigene UDS-Download-/Reflash-Unterstützung und die Umschaltung von UDS auf TunerStudio über CAN mit dynamischer CAN-ID-Zuordnung entfernt. Die reguläre UDS-Diagnose und der Einstieg in OpenBLT bleiben erhalten.
- Das Leerlauf-Zündkennfeld über Drehzahl und Kühlmitteltemperatur auf die ursprüngliche reine Drehzahlkennlinie zurückgesetzt. Das zweidimensionale Kennfeld für die Leerlaufstellerposition im Schubbetrieb bleibt erhalten.
- Die eigene Zuordnung eines separaten internen Flash-Bereichs für Langzeit-Kraftstoffkorrekturen entfernt.
- Die Unterstützung eines vom Empfänger angeforderten Frame-Mindestabstands größer null im rusEFI-CAN-Streaming-Pfad zurückgenommen. Die Zeitsteuerung der UDS-Antworten des Boards bleibt erhalten.

## 07.08.2026

- Die fehlerabhängige Aktivierung der Motorkontrollleuchte deaktiviert. Bei stehendem Motor bleibt die Leuchte angefordert; die überwachten Fehler schalten sie bei laufendem Motor nicht mehr ein.

## 06.08.2026

- PR #12 übernommen: Die Gangerkennung nach dem nächstliegenden Messwert durch feste Rohspannungsbereiche, einen engeren Neutralbereich und den Zustand „Gang unbekannt“ ersetzt. Das Ergebnis an die TunerStudio-Ganganzeige angebunden und die konkurrierende übersetzungsbasierte Erkennung deaktiviert.
- Eine CAN-Anforderung für die Motorkontrollleuchte bei stehendem Motor oder vorhandenem überwachten Fehler hinzugefügt. Die fehlerabhängige Aktivierung wurde am folgenden Tag wieder entfernt.
- Frühzeitige CAN-TX-Pull-ups hinzugefügt, damit PD1 bereits vor der CAN-Initialisierung rezessiv bleibt.
- Die Einbindung der Erkennung von Schreibzugriffen auf das vordere VE-Kennfeld durch eine boardspezifische Überschreibung korrigiert. (Vermutlich die tuning Erkennung bzgl. autotune / STFT)

## 05.08.2026

- Die Vmax-Begrenzung an das Ende der Drosselklappensollwertberechnung verlagert. Fortschreitendes Schließen oberhalb des Grenzwerts, eine Freigabehysterese von 2 km/h, langsames Wiederöffnen und das Beibehalten der letzten gültigen Geschwindigkeit bei ungültigem Sensorsignal während der Begrenzung hinzugefügt.
- Die Kühlungsübersteuerung per Gasgriff auf die Kühlmittelpumpe erweitert, sodass sie gemeinsam mit dem Lüfter betrieben wird. Beide manuellen Übersteuerungen werden bei aktivem Motor zurückgesetzt.

## 03.08.2026

- PR #10 übernommen: Schreibzugriffe auf das VE-Kennfeld des vorderen Zylinders werden nun von der Tuning-Erkennung berücksichtigt. Das umgekehrte Verhalten von „Detect Tuning and Suspend“ korrigiert.
- Die Auswahl des AFR-/Lambda-Zielkennfelds in VE Analyze korrigiert.

## 29.07.2026

- Die Breitbandlambda-Standardwerte auf zwei rusEFI-CAN-Eingänge an CAN1 geändert und die AFR-Mittelung beziehungsweise Glättung deaktiviert.

## 28.07.2026

- Einen einstellbaren Geschwindigkeitsbegrenzer hinzugefügt, der oberhalb von Vmax den Drosselklappensollwert reduziert und die Drosselklappe über einen einstellbaren weichen Begrenzungsbereich schließt. Der Begrenzer ist standardmäßig deaktiviert.

## 24.07.2026

- Die Begrenzung der Drosselklappenschließgeschwindigkeit als positionsabhängige Kennlinie mit separatem TunerStudio-Editor wieder eingeführt. Bei Schließraten kleiner oder gleich null bleibt unmittelbares Schließen erhalten.
- Die VE-Berechnung des vorderen Zylinders korrigiert, sodass sie die ausgewählte alternative VE-Lastachse berücksichtigt.

## 16.07.2026

- Die Lüfterübersteuerung per Gasgriff so angepasst, dass sie einen bereits temperaturbedingt laufenden Lüfter nicht übernimmt und das Steuergerät beim Abschalten nicht unnötig wachhält.
- Für die Annahme des Tempomat-Einschalters mehr als zehn Sekunden Motorlaufzeit vorausgesetzt. Bereitschaft ab 16 km/h über der Sollgeschwindigkeit hinzugefügt und die Wiederaufnahme gesperrt, wenn die gespeicherte Sollgeschwindigkeit mindestens 24 km/h über der aktuellen Geschwindigkeit liegt. Das SET-Verhalten oberhalb der Sollgeschwindigkeit verbessert.
- Die Leerlaufstellerposition im Schubbetrieb zu einem Kennfeld über Drehzahl und Kühlmitteltemperatur erweitert, einschließlich passendem TunerStudio-Editor.
- Eine Behandlung des beobachteten ABS-/Geschwindigkeitsfehlerbits in CAN-Frame `0x124` hinzugefügt: Bei dieser Fehleranzeige werden die Radschlupfdaten ungültig und die gemeldete Geschwindigkeit wird auf null gesetzt.
- Das bisher fest gesetzte höchstwertige Bit im Motorstatus-CAN-Byte gelöscht; die ausdrückliche Ansteuerung der Motorkontrollleuchte folgte im August.

## 10.07.2026

- Die manuelle Umschaltung des Kühlmittellüfters durch Halten des Gasgriffs über 95 % für mehr als drei Sekunden bei stehendem Motor hinzugefügt und die entsprechende Funktion per Merge übernommen. Jeder Haltevorgang löst einmal aus; beim Motorstart wird die manuelle Übersteuerung zurückgesetzt.
- Die CAN-Übertragung um den tatsächlichen Seitenständerzustand neben dem Tempomatstatus ergänzt und die Motorstatus-Bits angepasst.

## 08.07.2026

- Verhindert, dass der Leerlaufregler einen aktiven Tempomatbetrieb als Schubbetrieb einstuft.

## 06.07.2026

- Das Versetzen des Tempomaten in Bereitschaft beim Zurückdrehen des Gasgriffs unter −5 % hinzugefügt und die entsprechende Branch-Änderung per Merge übernommen.
- Die separate Leerlauf-Zündkennlinie zu einem Kennfeld über Drehzahl und Kühlmitteltemperatur erweitert. Dieses blieb bis zur Rücknahme am 10.08.2026 enthalten.

## 02.07.2026

- Die Tempomatunterbrechung durch die Fußbremse korrigiert: Sie verwendet nun den Bremswert aus CAN-Frame `0x324` statt des bisherigen Schalterbits.

## 25.06.2026

- Den übertragenen Fahrt-Kraftstoffverbrauch von einem massenbezogenen auf einen volumenbezogenen Wert umgestellt, mit einer angenommenen Kraftstoffdichte von 740 g/l.

## 24.06.2026

- Ein separates Zündkennfeld für den vorderen Zylinder und eine zylinderweise Zündzeitpunktberechnung hinzugefügt. Das bestehende Hauptzündkennfeld wird für den hinteren Zylinder verwendet.
- Separate Zündungsanzeigen für vorderen und hinteren Zylinder sowie einen Editor für das vordere Zündkennfeld in TunerStudio hinzugefügt.

## 17.06.2026

- Wiederholtes Ein-/Ausschalten des Chassis-Lüfters im Automatikmodus behoben, indem für die normale Aktivierung ein aktiver Motor vorausgesetzt wird.
- Die Einschalttemperatur der Kühlmittelpumpe auf höchstens die Einschalttemperatur des Kühlmittellüfters bei niedriger Geschwindigkeit begrenzt.
- Über den Merge von PR #5 den aufsummierten Fahrt-Kraftstoffverbrauch in die CAN-Nutzdaten aufgenommen und die bisherigen Nullwerte ersetzt.

## 16.06.2026

- Über den Merge von PR #4 Konfigurationsfelder für die Ausgangspins hinzugefügt. Die festen Board-Vorgaben bleiben C8 für den Kühlmittellüfter, C7 für die Kühlmittelpumpe, C9 für den Chassis-Lüfter und D10 für das Tankentlüftungsventil.
- Standardwerte und Plausibilitätsprüfungen für Kühlung und Tankentlüftung hinzugefügt, einschließlich Temperatur- und Geschwindigkeitsschwellen sowie Gasgriffgrenzen.
- Die Tankfüllstands-Standardwerte überarbeitet: ADC2-Eingang, Kalibrierkennlinie von 0,975–2,440 V, stärkere Glättung, Gültigkeitsgrenzen von 0,5–3,0 V, 22,7 l Tankvolumen und 5,5 l/100 km Durchschnittsverbrauch.

## 15.06.2026

- Eine einstellbare Untergrenze für die endgültige Leerlaufstellerposition bei aktiver geschlossener Leerlaufregelung hinzugefügt; der Board-Standardwert beträgt 14 %. Die Prüfung, wann diese Grenze anzuwenden ist, korrigiert.
- Einstellbares Tankvolumen und durchschnittlichen Kraftstoffverbrauch im Tankfüllstandsdialog hinzugefügt und für die über CAN übertragene Restreichweitenberechnung verwendet.
- Die Bedienelemente zur Tankfüllstandskalibrierung neu angeordnet und die aktuelle Rohspannung als Live-Referenz in der Kalibrierkennlinie ergänzt.

## 12.06.2026

- Das Abschalten des Chassis-Lüfters bei Motorstillstand und wiederholtes Ein-/Ausschalten im Modus „Ein“ korrigiert.
- Die Abschaltung im Automatikmodus so geändert, dass bereits die Geschwindigkeits- oder die Temperatur-Abschaltbedingung ausreicht.
- Manuelle Zwangsaktivierungen von Lüftern, Pumpe und Tankentlüftungsventil bei angeforderter Zündungsabschaltung zurückgesetzt.
- Temperatur- und Geschwindigkeitsbedingungen der Kühlungssteuerung sowie Beschriftungen der Testschaltflächen in TunerStudio präzisiert.

## 11.06.2026

- Die geschlossene Leerlaufregelung bei aktivem Tempomat ausgesetzt und den Leerlauf-PID zurückgesetzt, damit sich die Regler nicht gegenseitig beeinflussen.
- Die am 10.06.2026 zurückgenommenen rusEFI-Änderungen zum Auffüllen der CAN-Frames und zum Frame-Mindestabstand wiederhergestellt.

## 10.06.2026

- Durch Korrektur der festen Board-Vorgabe die tatsächlich wirksame VVT-Ausgangsfrequenz auf 110 Hz geändert.
- Die Kraftstoffwarnungen von der geschätzten Restreichweite auf den gemessenen Tankfüllstand umgestellt: 10 % für niedrigen Füllstand und 1 % für die verschärfte Warnung.
- Die erste Road-Glide-Kalibrierkennlinie für den Tankfüllstand aus den Board-Standardwerten entfernt; eine überarbeitete Kennlinie wurde am 16.06.2026 hinzugefügt.
- Die eingebundene rusEFI-Version zurückgesetzt. Dadurch entfielen vorübergehend das Auffüllen der TunerStudio-CAN-Frames auf acht Bytes und die Berücksichtigung des Frame-Mindestabstands im CAN-Streaming. Die separate UDS-Zeitsteuerung des Boards blieb erhalten.

## 08.06.2026

- Den Standardwert der VVT-Frequenz auf 110 Hz geändert. Die feste Board-Vorgabe erzwang zu diesem Zeitpunkt weiterhin 100 Hz; die tatsächlich wirksame Umstellung folgte am 10.06.2026.

## 05.06.2026

- Die Kühlmittelpumpensteuerung (CPC) per Merge übernommen: mit Temperaturschwellen, Abstimmung auf den Kühlmittellüfter, Einstellungen für den Motorstillstand, manuellen Testbefehlen und Live-Statusanzeige. Die übernommene Implementierung enthält bereits Korrekturen gegen wiederholtes Ein-/Ausschalten der Pumpe.
- Die Nachlaufbedingungen des Kühlmittellüfters korrigiert, um unerwünschtes Ein-/Ausschalten zu verhindern und die Abschaltschwellen zu prüfen.
- Die CAN-Übertragung der Zustände „Motor läuft“, „Zündung aus“ und Öldruck korrigiert.
- Die VVT-Ausgangsfrequenz sowohl in den Standardwerten als auch in den festen Board-Vorgaben auf 100 Hz gesetzt.

## 03.06.2026

- Den am 01.06.2026 eingeführten Syntaxfehler in den Bedingungen der Chassis-Lüftersteuerung behoben.
- ISO-TP-Frames für TunerStudio über CAN auf acht Bytes aufgefüllt.
- Die Berücksichtigung des vom Empfänger angeforderten Mindestzeitabstands zwischen gesendeten Frames hinzugefügt, sowohl für UDS-Antworten als auch für den rusEFI-CAN-Streaming-Transport.

## 01.06.2026

- Die Auswertung des Chassis-Lüftermodus korrigiert, indem nur die relevanten CAN-Bits berücksichtigt werden. Andere Einstellungen wie der Nebelscheinwerferzustand beeinflussen den erkannten Modus dadurch nicht mehr.
- Die Bedingungen für Motorzustand und Zwangsaktivierung des Chassis-Lüfters geändert. Dabei entstand ein Syntaxfehler, der am 03.06.2026 behoben wurde; weitere Korrekturen der Aktivierungslogik folgten am 12.06.2026 und 17.06.2026.

## 29.05.2026

- Über den Merge von PR #3 die Steuerung des Chassis-Kühllüfters (CCFC) hinzugefügt: über CAN empfangene Zustände Ein, Automatik, Aus und Deaktiviert sowie manuelle Testbefehle und Live-Anzeigen.
- Hysteresen für Geschwindigkeit und Umgebungstemperatur bei der Chassis-Lüftersteuerung hinzugefügt. Die temperaturabhängige Automatik verwendet die Motortemperatur.
- Die einzelne Geschwindigkeitsabschaltung des Kühlmittellüfters durch getrennte Temperaturschwellen für niedrige und hohe Geschwindigkeiten sowie eine Geschwindigkeitshysterese ersetzt.
- Eine einstellbare maximale Nachkühlzeit und Abschalttemperatur hinzugefügt.
- Live-Anzeigen für Kühlmittellüfter und Tankentlüftungsventil hinzugefügt und die Aktualisierung der Ventil-PWM bei Konfigurationsänderungen korrigiert.

## 22.05.2026

- Den fehlenden TunerStudio-Menüeintrag zur Konfiguration des Tankentlüftungsventils hinzugefügt.

## 21.05.2026

- Die manuelle Zwangsaktivierung des Kühlmittellüfters auf einen Laufzeitbefehl statt einer dauerhaft gespeicherten Kalibriereinstellung umgestellt.
- Aktivierungsbedingungen, PWM-Frequenz, Tastverhältnis und Laufzeitverzögerung des Tankentlüftungsventils einstellbar gemacht. Manuelle Testbefehle und einen Konfigurationsdialog hinzugefügt.
- Die Pull-up-Einstellungen der Temperatursensoren auf 1 kΩ für Motor-, Kühlmittel- und Ansauglufttemperatur sowie 10 kΩ für die Umgebungstemperatur geändert.

## 20.05.2026

- Das Wachhalten des Steuergeräts während der Lüfternachkühlung hinzugefügt, sofern der Lüfterbetrieb bei stehendem Motor erlaubt ist.
- TunerStudio-Befehle zum manuellen Einschalten des Kühlmittellüfters und zur Rückkehr in den Automatikbetrieb hinzugefügt.

## 18.05.2026

- Über den Merge von PR #2 eine eigene Ein-/Aus-Steuerung für den Kühlmittellüfter (CFC) hinzugefügt und die bisherige Fan-2-Zuordnung ersetzt.
- Einstellbare Ein-/Ausschalttemperaturen, eine geschwindigkeitsabhängige Abschaltung und eine Einschränkung der Aktivierung bei stehendem Motor samt TunerStudio-Dialog hinzugefügt. Die angezeigte Option zur Leerlaufanhebung war noch nicht implementiert.

## 12.05.2026

- Die Prozentwerte der Tankfüllstandskalibrierung umgekehrt, sodass eine niedrigere Sensorspannung einem volleren Tank entspricht.

## 11.05.2026

- Erste Standardwerte für die Tankfüllstandskalibrierung der Road Glide 2025 hinzugefügt, einschließlich Spannungs-Prozent-Kennlinie, Filterung und Grenzwerten für die Sensorspannung.

## 08.05.2026

- Über den Merge von PR #1 die Ansteuerung des Tankentlüftungsventils hinzugefügt. Das Ventil arbeitet mit 32 Hz und 30 % Tastverhältnis, wenn die Drehzahl mindestens 2.000 U/min, die Geschwindigkeit mindestens 10 km/h, die Gasgriffposition zwischen 5 % und 75 %, die Temperatur mindestens 90 °C und die Motorlaufzeit mindestens 180 Sekunden beträgt.
- Die PWM-Ansteuerung des Tankentlüftungsventils in der Hardwareinitialisierung des Boards eingerichtet und den Motorlaufzeitzähler für die Einschaltverzögerung verwendet.

## 05.05.2026

- Den USB-Produktnamen auf BremerECU geändert.
- OpenBLT ausdrücklich CAN1 mit den Pins PD0/PD1 zugeordnet.
- Die Lua-Hilfsfunktionen für Verbrauch, PID und Motorstopp deaktiviert.

## 29.04.2026

- Ein Kennfeld zur Schätzung des Motordrehmoments anhand von Drehzahl und Drosselklappenposition hinzugefügt, einschließlich TunerStudio-Editor und Wertebereich von −400 bis 400 Nm.
- Die Soll-/Ist-Felder im CAN-Frame `0x144` von Drosselklappenpositionen auf geschätzte Drehmomente umgestellt. Das angeforderte Drehmoment basiert auf dem Sollwert des ETB-Reglers, das geschätzte abgegebene Drehmoment auf der gemessenen Drosselklappenposition.

## 17.04.2026

- Die CAN-Übertragung der Drosselklappenwerte korrigiert: Verwendet werden nun der vom Regler angeforderte Sollwert und der zusammengeführte TPS-Messwert.
- Die CAN-Skalierung der Gasgriffposition auf 0,5 % pro Zählschritt geändert.

## 13.04.2026

- Die Begrenzung der Drosselklappenschließgeschwindigkeit samt Einstellung entfernt. Schließanforderungen werden nun unmittelbar weitergegeben; die Begrenzung der Öffnungsgeschwindigkeit bleibt aktiv.

## 10.04.2026

- Eine Begrenzung der Änderungsgeschwindigkeit des elektronischen Drosselklappensollwerts hinzugefügt: eine positionsabhängige Kennlinie für die Öffnungsgeschwindigkeit, eine maximale Schließgeschwindigkeit und zugehörige TunerStudio-Einstellungen. Die Begrenzung wird bei stehendem Motor oder ungültigem Gasgriffsensorsignal zurückgesetzt.