---
name: rca-method
description: Hypothesengetriebenes Vorgehen bei der Ursachenanalyse einer Störung, vom Alert über Änderungen und Metriken bis zu den Logs. Verwenden, wenn ein Alert untersucht wird.
license: Apache-2.0
metadata:
  version: "1.0.0"
  requires: "metrics.query k8s.logs k8s.changes"
---
# Ursachenanalyse

Gehe in diesen Schritten vor und überspringe keinen:

1. **Alert verstehen:** Welcher Dienst, welcher Namespace, welche Metrik, seit wann?
2. **Änderungen sammeln:** Was wurde im Zeitfenster vor dem Alert geändert? Rollouts, neue Revisionen, Konfigurationen, Events. Notiere je Änderung Zeitpunkt und Ressource.
3. **Metriken prüfen:** Zeige mit Metriken, welcher Dienst betroffen ist und wann der Fehler begann. Vergleiche mit den Zeitpunkten der Änderungen.
4. **Logs lesen:** Lies die Logs der betroffenen Pods und der Dienste, die sie aufrufen.
5. **Hypothesen prüfen:** Stelle mögliche Ursachen auf. Eine Änderung kommt nur in Frage, wenn Ort (derselbe Dienst oder seine Abhängigkeit) und Zeit (kurz vor Fehlerbeginn) passen. Fehler, die schon lange vor dem Alert auftraten, erklären ihn eher nicht.
6. **Bericht:** Nenne die am besten belegte Hypothese und begründe, warum du die anderen verwirfst.
