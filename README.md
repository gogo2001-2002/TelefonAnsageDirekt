# TelefonansageDirekt

IP-Symcon-9-Modul für ausgehende SIP-Anrufe mit individueller Sprachnachricht, AWS Polly oder Piper TTS und FIFO-Warteschlange.

## Branch-Konzept

- `main`: stabile, getestete Versionen
- `develop`: laufende Entwicklung und Testversionen

## TTS auswählen

In der Instanzkonfiguration unter „TTS-Instanz“ eine Instanz von **Text to Speech (AWS Polly)** oder **PiperTTS** auswählen. Das Modul erkennt die Bibliothek anhand der Modul-ID und verwendet die passende GenerateFile-Funktion. Die Instanz muss eine für VoIP geeignete WAV-Datei liefern. Für Polly WAV/PCM mit 8000 Hz konfigurieren. PiperTTS liefert WAV mit 8000 Hz.

Nach Gesprächsannahme wartet das Modul etwa zwei Sekunden vor der Wiedergabe. Die FIFO-Warteschlange bleibt über Neustarts erhalten. Wartezeit, Wiederholungen und Wiederholungspause sind konfigurierbar.

## Aufrufe

```php
TAD_StartCall(12345, '+491701234567', 'Dies ist eine Testansage.');
```

`TAD_ClearQueue(InstanzID)` leert die Warteschlange. `TAD_Hangup(InstanzID)` beendet den aktiven Anruf.
