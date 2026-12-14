<div align="center">

# 🔐 SwitchBot Keypad Bridge

**Ein SwitchBot Keypad lokal nutzen, mit oder ohne SwitchBot-Schloss.**

Ein ESP32, der sich über Bluetooth LE als SwitchBot-Schloss ausgibt. Ein echtes
Keypad verbindet sich mit ihm, und jede PIN, jeder Fingerabdruck, jede NFC-Karte
und jede Gesichtsentsperrung wird zu einem Home-Assistant-Ereignis – oder wird
optional über die Bridge an ein echtes SwitchBot-Schloss weitergeleitet. Das
Keypad glaubt weiterhin, mit einem Schloss zu sprechen. Du entscheidest, ob
dieses Schloss virtuell, physisch oder beides ist.

**Deutsch** · [English](README.md)

[![YouTube](https://img.shields.io/badge/YouTube-Video-FF0000?logo=youtube&logoColor=white)](https://youtu.be/uthgJpB7Axs) Erklärvideo: Überblick und Einrichtung (Deutsch, 3:23 min)

[![ESPHome](https://img.shields.io/badge/ESPHome-external__component-1d97d4?logo=esphome&logoColor=white)](https://esphome.io/)
[![ESP32](https://img.shields.io/badge/ESP32-ESP--IDF%20%2B%20NimBLE-e7352c?logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-events%20%26%20triggers-03a9f4?logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)

<img src="docs/pairing.gif" alt="Verbinden eines SwitchBot Keypads über den Einrichtungsassistenten am Gerät" width="320">

*Der Einrichtungsassistent am Gerät – keine Python-Skripte, kein BLE-Sniffing, kein Laptop.*

</div>

---

## ✨ Highlights

- 🔓 **Kein SwitchBot-Schloss nötig** – ein Keypad lässt sich als eigenständiger,
  vollständig lokaler Tür- und Zutrittscontroller nutzen.
- 🔒 **Optionale Weiterleitung an ein physisches Schloss** – verbindest du im
  selben Assistenten ein echtes SwitchBot-Schloss, leitet die Bridge die
  Keypad-Protokollnachrichten über verschlüsseltes BLE weiter.
- 📟 **Jedes SwitchBot-Keypad funktioniert** – Keypad, Keypad Touch, Keypad Vision
  und Vision Pro: das ist die ganze Reihe. Touch und Vision wurden an echter
  Hardware getestet, die beiden anderen nutzen exakt dieselben Protokolle.
- 📲 **Einrichtungsassistent am Gerät** – der ESP32 stellt eine kleine Webseite
  bereit: Mit deinem SwitchBot-Konto anmelden, Keypad auswählen, optional das
  Schloss verbinden, fertig.
- 👤 **Weiß, wer aufgeschlossen hat** – jede Entsperrung enthält die Methode
  (`pin` / `fingerprint` / `nfc` / `face` / `palm`) und den Credential-Slot, so
  kannst du pro Person handeln.
- 🔔 **Klingel ohne Schloss** – beim Keypad Vision wird die Klingeltaste während
  der Einrichtung automatisch aktiviert (die App blendet sie sonst aus, solange
  kein Schloss gebunden ist), und jeder Druck löst ein eigenes Home-Assistant-Ereignis aus.
- 🔋 **Batterieüberwachung** – Batteriestände von Keypad und verbundenem Schloss
  als Diagnosesensoren.
- 🔐 **Schlüsselmaterial bleibt aus dem YAML** – der Sitzungsschlüssel des Keypads
  wird auf dem ESP32 erzeugt; optionale Schlüssel für die Schloss-Weiterleitung
  werden während der Einrichtung geholt und im NVS gespeichert, nie in deinem
  YAML oder in Git.
- 🏠 **Nach der Einrichtung 100 % lokal** – die Cloud wird nur vom Assistenten
  während der Einrichtung kontaktiert. Im Alltag läuft alles über BLE und
  ESPHome, ohne Cloud-Anfragen.

## 🧠 So funktioniert es

Ein SwitchBot Keypad ist keine simple Tastenmatrix: Es verschlüsselt jeden Befehl
mit AES-CTR und spricht nur mit einem Gerät, das wie ein SwitchBot-Schloss wirbt,
das Schloss-GATT-Protokoll beantwortet **und** eine SwitchBot-MAC mit dem Präfix
`B0:E9:FE` trägt. Die Bridge übernimmt diese Rolle von Anfang bis Ende:

```mermaid
sequenceDiagram
    participant K as 🔢 SwitchBot Keypad
    participant B as 📡 ESP32 Bridge
    participant L as 🔒 SwitchBot-Schloss<br/>(optional)
    participant HA as 🏠 Home Assistant

    Note over B: wirbt als SwitchBot-Schloss<br/>(vorgetäuschte B0:E9:FE-MAC)
    K->>B: verschlüsseltes Entsperr-Frame (AES-CTR)
    B->>B: entschlüsseln → Methode + Credential-Slot
    B-->>K: verschlüsselte Schloss-ACK
    B->>HA: Ereignis: Unlock (fingerprint, Slot 0)
    opt Physisches Schloss verbunden
        B->>L: verschlüsselter Entsperrbefehl
        L-->>B: verschlüsselte Schloss-Antwort
    end
    HA->>HA: deine Automatisierung läuft 🎉
```

**Die Einrichtung** ist der einzige Schritt, der die Cloud berührt. Das Keypad
ist mit einem *Kommunikationsschlüssel* verschlüsselt, der auf den Servern von
SwitchBot liegt und nicht in der App. Der Assistent meldet dich an deinem Konto
an, holt diesen Schlüssel über HTTPS, verschlüsselt den Kopplungs-Handshake neu
und setzt einen frischen AES-128-Sitzungsschlüssel ein, der auf dem ESP32 erzeugt
wird. Wenn du ein physisches Schloss verbindest, nutzt der Assistent den
Kommunikationsschlüssel des Schlosses nur einmal und nur im RAM, um denselben
gemeinsamen Schlüssel im Schloss zu hinterlegen, und prüft danach den
Schlüssel-Slot. Ab da laufen Keypad-Ereignisse und die optionale
Schloss-Weiterleitung lokal.

Mehr Details – MAC-Spoofing, NimBLE, Schlüsselrotation? Siehe
[Unter der Haube](#-unter-der-haube).

## 🚀 Schnellstart

**Du brauchst:** einen ESP32 und ein SwitchBot Keypad, das bereits in deinem
SwitchBot-Konto eingetragen ist. Für die physische Weiterleitung füge zusätzlich
ein SwitchBot-Schloss im selben Konto hinzu und halte es während der Einrichtung
in der Nähe des ESP32.

### 1. `secrets.yaml` anlegen

Kopiere `secrets.example.yaml` nach `secrets.yaml` und trage deine Daten ein:

```yaml
wifi_ssid: "dein_netzwerkname"
wifi_password: "dein_wlan_passwort"
ota_password: "ein_sicheres_ota_passwort"
```

### 2. ESP32 flashen

```bash
pip install esphome
esphome run switchbot-keypad-bridge.yaml
```

### 3. Keypad verbinden

Beim ersten Start – ohne verbundenes Keypad – öffnet das Gerät seinen
**Einrichtungsassistenten** automatisch. Öffne ihn im Browser unter
`http://<geräte-ip>/` (die IP steht im Boot-Log, oder nutze den Link
**Visit Device** in Home Assistant auf der Geräteseite):

1. Mit deinem SwitchBot-Konto anmelden.
2. Dein Keypad aus der Liste auswählen.
3. Warten, bis der Assistent fertig ist.

> Der Assistent erkennt das Keypad anhand seiner aktuellen BLE-Werbung. Halte es
> eingeschaltet und in etwa 2 m Entfernung zum ESP32 – Geräte außerhalb der
> Reichweite werden nicht angezeigt.

Danach erscheint der Name des Keypads im Sensor **Keypad**, und Tastendrücke
kommen in Home Assistant als `Lock` / `Unlock` / `Doorbell`-Ereignisse an.

### 4. Optional: ein physisches Schloss verbinden

Nach dem Verbinden des Keypads wird der Reiter **Lock** freigeschaltet. Wähle
ein unterstütztes SwitchBot-Schloss aus der Liste und warte, bis der
Verbindungsauftrag den verschlüsselten BLE-Schlüssel geprüft hat. Bei Erfolg zeigt
der Sensor **Lock** den Namen des verbundenen Schlosses, und
Keypad-Protokollnachrichten werden standardmäßig an dieses Schloss weitergeleitet.

Der Standalone-Modus funktioniert auch ohne verbundenes Schloss: Die Bridge
bestätigt die Keypad-Befehle lokal und veröffentlicht weiterhin
Home-Assistant-Ereignisse.

> **Neu verbinden** – um auf ein anderes Keypad oder Schloss zu wechseln, drücke
> in Home Assistant den Button **Reset**. Das Gerät vergisst das aktuelle Keypad
> und Schloss, rotiert seinen Sitzungsschlüssel und öffnet sofort wieder den
> Einrichtungsassistenten – ohne Neustart.

Logs jederzeit live anzeigen:

```bash
esphome logs switchbot-keypad-bridge.yaml
```

## 👤 Wissen, wer die Tür geöffnet hat

Jeder `on_unlock`-Trigger liefert zwei Werte:

| Parameter | Typ | Werte |
|---|---|---|
| `method` | `std::string` | `"pin"`, `"fingerprint"`, `"nfc"`, `"face"`, `"palm"` oder `"unknown"` |
| `index` | `int` | Numerische ID des Credential-Slots |

`index` ist der Slot, den die SwitchBot-App beim Anlegen eines Credentials
vergibt – das erste bekommt `0`, das nächste `1` usw. Zusammen mit `method`
verrät er genau, wer vor der Tür steht.

Das sauberste Muster: beide Werte als eigenes Ereignis an Home Assistant senden
und dort pro Person Automatisierungen bauen, ohne die Firmware neu zu kompilieren:

```yaml
switchbot_keypad_bridge:
  on_unlock:
    - homeassistant.event:
        event: esphome.switchbot_keypad_unlock
        data:
          method: !lambda 'return method;'
          index: !lambda 'return to_string(index);'
```

Dann in Home Assistant eine Automatisierung pro Credential:

```yaml
alias: Willkommen zu Hause – Fingerabdruck Besitzer
triggers:
  - trigger: event
    event_type: esphome.switchbot_keypad_unlock
conditions:
  - condition: template
    value_template: >
      {{ trigger.event.data.method == 'fingerprint' and
         trigger.event.data.index == '0' }}
actions:
  - action: notify.mobile_app
    data:
      message: Willkommen zu Hause!
```

## 🔒 Weiterleitung an ein physisches Schloss

Besitzt du zusätzlich ein SwitchBot-Schloss, kann die Bridge dazwischenbleiben,
statt nur ein virtuelles Schloss zu sein. Der Einrichtungsassistent listet
unterstützte Schlösser aus demselben SwitchBot-Konto auf, prüft, ob das gewählte
Schloss in der Nähe ist, hinterlegt den gemeinsamen Keypad-/Schloss-Schlüssel der
Bridge im Schloss und prüft den gemeinsamen Slot, bevor er ihn speichert.

Mit verbundenem Schloss werden Keypad-Befehle, die etwas auslösen, an das
physische Schloss gespiegelt. Home-Assistant-Ereignisse und die Keypad-Antwort
bleiben lokal und sofort verfügbar, sodass deine Automatisierungen dieselben
Keypad-Aktionen sehen, während die Schloss-Weiterleitung im Hintergrund läuft.

Die verschlüsselte Antwort des physischen Schlosses dient nur dazu, das Ergebnis
der Weiterleitung zu protokollieren; sie wird nicht an das Keypad zurückgegeben.
Schlägt der BLE-Austausch fehl, hat das Keypad bereits seine lokale
Schloss-Antwort erhalten, und der Fehler steht in den ESPHome-Logs.

```yaml
switchbot_keypad_bridge:
  linked_lock:
    name: "Lock"
```

Unterstützte Schloss-Familien: Lock, Lock Lite, Lock Pro, Lock Pro Wi-Fi, Lock
Ultra, Lock Vision und Lock Vision Pro. Halte das Schloss während der Einrichtung
in der Nähe des ESP32; der Assistent lässt nur Schlösser verbinden, die er per
BLE sehen kann.

## 🔔 Klingel (Keypad Vision)

Die offizielle App blendet die Klingeltaste aus, solange kein SwitchBot-Schloss
an dein Konto gebunden ist. Deshalb aktiviert die Bridge sie am Ende der
Keypad-Einrichtung automatisch. Jeder Druck löst den Trigger `on_doorbell` und
ein `Doorbell`-Ereignis aus:

```yaml
switchbot_keypad_bridge:
  on_doorbell:
    - homeassistant.event:
        event: esphome.switchbot_keypad_doorbell
```

> Nur die Vision-Familie – Original- und Touch-Keypads haben keine Klingeltaste.

## 🔋 Batteriesensoren

Keypad und verbundenes physisches Schloss senden ihren Batteriestand in
BLE-Werbungen. Füge einen der Sensoren hinzu, und die Bridge liest ihn über einen
kurzen, gemeinsamen Hintergrund-Scan aus (standardmäßig alle 15 Minuten). Enthält
eine Schloss-Werbung keine Batteriedaten, bleibt der Wert unverändert und wird
beim nächsten Scan-Intervall erneut geprüft:

```yaml
switchbot_keypad_bridge:
  keypad_battery_level:
    name: "Keypad Battery"
  lock_battery_level:
    name: "Lock Battery"
  battery_scan_interval: 15min
```

## ⚙️ Konfigurationsreferenz

| Option | Typ | Pflicht | Beschreibung |
|---|---|---|---|
| `keypad_action` | event | nein | Standard-ESPHome-`event`-Entität für Keypad-Aktionen. Erscheint in HA als `event.<gerät>_action` mit den Ereignistypen `Lock` / `Unlock` / `Doorbell`. |
| `keypad` | text_sensor | nein | Diagnose-Textsensor; sein Zustand ist der Name des verbundenen Keypads oder `Unlinked`, wenn kein Keypad verbunden ist. |
| `linked_lock` | text_sensor | nein | Diagnose-Textsensor; sein Zustand ist der Name des verbundenen physischen Schlosses oder `Unlinked`, wenn der Weiterleitungsmodus inaktiv ist. |
| `keypad_battery_level` | sensor | nein | Batterieprozent des verbundenen Keypads, aus der BLE-Werbung gelesen (Kategorie Diagnose). |
| `lock_battery_level` | sensor | nein | Batterieprozent des verbundenen physischen Schlosses, aus der BLE-Werbung gelesen (Kategorie Diagnose). |
| `battery_scan_interval` | time | nein | Wie oft die Bridge die Batteriesensoren von Keypad und Schloss über den gemeinsamen Werbungs-Scan aktualisiert. Standard `15min`. |
| `reset_button` | button | nein | Button, der das verbundene Keypad und Schloss vergisst, den Sitzungsschlüssel rotiert und den Einrichtungsassistenten neu öffnet (ohne Neustart). |
| `on_lock` | automation | nein | Wird bei jedem `lock`-Befehl ausgelöst. |
| `on_unlock` | automation | nein | Wird bei jedem `unlock`-Befehl ausgelöst – Parameter `(std::string method, int index)`. |
| `on_doorbell` | automation | nein | Wird bei jedem Klingeldruck ausgelöst (Keypad Vision). Keine Parameter. |

## 🔬 Unter der Haube

- **Modellerkennung über BLE** – der Assistent erkennt das Keypad-Modell anhand
  seiner aktuellen Werbung (pySwitchbot-artig) und passt das Kopplungsprotokoll
  entsprechend an. So lässt sich auch ein künftiges Modell verbinden, solange es
  eine der beiden Protokollfamilien spricht (*Original* oder *Vision*).
- **MAC-Spoofing** – beim Start schreibt die Bridge ihre BLE-Adresse in den
  SwitchBot-OUI um (`B0:E9:FE:xx:xx:xx`) und behält dabei die chipeindeutigen
  letzten drei Bytes. Das Keypad Vision filtert Scan-Ergebnisse nach diesem Präfix
  und würde die Bridge sonst ignorieren.
- **NimBLE statt des ESPHome-BLE-Stacks** – die Komponente steuert NimBLE direkt
  (über die verwaltete Komponente `esp-nimble-cpp`) und nutzt die mbed-TLS-PSA-
  Crypto-API, die ESP-IDF ohnehin mitbringt. Es sind keine zusätzlichen Python-
  oder C++-Abhängigkeiten nötig. Dafür kann sie nicht zusammen mit dem BLE-Stack
  von ESPHome laufen (`esp32_ble`, `esp32_ble_tracker`, `esp32_improv`, …).
- **Weiterleitung an ein physisches Schloss** – der Assistent erkennt unterstützte
  SwitchBot-Schloss-Modelle am Cloud-Gerätetyp, nutzt den Kommunikationsschlüssel
  des Schlosses nur als einmaligen Einrichtungsschlüssel, um den gemeinsamen
  Keypad-/Schloss-Schlüssel zu hinterlegen, und prüft danach diesen Slot. Jeder
  weitergeleitete Befehl öffnet eine kurze BLE-Verbindung und trennt sie wieder
  mit dem gemeinsamen Schlüssel.
- **Schlüsselhygiene** – Reset rotiert den gemeinsamen Sitzungsschlüssel von
  Keypad und Schloss und löscht den Schloss-Eintrag. Ein zuvor verbundenes Keypad
  kann die Bridge danach nicht mehr steuern.

## ❓ FAQ

<details>
<summary><b>Warum muss ich mich mit meinem SwitchBot-Konto anmelden?</b></summary>

Das Keypad verschlüsselt seinen Kopplungs-Handshake mit einem *Kommunikationsschlüssel*,
den die Server von SwitchBot ausstellen und speichern. Er steht nicht in der App
und lässt sich nicht vom Keypad selbst auslesen. Der Assistent meldet sich vom
ESP32 aus an, holt diesen Schlüssel über HTTPS und nutzt ihn einmal, um den
Keypad-Handshake abzuschließen. Wenn du ein physisches Schloss verbindest, wird
der Kommunikationsschlüssel des Schlosses einmalig als Einrichtungsschlüssel
genutzt, um den gemeinsamen Schlüssel der Bridge im Schloss zu hinterlegen. Die
Weiterleitung nutzt diesen gemeinsamen Schlüssel bzw. Slot, nicht den
Cloud-Kommunikationsschlüssel des Schlosses.
</details>

<details>
<summary><b>Ist nach der Einrichtung noch etwas von der Cloud abhängig?</b></summary>

Nein. Entsperr-Ereignisse, die Klingel, Batteriewerte des Keypads und die
Weiterleitung an das Schloss laufen alle lokal über BLE und danach über die
native API zwischen ESP32 und Home Assistant. Die Cloud wird nur vom
Einrichtungsassistenten genutzt.
</details>

<details>
<summary><b>Brauche ich trotzdem ein SwitchBot-Schloss?</b></summary>

Nein. Der Standalone-Modus ist weiterhin der Standard: Die Bridge übernimmt die
Rolle des Schlosses, veröffentlicht Home-Assistant-Ereignisse und bestätigt die
Keypad-Befehle lokal. Ein echtes Schloss zu verbinden ist optional und nur nötig,
wenn das Keypad das physische Schloss direkt bedienen soll.
</details>

<details>
<summary><b>Welche physischen Schlösser lassen sich verbinden?</b></summary>

Die Weiterleitung erkennt die unterstützten SwitchBot-Schloss-Familien aus der
Cloud-API: Lock, Lock Lite, Lock Pro, Lock Pro Wi-Fi, Lock Ultra, Lock Vision und
Lock Vision Pro. Der Assistent bietet nur Geräte deines SwitchBot-Kontos an, die
zu diesen Schlosstypen passen.
</details>

<details>
<summary><b>Home Assistant zeigt eine andere MAC als das Boot-Log – welche stimmt?</b></summary>

Beide. Home Assistant zeigt die WLAN-MAC. Das Boot-Log (`Ready. Advertising on …`)
zeigt die BLE-Adresse, die die Bridge in den SwitchBot-OUI `B0:E9:FE` umschreibt,
damit das Keypad sie akzeptiert.
</details>

<details>
<summary><b>Mein Keypad taucht im Assistenten nicht auf.</b></summary>

Der Assistent zeigt nur Geräte, die er per BLE *sehen* kann. Stelle sicher, dass
das Keypad eingeschaltet ist, in etwa 2 m Entfernung zum ESP32 steht und in dem
SwitchBot-Konto eingetragen ist, mit dem du dich angemeldet hast.
</details>

<details>
<summary><b>ESPHome bricht beim Kompilieren ab, wenn <code>esp32_ble</code> / <code>esp32_ble_tracker</code> in meiner Konfiguration stehen.</b></summary>

Das ist beabsichtigt. Die Bridge steuert NimBLE direkt und kann sich das Funkmodul
nicht mit dem BLE-Stack von ESPHome teilen. Die Konfigurationsprüfung schlägt
deshalb sofort fehl, statt eine Firmware zu erzeugen, die zur Laufzeit abstürzt.
Entferne die kollidierenden Komponenten (einschließlich `esp32_improv`).
</details>

## ☕ Unterstützung

Wenn dir dieses Projekt die Kosten für ein SwitchBot-Schloss gespart, dein
vorhandenes Schloss nützlicher gemacht oder dir einfach den Tag verschönert hat,
darfst du mir gern einen Kaffee spendieren. Das ist eine schöne Art, Danke zu
sagen und die Arbeit am Laufen zu halten.
