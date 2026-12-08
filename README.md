<a href="https://abbadontrd.github.io/Swisscom-Treue-Paket/"><img src=".github/assets/hero.webp" alt="Das Treue-Paket, ein klickbarer Prototyp für langjährige Swisscom-Kundinnen und -Kunden" width="100%"></a>

<p align="center">
  <a href="https://abbadontrd.github.io/Swisscom-Treue-Paket/"><b>Prototyp öffnen</b></a> &nbsp;·&nbsp;
  <a href="#so-sieht-er-aus">Screenshots</a> &nbsp;·&nbsp;
  <a href="#wofür-wir-ihn-gebraucht-haben">Einsatz im üK</a> &nbsp;·&nbsp;
  <a href="#warum-er-online-ist">Warum online</a>
</p>

<br>

Wer seit Jahren bei Swisscom ist, zahlt oft deutlich mehr als Neukunden für dieselbe Leistung und bekommt für die Treue kaum etwas zurück. Das Treue-Paket dreht das um: Treuepunkte, die mit den Jahren mehr wert werden, ein Overpay-Schutz, der sich von selbst meldet, ein persönlicher Jahresrückblick und eine feste Ansprechperson.

Dieses Repository enthält den klickbaren Prototyp dazu. Er ist eine einzige HTML-Datei, läuft ohne Server und sieht aus wie swisscom.ch. Entstanden ist er im üK 368 am ZLI als Gruppenarbeit von Hannah und Tiago.

<br>

## Was im Paket steckt

<img src=".github/assets/paket.webp" alt="Die sechs Bausteine: Treuepunkte x2, Overpay-Schutz, Treue-Rückblick, Prämien statt Gewinnspiele, feste Ansprechperson und Treue Plus" width="100%">

<br>

## So sieht er aus

<img src=".github/assets/screens.webp" alt="Sechs Screens des Prototyps: Startseite, Treue Dashboard, Abo-Check, Prämien-Shop, Treue Basis und Treue Plus, Bestellung" width="100%">

<br>

<img src=".github/assets/rueckblick.webp" alt="Der Treue-Rückblick animiert: alle 13 Folien aus dem Prototyp, mit Ratefrage, aufgedeckter Sammelkarte und Jahresvergleich" width="100%">

<br>

## Wofür wir ihn gebraucht haben

Der Prototyp gehört zur Leistungsbeurteilung im üK 368 "Lösungsmöglichkeiten für Kundenerlebnisse erarbeiten". In Element b haben wir das Treue-Paket als Konzept ausgearbeitet, mit der Persona Marlies Brunner, 60, seit 2006 Kundin, und sechs Hypothesen. Element c verlangt einen Prototyp, ein Testkonzept und Tests mit echten Personen.

Am 8. Dezember 2026 haben fünf Testpersonen je fünf Aufgaben gelöst. Sie sollten den Rückblick finden, herausfinden, ob sie zu viel zahlen, eine Prämie einlösen, ein Handy-Abo bestellen und ihre Ansprechperson kontaktieren. Gemessen hat der Prototyp selbst.

<img src=".github/assets/testmodus.webp" alt="Der eingebaute Testmodus mit Auswertung, Testperson anlegen und Heatmap" width="100%">

<table>
  <tr><td><sub>SHIFT + K</sub></td><td>Testmodus: Testperson anlegen, Test führen, auswerten und als JSON oder CSV exportieren</td></tr>
  <tr><td><sub>SHIFT + L</sub></td><td>Testleitung: Klick-Log mit Zeitstempel und Sprung zu jedem Screen</td></tr>
  <tr><td><sub>SHIFT + H</sub></td><td>Hilfe während einer Aufgabe vermerken, die Aufgabe läuft weiter</td></tr>
</table>

<br>

## Was die Tests gezeigt haben

<img src=".github/assets/ergebnisse.webp" alt="Ergebnisse: 24 von 25 Aufgaben gelöst, Einfachheit 5.6 von 7, Fairness von 2.8 auf 4.4, Treue Plus nur 2.4 von 5 verstanden" width="100%">

Am besten hat der Overpay-Schutz funktioniert. Alle fanden ihn ohne Hilfe, und die Fairness stieg deutlich. Treue Plus hat dagegen kaum jemand verstanden, und den Menüpunkt Support klickten alle zuerst an, obwohl er im Prototyp nirgends hinführt. Weil die Testpersonen selbst Lernende zwischen 18 und 21 waren und nicht die Zielgruppe ab 50, lesen wir die Zahlen als Tendenzen.

<sub>H1 bis H3 sind die Hypothesen von Hannah, T1 bis T3 die von Tiago, beide aus Element b.</sub>

<br>

## Warum er online ist

Abgegeben wird Element c als Dokument oder Link, und ein Prototyp in einem Dokument lässt sich nicht anklicken. Deshalb läuft er hier auf GitHub Pages. Wer das Abgabedokument liest, öffnet ihn mit einem Klick im Browser, ohne Download und auch auf dem Handy. Der Link steht auf der Titelseite.

Eine einzelne HTML-Datei ohne Build-Schritt passt genau zu GitHub Pages. Weil die Seite aussieht wie swisscom.ch, steht oben in der Menüleiste ein Hinweis, dass es ein Schulprototyp ist, und Suchmaschinen sind per `noindex` ausgeschlossen.

<br>

## Lokal öffnen

Die Datei `index.html` lässt sich direkt im Browser öffnen. Mit einem kleinen Server geht es so:

```bash
git clone https://github.com/AbbadonTRD/Swisscom-Treue-Paket.git
cd Swisscom-Treue-Paket
python -m http.server 8000
```

Danach `http://localhost:8000` aufrufen.

<details>
<summary><b>Gut zu wissen</b></summary>
<br>

<table>
  <tr><td><sub>STATUS</sub></td><td>Schulprototyp zu Lernzwecken, kein Angebot von Swisscom. Marke und Design gehören Swisscom.</td></tr>
  <tr><td><sub>DATEN</sub></td><td>Alle Personen und Zahlen sind fiktiv, Preise und Punktwerte sind Annahmen.</td></tr>
  <tr><td><sub>TESTDATEN</sub></td><td>Der Testmodus speichert nur im Browser. Exportierte Testdaten enthalten Kürzel statt Namen.</td></tr>
  <tr><td><sub>CODE</sub></td><td>Geschrieben von Claude nach unseren Skizzen und Vorgaben. Konzept, Inhalte und Entscheide stammen von uns.</td></tr>
</table>

</details>

<br>

<sub>Konzept und Tests von Gruppe 4, Hannah und <a href="https://github.com/AbbadonTRD">Tiago Cevallos</a>, im üK 368 am ZLI in Zürich.</sub>
