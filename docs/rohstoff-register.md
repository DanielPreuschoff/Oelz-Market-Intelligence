# Rohstoff-Register

Fortlaufende Liste aller Rohstoffe, Ingredients, Verfahren und Technologien, die durch die
Recherche gelaufen sind — **auch die verworfenen**. Zwei Aufgaben:

1. **Ausschlussliste für den Explorationslauf.** Der Platzhalter `{BEKANNT}` in
   `prompts/rohstoff-exploration.md` wird aus der Spalte „Gegenstand" gefüllt. Ohne das
   liefert die Recherche jeden Monat dieselben bekannten Kandidaten.
2. **Gedächtnis für Verworfenes.** Was nicht taugte, steht in keiner Datenbank — nur hier.
   Mit Begründung, damit dieselbe Sackgasse nicht zweimal recherchiert wird.

Wird beim Aufbereiten der Berichte fortgeschrieben, nicht von Hand gepflegt.

**Grenze:** Ein Rohstoffsignal, das direkt im Admin-Formular angelegt wurde ohne durch
diesen Ablauf zu laufen, steht hier nicht und kann erneut gemeldet werden. Die Dublette
fällt beim Durchsehen auf.

---

## Stand der Linsenrotation

| | |
|---|---|
| Bisherige Explorationsläufe | 5 |
| Nächste Linse | **1 — Verfahren und Prozesstechnik** (zweite Runde) |

Die Linse rotiert nach Zahl der Läufe, nicht nach Kalendermonat — ein ausgefallener Monat
verschiebt die Reihenfolge dadurch nicht. Reihenfolge siehe
`prompts/rohstoff-exploration.md`.

---

## Erfasste Gegenstände

Stand nach der ersten Erhebung (August 2026, Zeitraum Januar–August, 24 Berichte aus
3 Anbietern nach Korrektur eines Ablagefehlers, 140 Blöcke → 96 importierte Entwürfe:
94 im Erstimport, 2 im Nachtrag; 2 weitere beim Import als Dubletten erkannt).

Davon beim redaktionellen Durchsehen 3 verworfen (eine Dublette, eine Ausweitung einer
bestehenden Zulassung ohne eigenen Befund, ein Verfahren ohne fassbaren Gegenstand) und
**15 als Grundstock veröffentlicht**. Die übrigen 78 bleiben Entwurf und werden Monat
für Monat nachgezogen, statt auf einmal zu erscheinen.

Zweiter Explorationslauf (Oktober 2026, Linse 2 „Nebenströme und Regionales“, Zeitraum
Januar–September, weil die Linse zum ersten Mal lief): 2 Berichte (Gemini, Perplexity;
der ChatGPT-Lauf lieferte ein Systemkonzept statt Signalen, siehe unten), 12 Blöcke →
11 Funde → **6 importiert und veröffentlicht**, 4 verworfen, 1 wartet auf Funktion.

Dritter Explorationslauf (Oktober 2026, Linse 3 „Regulatorik“, Zeitraum Januar–Oktober, weil die
Linse zum ersten Mal lief) und **erste Funktionsläufe** (acht Funktionen, ChatGPT, Fenster
August–Oktober): 3 + 8 Berichte, 40 Blöcke → **25 importiert und veröffentlicht** (8 aus der
Linse, 17 aus den Funktionsläufen), Dubletten über Läufe zusammengeführt (ProteinPro dreifach,
PowderGel und Meala doppelt, Xylanase NZYM-FB bei Gemini und Perplexity). Sichtung in
`research/2026-11/SICHTUNGSLISTE-ROHSTOFF.md`. Radar danach: 124 veröffentlicht, 0 Entwürfe — die älteren Zeilen mit „Entwurf“ sind inzwischen
alle veröffentlicht; der Status in dieser Tabelle bildet den Stand beim Import ab.

Vierter Explorationslauf (26.11.2026, Linse 4 „Frühphase“, Zeitraum 1. Januar bis 26. November, weil die
Linse zum ersten Mal lief): ChatGPT (6 Signale) und Gemini (Fließtext ohne Links, Ausschlussliste ignoriert —
Funde per Websuche belegt) → **9 Signale**, am 27.11.2026 veröffentlicht (`research/2026-12/import-rohstoffe-2026-12.json`,
Sichtung in `research/2026-12/SICHTUNGSLISTE-ROHSTOFF.md`). Zya und MicroLub fanden beide Dienste.

Fünfter Explorationslauf (29.12.2026, Linse 5 „Angrenzende Kategorien“, zum ersten Mal): ChatGPT und Gemini →
**6 Signale** (`research/2027-01/import-rohstoffe-2027-01.json`).

| Gegenstand | Art | Erhebung | Funktionen | Ergebnis |
|---|---|---|---|---|
| ADM Pea Flour | Ingredient | 2026-08 | Proteinanreicherung, Ballaststoffanreicherung | Entwurf |
| Alfalfa-Proteinkonzentrat, Rapsprotein-Isolat, Mungbohnenprotein-Isolat | Ingredient | 2026-08 | Proteinanreicherung | Veröffentlicht |
| Alternansucrase (SEBake SR) | Ingredient | 2026-08 | Zuckerreduktion, Frischhaltung, Ballaststoffanreicherung | Entwurf |
| avanté 25 | Ingredient | 2026-08 | Zuckerreduktion, Ballaststoffanreicherung, Textur & Mundgefühl | Veröffentlicht |
| C-terminal verkürzte Aspergillus-oryzae-α-Amylase AoAmyB1 | Ingredient | 2026-08 | Frischhaltung, Textur & Mundgefühl | Entwurf |
| Casein phosphopeptide (CPP) | Ingredient | 2026-08 | Frischhaltung, Textur & Mundgefühl, Prozessstabilität | Entwurf |
| Citrose | Ingredient | 2026-08 | Zuckerreduktion, Clean Label | Entwurf |
| Citrusfaser CEAMFIBRE / Finix | Ingredient | 2026-08 | Ballaststoffanreicherung, Textur & Mundgefühl, Prozessstabilität | Veröffentlicht |
| Cys-CGH, durch Plasteinreaktion mit Cystein modifiziertes Maisglutelinhydrolysat | Ingredient | 2026-08 | Textur & Mundgefühl, Prozessstabilität | Entwurf |
| Durch Shiitake-Myzel fermentiertes Erbsen- und Reisprotein | Ingredient | 2026-08 | Proteinanreicherung, Textur & Mundgefühl | Veröffentlicht |
| Dutch Gum | Ingredient | 2026-08 | Ballaststoffanreicherung, Clean Label | Entwurf |
| Enconzym Fresh D50 maltogene Amylase für verlängerte Frischhaltung | Ingredient | 2026-08 | Frischhaltung | Entwurf |
| Entöltes Lecithin (Cargill Infuse) | Ingredient | 2026-08 | Frischhaltung, Prozessstabilität, Clean Label | Veröffentlicht |
| Entöltes Lecithin sowie kombinierte Lecithin-Enzym-Systeme als Ersatz für Mono- und Diglyceride beziehungsweise DATEM | Ingredient | 2026-08 | Frischhaltung, Prozessstabilität, Clean Label | verworfen: Dublette von „Entöltes Lecithin (Cargill Infuse)“ |
| EPS-produzierende Milchsäurebakterien (L. brevis, L. coryniformis, L. plantarum) | Ingredient | 2026-08 | Frischhaltung, Textur & Mundgefühl, Clean Label | Entwurf |
| Fermentativ produzierter Mönchsfrucht-Süßstoff mit optimiertem Mogrosidprofil | Ingredient | 2026-08 | Zuckerreduktion, Prozessstabilität | Entwurf |
| Fermentierter glutenfreier Brot-Binder von Ferm Food | Ingredient | 2026-08 | Frischhaltung, Clean Label | Entwurf |
| Fermotein (EU-Novel-Food) | Ingredient | 2026-08 | Proteinanreicherung, Ballaststoffanreicherung | Veröffentlicht |
| FIBERTEX CF / Citri-Fi | Ingredient | 2026-08 | Ballaststoffanreicherung, Textur & Mundgefühl, Clean Label | Veröffentlicht |
| Fresh-Mate, fermentiertes Ingredient auf Basis von Tapiokastärke | Ingredient | 2026-08 | Frischhaltung, Clean Label | Entwurf |
| Galactolipase nach europäischer Patentanmeldung EP4694689A1 | Ingredient | 2026-08 | Textur & Mundgefühl, Prozessstabilität, Clean Label | Entwurf |
| GemPro Max | Ingredient | 2026-08 | Frischhaltung, Prozessstabilität, Clean Label | Entwurf |
| GOOD NatureRelax | Ingredient | 2026-08 | Textur & Mundgefühl, Prozessstabilität, Clean Label | Entwurf |
| Groundbaker | Ingredient | 2026-08 | Proteinanreicherung, Textur & Mundgefühl, Clean Label | Entwurf |
| HI-GF XTEND B | Ingredient | 2026-08 | Frischhaltung, Textur & Mundgefühl | Entwurf |
| Hi-Maize 260, Novelose 330, Novelose 8490, Fibersym RW (RS-II, RS-III, RS-IV resistente Stärken in Brotanwendungen) | Ingredient | 2026-08 | Ballaststoffanreicherung, Frischhaltung | Entwurf |
| IFF In-situ-Enzymsysteme (ENOVERA) | Ingredient | 2026-08 | Prozessstabilität, Clean Label | Entwurf |
| Inulin-Propionat-Ester (IPE) als Novel-Food-Zutat | Ingredient | 2026-08 | Ballaststoffanreicherung | Entwurf |
| Isomalt (Polyol) | Ingredient | 2026-08 | Zuckerreduktion, Textur & Mundgefühl, Prozessstabilität | Entwurf |
| Kemin-Enzymmischung als Ersatz für DATEM/Monoglyceride in Dough-Conditionern | Ingredient | 2026-08 | Frischhaltung, Prozessstabilität, Clean Label | Entwurf |
| Kerry Enzymsysteme (Biobake) | Ingredient | 2026-08 | Frischhaltung, Prozessstabilität, Clean Label | Veröffentlicht |
| Kestose / Fibernova (kristalline Fructooligosaccharid-Dietary-Fiber von Samyang) | Ingredient | 2026-08 | Zuckerreduktion, Ballaststoffanreicherung, Prozessstabilität | Entwurf |
| Koji Cocoa aus fermentierten Kakaoschalen | Ingredient | 2026-08 | Textur & Mundgefühl, Clean Label | Entwurf |
| LEVAIR Optimize 7000 | Ingredient | 2026-08 | Frischhaltung, Prozessstabilität, Clean Label | Veröffentlicht |
| Meltec von HiFood | Ingredient | 2026-08 | Zuckerreduktion, Ballaststoffanreicherung, Textur & Mundgefühl | Entwurf |
| Oat Okara Sourdough | Ingredient | 2026-08 | Ballaststoffanreicherung, Textur & Mundgefühl, Prozessstabilität | Entwurf |
| one.bio 01 oat fiber | Ingredient | 2026-08 | Ballaststoffanreicherung, Textur & Mundgefühl | Entwurf |
| Optiva LS Prime | Ingredient | 2026-08 | Frischhaltung, Prozessstabilität, Clean Label | Veröffentlicht |
| OvoPro, präzisionsfermentiertes Eiklarprotein | Ingredient | 2026-08 | Proteinanreicherung, Textur & Mundgefühl, Prozessstabilität | Entwurf |
| Pandezyme SR+ BG | Ingredient | 2026-08 | Zuckerreduktion, Frischhaltung | Veröffentlicht |
| Peanut (Arachis hypogaea) protein powder | Ingredient | 2026-08 | Proteinanreicherung | Entwurf |
| Pektinreicher Arabica-Extrakt (Ballaststoffadditiv aus Coffea arabica-Frucht) | Ingredient | 2026-08 | Ballaststoffanreicherung, Clean Label | Entwurf |
| Pflanzliche Proteinisolate (Vergleich zwischen Erbse und Reis) | Ingredient | 2026-08 | Proteinanreicherung, Textur & Mundgefühl | Entwurf |
| Polydextrose als partieller Saccharoseersatz | Ingredient | 2026-08 | Zuckerreduktion, Ballaststoffanreicherung, Textur & Mundgefühl | Entwurf |
| POWERFRESH ACE 2000 | Ingredient | 2026-08 | Frischhaltung, Textur & Mundgefühl, Clean Label | Entwurf |
| Puratos Acti- und Intens-Systeme als clean-label-Enzymlösungen für Patisserie und laminierte Hefeteige | Ingredient | 2026-08 | Frischhaltung, Clean Label | Entwurf |
| Rhamnogalacturonan-I angereicherter Karottenextrakt (cRG-I) | Ingredient | 2026-08 | Ballaststoffanreicherung, Clean Label | Veröffentlicht |
| Rubisco-Proteinkonzentrat (Leaft) | Ingredient | 2026-08 | Proteinanreicherung, Textur & Mundgefühl, Clean Label | Entwurf |
| Soluble edestin from Cannabis sativa L | Ingredient | 2026-08 | Proteinanreicherung | Entwurf |
| SternEnzym Inulinase-Enzymsystem | Ingredient | 2026-08 | Zuckerreduktion, Ballaststoffanreicherung, Prozessstabilität | Entwurf |
| sweelin, präzisionsfermentiertes Süßprotein (Amai Proteins) | Ingredient | 2026-08 | Zuckerreduktion | Entwurf |
| Synthetische Antifrost-Proteine (AFP) / Polymer-Biomimikry | Ingredient | 2026-08 | Textur & Mundgefühl, Prozessstabilität, Clean Label | Entwurf |
| VITESSENCE Pea 100 HD | Ingredient | 2026-08 | Proteinanreicherung, Frischhaltung | Entwurf |
| Zukora Honey Truffle Sweet Protein + Reb M Stevia | Ingredient | 2026-08 | Zuckerreduktion, Textur & Mundgefühl | Entwurf |
| AngeoPro Yeast Protein Hi90-A | Rohstoff | 2026-08 | Proteinanreicherung, Textur & Mundgefühl | Entwurf |
| Binäre Weizen-Hafer-Mehlmischungen (mit Haferkleie oder gekeimtem Hafermehl) | Rohstoff | 2026-08 | Proteinanreicherung, Ballaststoffanreicherung, Prozessstabilität | Entwurf |
| Endo-1,4-β-Xylanase (Trichoderma reesei AR-999) | Rohstoff | 2026-08 | Ballaststoffanreicherung, Textur & Mundgefühl, Prozessstabilität | Entwurf |
| Entfettetes Rapspulver (EU-Novel-Food) | Rohstoff | 2026-08 | Proteinanreicherung, Ballaststoffanreicherung | Veröffentlicht |
| Getrockneter und vermahlener Brauereitreber als Mehlersatz | Rohstoff | 2026-08 | Proteinanreicherung, Ballaststoffanreicherung, Textur & Mundgefühl | Entwurf |
| Glucan-1,4-α-Maltohydrolase (EFSA-Bewertung) | Rohstoff | 2026-08 | Frischhaltung, Textur & Mundgefühl | Entwurf |
| Goldenes Kiwifruchtmehl (Actinidia chinensis) | Rohstoff | 2026-08 | Ballaststoffanreicherung, Frischhaltung, Clean Label | Entwurf |
| High-Amylose-Weizen („Wise Wheat“-Mehl von CSIRO/Allied Pinnacle) | Rohstoff | 2026-08 | Ballaststoffanreicherung, Clean Label | Entwurf |
| Mehl aus gekeimten Samen (Dinkel, Hafer) | Rohstoff | 2026-08 | Ballaststoffanreicherung, Frischhaltung, Clean Label | Entwurf |
| Neu entwickelte Weißweizenlinien YxV-071A, YxV-104, YxV-010 und YxV-078 | Rohstoff | 2026-08 | Ballaststoffanreicherung, Textur & Mundgefühl | Entwurf |
| Protein-Inhaltsstoffe aus aufbereiteten Brau- und Destillationsnebenprodukten (Co-Products) | Rohstoff | 2026-08 | Proteinanreicherung | Entwurf |
| T60/T80-Nebenfraktionen aus TVP-Herstellung | Rohstoff | 2026-08 | Proteinanreicherung, Textur & Mundgefühl | Entwurf |
| TagaLite, Tagatose-Süßungsmittel | Rohstoff | 2026-08 | Zuckerreduktion | Entwurf |
| Unreifes Kochbananen- und Erdmandelmehl (Composite Flour) | Rohstoff | 2026-08 | Ballaststoffanreicherung, Textur & Mundgefühl, Clean Label | Entwurf |
| Alpha-Amylase aus genmodifiziertem Aspergillus niger (Stamm NZYM-SB) | Technologie | 2026-08 | Frischhaltung, Prozessstabilität | Veröffentlicht |
| BENEO High Protein Fibre Bread Concept | Technologie | 2026-08 | Proteinanreicherung, Ballaststoffanreicherung, Textur & Mundgefühl | Entwurf |
| Carbon Crafted Spezialfette für Backwaren | Technologie | 2026-08 | Textur & Mundgefühl, Prozessstabilität | Entwurf |
| Frozen Dough 3.0 & High-Sugar Tolerant Instant Dry Yeast | Technologie | 2026-08 | Textur & Mundgefühl, Prozessstabilität | Entwurf |
| In Produktionslinien integrierte KI-Bildverarbeitung von Rademaker und Sensure | Technologie | 2026-08 | Prozessstabilität | Entwurf |
| KI-unterstützte Gestaltung synthetischer mikrobieller Gemeinschaften (SynComs) für Sauerteigfermentation | Technologie | 2026-08 | Frischhaltung, Prozessstabilität | Entwurf |
| Kommerzielle Xylanase-Systeme für optimierte Krume und Prozessleistung im Weißbrot | Technologie | 2026-08 | Frischhaltung, Prozessstabilität | Entwurf |
| Laktase-Enzyme (Lactose Hydrolysis) | Technologie | 2026-08 | Zuckerreduktion, Textur & Mundgefühl, Clean Label | Entwurf |
| Multivariates Analyse- und Klassifikationsmodell für Weizenmehl auf Basis von Proteinfraktionen, Stärke- und Fasermerkmalen | Technologie | 2026-08 | Prozessstabilität | Entwurf |
| Nexture Generate 2026, Frühphasenprogramm für Frische- und Weichhalteenzyme, Gluten-Technologien sowie funktionelle Proteine und Fasern | Technologie | 2026-08 | Proteinanreicherung, Frischhaltung, Prozessstabilität | Entwurf |
| PEF-Behandlung während des Gefrierens von Weizenteig | Technologie | 2026-08 | Textur & Mundgefühl, Prozessstabilität | Entwurf |
| Rademaker Radini‑Plattform und Koenig Artisan SFE EC Dough‑Sheeting‑Line | Technologie | 2026-08 | Prozessstabilität | Entwurf |
| Rheology-guided flour and dough mapping | Technologie | 2026-08 | Prozessstabilität | Entwurf |
| Sucralose (E 955) als Hochintensiv-Süßstoff für zuckerreduzierte Produkte | Technologie | 2026-08 | Zuckerreduktion | Entwurf |
| Tastesense Sweet Reduction | Technologie | 2026-08 | Zuckerreduktion, Frischhaltung, Prozessstabilität | Veröffentlicht |
| Array Vibrating-Plate Ultrasound Treatment | Verfahren | 2026-08 | Textur & Mundgefühl, Prozessstabilität | Entwurf |
| Feststofffermentierte Weizenkleie (mittels Teekulturen QD und FY) | Verfahren | 2026-08 | Ballaststoffanreicherung, Textur & Mundgefühl, Prozessstabilität | Entwurf |
| Gekeimtes Kichererbsen- und weißes Kidneybohnenmehl in Kombination mit Phospholipase und Natriumstearoyl-2-lactylat | Verfahren | 2026-08 | Proteinanreicherung, Frischhaltung, Textur & Mundgefühl | Entwurf |
| Hyfé-Fraktionierungsplattform für feste pflanzliche Nebenströme | Verfahren | 2026-08 | Ballaststoffanreicherung, Textur & Mundgefühl, Clean Label | Entwurf |
| Kombinierte Xylanase- und β-Glucanasebehandlung in einem Weizen-Hochlandgersten-Teig | Verfahren | 2026-08 | Ballaststoffanreicherung, Textur & Mundgefühl, Prozessstabilität | Entwurf |
| Leuconostoc citreum DSM 5577 | Verfahren | 2026-08 | Zuckerreduktion, Textur & Mundgefühl, Clean Label | Entwurf |
| Mechanical Aeration Methods (Mechanische Teigbelüftung) | Verfahren | 2026-08 | Prozessstabilität, Clean Label | Entwurf |
| Proteinreiche Sauerteigverfahren auf Basis von Hülsenfrüchten („pulse-based sourdough innovations“) | Verfahren | 2026-08 | Proteinanreicherung | verworfen: Dublette (gleiche Quelle wie „Protein-Inhaltsstoffe aus Brau- und Malz-Nebenströmen“) |
| Schrittweise Entfernung von Monocalciumphosphat, Natriumhydrogencarbonat sowie Mono- und Diglyceriden aus einer glutenfreien Brotrezeptur | Verfahren | 2026-08 | Frischhaltung, Textur & Mundgefühl, Clean Label | Entwurf |
| Sensorisch geführtes Consumer-Rejection-Threshold-Verfahren für die schrittweise Saccharosereduktion | Verfahren | 2026-08 | Zuckerreduktion, Textur & Mundgefühl | Entwurf |
| Teilbackverfahren mit Tiefkühllagerung und späterer Endbackung | Verfahren | 2026-08 | Frischhaltung, Textur & Mundgefühl, Prozessstabilität | Entwurf |
| Vor-Emulgierung von Sonnenblumenöl mit anschließender Lipasewirkung im Kuchenteig | Verfahren | 2026-08 | Textur & Mundgefühl, Prozessstabilität, Clean Label | Entwurf |
| Verfahren zum Backen mit thermostabilen AMG-Glucosidasevaria | — | 2026-08 | — | verworfen: Quelle nicht belastbar (perplexity.ai-Eigenlink) |
| Modifizierter Malzprozess zur Herstellung maltogenenzym-ange | — | 2026-08 | — | verworfen: Quelle nicht belastbar (perplexity.ai-Eigenlink) |
| Maltogenic-enzyme-enriched malted flour aus modifiziertem Ma | — | 2026-08 | — | verworfen: Quelle nicht belastbar (perplexity.ai-Eigenlink) |
| Enzymatische Methode mit maltose α‑Amylase zur Reduktion von | — | 2026-08 | — | verworfen: Quelle nicht belastbar (perplexity.ai-Eigenlink) |
| Verfahren mit thermostabiler Glucoamylase für Backwaren mit  | — | 2026-08 | — | verworfen: Quelle nicht belastbar (perplexity.ai-Eigenlink) |
| Enzym Alternansucrase zur Zuckerreduktion in Backwaren (US20 | — | 2026-08 | — | verworfen: Quelle nicht belastbar (perplexity.ai-Eigenlink) |
| Thermostabile AMG-Glucoamylase-Varianten für zuckerreduziert | — | 2026-08 | — | verworfen: Quelle nicht belastbar (perplexity.ai-Eigenlink) |
| Zuckerersatz-Mischung für Backwaren und Feinbackgebäck (US12 | — | 2026-08 | — | verworfen: Quelle nicht belastbar (perplexity.ai-Eigenlink) |
| PhenOlives Olivenmehl aus Ölmühlen-Nebenprodukten | Rohstoff | 2026-10 | Ballaststoffanreicherung | Veröffentlicht |
| fazenda Lieto C (Ulrick + Short), Sonnenblumenmehl aus Presskuchen | Rohstoff | 2026-10 | Proteinanreicherung, Ballaststoffanreicherung | Veröffentlicht |
| Fiba, Brokkoli-Ballaststoff von Upcycled Plant Power (UPP) | Ingredient | 2026-10 | Ballaststoffanreicherung | Veröffentlicht |
| MOA Q5 (MOA Foodtech) | Ingredient | 2026-10 | Textur & Mundgefühl, Frischhaltung, Clean Label | Veröffentlicht |
| Greencovery Kakaofaser, lösliche Kakaofaser und Kakaoextrakt aus Kakaoschalen | Ingredient | 2026-10 | Ballaststoffanreicherung | Veröffentlicht |
| Inline-Verfahren für Flüssigmehl aus nassem Brauereitreber (WO2026008767A1, Valuegrain) | Verfahren | 2026-10 | Ballaststoffanreicherung, Textur & Mundgefühl, Frischhaltung | Veröffentlicht |
| Revyve, Upcycling-Brauhefe als Ei-Ersatz | Ingredient | 2026-10 | — | verworfen: Quelle von 2024 und für Burger; die angebliche glutenfreie Variante für Q3 2026 steht in keiner Quelle |
| Kern Tec, Entgiftungsverfahren für Steinobstkerne | Verfahren | 2026-10 | — | verworfen: kein Ereignis im Zeitraum (Porträt; Finanzierungsrunde 2023) |
| 2nd Nature, KI-Plattform für Süßstoffe aus Getreidenebenströmen | Technologie | 2026-10 | — | verworfen: Firmenporträt ohne prüfbaren Befund, Stoffe ungenannt |
| Perfat Soft, Oleogel aus High-Oleic-Sonnenblumenöl und Maisfaser | Ingredient | 2026-10 | — | verworfen: kein Nebenstrom — im Funktionslauf (November) zulässig |
| Symbio Bioculinary, Backreste werden vor Ort zu Zucker zurückgeführt | Verfahren | 2026-10 | — | wartet auf Funktion: Reststoffverwertung |
| Curdlan (E 424) | Ingredient | 2026-11 | Textur & Mundgefühl, Prozessstabilität | Veröffentlicht |
| Kerne der essbaren Jatropha curcas L. (Chuta / Xuta) als Mehl und Paste | Rohstoff | 2026-11 | Rohstoffersatz, Proteinanreicherung, Textur & Mundgefühl | Veröffentlicht |
| Hafer-Beta-Glucane | Ingredient | 2026-11 | Ballaststoffanreicherung | Veröffentlicht |
| E 960c, enzymatisch erzeugtes Rebaudiosid M und Rebaudiosid D | Verfahren | 2026-11 | Zuckerreduktion | Veröffentlicht |
| Saure Prolyl-Endopeptidase aus Aspergillus niger (Stamm GEP, DSM) | Ingredient | 2026-11 | Prozessstabilität, Textur & Mundgefühl, Clean Label | Veröffentlicht |
| Endo-1,4-β-Xylanase aus Aspergillus oryzae (Stamm NZYM-FB, Novonesis) | Ingredient | 2026-11 | Prozessstabilität, Textur & Mundgefühl, Frischhaltung | Veröffentlicht |
| Triacylglycerol-Lipase aus Aspergillus oryzae (Stamm NZYM-AL, Novonesis) | Ingredient | 2026-11 | Textur & Mundgefühl, Rohstoffersatz, Clean Label | Veröffentlicht |
| Fermentierter Rapskuchen von Ferm Food | Rohstoff | 2026-11 | Proteinanreicherung, Ballaststoffanreicherung, Rohstoffersatz | Veröffentlicht |
| Botanical-Synthesis-Plattform (BioHarvest) für eine neue Süßungslösung von Tate & Lyle | Technologie | 2026-11 | Zuckerreduktion | Veröffentlicht |
| ProteinPro Strength und ProteinPro Flex (Puratos) | Ingredient | 2026-11 | Proteinanreicherung, Ballaststoffanreicherung, Textur & Mundgefühl | Veröffentlicht |
| Kombinierte Vorbehandlung von Erbsenmehl mit Rösten, Ultraschall und Mikrowelle | Verfahren | 2026-11 | Proteinanreicherung, Textur & Mundgefühl, Prozessstabilität | Veröffentlicht |
| Mykoprotein als Teilersatz von Weizenmehl in Toastbrot | Rohstoff | 2026-11 | Proteinanreicherung, Textur & Mundgefühl | Veröffentlicht |
| Enzymatisch erzeugtes Protein-Polysaccharid-IPN-Pre-Gel (Patent KR102999563B1) | Verfahren | 2026-11 | Proteinanreicherung, Textur & Mundgefühl, Frischhaltung | Veröffentlicht |
| Cocoa Booster (Planet A Foods) | Ingredient | 2026-11 | Ballaststoffanreicherung, Rohstoffersatz, Prozessstabilität | Veröffentlicht |
| Fibregum und inavea Akazienfasern (Nexira) | Ingredient | 2026-11 | Ballaststoffanreicherung, Prozessstabilität | Veröffentlicht |
| VERON MaxiFresh (AB Enzymes) | Ingredient | 2026-11 | Frischhaltung, Textur & Mundgefühl | Veröffentlicht |
| Fermentierte Erbsen- und Platterbsenmehle mit Milchsäurebakterien | Verfahren | 2026-11 | Frischhaltung, Clean Label, Textur & Mundgefühl | Veröffentlicht |
| Typ-III-Sauerteig aus mit L. plantarum fermentiertem Apfeltrester | Ingredient | 2026-11 | Frischhaltung, Ballaststoffanreicherung | Veröffentlicht |
| Wellence GF 1229 (Roquette) | Ingredient | 2026-11 | Textur & Mundgefühl, Frischhaltung, Prozessstabilität | Veröffentlicht |
| PowderGel 6800 (Palsgaard) | Ingredient | 2026-11 | Textur & Mundgefühl, Prozessstabilität, Rohstoffersatz | Veröffentlicht |
| Meala texturierendes Erbsenprotein (Lasenor VP-100) | Ingredient | 2026-11 | Rohstoffersatz, Textur & Mundgefühl, Clean Label | Veröffentlicht |
| Enzymatische Interesterifizierung, neue Linie von SD Guthrie in Liverpool | Verfahren | 2026-11 | Prozessstabilität, Textur & Mundgefühl | Veröffentlicht |
| Phospholipase A1 aus Fusarium commune (nicht gentechnisch veränderter Stamm) | Ingredient | 2026-11 | Clean Label, Prozessstabilität, Rohstoffersatz | Veröffentlicht |
| Wasserlösliches Albumin aus Weizenkleie | Rohstoff | 2026-11 | Rohstoffersatz, Textur & Mundgefühl, Clean Label | Veröffentlicht |
| Candelillawachs-Sonnenblumenöl-Oleogel | Ingredient | 2026-11 | Rohstoffersatz, Textur & Mundgefühl, Clean Label | Veröffentlicht |
| Fermotein / Myzel von Rhizomucor pusillus (EU-Zulassung 2026/1507) | Ingredient | 2026-11 | — | verworfen: steht seit August veröffentlicht |
| 2nd Nature, KI-Süßstoffplattform (Funktionslauf Zuckerreduktion) | Technologie | 2026-11 | — | verworfen: zum zweiten Mal gemeldet, im Oktober als Porträt ohne Befund verworfen |
| Citri-Fi Pro, Citri-Fi-Anwendungsbericht, Citri-Fi 400 (Funktionslauf Clean Label) | Rohstoff | 2026-11 | — | verworfen: Citri-Fi seit August erfasst, Pro-Meldung vom 04.02. vor dem Fenster |
| Blue Galdieria Extract (Algenblau, EFSA) | Ingredient | 2026-11 | — | wartet auf Funktion: Färbung |
| Hesperetin-Dihydrochalcon (Aromastoff, VO 2026/175) | Ingredient | 2026-11 | — | wartet auf Funktion: Aroma |
| BfR 008/2026 Azofarbstoff-Spuren in Papier-Backformen | Technologie | 2026-11 | — | verworfen: Kontaktmaterial, gehört ins Regulatorik-Radar |
| Convero, Inulosucrase-Enzym von Zya | Ingredient | 2026-12 | Zuckerreduktion, Ballaststoffanreicherung | Veröffentlicht |
| MicroLub, proteinbasierte Mikroschmierstoffe | Ingredient | 2026-12 | Textur & Mundgefühl, Rohstoffersatz, Proteinanreicherung | Veröffentlicht |
| Gasbasierte Biokonservierung von BioBlends | Technologie | 2026-12 | Frischhaltung, Clean Label | Veröffentlicht |
| Edo und Edonization-Verfahren von Edonia | Ingredient | 2026-12 | Proteinanreicherung, Clean Label | Veröffentlicht |
| Protein Micro-Architecting von EdiMembre | Verfahren | 2026-12 | Proteinanreicherung, Textur & Mundgefühl | Veröffentlicht |
| Perfat Soft (Perfat Technologies) | Ingredient | 2026-12 | Rohstoffersatz, Ballaststoffanreicherung | Veröffentlicht |
| Hefebasiertes Kakaobutter-Ersatzfett von Sun Bear Biofuture | Ingredient | 2026-12 | Rohstoffersatz | Veröffentlicht |
| Kohlenstoffbasierte Fette von Savor, Kooperation mit AAK | Ingredient | 2026-12 | Rohstoffersatz | Veröffentlicht |
| Nukoko, kakaofreie Schokoladenalternative (Döhler) | Ingredient | 2026-12 | Rohstoffersatz | Veröffentlicht |
| DigiFoundry 2.0 (ÄIO / TFTAK), mikrobielle Spezialfette | Technologie | 2026-12 | — | verworfen: Förderprojekt für eine Entwicklungsplattform, kein Fett in Sicht |
| Clean Food Group, Hefeöle aus Lebensmittelabfällen | Ingredient | 2026-12 | — | verworfen: Lebensmittelzulassung offen, zuerst Kosmetik; Hefefett über Sun Bear erfasst |
| Neggst, pflanzliches Ei (Übernahme durch Greenforce) | Ingredient | 2026-12 | — | verworfen: Übernahme ohne neuen Befund zur Backfähigkeit |
| Kokumesan / Kokumi-Peptide (Ferm Labs) | Ingredient | 2026-12 | — | wartet auf Funktion: Aroma |
| Ohmsches Backen, Radiofrequenz-Erhitzung, Kaltplasma nach dem Backen | Verfahren | 2026-12 | — | verworfen: Reviews und Forschung ohne Frühphasen-Ereignis |
| Thermostabile Popping Bobas von Zentis | Ingredient | 2027-01 | Textur & Mundgefühl, Prozessstabilität | Veröffentlicht |
| PuraMYL 440 von Avebe | Ingredient | 2027-01 | Prozessstabilität, Textur & Mundgefühl, Clean Label | Veröffentlicht |
| ILLEXAO EN 10 von AAK | Ingredient | 2027-01 | Rohstoffersatz, Prozessstabilität, Textur & Mundgefühl | Veröffentlicht |
| Creamilux von Nourish Ingredients | Ingredient | 2027-01 | Rohstoffersatz, Textur & Mundgefühl | Veröffentlicht |
| Eficacia Advanced von Nexira | Ingredient | 2027-01 | Clean Label, Prozessstabilität | Veröffentlicht |
| Andfoods Whip | Ingredient | 2027-01 | Textur & Mundgefühl, Rohstoffersatz | Veröffentlicht |
| TasteNrich Harmony KOKU, Kokumi-Zutat (CJ BIO) | Ingredient | 2027-01 | — | verworfen: für herzhafte Rezepturen entwickelt; wäre außerdem ein Fall für „Aroma“ |
| Vertis TVP mit ModulaSENSE (dsm-firmenich) | Ingredient | 2027-01 | — | verworfen: texturiertes Erbsenprotein, zu weit weg von Feingebäck |
| NextCoa, kakaofreie Alternative (Voyage Foods / Cargill) | Ingredient | 2027-01 | — | verworfen: bisher nur in den USA verfügbar |
| Flavourcode (Barry Callebaut) | Ingredient | 2027-01 | — | wartet auf Funktion: Aroma |
| MWHI-Blaulichtsystem von Spectral Blue | Technologie | 2027-01 | — | wartet auf Funktion: Anlagenhygiene |

**Ergebnis** ist einer von:
`veröffentlicht` · `Entwurf` · `verworfen: <Grund>` · `wartet auf Funktion: <welche>`

Der letzte Wert steht für Funde, die in keine der sieben Funktionen passen und deshalb
nicht veröffentlicht werden können. Häufen sie sich mit demselben Nenner, ist das der
Anlass, die Taxonomie zu erweitern — siehe `prompts/rohstoff-exploration.md`,
Abschnitt „Wenn nichts passt".

**Beobachteter Nenner (Oktober 2026):** Ei-Ersatz (MOA Q5), Kakao-Teilersatz
(Greencovery) und Fettersatz (Perfat) passen nur notdürftig in die sieben Funktionen —
getrieben sind sie von Kosten und Versorgungsrisiko bei Ei, Kakao und Fett. Taucht das im
Novemberlauf wieder auf, ist eine achte Funktion „Rohstoffersatz“ fällig. **Entschieden
am 30.09.2026: „Rohstoffersatz“ ist die achte Funktion** (Daniel); MOA Q5 und Greencovery
wurden nachträglich darauf umgestellt, Perfat Soft ist Kandidat für den ersten
Rohstoffersatz-Lauf im November.

**Nachtrag (29.10.2026):** Der erste Rohstoffersatz-Lauf meldete Perfat Soft nicht; als
Fettersatz kam stattdessen ein Candelillawachs-Oleogel (Laborstudie). Neue Kandidaten für
weitere Funktionen: Färbung (Algenblau) und Aroma (Hesperetin-DHC) — je ein Fund, noch kein Muster.

**Nachtrag (26.11.2026):** Linse 4 brachte vor allem Rohstoffersatz für Fett und Kakao (Perfat Soft, Sun Bear,
Savor × AAK, Nukoko/Döhler). Aroma fehlt zum zweiten Mal als Funktion (Hesperetin-DHC im Oktober, Kokumi jetzt) —
beim nächsten Fund ist eine neunte Funktion „Aroma“ zu entscheiden.

**Nachtrag (29.12.2026):** Mit Flavourcode (Kakaoaromen) liegt der dritte Aroma-Fund in Folge vor.
Die neunte Funktion „Aroma“ ist damit zur Entscheidung fällig.

---

## Bekannte Aufbereitungsfallen

**ChatGPT-Zitatmarker.** Deep-Research-Ausgaben von ChatGPT enthalten unsichtbare
Steuerzeichen der Private Use Area (`U+E200`, `U+E201`, `U+E202`), die einen
Zitatverweis einrahmen. Im Editor werden sie als Buchstabensalat sichtbar
(`citeturn3search8`), im Rohtext stehen sie zwischen den Buchstaben — ein
Muster wie `citeturn\S+` greift deshalb **nicht**.

Beim Aufbereiten immer zuerst entfernen:

```python
re.sub(".*?", "", text)      # ganzer Marker
re.sub("[-]", "", text)      # versprengte Einzelzeichen
```

Bei der ersten Erhebung nachträglich aufgefallen: 32 von 100 Signalen betroffen,
korrigiert per `research/2026-08/bereinigung-zitatmarker.sql`.

**Umlaute in SQL für den Supabase-Editor.** SQL, das über die Zwischenablage in den
Web-Editor geht, muss **reines ASCII** sein. In der Entwicklungsumgebung steht
`LC_CTYPE` auf `C`; `pbcopy` meldet den Text dann als MacRoman an, der Browser
dekodiert ihn entsprechend, und aus `é` wird `√©`. Ein `pbpaste`-Test zeigt den
Fehler nicht — dieselbe Fehlannahme macht ihn beim Zurücklesen rückgängig.

Deshalb beim Schreiben solcher Skripte:

- Sonderzeichen über `chr()` bilden — `chr(252)`=ü, `chr(246)`=ö, `chr(228)`=ä, `chr(233)`=é
- beim Suchen stattdessen Platzhalter setzen: `subject_name like 'avant%25'`
- vor dem Kopieren prüfen — `LC_ALL=C grep -n '[^ -~\t]' skript.sql` muss leer bleiben

Beim Veröffentlichen des Grundstocks nicht beachtet: von 18 Anweisungen enthielten 5
Sonderzeichen. Zwei Löschungen und zwei Veröffentlichungen trafen ins Leere, eine
Zuweisung schrieb `Pr√ºfen` in die Datenbank. Ein `update` ohne Treffer meldet keinen
Fehler — der Schaden fiel erst beim Zählen der Kacheln auf. Korrigiert per
`research/2026-08/reparatur-und-nachtrag.sql`.

Für JSON-Importdateien gilt das nicht: `LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 pbcopy < datei.json`
bringt Umlaute korrekt in das Importfeld (geprüft im Oktoberlauf).

**ChatGPT behandelt lange Prompts als Anhang.** Im Oktober wurde der Explorations-Prompt
mit seiner langen Liste „BEREITS ERFASST“ zur Datei, und Deep Research schrieb darüber ein
Konzept für ein Scouting-System (Architektur, Budget, Roadmap) statt SIGNAL-Blöcken.
Deshalb bei ChatGPT immer einen Satz ins Eingabefeld: „Führe den Rechercheauftrag im
Anhang selbst aus. Liefere ausschließlich die SIGNAL-Blöcke und die Endzeile.“
