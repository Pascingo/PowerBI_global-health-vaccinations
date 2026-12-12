# 💉 13,8 Millionen Kinder ohne jegliche Impfung

**Eine datenjournalistische Geschichte über Kinderimpfungen weltweit, umgesetzt in Power BI.**

[![Datenstory](https://img.shields.io/badge/Datenstory-PDF-red)](report/Impfungen_weltweit_Datenstory.pdf)
![Power BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?logo=powerbi&logoColor=black)
![Data](https://img.shields.io/badge/Daten-WHO%2FUNICEF%20%C2%B7%20Weltbank-lightgrey)
![HSLU](https://img.shields.io/badge/HSLU-Data%20Visualization-lightgrey)

*English summary: A data-journalism story on childhood immunisation, built in Power BI. Since 2000 the number of "zero-dose" children (children who received no vaccine at all in their first year) has fallen by about 40 %. Countries affected by conflict and fragility have seen almost no progress: they account for a quarter of all births but half of all zero-dose children. Based on WHO/UNICEF immunisation estimates (WUENIC 2025) and World Bank data.*

📄 **[Ganze Datenstory lesen (PDF)](report/Impfungen_weltweit_Datenstory.pdf)**

![13,8 Millionen Kinder ohne jegliche Impfung](img/01_titel.png)

---

## Die Geschichte

Die allermeisten Kinder auf der Welt werden heute geimpft: 2025 erhielten 90 % der Säuglinge mindestens eine DTP-Dosis (Diphtherie, Starrkrampf, Keuchhusten). Die Story geht der Frage nach, wer die übrigen sind und wo sie leben. Sie ist in acht Kapitel gegliedert:

| # | Kapitel | Kernaussage |
|---|---|---|
| 01 | Ein Erfolg mit Lücken | 13,8 Mio. Zero-dose-Kinder, so viele wie 176 Schweizer Geburtsjahrgänge |
| 02 | 25 Jahre Fortschritt | Rund −40 % seit 2000, Rückschlag durch die Pandemie (2021: 18,8 Mio.) |
| 03 | Der Fortschritt hat die Konfliktländer nicht erreicht | In Konflikt- und fragilen Staaten seit 25 Jahren konstant 7–9 Mio. |
| 04 | Ein Viertel der Geburten, die Hälfte der Ungeimpften | Anteil Ungeimpfter dort doppelt so hoch wie im Weltdurchschnitt |
| 05 | Wo die ungeimpften Kinder leben | Nigeria allein über 2 Mio.; Prozent und Köpfe erzählen verschiedene Geschichten |
| 06 | Nach der Pandemie: Nicht alle kommen zurück | Die meisten haben aufgeholt, Südafrika fiel von über 80 % auf 65 % (DTP3) |
| 07 | Was die Zahlen nicht zeigen | Datenqualität, weniger Umfragen, Folgen der Finanzierungskürzungen |
| 08 | Fortschritt, der nicht alle erreicht | Fazit |

<table>
<tr>
<td width="50%"><img src="img/02_trend.png" alt="Weniger Kinder ohne Impfung, bis zur Pandemie"></td>
<td width="50%"><img src="img/03_konfliktlaender.png" alt="In Konfliktländern hat sich seit 25 Jahren kaum etwas bewegt"></td>
</tr>
<tr>
<td><img src="img/04_geburten_vs_ungeimpfte.png" alt="Die Hälfte der ungeimpften Kinder lebt in Konflikt- und fragilen Staaten"></td>
<td><img src="img/06_spritzen.png" alt="Die meisten haben aufgeholt, Südafrika nicht"></td>
</tr>
<tr>
<td><img src="img/05_karte.png" alt="Karte der ungeimpften Kinder"></td>
<td><img src="img/05b_top10.png" alt="Die zehn Länder mit den meisten ungeimpften Kindern"></td>
</tr>
</table>

## Gestaltung

- **Storytelling-Format:** ein durchgehender, vertikal scrollender Artikel mit Titel, Lead, Kennzahlen («13,8 Mio.», «−40 %», «2×») und kurzen Textblöcken zwischen den Grafiken.
- **Eine Akzentfarbe:** Orange markiert durchgehend die Konflikt- und fragilen Staaten, Grau alle übrigen Länder. Kontext und Annotationen ersetzen Legenden.
- **Bildstatistiken (Isotype):** Ein Symbol steht immer für dieselbe Menge (1 Schweizer Geburtsjahrgang, 1 Mio. Kinder oder 1 von 100 Kindern). Das macht abstrakte Grössen greifbar.
- **Eigene Visuals:** Spritzen als Fortschrittsbalken mit Referenzlinie 2019, eine Proportional-Symbol-Karte und eine Rangliste mit Symbolen.
- **Transparenz:** Am Ende stehen ein Methodenteil («So haben wir gerechnet») und alle Quellen.

## Daten und Methode

| Quelle | Verwendung |
|---|---|
| [WHO/UNICEF Estimates of National Immunization Coverage (WUENIC)](https://www.who.int/data/gho), Revision Juli 2026 (Daten bis 2025) | Impfquoten DTP1, DTP3, MCV1, MCV2 pro Land und Jahr |
| [Weltbank WDI: Geburtenrate (SP.DYN.CBRT.IN)](https://data.worldbank.org/indicator/SP.DYN.CBRT.IN) und [Bevölkerung (SP.POP.TOTL)](https://data.worldbank.org/indicator/SP.POP.TOTL) | Geburten pro Land und Jahr |
| [Weltbank: FY26 List of Fragile and Conflict-affected Situations](https://thedocs.worldbank.org/en/doc/5c7e4e268baaafa6ef38d924be9279be-0090082025/original/FCSListFY26.pdf) | Einstufung der 38 Konflikt- und fragilen Staaten |
| [Weltbank: Country and Lending Groups](https://datahelpdesk.worldbank.org/knowledgebase/articles/906519-world-bank-country-and-lending-groups) | Einkommensgruppen |

**Berechnung:**
- **Kinder ohne Impfung** = (1 − DTP1-Quote) × Geburten. WHO und UNICEF rechnen mit den Säuglingen, die das erste Lebensjahr überleben. Die eigenen Werte liegen deshalb leicht über den offiziellen (2025: 13,8 statt 13,5 Mio.).
- **Geburten** = Geburtenrate × Bevölkerung. Fehlen für ein Jahr Weltbank-Daten, wird der letzte verfügbare Wert übernommen.
- **Durchschnitte** von Ländergruppen sind nach Geburten gewichtet.
- **Ländergruppen:** Die aktuelle Weltbank-Einstufung (FY26) gilt für alle Jahre.

Die vollständigen Angaben und die Liste der Presse- und Fachquellen stehen am Ende der [Datenstory](report/Impfungen_weltweit_Datenstory.pdf).

## Repository-Struktur

```
├── report/
│   └── Impfungen_weltweit_Datenstory.pdf   # fertige Datenstory (Export aus Power BI)
├── powerbi/
│   └── Impfungen_weltweit.pbix             # Power-BI-Bericht mit Datenmodell
└── img/                                    # Ausschnitte für dieses README
```

## Öffnen

Die `.pbix`-Datei lässt sich mit dem kostenlosen [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows) öffnen. Die Daten sind im Datenmodell enthalten. Wer kein Power BI hat, findet das Ergebnis vollständig im PDF.

## Autor

**Pascal Ingold**

*Einzelarbeit im Modul Data Visualization, MSc Applied Information and Data Science, Hochschule Luzern (HSLU), Dezember 2026.*
