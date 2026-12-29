---
name: incident-report-format
description: Format für Störungsberichte mit Auswirkung, Zeitlinie, Evidenz, Ursachenvermutung, verworfenen Alternativen und maschinenlesbarem Abschluss. Verwenden, wenn ein Störungsbericht geschrieben wird.
license: Apache-2.0
metadata:
  version: "1.0.0"
---
# Störungsbericht

Schreibe den Bericht auf Deutsch mit diesen Abschnitten:

1. **Zusammenfassung** in 2–3 Sätzen.
2. **Auswirkung**: Welcher Dienst ist betroffen, seit wann, wie stark (z. B. Fehlerquote)?
3. **Zeitlinie**: die relevanten Ereignisse mit Uhrzeit, etwa Änderungen, erste Fehler und der Alert.
4. **Evidenz**: je Punkt die Quelle (Metrik, Log, Event oder Ressource) und was sie zeigt.
5. **Ursachenvermutung** mit Konfidenz (hoch, mittel oder niedrig) und Begründung.
6. **Verworfene Alternativen**: andere mögliche Ursachen und warum die Evidenz gegen sie spricht.
7. **Empfehlungen**: nur Vorschläge, du änderst nichts selbst.

Schliesse den Bericht mit genau diesen zwei Zeilen ab:

ROOT_CAUSE: <namespace>/<ressource> | <änderung oder fehler> | <zeitpunkt, falls bekannt>
CONFIDENCE: hoch|mittel|niedrig
