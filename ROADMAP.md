# HaushaltOS — Product Roadmap

**Weniger organisieren. Besser essen. Mehr gemeinsam genießen.**

## Vision
Ein personalisiertes Haushaltsbetriebssystem, das Ernährung, Einkauf, Lagerung, Zubereitung und Aufgabenverteilung zu einem lernenden Versorgungsprozess verbindet. Ziel ist weniger mentale Organisationsarbeit, nicht mehr Verwaltungsaufwand.

## Problem und Nutzenversprechen
Fragmentierte Rezept-, Einkaufs- und Aufgabenlösungen überlassen die Koordination dem Haushalt. HaushaltOS verbindet Entscheidungen mit ihrer praktischen Ausführung und berücksichtigt Genuss, ausgewogene Ernährung, verfügbare Zeit, Geräte, Bestände und Haltbarkeit. Der initiale Anwendungsfall ist ein Zweipersonenhaushalt mit unterschiedlichen Vorlieben und Essensorten. Persönliche Gesundheitsdaten bleiben privat.

## Roadmap
| Phase | Nutzenversprechen | Deliverables | Exit-Kriterium |
|---|---|---|---|
| 1 — Structured Household (MVP / v0.1) | Verlässliche Grundversorgung | Gemeinsame Menüfreigabe, Portionsbilanz, Einkaufsliste, Sonntagsbrunch, Meal Prep, Lager- und Auftauplan, Rollen | Eine Woche praktisch erprobt, Abweichungen und Feedback dokumentiert |
| 2 — Connected Household (v0.2) | Ein durchgängiger Workflow statt manueller Übertragungen | Rezeptdatenmodell, aggregierte Mengen und Packungsgrößen, Bestandsabzug, Bring-Import, Tagesaufgaben | Eine freigegebene Woche erzeugt konsistente Einkaufsliste und Ablaufplan; Import am Mobilgerät geprüft |
| 3 — Adaptive Household (v0.3) | Planung passt sich tatsächlichem Verbrauch an | Individuelle Präferenzen, Portionen, Aufwärmqualität, Feedback, Verbrauchs- und Restedaten, Rezeptbewertung | Mindestens drei Wochen mit dokumentierten Anpassungen; beide akzeptieren die Vorschläge |
| 4 — Intelligent Household (v0.4) | Proaktive Unterstützung statt reaktiver Organisation | Haltbarkeitsprüfung, Verbrauchsprioritäten, Auftauerinnerungen, flexible Ersatzgerichte, Bestandsprognosen | Geplante Änderungen lösen konsistente Mengen- und Aufgabenupdates aus; keine ungeprüften Haltbarkeitsannahmen |
| 5 — Autonomous Household (v1.0) | Weitgehend selbstorganisierte Versorgung unter menschlicher Kontrolle | Automatischer Wochenentwurf, Freigabe, Einkaufsexport, tägliche Unterstützung, kontinuierliches Review | Regelbetrieb über vier Wochen; Freigabe und Ausnahmen bleiben beim Haushalt; messbar weniger Organisationszeit als im Pilot |

Phasen sind abhängig von der Praxiserprobung, keine verbindlichen Liefertermine. Externe Integrationen hängen von Berechtigungen und verfügbaren Schnittstellen ab.

## MECE-Backlog
Die sieben Arbeitsbereiche in [Haushaltssystem-Projekt.md](Haushaltssystem-Projekt.md) bleiben die operative Struktur: Anforderungen, Planung, Einkauf, Lagerung, Produktion, Ausführung, Evaluation. Automatisierung ist eine Querschnittsfunktion. Die Roadmap gruppiert deren Ergebnisse nach zunehmendem Nutzwert.

## Erfolgsmessung
- Aktive Organisationszeit pro Woche (Pilot-Baseline erfassen; Zielhypothese: mindestens 50 % Reduktion bis v1.0).
- Anteil tatsächlich genutzter geplanter Mahlzeiten (Zielhypothese: mindestens 80 %, spontane Änderungen sind zulässig).
- Ungeplante Nachkäufe und entsorgte Lebensmittel (Trend gegenüber Baseline reduzieren).
- Genuss, Alltagstauglichkeit und Fairness: beide bewerten separat auf einer Skala von 1–5 (Zielhypothese: mindestens 4).
- Verlässliche verfügbare Mahlzeiten, ohne ausfallende Mahlzeiten oder zu geringe Ernährung als Erfolg zu werten.

Ziele sind Hypothesen, keine gemessenen Ergebnisse. Wöchentlich höchstens drei Verbesserungen nach PDCA.

## Aktueller Stand — 05.12.2026
Phase 1 im Test, nicht abgeschlossen. Gemeinsame Präferenzen, Brunch, kleinere Portionen, Bolognese-Meal-Prep und Lagerlogik geplant. Der letzte Einkauf wurde auf Brunch und Bolognese begrenzt; restliche Wochenversorgung nicht bestätigt. Bring-Import nicht validiert. GitHub-Dokumentation erfolgreich versioniert.

## Nächste Schritte
1. Sonntagsprozess praktisch testen und Aufwand/Portionen erfassen.
2. Restliche Wochenversorgung mit tatsächlichen Beständen abgleichen.
3. Wochenreview durchführen und maximal drei Änderungen priorisieren.
4. Danach konsistente Rezept-/Mengenstruktur und Bring-Integration entwickeln.

## 30-Sekunden-Pitch
HaushaltOS macht aus fragmentierten Rezepten, Einkaufslisten und Aufgaben ein zusammenhängendes Versorgungssystem. Es plant nach Geschmack, Alltag und vorhandenen Ressourcen, verbindet Einkauf mit Lagerung und Zubereitung und verbessert sich durch reale Rückmeldungen. Wir starten mit einem praktisch erprobten Wochenprozess und automatisieren schrittweise die Koordination – bei jederzeitiger menschlicher Freigabe. Der Nutzen: weniger mentale Belastung, weniger Verschwendung und mehr verlässlich verfügbare, genussvolle Mahlzeiten.
