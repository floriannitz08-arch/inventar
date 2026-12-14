# Studio Inventar

index.html herunterladen und in einem aktuellen Browser öffnen. Die Anwendung benötigt keinen Build und lädt keine externen Skripte. Die fünf Bereiche starten leer. Für jede Größe oder Materialvariante einen eigenen Artikel erfassen.

## Beim ersten Einsatz

1. Bereich auswählen und „Neuer Artikel“ öffnen. Namen und Stückzahl eintragen, Foto auswählen und speichern.
2. Unter „QR & Details“ das Etikett drucken. Den Code vor dem Seriendruck auf dem vorgesehenen Gerät testen.
3. „QR scannen“ öffnen und die Kamera erlauben. Die App zeigt den zuletzt gespeicherten Bestand. Mit − oder + anpassen oder die Zahl überschreiben. Erst „Speichern“ übernimmt die Änderung. Wer nur nachschauen möchte, schließt das Fenster.
4. Über „Zählen“ den tatsächlichen Bestand eintragen. Das Inventurprotokoll zeigt vorherige und neue Mengen. Bei Erreichen oder Unterschreiten des Mindestbestands erscheint „Nachbestellen“.
5. Regelmäßig eine Datensicherung herunterladen, besonders vor Änderungen am Browser oder einem Umzug. Die JSON-Datei enthält auch Fotos und private Daten. Nicht in GitHub hochladen.

## Grenzen dieser Version

- Ein Gerät, ein Browserprofil, ein geöffnetes Fenster. Daten liegen lokal in IndexedDB. Browserdaten löschen, Inkognitomodus, andere Dateipfade oder eine andere Webadresse können zum Verlust des Zugriffs führen. Wiederherstellen ersetzt den gesamten Bestand. Es gibt keine automatische Synchronisierung.
- Alle fünf Bereiche einschließlich Mads Privat sind für jeden mit Zugriff auf das Browserprofil sichtbar. Keine getrennten Zugriffsrechte.
- Die lokale Datei erzeugt Codes mit Artikelnummer. Bei Bereitstellung über eine kurze HTTPS-Adresse enthalten neu gedruckte Codes einen Link. Die Daten müssen im aufgerufenen Browser vorhanden sein. Der QR-Code speichert keine Mengen und bleibt nach Änderungen gültig.
- Kamerascan erfordert einen Browser mit BarcodeDetector, Kamerazugriff und sicherem Kontext. Alternativ die gedruckte Nummer eingeben oder den Text aus der Kamera-App einfügen.
- Bei Speicherung auf GitHub nur die Projektdateien versionieren. GitHub allein synchronisiert keine Bestände. Für gemeinsamen Live-Betrieb sind eine zentrale Datenbank und Benutzerzugänge erforderlich.

QR-Code-Generator von Kazuhiko Arase, MIT-Lizenz in index.html, aus der Node-Fassung von qrcode-terminal. Die Module sind für den Offline-Betrieb zusammengefasst.
