# Abgabe der Gruppe

Vor der Abgabe ausfüllen und committen. Ablauf: [Abgabeanleitung](docs/ABGABE.md).

**Moodle-Gruppe (A, B, C oder G):** C

## Mitglieder

| GitHub-Benutzername        | Arbeitsteam beim Einstieg (1 oder 2) |
|----------------------------|--------------------------------------|
| AdeaB5                     | 1                                    |
| RamzyYoussef               | 2                                    |
| SarahKha1                  | 1                                    |
| NataliiaVoroninaCampus02AT | 2                                    |

Gruppe G ergänzt eine fünfte Zeile. Nennt alle Mitglieder und dokumentiert unten
auch die wechselnde Besetzung des Zweier- und Dreierteams.
Vollständige Namen und die Zuordnung zu den GitHub-Benutzernamen meldet ihr in Moodle.

## Aufgaben und Nachweise

Status: noch nicht freigegeben, in Arbeit oder erledigt.

| Aufgabe | Status   | Issues / Pull Requests                                                           | Neue Tests bzw. CI-Nachweis |
| --- |----------|----------------------------------------------------------------------------------| --- |
| 1: Modulo | erledigt | [Issue #3](https://github.com/SarahKha1/calculator-gruppe-c/issues/3)                | 5 Unit-Tests (testModuloOperation, testModuloWithoutRemainder, testModuloWithNegativeNumber, testModuloByZero, testModuloWithOneNumber), 1 Parser-Test (testParserModulo), XML-Datei testModulo.xml, CI erfolgreich |
| 2: E2E-Tests | erledigt | [Issue #4](https://github.com/SarahKha1/calculator-gruppe-c/issues/4)            | 2 E2E-Tests (testAdditionAndMultiplication, testSubtractionAndDivision), 2 XML-Testdateien (e2eTest01.xml, e2eTest02.xml), ohne Mocks, CI erfolgreich |
| 3: sin/cos | erledigt | [Issue #1](https://github.com/SarahKha1/calculator-gruppe-c/issues/1), [Pull Request #2](https://github.com/SarahKha1/calculator-gruppe-c/pull/2) | 6 Unit-Tests, 2 E2E-Tests (e2eSin.xml, e2eCos.xml), CI: 24 Tests erfolgreich, 0 Fehler |
| 4: Skalarprodukt | erledigt | [Pull Request #5](https://github.com/SarahKha1/calculator-gruppe-c/pull/5)       | 3 Unit-Tests, 2 XML-Tests (dotproduct-length-one.xml, dotproduct-length-two.xml), CI erfolgreich |
| CI | erledigt | [GitHub Actions](https://github.com/SarahKha1/calculator-gruppe-c/actions) | [JavaCI #16 erfolgreich](https://github.com/SarahKha1/calculator-gruppe-c/actions/runs/46126023344) | 

## Zusammenarbeit

Nennt für die fälligen Aufgaben die beteiligten Arbeitsteams und verlinkt die
gegenseitigen Reviews. Beschreibt kurz, wie ihr die Rollen gewechselt habt.

Unsere Gruppe C besteht aus vier Personen, die zu Beginn in zwei Arbeitsteams eingeteilt wurden:

- **Arbeitsteam 1:** SarahKha1 und AdeaB5
- **Arbeitsteam 2:** RamzyYoussef und NataliiaVoroninaCampus02AT

Aufgrund zeitlicher Schwierigkeiten und unterschiedlicher Verfügbarkeiten haben wir uns dazu entschieden, die Aufgaben untereinander aufzuteilen und größtenteils selbstständig zu bearbeiten. So konnte jeder seine Aufgaben zeitlich flexibel umsetzen.

**Übung 1 – Modulo**

Die Modulo-Operation wurde von SarahKha1 (Arbeitsteam 1) implementiert und mit verschiedenen Unit-Tests überprüft. Die Aufgabe wurde über [Issue #3](https://github.com/SarahKha1/calculator-gruppe-c/issues/3) dokumentiert. Die Änderungen wurden direkt auf main gepusht, weshalb kein Pull Request und kein reguläres Review durchgeführt wurde.

**Übung 2 – E2E-Tests**

Die E2E-Tests wurden ebenfalls von SarahKha1 (Arbeitsteam 1) übernommen. Dafür wurden zwei XML-Testdateien und eine neue Testklasse erstellt. Die Umsetzung wurde über [Issue #4](https://github.com/SarahKha1/calculator-gruppe-c/issues/4) dokumentiert. Auch hier wurden die Änderungen direkt auf main gepusht.

**Übung 3 – Sinus und Kosinus**

Diese Aufgabe wurde von AdeaB5 (Arbeitsteam 1) übernommen. Dabei wurden die Sinus- und Kosinus-Funktionen implementiert sowie Unit- und E2E-Tests erstellt. Die Änderungen wurden über [Issue #1](https://github.com/SarahKha1/calculator-gruppe-c/issues/1) und [Pull Request #2](https://github.com/SarahKha1/calculator-gruppe-c/pull/2) dokumentiert und anschließend in main übernommen. Arbeitsteam 2 wurde um ein Review gebeten.

**Übung 4 – Skalarprodukt**

Die vierte Aufgabe wurde von Nataliia (Arbeitsteam 2) übernommen. Dabei wurde die Skalarprodukt-Funktion implementiert und getestet. Die Änderungen wurden über [Pull Request #5](https://github.com/SarahKha1/calculator-gruppe-c/pull/5) dokumentiert und anschließend in main übernommen.

**Übungen im Puzzleroom**

RamzyYoussef (Arbeitsteam 2) war für die Bearbeitung der Übungen im Puzzleroom zuständig.

## Offene Probleme

Was funktioniert noch nicht oder weicht von der Aufgabenstellung ab?
Wenn keine Probleme bekannt sind, schreibt ausdrücklich „Keine bekannt“.


**Übung 1 – Modulo**

Bei Übung 1 wurde die Modulo-Operation erfolgreich implementiert und getestet. 
Die Änderungen wurden jedoch direkt auf den Main-Branch gepusht, weshalb kein Pull Request und somit kein reguläres Code-Review durchgeführt wurde. 
Weitere Probleme sind nicht bekannt.

**Übung 2 -  E2E Tests**

Bei Übung 2 wurden die End-to-End-Tests erfolgreich umgesetzt und getestet. 
Auch hier wurden die Änderungen direkt auf den Main-Branch gepusht, weshalb kein Pull Request und somit kein reguläres Code-Review durchgeführt wurde. 
Weitere Probleme sind nicht bekannt.

**Übung 3 - sin/cos**

Bei Aufgabe 3 gab es zunächst Schwierigkeiten beim Ausführen der Tests über IntelliJ und Maven.
Das Problem konnte behoben werden. Anschließend liefen alle 24 Tests erfolgreich durch.
Aktuell sind keine offenen Probleme bekannt.

**Übung 4 – Skalarprodukt**

Die Skalarprodukt-Funktion wurde erfolgreich implementiert und getestet. 
Der Pull Request wurde in main übernommen. Ein reguläres Code-Review wurde nicht dokumentiert. 
Weitere Probleme sind nicht bekannt.


Release-Link, Tag und vollständige Commit-ID nach dem Release in Moodle eintragen.
