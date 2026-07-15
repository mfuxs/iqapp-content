# IQ.app Content

Dieses öffentliche Repository verteilt die unabhängig geprüften,
deutschsprachigen Aufgabenpakete für IQ.app. Es enthält keinen App-Code und
keine privaten Signaturschlüssel.

## Aktuelles Paket

- `manifest.json`: maschinenlesbarer Verweis auf das aktuelle Release
- `puzzles_de.json`: lesbare Kopie des aktuellen Aufgabenbestands
- `content_public.key`: Ed25519-Schlüssel zur Signaturprüfung
- `schema/puzzle.schema.json`: Schema der derzeit unterstützten Aufgaben

Die App lädt zuerst das Manifest und akzeptiert ein Paket nur bei passender
SHA-256-Prüfsumme, gültiger Ed25519-Signatur, kompatibler Schema-/App-Version
und zwei gespeicherten unabhängigen Reviewer-Freigaben pro Aufgabe.

## Erweiterbarkeit

Neue Aufgaben in vorhandenen Kategorien und Antworttypen können ohne App-Update
erscheinen. Neue Kategorie-IDs benötigen mit Schema-Version 1 noch ein
App-Update; neue Interaktionstypen benötigen grundsätzlich einen Renderer,
Evaluator und Validator in der App.

## Lizenz

Das Repository ist zur technischen Auslieferung öffentlich. Eine Lizenz für
Weiterverwendung oder kommerzielle Nutzung wird vor der Öffnung für externe
Beiträge separat festgelegt.
