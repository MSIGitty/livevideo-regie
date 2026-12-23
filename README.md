# Livevideo-Regie

Mehrere Handys filmen, eine Person wählt auf dem Laptop oder Tablet das Bild, der Beamer zeigt es live. Gedacht für
Gottesdienste, Krippenspiele und andere Veranstaltungen in der Kirche. Alles läuft im eigenen WLAN, ohne Internet und
ohne App auf den Handys.

## Herunterladen

**[Setup für Windows 10/11 (64 Bit)](https://github.com/MSIGitty/livevideo-regie/releases)**: dort die Datei
`Livevideo-Regie-Setup-….exe` anklicken (83 MB).

> **Vorabversion:** Das Setup selbst ist noch nicht auf verschiedenen Windows-Rechnern erprobt. Bitte rechtzeitig vor
> einer Veranstaltung installieren und mit den eigenen Geräten proben.

## Installieren

1. Setup doppelklicken. Windows warnt vor einem unbekannten Herausgeber, weil das Setup nicht signiert ist:
   „Weitere Informationen“, dann „Trotzdem ausführen“. Die Prüfsumme (SHA-256) zum Vergleichen steht beim Download.
2. Den [Lizenzvertrag](Lizenzvertrag.txt) lesen und annehmen.
3. „Firewall öffnen“ angehakt lassen, sonst erreichen die Handys den Rechner nicht. Dafür fragt Windows nach
   Adminrechten. Freigegeben wird nur das eigene Netz.
4. Den Beamer anstecken, mit Windows-Taste + P auf „Erweitern“ stellen und „Livevideo starten“ öffnen.
   „Livevideo Übersicht“ zeigt dann die QR-Codes für Handys und Regie.

Eine Kurzanleitung liegt nach der Installation im Startmenü.

## Was man braucht

- Windows-Laptop oder Mini-PC mit HDMI-Anschluss am Beamer
- eigener WLAN-Router (5 GHz), nah an der Bühne
- Handys mit Ladekabel und Stativ, der Browser genügt
- auf Wunsch ein Tablet für die Regie

## Bild, Ton und Datenschutz

Aufgenommen wird nur, wenn in der Regie „Aufnahme“ gedrückt ist. Aufnahmen bleiben auf dem Rechner. Wer die
Veranstaltung durchführt, ist für Bild und Ton verantwortlich: Anwesende informieren und Kinder nur mit Einwilligung der
Sorgeberechtigten aufnehmen. Mehr dazu in Ziffer 6 des Lizenzvertrags.

## Lizenz

Kostenlos nutzbar, das unveränderte Setup darf kostenlos weitergegeben werden. Es gilt der
[Lizenzvertrag](Lizenzvertrag.txt).

Das Setup enthält Software anderer Hersteller unter eigenen Lizenzen: MediaMTX, .NET und QRCoder (MIT) sowie ffmpeg
(GPLv3). Einzelheiten und Verweise auf den Quelltext von ffmpeg stehen in [Bestandteile.txt](Bestandteile.txt).
