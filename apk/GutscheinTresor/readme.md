# 🎁 GutscheinTresor – Android-App

**Ein digitaler Safe für deine Gutscheine.**

Statt Zettel in der Schublade oder Screenshots in der Galerie: Jeder Gutschein
wird einmal erfasst – mit Foto, Code, Betrag und Ablaufdatum – und ist danach
immer dabei.

---

## Was die App kann

* **Erfassen per Foto** – Kamera oder Galerie; die App liest Anbieter, Code,
  Betrag und Ablaufdatum automatisch aus (Texterkennung läuft auf dem Gerät)
* **Restwert verwalten** – Beträge abbuchen, Historie mit Datum und Notiz
* **Ablauf im Blick** – Gutscheine, die in den nächsten 30 Tagen ablaufen,
  werden farbig markiert
* **Suchen & filtern** – nach Anbieter, Code, Notiz, Status und Kategorie
* **An der Kasse zeigen** – Foto antippen, in Vollbild vergrößern,
  Barcode/QR-Code vorzeigen
* **Code kopieren** – mit einem Tipp in die Zwischenablage
* **PIN-Schutz** – 4-stelliger PIN (Standard beim ersten Start: `0000`)
* **Sicherung** – automatisch nach jeder Änderung nach
  `Documents/GutscheinTresor/`, zusätzlich Export/Import in einen selbst
  gewählten Ordner

## Was sie nicht braucht

* **Kein Konto, keine Anmeldung, kein Server**
* **Keine Internetverbindung** – alles läuft offline auf dem Gerät
* **Keine Google-Dienste** – kein Play Services, kein Firebase, kein Google
  Drive. Läuft auch auf LineageOS, /e/OS und anderen entgoogelten Geräten.

---

## Systemvoraussetzungen

| | |
|---|---|
| **Betriebssystem** | Android **5.1 (API 22)** oder neuer |
| **WebView** | Android System WebView **60** oder neuer (bei aktuellen Geräten automatisch vorhanden) |
| **Speicher** | wenige Megabyte |
| **Berechtigungen** | Kamera (nur beim Fotoaufnehmen), Zugriff auf den gewählten Sicherungsordner |

---

## Installation

1. APK herunterladen und aufs Gerät kopieren (oder direkt am Handy laden)
2. Datei antippen
3. „Installation aus unbekannten Quellen“ für den Dateimanager erlauben
4. Installieren – fertig

**Standard-PIN beim ersten Start: `0000`** – bitte danach unter
⚙️ *Einstellungen* → *PIN ändern* abändern.

---

## Hinweise

* Die App ist **nicht im Play Store** – die APK wird direkt installiert.
* Alle Daten bleiben **auf dem Gerät**. Es gibt keinen Abgleich zwischen
  Handys – für ein Backup außerhalb des Geräts den Export in den Einstellungen
  nutzen.
* Der PIN ist eine Zugriffshürde, keine Verschlüsselung.
