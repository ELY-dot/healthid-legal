# Datenschutzerklarung — Health ID

> **HINWEIS: ENTWURF — KEINE RECHTSBERATUNG**
> Dieses Dokument ist ein Entwurf und stellt keine Rechtsberatung dar. Es wurde als Vorlage erstellt und muss vor der Veroffentlichung von einem auf Datenschutzrecht spezialisierten Rechtsanwalt gepruft und freigegeben werden. Insbesondere sollte ein Anwalt die Rechtsgrundlagen, die Verarbeitung von Gesundheitsdaten (Art. 9 DSGVO) und die Drittlandtransfers prufen.
>
> Erstellt am: 15. Marz 2026
> Status: ENTWURF — nicht veroffentlicht

---

## 1. Verantwortlicher

Verantwortlicher im Sinne der Datenschutz-Grundverordnung (DSGVO) und anderer datenschutzrechtlicher Bestimmungen ist:

**HealthID Labs — Elyesa Ege Sahinbas**
(Einzelunternehmen)

Website: https://healthidapp.com
E-Mail: hello@healthidapp.com
Datenschutz-Kontakt: privacy@healthidapp.com

---

## 2. Ubersicht der Datenverarbeitung

Health ID ist eine Gesundheits-, Ernahrungs- und Fitness-Tracking-App. Wir verarbeiten personenbezogene Daten nur, soweit dies zur Bereitstellung der App-Funktionen erforderlich ist oder Sie in die Verarbeitung eingewilligt haben. Wir verkaufen keine personenbezogenen Daten an Dritte. Wir verwenden keine Werbe-Tracker oder Analyse-SDKs.

---

## 3. Rechtsgrundlagen der Verarbeitung

Die Verarbeitung Ihrer personenbezogenen Daten erfolgt auf Grundlage folgender Rechtsgrundlagen:

| Rechtsgrundlage | Anwendungsbereich |
|-----------------|-------------------|
| **Art. 6 Abs. 1 lit. a DSGVO** (Einwilligung) | Gesundheitsdaten, HealthKit-Zugriff, Menstruationszyklus-Tracking, Lifestyle-Journal |
| **Art. 6 Abs. 1 lit. b DSGVO** (Vertragserfullung) | Benutzerkonto, Profildaten, Ernahrungstracking, Haushaltsgruppen |
| **Art. 6 Abs. 1 lit. f DSGVO** (Berechtigtes Interesse) | Technische Sicherheit, Fehlerbehebung |
| **Art. 9 Abs. 2 lit. a DSGVO** (Ausdruckliche Einwilligung) | Verarbeitung besonderer Kategorien personenbezogener Daten (Gesundheitsdaten) |

Gesundheitsdaten (Gewicht, Korpermasze, Schlaf, Herzfrequenz, Menstruationszyklus etc.) sind besondere Kategorien personenbezogener Daten im Sinne von Art. 9 DSGVO. Deren Verarbeitung erfolgt ausschlieszlich auf Grundlage Ihrer ausdrucklichen Einwilligung (Art. 9 Abs. 2 lit. a DSGVO). Sie konnen diese Einwilligung jederzeit mit Wirkung fur die Zukunft widerrufen.

---

## 4. Erhobene Daten im Detail

### 4.1 Kontodaten

- Name, Benutzername
- E-Mail-Adresse
- Alter
- Telefonnummer (optional)

**Zweck:** Erstellung und Verwaltung Ihres Benutzerkontos, Authentifizierung, Kommunikation.
**Rechtsgrundlage:** Art. 6 Abs. 1 lit. b DSGVO (Vertragserfullung).
**Speicherort:** Supabase (Frankfurt, EU — eu-central-1).

### 4.2 Gesundheits- und Fitnessdaten

- Gewicht, Korpergrosze, Korpermasze
- Fitnessziele, Aktivitatslevel
- Schlaf- und Stressdaten
- Ernahrungsgewohnheiten

**Zweck:** Bereitstellung der Gesundheits- und Fitness-Tracking-Funktionen.
**Rechtsgrundlage:** Art. 6 Abs. 1 lit. a i.V.m. Art. 9 Abs. 2 lit. a DSGVO (ausdruckliche Einwilligung).
**Speicherort:** Lokal auf Ihrem Gerat (AsyncStorage). Die Daten werden nicht auf unsere Server ubertragen, es sei denn, dies ist fur eine bestimmte Funktion erforderlich (z. B. Haushaltsgruppen).

### 4.3 Apple HealthKit-Daten

- Schritte, verbrannte Kalorien (aktiv und Ruhe)
- Herzfrequenz, Ruheherzfrequenz
- Trainingseinheiten (Workouts) inkl. Typ, Dauer, Distanz, Kalorien
- Quellen-App-Zuordnung (z. B. "Strava", "Garmin Connect", "adidas Running", "Apple Watch")
- Schlafanalyse
- Blutdruck, Korperfettanteil, BMI, Gewicht, Groesse
- Zurueckgelegte Distanz (Gehen/Laufen/Radfahren/Schwimmen)

**Zweck:** Import von Gesundheits- und Fitnessdaten aus Apple Health zur ganzheitlichen Darstellung Ihrer Gesundheitsdaten und zur Anzeige einzelner Trainingseinheiten mit Quell-App-Zuordnung.
**Rechtsgrundlage:** Art. 6 Abs. 1 lit. a i.V.m. Art. 9 Abs. 2 lit. a DSGVO (ausdruckliche Einwilligung).
**Zugriff:** Ausschlieszlich lesend (read-only). Health ID schreibt keine Daten in Apple HealthKit.
**Speicherort:** Die aus HealthKit importierten Daten werden ausschlieszlich lokal auf Ihrem Gerat verarbeitet und gespeichert. Sie werden nicht an unsere Server oder Dritte uebermittelt.
**Werbung:** Wir verwenden HealthKit-Daten unter keinen Umstaenden fuer Werbung, Marketingzwecke oder Profiling.
**Weitergabe an Dritte:** Wir geben HealthKit-Daten nicht an Dritte weiter und verkaufen sie nicht.
**Drittanbieter-Quellen (Strava, Garmin, adidas Running u.a.):** Health ID integriert sich nicht direkt mit diesen Diensten. Diese Apps schreiben eigenstaendig Daten in Apple HealthKit, sofern Sie dies in der jeweiligen App aktiviert haben. Health ID liest diese Daten anschliessend lokal ueber HealthKit, inklusive der von Apple bereitgestellten Quell-App-Zuordnung zur Anzeige in der App. Es besteht keine direkte Datenverbindung oder Vertragsbeziehung zwischen Health ID und diesen Drittanbietern.
**Hinweis:** Der Zugriff auf HealthKit erfordert Ihre explizite Zustimmung ueber den iOS-Berechtigungsdialog. Sie koennen die Berechtigung jederzeit in den iOS-Einstellungen unter Datenschutz > Gesundheit widerrufen.

**English summary (Apple App Review compliance):** HealthID reads workout, heart rate, steps, sleep, and related metrics from Apple HealthKit with your permission. Data including source app attribution (e.g. Strava, Garmin, adidas Running) is processed on-device. We do not share HealthKit data with third parties and we do not use HealthKit data for advertising. HealthID does not write data to HealthKit.

### 4.4 Ernahrungsdaten

- Lebensmitteleinträge und Mahlzeiten-Logging
- Kalorienverfolgung, Makronahrstoffe (Proteine, Kohlenhydrate, Fette, Ballaststoffe)
- Suchanfragen fur Lebensmittel

**Zweck:** Ernahrungstracking und Nahrstoffanalyse.
**Rechtsgrundlage:** Art. 6 Abs. 1 lit. b DSGVO (Vertragserfullung) fur das Tracking; Art. 6 Abs. 1 lit. a DSGVO (Einwilligung) fur gesundheitsbezogene Aspekte.
**Speicherort:** Lokal auf Ihrem Gerat (AsyncStorage). Suchanfragen werden an die USDA- und Open Food Facts-APIs gesendet (siehe Abschnitt 6).

### 4.5 Menstruationszyklus-Tracking (optional)

- Zyklusdaten, Periodentracking

**Zweck:** Optionale Gesundheitsfunktion zur Zyklus-Uberwachung.
**Rechtsgrundlage:** Art. 9 Abs. 2 lit. a DSGVO (ausdruckliche Einwilligung).
**Speicherort:** Ausschlieszlich lokal auf Ihrem Gerat.

### 4.6 Fortschrittsfotos

- Von Ihnen aufgenommene Fotos

**Zweck:** Visuelle Dokumentation Ihres Fortschritts.
**Speicherort:** Ausschlieszlich lokal auf Ihrem Gerat. Die Fotos werden zu keinem Zeitpunkt auf unsere Server hochgeladen oder an Dritte ubermittelt.

### 4.7 Lifestyle-Journal

- Stimmung, Stress, Energielevel
- Personliche Notizen und Eintrage

**Zweck:** Selbstreflexion und ganzheitliches Gesundheitstracking.
**Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung).
**Speicherort:** Lokal auf Ihrem Gerat (AsyncStorage).

### 4.8 Haushaltsgruppen-Daten

- Geteilte Einkaufslisten
- Aufgabenzuweisungen
- Gruppenname, Einladungscodes

**Zweck:** Gemeinsame Organisation von Einkaufen und Aufgaben innerhalb einer Haushaltsgruppe.
**Rechtsgrundlage:** Art. 6 Abs. 1 lit. b DSGVO (Vertragserfullung).
**Speicherort:** Supabase (Frankfurt, EU — eu-central-1).
**Hinweis:** Innerhalb einer Haushaltsgruppe konnen andere Gruppenmitglieder die geteilten Einkaufslisten und Aufgaben sehen. Es werden keine Gesundheitsdaten mit der Gruppe geteilt.

---

## 5. Datenspeicherung und Sicherheit

### 5.1 Speicherorte

| Datenart | Speicherort | Region |
|----------|-------------|--------|
| Authentifizierung (Konto) | Supabase Auth | Frankfurt, EU (eu-central-1) |
| Profil- und Gruppendaten | Supabase PostgreSQL | Frankfurt, EU (eu-central-1) |
| Gesundheits-, Ernahrungs- und Journaldaten | AsyncStorage (lokal auf Gerat) | Auf Ihrem Gerat |
| Session-Tokens | iOS Keychain (expo-secure-store) | Auf Ihrem Gerat (verschlusselt) |
| Fortschrittsfotos | Lokaler Geratespeicher | Auf Ihrem Gerat |

### 5.2 Sicherheitsmaßnahmen

- **Passwörter:** Werden durch Supabase Auth verarbeitet, mit bcrypt gehasht und niemals im Klartext gespeichert. Passworter werden nicht lokal auf Ihrem Gerat gespeichert.
- **Session-Tokens:** Werden verschlusselt im iOS Keychain gespeichert (uber expo-secure-store).
- **Datenbankzugriff:** Row-Level Security (RLS) in Supabase stellt sicher, dass Nutzer nur auf ihre eigenen Daten zugreifen konnen.
- **Transportverschlüsselung:** Alle Kommunikation zwischen App und Server erfolgt uber HTTPS/TLS.
- **Lokale Daten:** Gesundheitsdaten werden in der App-Sandbox Ihres iOS-Gerats gespeichert und sind fur andere Apps nicht zuganglich.

---

## 6. Weitergabe an Dritte und Auftragsverarbeitung

### 6.1 Supabase

- **Anbieter:** Supabase Inc.
- **Zweck:** Authentifizierung, Benutzerkontoverwaltung, Speicherung von Profil- und Gruppendaten.
- **Serverstandort:** Frankfurt, Deutschland (EU — eu-central-1).
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. b DSGVO (Vertragserfullung); Auftragsverarbeitungsvertrag (AVV) gemaesz Art. 28 DSGVO.
- **DSGVO-Konformitat:** Supabase bietet einen Data Processing Agreement (DPA) an und betreibt Server innerhalb der EU.
- **Ubermittelte Daten:** E-Mail, gehashtes Passwort, Profilinformationen, Gruppendaten.

### 6.2 USDA FoodData Central API

- **Anbieter:** United States Department of Agriculture (US-Regierungsbehorde).
- **Zweck:** Suche nach Nahrwertdaten von Lebensmitteln.
- **Serverstandort:** USA.
- **Ubermittelte Daten:** Suchanfragen (Lebensmittelname). Es werden keine personenbezogenen Daten (Name, E-Mail etc.) ubermittelt.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. b DSGVO (Vertragserfullung).
- **Hinweis zur Drittlanduebertragung:** Die Suchanfragen werden in die USA ubermittelt. Da ausschlieszlich nicht-personenbezogene Suchbegriffe ubertragen werden und keine Zuordnung zu Ihrem Konto erfolgt, ist das Datenschutzrisiko minimal. Rechtsgrundlage fur die Ubertragung: Art. 49 Abs. 1 lit. b DSGVO (Vertragserfullung).

### 6.3 Open Food Facts API

- **Anbieter:** Open Food Facts (gemeinnützige Organisation, Frankreich).
- **Zweck:** Suche nach Lebensmittel- und Barcode-Informationen.
- **Serverstandort:** Frankreich (EU).
- **Ubermittelte Daten:** Suchanfragen (Lebensmittelname, Barcode). Es werden keine personenbezogenen Daten ubermittelt.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. b DSGVO (Vertragserfullung).

### 6.4 Apple HealthKit

- **Anbieter:** Apple Inc.
- **Zweck:** Lesender Zugriff auf Gesundheitsdaten auf Ihrem Gerat.
- **Datenverarbeitung:** Vollstandig lokal auf Ihrem Gerat. Es erfolgt keine Ubertragung von HealthKit-Daten an unsere Server oder Dritte.
- **Rechtsgrundlage:** Art. 9 Abs. 2 lit. a DSGVO (ausdruckliche Einwilligung uber iOS-Berechtigungsdialog).

### 6.5 Zukunftige Dienste

Folgende Dienste sind fur zukunftige Versionen geplant und werden vor Aktivierung in dieser Datenschutzerklerung aktualisiert:

- **RevenueCat:** Abonnementverwaltung und In-App-Kaufe.
- **Strava / adidas Running:** Optionale Verbindung uber OAuth zur Import von Trainingsdaten.

Vor der Integration dieser Dienste werden wir diese Datenschutzerklarung aktualisieren und, soweit erforderlich, Ihre Einwilligung einholen.

---

## 7. Keine Werbung, kein Tracking, keine Analyse-SDKs

Health ID verwendet:

- **Keine** Werbe-Tracker (kein Google Ads, kein Facebook Pixel)
- **Keine** Analyse-SDKs (kein Google Analytics, kein Firebase Analytics, kein Mixpanel)
- **Keine** Fingerprinting-Technologien
- **Keine** Weitergabe von Daten zu Werbezwecken

Ihre Daten dienen ausschlieszlich der Bereitstellung der App-Funktionen fur Sie.

---

## 8. Speicherdauer

| Datenart | Speicherdauer |
|----------|---------------|
| Kontodaten (Supabase) | Bis zur Loschung Ihres Kontos |
| Profildaten (Supabase) | Bis zur Loschung Ihres Kontos |
| Gruppendaten (Supabase) | Bis zum Verlassen/Loschen der Gruppe oder Kontoloschung |
| Lokale Gesundheitsdaten | Bis Sie die App deinstallieren oder Daten manuell loschen |
| Lokale Ernahrungsdaten | Bis Sie die App deinstallieren oder Daten manuell loschen |
| Journal-Eintrage | Bis Sie die App deinstallieren oder Daten manuell loschen |
| Fortschrittsfotos | Bis Sie die Fotos oder die App loschen |

Bei Loschung Ihres Kontos werden alle serverseitig gespeicherten Daten (Supabase) unwiderruflich geloscht. Lokal gespeicherte Daten werden bei Deinstallation der App automatisch entfernt.

---

## 9. Ihre Rechte als betroffene Person

Sie haben gemaesz der DSGVO folgende Rechte:

### 9.1 Auskunftsrecht (Art. 15 DSGVO)

Sie haben das Recht, Auskunft uber Ihre bei uns gespeicherten personenbezogenen Daten zu erhalten. Health ID bietet eine integrierte **"Meine Daten exportieren"**-Funktion, mit der Sie alle Ihre Daten als JSON-Datei herunterladen konnen.

### 9.2 Recht auf Berichtigung (Art. 16 DSGVO)

Sie haben das Recht, unrichtige oder unvollstandige Daten berichtigen zu lassen. Sie konnen Ihre Profildaten direkt in der App bearbeiten.

### 9.3 Recht auf Loschung (Art. 17 DSGVO)

Sie haben das Recht auf Loschung Ihrer personenbezogenen Daten. Health ID bietet eine integrierte **"Konto loschen"**-Funktion, die:

- Alle Ihre Daten auf dem Server (Supabase) unwiderruflich loscht
- Ihr Supabase-Auth-Konto permanent entfernt
- Alle Gruppenmitgliedschaften beendet

Lokal gespeicherte Daten werden durch Deinstallation der App geloscht.

### 9.4 Recht auf Einschrankung der Verarbeitung (Art. 18 DSGVO)

Sie haben das Recht, die Einschrankung der Verarbeitung Ihrer personenbezogenen Daten zu verlangen.

### 9.5 Recht auf Datenubertragbarkeit (Art. 20 DSGVO)

Sie haben das Recht, Ihre personenbezogenen Daten in einem strukturierten, gangigen und maschinenlesbaren Format zu erhalten. Die Export-Funktion in Health ID stellt Ihre Daten als JSON-Datei bereit.

### 9.6 Widerspruchsrecht (Art. 21 DSGVO)

Sie haben das Recht, gegen die Verarbeitung Ihrer personenbezogenen Daten Widerspruch einzulegen, soweit die Verarbeitung auf Art. 6 Abs. 1 lit. f DSGVO (berechtigtes Interesse) beruht.

### 9.7 Recht auf Widerruf der Einwilligung (Art. 7 Abs. 3 DSGVO)

Sie haben das Recht, eine erteilte Einwilligung jederzeit mit Wirkung fur die Zukunft zu widerrufen. Durch den Widerruf wird die Rechtmaszigkeit der aufgrund der Einwilligung bis zum Widerruf erfolgten Verarbeitung nicht beruhrt.

Fur Gesundheitsdaten konnen Sie:
- Den HealthKit-Zugriff in den iOS-Einstellungen widerrufen
- Einzelne Tracking-Funktionen in der App deaktivieren
- Ihr gesamtes Konto loschen

### 9.8 Beschwerderecht bei einer Aufsichtsbehorde (Art. 77 DSGVO)

Sie haben das Recht, sich bei einer Datenschutz-Aufsichtsbehorde zu beschweren. Die zustandige Aufsichtsbehorde richtet sich nach dem Bundesland, in dem der Verantwortliche seinen Sitz hat.

Eine Liste der Datenschutzbeauftragten sowie deren Kontaktdaten finden Sie unter:
https://www.bfdi.bund.de/DE/Service/Anschriften/Laender/Laender-node.html

---

## 10. Kontakt fur Datenschutzanfragen

Fur alle Fragen zum Datenschutz, zur Ausubung Ihrer Betroffenenrechte oder bei Beschwerden wenden Sie sich bitte an:

**E-Mail:** privacy@healthidapp.com

Wir werden Ihre Anfrage innerhalb der gesetzlich vorgeschriebenen Frist von einem Monat beantworten (Art. 12 Abs. 3 DSGVO).

---

## 11. Anderungen dieser Datenschutzerklerung

Wir behalten uns vor, diese Datenschutzerklerung bei Bedarf anzupassen, insbesondere bei:

- Einfuhrung neuer App-Funktionen
- Integration neuer Drittanbieterdienste
- Anderungen der Rechtslage

Uber wesentliche Anderungen werden wir Sie uber die App oder per E-Mail informieren. Die aktuelle Version ist stets in der App und unter https://healthidapp.com/privacy abrufbar.

---

## 12. Geltungsbereich

Diese Datenschutzerklarung gilt fur die mobile App "Health ID" sowie die zugehorige Website https://healthidapp.com.

---

## 13. Anwendbare Gesetze

- **DSGVO** — Verordnung (EU) 2016/679 (Datenschutz-Grundverordnung)
- **BDSG** — Bundesdatenschutzgesetz
- **TTDSG** — Telekommunikation-Telemedien-Datenschutz-Gesetz

---

*Stand: April 2026*
*Version: ENTWURF 1.1 — HealthKit-Abschnitt erweitert um Quell-App-Zuordnung, Werbeverbot, Drittanbieter-Klarstellung (Strava/Garmin/adidas Running) und englische Apple-Review-Zusammenfassung.*
