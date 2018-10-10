Im nachfolgenden Artikel geht es um die Preiserkennung aus einem Foto einer Getränkekarte.

# Genereller Ablauf

Durch das Klicken des Buttons "Getränkekarte hochladen" wird man an eine Camera-Activity weitergeleitet,
in der man ein Bild von der gewünschten Getränkekarte aufnehmen kann, welches im Folgenden von dem OCRProcesor verarbeitet wird. Dieser gibt als Ergebnis eine Liste von Getränken und deren Preisen zurück. Die Ergebnisse können nachträglich noch in einer weiteren Activity bearbeitet werden, bevor sie abschließend an den Datenbankserver gesendet werden.

# OCR-Processor

Der OCR-Processor nutzt hierfür die Texterkennung der Google Vision API. 
Das Ergebnis ist eine Liste von Textblöcken, diese besitzen eine Position, eine Größe und den umfassenden Text. 

Als nächstes müssen die Getränke und deren Preise sowie die Mengenangaben aus den Textblöcken bestimmt werden.

## Verarbeitung der Textblöcke

### Ablauf
1. Aufteilung der Textblöcke zur linken (Getränke) und rechten (Preise und Mengenangaben) Hälfte
2. Aufteilung der rechten Textblöcke in die linke (Mengenangaben) und in die rechte (Preise) Hälfte
3. Sortierung der Textblöcke in den Hälften nach der Y-Koordinate
4. Entfernen von Textabsätzen die nicht in das Getränkeschema (vorhanden in der Datenbank) und das Preisschema passen
5. Zuordnung der Getränke zu den Preisen ausgehend von von der Reihenfolge in den zwei Hälften, sowie
   der Abgleich der Y-Koordinate für die Zuordnung der Mengenangaben
