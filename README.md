# XpForward

XpForward ist ein Freeware-Tool für FidoNet-Sysops, die CrossPoint (XP 3.11) im
Sysop-Point-Modus betreiben. Geschrieben 1996–1999 von Tobias Melchers
(2:241/320@fidonet) in Turbo Pascal 7.0.

Die Quelltexte sind verloren. Dieses Repository archiviert die veröffentlichten
Binaries, die Dokumentation und die alte Homepage.

## Funktionen

- NetMails direkt aus der *.MSG-NetMailBase als .PKT nach CrossPoint importieren
- OutboundFiles verschieben
- Requests (REQUEST.DAT) und CrashMails aus XP an den Mailer weiterleiten
- Drive-Remapping für Netzwerkbetrieb
- Menügeführtes Setup (XPFWDCFG.EXE)
- Unterstützte Outbounds: Binkley Style (4D/5D) und FrontDoor Style

## Inhalt

| Datei | Beschreibung |
|---|---|
| `xpf10g65.zip` | Release v1.0g6.54 (Stand März 1998) mit allen Programmen und Dokus |
| `XPFWDCFG.EXE` | Setup-Programm, identisch mit der Version im ZIP |
| `index.html`, `xpforward*-pic.html`, `*.jpg` | Alte Homepage mit Screenshots |

Inhalt von `xpf10g65.zip`:

| Datei | Größe | Beschreibung |
|---|---|---|
| `XPFORWD.EXE` | 68.400 | Hauptprogramm |
| `XPFWDCFG.EXE` | 50.320 | Setup-Programm (erzeugt `XPFORWD.CFG`) |
| `XPFPKTPC.EXE` | 6.560 | Packet Point-Changer: patcht die Point-Nummer in XP-Paketen |
| `XPFORWD.DOK` | 16.128 | Anleitung (Kommandozeile, Installation, Konfiguration) |
| `XPFPKTPC.DOK` | 1.331 | Anleitung zum Point-Changer |
| `HISTORY.TXT` | 4.317 | Versionshistorie v0.1b bis v1.0g6.5 |
| `FILE_ID.DIZ` | 897 | Kurzbeschreibung |

Die Textdateien sind in Codepage 437 kodiert.

## Technischer Befund zu den Binaries

Analysiert im Dezember 2026, als Grundlage für eine spätere Rekonstruktion:

- Compiler: Turbo Pascal 7.0 (Runtime „Portions Copyright (c) 1983,92 Borland“,
  XPFWDCFG enthält den String „Compiled with TP 7“).
- Die EXEs sind nicht gepackt, haben keine Overlays und keine Debug-Infos
  (keine Symbolnamen).
- XPFORWD.EXE und XPFWDCFG.EXE enthalten jeweils ca. 40 KB eigenen Code im
  Hauptsegment, dazu 2–3 kleine Units (vermutlich Crt/Dos und eigene
  Screen-Routinen) sowie die System-Unit. Es gibt Inline-Assembler.
- `XPFORWD.CFG` ist binär, versioniert und mit einer Checksumme gesichert.
  XPFORWD.EXE prüft zusätzlich die Integrität von `XPFORWD.KEY`.

Mögliche Wege, die Quellen wiederherzustellen:

1. Disassemblieren/Dekompilieren (z. B. Ghidra oder IDA mit TP7-Signaturen) und
   Übertragung nach TP7-Pascal; Verhaltensvergleich unter DOSBox.
2. Neuimplementierung anhand von Doku, Strings und den FTS-Formaten (MSG/PKT,
   Binkley/FrontDoor-Outbound); das CFG-Format müsste aus XPFWDCFG ausgelesen
   werden.

## Copyright

Copyright (c) 1996–1999 Tobias Melchers. Freeware.
