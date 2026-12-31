[English](README.md) · [Italiano](README.it.md) · **Deutsch** · [Español](README.es.md) · [Français](README.fr.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [中文](README.zh.md)

# PROTON

**Eine komplette FT8-, FT4- und JTTY-Station für Windows: Empfänger, Sender, automatischer Operator, Logbuch und Fernbedienung per Telefon in einem Programm.**

by IU5VLR · Gabriele Ciampalini

**[⬇ Herunterladen](https://github.com/IU5VLR/proton-update/releases/latest)** · 30 Tage kostenlos

[![PROTON](docs/img/cover.de.jpg)](https://iu5vlr.github.io/proton-update/?lang=de)

![PROTON](docs/img/radio.png)

*Der Radio-Bildschirm (englische Oberfläche). Die Stationen stammen aus öffentlichen Testaufnahmen.*

## Was PROTON ist

PROTON ist Software für lizenzierte Funkamateure. Du verbindest deinen Transceiver per USB-Kabel mit dem PC, und PROTON erledigt alles, was eine Station für digitale Betriebsarten braucht: Es hört das Band ab, dekodiert die Signale, sendet deine Antworten, stellt das Funkgerät ein und schreibt das Log.

Ein weiteres Programm für digitale Betriebsarten ist nicht nötig: Dekoder und Sender sind eigene Entwicklungen.

## Was es in der Praxis tut

- **Dekodiert FT8 und FT4** mit eigenem Empfänger und zeigt jede Station mit Flagge, Land, Entfernung und Richtung.
- **Fährt das QSO für dich, wenn du willst.** In AUTO wählt es, wen es ruft, führt die Verbindung zu Ende und loggt sie. In MANUELL klickst du, und es folgt dir wie in den Programmen, die du schon kennst.
- **Sagt dir, wen sich zu rufen lohnt.** Die Rangliste ordnet die Stationen jeder Periode: neue Länder und andere Kontinente zuerst, und wer dich ruft, steht immer ganz oben.
- **Zeigt, wo du gehört wirst**, live auf einer Karte, aus den öffentlichen Empfangsberichten.
- **Verliert keinen Anrufer.** Wer dich während eines QSOs ruft, wartet in einer Warteschlange und bekommt direkt danach Antwort.
- **Steuert das Funkgerät selbst**: findet den Port, stellt Band, Betriebsart und Frequenz ein, liest Leistung und SWR.
- **Führt das Log**: Export als ADIF und Excel, dazu eQSL, QRZ.com-Logbuch und DX-Cluster-Spots, sobald ein QSO geloggt ist.
- **Läuft vom Telefon aus.** QR-Code scannen, und du bedienst die Station von überall, auch über 4G und 5G, mit dem Audio des Funkgeräts. Auf dem Telefon wird nichts installiert.
- **JTTY**, die neue Freitext-Betriebsart, mit QSO-Logging.
- **Neun Sprachen**: Deutsch, Englisch, Italienisch, Spanisch, Französisch, Portugiesisch, Russisch, Japanisch, Chinesisch.

## Es weiß, wer antworten wird.

Alle 15 Sekunden betrachtet PROTON jede gehörte Station und schätzt die Chance, dass das QSO von deiner Station aus wirklich zustande kommt, heute, auf diesem Band. Dann wägt es ab, was dir dieser Kontakt wert ist.

- **In AUTO ist es dein Operator.** Es ruft, antwortet, schließt ab und loggt selbst. Es gibt einem Anrufer von einem anderen Kontinent den Vortritt, stellt Anrufer während eines QSOs in die Warteschlange und hört auf zu rufen, wenn niemand antwortet.
- **In der Rangliste behältst du das Kommando.** Dieselben Vorhersagen werden zu einer geordneten Liste, mit der Antwortchance neben jedem Rufzeichen. Du wählst mit einem Klick, und PROTON übernimmt nie von sich aus.
- **Es sagt dir, warum.** Jeder Vorschlag kommt mit seinen Gründen in einfachen Worten: hat gerade ein QSO beendet, niemand sonst ruft, neues Land.

**Wenn PROTON eine Zahl nennt, trifft sie ein.** Geprüft an 525.742 Fällen aus Regionen und Tagen, die es nie gesehen hatte.

| PROTON sagt | 20 % | 40 % | 60 % | 80 % |
|---|:---:|:---:|:---:|:---:|
| Eingetroffen | **20 %** | **38 %** | **57 %** | **77 %** |

**Zwei Stationen rufen, eine bekommt Antwort.** PROTON tippt in 81 von 100 Fällen auf die richtige. Geprüft an 67.419 Anrufen, die es nie gesehen hatte.

![Ranking](docs/img/ranking.png)

*Die Rangliste: wen man jetzt rufen sollte, mit der Antwortchance (englische Oberfläche).*

## Gemessen, nicht versprochen

Wir haben PROTON und die zwei meistgenutzten FT8-Programme mit denselben Aufnahmen laufen lassen. **A** ist das meistgenutzte, **B** die bekannteste Alternative. Beide waren auf die empfindlichste Dekodierung eingestellt.

### 1. Echte Bandaufnahmen

62 Perioden zu 15 Sekunden aus einem öffentlichen FT8-Testsatz, 38 davon von einem vollen 20-m-Band.

| | Dekodierte Nachrichten | Vorteil von PROTON |
|---|---:|---:|
| PROTON, jede Periode für sich | **1.836** | |
| Programm B | 1.645 | **+12 %** |
| Programm A | 1.460 | **+26 %** |
| PROTON im normalen Betrieb (merkt sich die vorigen Perioden) | **2.038** | **+24 %** gegenüber B · **+40 %** gegenüber A |

Von den Nachrichten, die A dekodiert hat, fehlten PROTON 1,3 %. Von denen, die B dekodiert hat, 3,0 %.

### 2. Schwache Signale, mit bekannter Wahrheit

600 erzeugte Signale mit exaktem Pegel in weißem Rauschen, 60 je Pegel.

![sensitivity](docs/img/sensitivity.png)

| Signalpegel | PROTON | A | B |
|---|:---:|:---:|:---:|
| −21 dB | **59 / 60** | 30 / 60 | 3 / 60 |
| −22 dB | **50 / 60** | 2 / 60 | 0 / 60 |
| −23 dB | **32 / 60** | 0 / 60 | 0 / 60 |
| −24 dB | **16 / 60** | 0 / 60 | 0 / 60 |
| Hälfte der Signale dekodiert bei | **−23 dB** | −21 dB | −20 dB |

### 3. Volles Band, mit bekannter Wahrheit

1.200 erzeugte Signale, 40 je Periode, von sehr schwach bis sehr stark.

| | PROTON | A | B |
|---|:---:|:---:|:---:|
| Alle Signale | **95,9 %** | 85,6 % | 83,6 % |
| Schwache Signale (unter −15 dB) | **86 %** | 56 % | 46 % |

### Was das für dich bedeutet

PROTON dekodiert Signale, die **2 dB schwächer sind als bei A und 3 dB schwächer als bei B**. Um von den anderen Programmen dekodiert zu werden, bräuchte dieselbe Station etwa 60 % mehr Leistung (A) oder die doppelte Leistung (B). Das gilt für den Empfang: Wie weit dein eigenes Signal reicht, ändert sich dadurch nicht.

### Wie wir gemessen haben, und die Grenzen

- Die anderen Programme wurden unverändert so benutzt, wie sie verteilt werden, in den Versionen aus Ubuntu 24.04 LTS (Dezember 2026). Neuere Versionen können sich anders verhalten.
- Die erzeugten Signale sind Standardnachrichten in gaußschem Rauschen, mit dem Signal-Rausch-Verhältnis wie üblich auf 2500 Hz bezogen. Echte Bänder haben auch Schwund und Störungen, deshalb zeigen wir beide Arten von Test.
- Deine Ergebnisse hängen von deiner Antenne, deinem Störpegel und den Ausbreitungsbedingungen ab. Dafür ist der kostenlose Monat da.

## Unser Sender arbeitet besser.

Mehr zu dekodieren ist die halbe Arbeit. Die andere Hälfte ist, mit dem eigenen Anruf durchzukommen, wenn zehn Stationen dieselbe rufen. PROTON steuert die Aussendung für dich.

- **Es merkt den Anruf vor.** Mit Vormerken wartet dein Anruf, solange die Station beschäftigt ist, und geht hinaus, sobald sie dir zuhören kann.
- **Sauberes Signal, automatisch.** PROTON hält den Audiopegel im Zaum, damit die ALC bleibt, wo sie hingehört, und zeigt beim Senden Leistung und SWR.
- **Es verschenkt keine Periode.** Antworten gehen in der direkt folgenden Periode hinaus, und wenn ein QSO endet, wird der nächste Anrufer schon bedient.

| | Antworten je 100 Anrufe | |
|---|:---:|:---:|
| PROTON | **17** | |
| Programm B, Standardeinstellungen | 10 | **+70 %** |
| Programm A, Standardeinstellungen | 15 | **+13 %** |

Berechnet aus den Antwortquoten, gemessen an 172.596 echten Anrufen von 13.434 Stationen, in derselben Periode und bei gleichem Signal. Die beiden anderen Programme laufen mit ihren Standard-Sendeeinstellungen.

## Gebaut wie ein Steuerungssystem

- **Kern in Rust geschrieben**: native Geschwindigkeit, keine Laufzeitumgebung zu installieren, speichersicher. Das Fenster nutzt Webtechnik, deshalb haben PC, Tablet und Telefon dieselbe Oberfläche.
- **Ein Aufbau wie bei den Echtzeitsystemen in Autos und Industrieanlagen**: viele kleine Prozesse mit je einer Aufgabe, die nur über geprüfte Nachrichten miteinander sprechen. Fällt einer aus, wird nur er neu gestartet, die anderen arbeiten weiter.
- **Ein Wächter über allem**, mit einer Regel: im Zweifel ist der Sender aus. Jede Aussendung hat ein Ablaufdatum, und wenn das Programm abstürzt, geht das Funkgerät auf Empfang zurück.
- **Fenster schließen, und alles stoppt** in weniger als einer Sekunde (gemessen 0,6 s).
- **Senderschutz**: eine einstellbare Grenze für die Sendeminuten pro Stunde.
- **Fernverbindung verschlüsselt** von Ende zu Ende, direkt zwischen Telefon und Station.
- **Mehr als 800 automatische Prüfungen** vor jeder Version.
- **Kein Code aus anderen Programmen**: Der Dekoder wurde von Grund auf neu geschrieben. Die Lizenzen der Fremdkomponenten liegen dem Paket bei.

![Dashboard](docs/img/dashboard.png)

*Das Dashboard: das laufende QSO und die Karte, wo du gehört wirst (italienische Oberfläche).*

<img src="docs/img/phone.png" width="300" alt="PROTON on a phone">

*Dieselbe Station auf dem Telefon.*

## 30 Tage kostenlos testen

1. [Installer herunterladen](https://github.com/IU5VLR/proton-update/releases/latest) und starten.
2. Funkgerät per USB-Kabel anschließen.
3. Rufzeichen und Locator eintragen. PROTON findet das Funkgerät selbst.

Es ist die Vollversion: keine Zahlungskarte, keine Registrierung. Während der öffentlichen Beta ist auch der Lizenzcode nach den 30 Tagen kostenlos: bei IU5VLR anfragen.

### Was du brauchst

- Windows 10 oder 11, 64 Bit.
- Einen Icom- (CI-V) oder Yaesu-Transceiver (CAT) mit USB. PROTON wird mit einem Icom IC-7300 entwickelt und im Funkbetrieb getestet.
- Internet nur für die Karten, die Empfangsberichte und die Verbindung zum Telefon.

---

PROTON ist eine öffentliche Beta, nicht kommerziell, ohne jede Gewährleistung. Jede Kopie ist persönlich und darf nicht weitergegeben werden. Für den Sendebetrieb ist der lizenzierte Operator verantwortlich: Beachte die Vorschriften deines Landes, auch die zum automatischen Betrieb.

© 2026 IU5VLR · Gabriele Ciampalini
