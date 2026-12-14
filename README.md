# Studio Inventar

[App öffnen](https://floriannitz08-arch.github.io/inventar/)

## Auf dem iPad

1. Die App in Safari öffnen. Für den schnellen Zugriff ein Lesezeichen anlegen.
2. Unter „I Got Piercings“ ein Modell auswählen. Bei mehreren Varianten nach Farbe, Material oder Größe filtern und die gewünschte Variante antippen.
3. Die erste Stückzahl eingeben und speichern. „Noch nicht gezählt“ bedeutet, dass die Menge offen ist. Eine gespeicherte Null bezeichnet einen leeren Bestand.
4. Über „Etikett drucken“ ein Etikett für diese Variante erstellen. Beim Scannen mit der Kamera-App den Link im selben Safari-Profil öffnen. Alternativ unter „QR scannen“ die Artikelnummer eingeben. Der direkte Kamerascan in der App benötigt BarcodeDetector.
5. Mit Minus und Plus oder per Zahleneingabe die Menge anpassen und speichern. Das Protokoll zeigt frühere Zählungen und Änderungen. „Nachbestellen“ filtert gezählte Varianten, deren Stückzahl höchstens dem Mindestbestand entspricht.

## Sortiment und Speicherung

Die erste Kollektion enthält 214 Varianten in 36 Modellgruppen. Die öffentlich enthaltenen Beispielbilder gelten jeweils für eine Modellgruppe. Für die genaue Ausführung die Variantenangaben beachten. Das Startsortiment enthält keine Preise oder Bestellmengen.

Die fünf Bereiche sind Kategorien ohne getrennte Zugriffsrechte. Die öffentliche Website stellt den Startkatalog bereit. Nachträglich eingetragene Bestände, Fotos und Protokolle liegen in IndexedDB im Browserprofil. Es gibt keinen automatischen Abgleich zwischen Geräten. Andere Anwendungen auf derselben Web-Origin können denselben Browserspeicher erreichen.

Regelmäßig eine Sicherung über „Datensicherung“ herunterladen, besonders vor einem Gerätewechsel oder dem Löschen von Browserdaten. Eine Wiederherstellung ersetzt alle fünf Bereiche. Sicherungen vertraulich aufbewahren und niemals ins öffentliche Repository hochladen.

## Technik

index.html enthält die gesamte App und benötigt keinen Build. Beim lokalen Öffnen enthalten QR-Codes nur die Artikelnummer. Für verlinkte Etiketten die veröffentlichte HTTPS-Adresse verwenden.

QR-Code-Generator von Kazuhiko Arase, MIT-Lizenz in index.html, aus der Node-Fassung von qrcode-terminal.
