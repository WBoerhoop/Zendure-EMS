# Zendure EMS: Home Assistant-package in YAML

Nul op de meter en sturing op dynamische prijzen voor **1, 2, 3 of 4 Zendure SolarFlow-sets**
(2400 AC+ / 2400 Pro / 4000 Mix; andere SolarFlow-modellen werken via dezelfde lokale API).
Alles in YAML: geen Python en geen extra integraties. Alleen de grafieken op het tabblad Statistieken gebruiken de
HACS-kaart [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card).

Gebaseerd op de regelaanpak en de Zendure-API-kennis van
[Omnibattery](https://github.com/ffunes/omnibattery) (GPL-3.0). Dit package valt daarom ook onder GPL-3.0.

> **Let op:** dit package stuurt het laad- en ontlaadvermogen van je batterijen. Gebruik het op eigen risico
> en begin altijd met lage vermogens (zie *Eerste keer testen*).

## Nieuw in versie 1.26.0: veiligheidsbewaking, kalibratie per set en meer uit het rapport van de set

* **Veiligheidsbewaking** per set: stroom door de verbinding onder accu 1, spanningsval tussen twee packs, de
  temperatuurverschillen, de warmste pack, de omvormer en de celdelta. Een melding in Home Assistant en, als je
  dat invult, op je telefoon. Alles staat op Instellingen in de nieuwe groep *Veiligheid*: aan/uit voor de hele
  bewaking, per set en per controle, alle grenzen en de wachttijden. Zie
  [Veiligheidsbewaking](#veiligheidsbewaking).
* **Eén set kalibreren** zonder de andere: de knop *Set N kalibreren vannacht* of een eigen datum per set. Zie
  [Kalibratie: één set apart](#kalibratie-één-set-apart).
* **Firmware per accupack** (BMS-versie) en de API-versie per set; een kolom *BMS* in de tabel per accupack.
* **Gezondheid van de accupacks** voor packs met nieuwere firmware (bijvoorbeeld de 3000 Mix): cycli, totaal
  geladen en ontladen, resterende capaciteit en tellers voor diep ontladen, overladen en tijd buiten het
  temperatuurbereik, met een melding als zo'n teller oploopt.
* **Teruggeregelde set** (`derateFlag`): meldt een set zelf dat hij minder levert, dan verdeelt de regeling het
  tekort meteen over de andere sets in plaats van na 15 seconden.
* **3000/4000 Mix** wordt aan elke productnaam met *Mix* herkend, en een pack dat zijn eigen nominale energie meldt
  telt met die waarde. Klopt de capaciteit niet, dan waarschuwt de installatiecheck (*Controleer Accucapaciteit*).
* **Zonneverwachting per kwartier uit een eigen sensor** (optioneel), bijvoorbeeld een verwachting die meerdere
  bronnen combineert. Zie [Zonneverwachting per kwartier uit een eigen sensor](#zonneverwachting-per-kwartier-uit-een-eigen-sensor).
* **Prijsverwachting (72 uur):** de lege kW-as rechts is weg; laadmomenten staan als lichte banden in de grafiek.
* De installatiecheck kent een nieuwe stand ⚠️ (waarschuwing): die telt niet als open punt.

Vervang het package, herstart Home Assistant en plak het dashboard opnieuw. Na de update staat de bewaking aan met de
standaardgrenzen. Vul bij *Accupacks per set* de volgorde van de packs in, anders worden stroom en spanningsval niet
gecontroleerd. Zie ook [CHANGELOG.md](CHANGELOG.md).

## Versie 1.25.8: zonnepanelen op de set, op een eigen omvormer of allebei

Alleen documentatie; het package werkt hetzelfde als 1.25.7. Nieuw hoofdstuk
[Zonnepanelen: op de set, op een eigen omvormer of allebei](#zonnepanelen-op-de-set-op-een-eigen-omvormer-of-allebei):
welke velden je invult als je panelen op de zonne-ingangen van een set hebt (bijvoorbeeld een SolarFlow 2400 Pro),
op een eigen omvormer (bijvoorbeeld SolarEdge) of allebei, hoe je Forecast.Solar instelt en hoe je controleert dat
niets dubbel of te weinig telt. Ook in de handleiding (hoofdstuk 4.5, scenario 6, Problemen oplossen). Vervang het package,
herstart Home Assistant en plak het dashboard opnieuw (alleen het versienummer is gewijzigd).

## Versie 1.25.7: fysieke volgorde van de accupacks

Vul per set de serienummers van je accupacks in, van de omvormer naar beneden (Instellingen → *Accupacks per set* →
*Fysieke volgorde accupacks*). De tabel per set, de celbalans en de melding *celbalans Onbalans* noemen dan de
echte plek: *accu 1* is het pack direct onder de omvormer. Zie [Fysieke volgorde van de accupacks](#fysieke-volgorde-van-de-accupacks)
en [CHANGELOG.md](CHANGELOG.md). Vervang het package, herstart Home Assistant en plak het dashboard opnieuw.

## Versie 1.25.6: geen Spook-melding over het verbruiksprofiel

Spook meldde dat *Zendure EMS verbruiksprofiel* attributen leest die niet bestaan (`kwartier` en `metingen`). Dat
was een onschuldige controle op een oud profiel uit versie 1.2; de namen staan er nu niet meer letterlijk in en het
profiel werkt hetzelfde. Vervang het package, herlaad de template-entiteiten (of herstart) en plak het dashboard
opnieuw; zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.25.5: accupacks apart uitklapbaar

De tabellen per accupack staan nu in een eigen groep *Accupacks per set*, direct onder *Grenzen per set* op het
tabblad Instellingen. De uitleg over celverschil en celbalans staat er één keer onderaan in plaats van onder elke set.
Vervang het package, herstart Home Assistant en plak het dashboard opnieuw; zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.25.4: uitleg Grenzen één keer

Onder *Grenzen per set* stond hetzelfde tekstblok (Accucapaciteit, Max laadvermogen, …) onder elke set, en bij twee
sets ook nog twee keer onder set 2 voor de sets 3 en 4 die je niet hebt. Nu staat het één keer, onder Grenzen set 1.
Plak het dashboard opnieuw (en vervang het package voor het versienummer); zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.25.3: geen Spook-melding meer

Spook meldde *Onbekende entiteiten gebruikt in template-entiteit: Zendure EMS installatie* als je geen
`binary_sensor.workday_sensor` hebt. De installatiecheck kijkt of zo'n sensor bestaat, en Spook zag die naam als
verwijzing. Nu staat de naam er niet meer letterlijk in; de check werkt hetzelfde. Vervang het package, herstart
Home Assistant en plak het dashboard opnieuw; zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.25.2: installatiecheck zichtbaar

De lijst van de installatiecheck bleef op het dashboard leeg, de knoppen kapten hun naam af, en na een herstart
meldde de check tot 5 minuten ten onrechte *Sets niet bereikbaar*. Alle drie hersteld. Verder krijgen ook de andere
lange veldnamen op Instellingen een korte naam, met de toelichting in het tekstblok onder de kaart. Vervang het package, herstart
Home Assistant en plak het dashboard opnieuw; zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.25.1: installatiecheck werkt

In 1.25.0 bleef de installatiecheck leeg (*punten open* zonder punten). Dat is hersteld. Vervang het package en
herstart Home Assistant; zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.25.0: installatiecheck en aanbevolen instellingen

* **De EMS zoekt je sensoren zelf.** Netmeter (HomeWizard Instant of HomeWizard), prijssensor (Nordpool, Zonneplan ONE,
  ENTSO-e) en zonneverwachting (Forecast.Solar, Open-Meteo Solar Forecast, Solcast) worden herkend en voorgesteld voor
  elk veld dat leeg is of niet werkt. Een veld dat werkt, blijft altijd staan.
* **Eén knop voor een werkende basis:** *Aanbevolen instellingen toepassen* bewaart eerst je huidige instellingen,
  neemt de voorstellen over, activeert *Dynamisch NOM* (of *Nul op de meter* zonder prijssensor), zet het seizoen op
  *Automatisch* en start **veilig op Nul op de meter**.
* Nieuwe installatie: bovenaan het *Overzicht* staat het blok **Installatie**. Bestaande installatie: niets verandert;
  de checklist staat bij *Instellingen → Installatiecheck*. Zie
  [Installatiecheck en aanbevolen instellingen](#installatiecheck-en-aanbevolen-instellingen) en
  [CHANGELOG.md](CHANGELOG.md).

## Versie 1.24.3: na de kalibratie vol houden

* **Een set blijft na zijn kalibratie een tijd vol.** Nieuwe instelling *Daarna vol houden* bij Instellingen →
  Kalibratie (standaard **2 uur**, 0 = uit). Haalt een set tijdens zijn kalibratie 100 %, dan ontlaadt hij zo lang
  niet, zodat het BMS de cellen gelijk kan trekken. De andere sets leveren in die tijd aan het huis.
* **De planner laadt daarvoor eerder vol:** met *Klaar om* 07:00 en 2 uur vol houden is de set uiterlijk om 05:00 vol
  en om 07:00 weer beschikbaar voor de ochtendpiek. Lukt dat niet, dan laadt hij door tot *Klaar om* en gaat het
  vasthouden voor.
* Op het dashboard staat dan *Vol houden tot …*; *Waarom dit plan* noemt het ook. Zie
  [Kalibratie: daarna vol houden](#kalibratie-daarna-vol-houden) en [CHANGELOG.md](CHANGELOG.md).

## Versie 1.24.2: leesbare velden en legenda's

* **Korte veldnamen op Instellingen.** Tekstvelden met een voorbeeld in de naam liepen door de ingevulde waarde heen.
  Ze hebben nu een korte naam; het voorbeeld staat in een klein tekstblok onder de kaart.
* **Geen `unknown` meer in lege velden.** Bij het starten van Home Assistant maakt de EMS een nooit ingevuld tekstveld
  echt leeg.
* **Prijsverwachting (72 uur)** toont de proefreeksen alleen in de stand *Alleen tonen*. (Vanaf 1.26.0 staan de
  laadmomenten als lichte banden in de grafiek, zonder kW-as.) In de stand *Gebruiken* staan
  er alleen *Prijs (bekend)*, *Prijs (verwachting)* en *Laden (plan)*.
* **Uurprijzen vandaag en morgen** heeft een korte legenda: *Inkoop* en *Verkoop 2027* (vanaf 2027 vanzelf
  *Inkoop 2027* en *Verkoop 2027*).

Vervang het package, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw; zie
[CHANGELOG.md](CHANGELOG.md).

## Versie 1.24.1: juiste uitleg bij niet laden

*Waarom dit plan* zoekt nu het beste moment om te laden dat vóór een duurder moment ligt, en rekent met dezelfde
drempel als de planner (rendement, slijtage en minimale winst). 1.24.0 kon ten onrechte zeggen dat de lading de dure
momenten al dekte. Alleen het package vervangen en herstarten; zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.24.0: andere sturing herkennen, uitleg bij het plan

* **Andere sturing op een set herkennen.** De EMS onthoudt wat hij naar elke set schreef. Meldt een set een limiet die
  hij niet zelf heeft ingesteld, dan heeft iets anders de set aangestuurd: de Zendure-app (eigen modus of schema), een
  andere integratie of een automatisering. Gebeurt dat **3 keer in 10 minuten**, dan verschijnt een melding *Set N doet
  iets anders dan opgedragen*. De EMS zet zijn eigen waarde meteen terug, zoals altijd. De melding verdwijnt vanzelf
  zodra het weer klopt. Niet in de schaduwmodus (daar is een andere sturing juist de bedoeling) en niet bij *Niet
  aansturen*. Zie [Andere sturing herkennen](#andere-sturing-herkennen).
* **Waarom dit plan.** Op het *Overzicht*, in de groep *Planner (per kwartier)*, staat het plan nu in gewone taal: wat de EMS nu doet en waarom, wanneer
  hij van het net laadt en tegen welke prijs, wanneer de accu levert, wat het verschil na rendementsverlies oplevert,
  en als hij niet laadt waarom niet (het beste laad- en gebruiksmoment, en de drempel uit rendement, slijtage en
  minimale winst). Ook als attribuut `uitleg` van `sensor.zendure_ems_prijsactie`.
* **Bijwerken:** vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml`
  opnieuw in de Raw-configuratie-editor. Je instellingen blijven bewaard. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.23.2: minimale laadstand bewaken, schaduwmodus, voorzichtiger verwachting

* **Minimale laadstand bewaken.** Een set die in rust door eigen verbruik **2 % of meer** onder zijn *Min SOC* zakt en
  daar **10 minuten** blijft, wordt van het net bijgeladen met ongeveer **300 W** (hooguit *Max laadvermogen*, binnen
  *Max netafname* en *Systeem max laden*), tot **1 % boven** *Min SOC*. Dit is een beveiliging: het gaat voor elke modus
  en eigen modus, ook *Uit (stand-by)* en *Alleen slim ontladen*. Alleen in *Niet aansturen* gebeurt er niets. De
  andere sets dekken zolang alleen het huis, zodat de ene accu niet uit de andere laadt. Zie
  [Minimale laadstand bewaken](#minimale-laadstand-bewaken).
* **Schaduwmodus (niets aansturen).** Nieuwe schakelaar onder *Modus* op het Overzicht. De EMS rekent alles uit zoals
  altijd (planner, prijsacties, vermogen per set) maar schrijft **niets** naar de sets: geen vermogen, geen SOC-grenzen,
  geen standby en geen smartMode. Handig om een nieuwe versie of instelling veilig mee te laten kijken naast de
  Zendure-app of een ander systeem. Zie [Schaduwmodus](#schaduwmodus-niets-aansturen).
* **Prijsverwachting: alleen dure uren gedempt.** *Vertrouwen* trekt nu alleen verwachte prijzen **boven** het
  gemiddelde omlaag; verwachte goedkope uren blijven zoals ze zijn. In de proef (7 tot 9 december) gaf dat op alle
  drie de dagen de kleinste afwijking, en de planner sloeg niet langer een goedkope nacht over voor een verwacht duur
  uur dat nooit zo duur werd.
* **Grafiek Prijsverwachting** bovenaan *Statistieken*, over de volle breedte en apart inklapbaar (zichtbaar zodra de
  prijsverwachting niet op *Uit* staat): bekende prijs, verwachte prijs en de geplande laadmomenten.
* **Bijwerken:** vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml`
  opnieuw in de Raw-configuratie-editor. Je instellingen blijven bewaard. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.23.1: planner houdt zich aan het max laad- en ontlaadvermogen

De planner liet de accu per kwartier het hele tekort van het huis dekken en alle zon opnemen, ook boven *Max
ontlaadvermogen* / *Max laadvermogen* van de sets. Met een laag ingesteld vermogen (bijvoorbeeld 800 W) was de accu in
het plan veel te vroeg leeg. Nu komt het deel boven het maximum in het plan van het net (of gaat het bij zon naar het
net), net als in de regeling. Zie CHANGELOG.md.

## Versie 1.23.0: prijsverwachting in de planner

De planner kijkt tot nu toe alleen zover als de prijzen bekend zijn: tot middernacht, of na de publicatie van de
prijzen voor morgen (rond 13:00) tot het eind van morgen. Met een **verwachting** van de day-ahead-prijs kijkt hij
verder vooruit, standaard 72 uur. Zo kan hij bijvoorbeeld op zondagochtend al goedkoop bijladen voor een dure
maandagavond, in plaats van te wachten tot de prijzen van maandag bekend zijn.

* **Staat standaard Uit.** Zonder verwachting is de planning precies gelijk aan 1.22.3.
* **Drie standen** (Instellingen → *Prijssturing* → *Prijsverwachting in de planner*):
  * *Uit*: niets verandert.
  * *Alleen tonen*: de regeling gebruikt de verwachting niet. De nieuwe sensor *Zendure EMS planner met verwachting*
    laat elk kwartier zien wat de planner met de verwachting zou doen (actie, laadmomenten, kWh). Zo kun je eerst een
    paar dagen meekijken.
  * *Gebruiken*: de planner rekent met de verwachting en de regeling volgt dat plan.
* **Bron:** het nieuwe, optionele bestand `packages/zendure_ems_prijsverwachting.yaml` haalt elk uur een gratis
  verwachting op bij EPEX Predictor (tot 120 uur vooruit, ook voor Nederland). De HACS-integratie EPEX Spot werkt ook,
  bijvoorbeeld met energyforecast.de als bron.
* **Omrekenen gaat vanzelf:** de verwachting is een kale beursprijs. De EMS ijkt hem op de kwartieren waarvan de echte
  prijs al bekend is (prijs = 1,21 × kaal + opslag), zodat hij past bij jouw contract en prijssensor.
* **Voorzichtig met onzekere pieken:** *Vertrouwen* (standaard 70 %) trekt de verwachte prijzen naar hun gemiddelde.
  Een verwachte piek of dip telt zo minder zwaar dan een echte. Zodra de echte prijzen er zijn, vervangen die de
  verwachting.
* **Zon voor latere dagen:** voor een dag zonder zonneverwachting (meestal overmorgen en later) neemt de planner de zon
  van de dag ervoor.
* Zie [Prijsverwachting](#prijsverwachting-verder-vooruitkijken) voor installatie, instellingen en tips.
* **Bijwerken:** vervang `packages/zendure_ems.yaml` en `packages/zendure_ems_recorder.yaml`, zet eventueel
  `packages/zendure_ems_prijsverwachting.yaml` erbij, herstart Home Assistant en plak `dashboards/dashboard.yaml`
  opnieuw in de Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.22.3: eerlijker gepland tegenover werkelijk, doel netvermogen in de planner en na salderen

Aanleiding: bij een gebruiker haalde *werkelijk* maar 64 % van *gepland*, waardoor *Minimale winst bijleren* de
minimale winst steeds verder verhoogde en de planner minder ging laden. Uit zijn gegevens bleek dat het verschil vooral
kwam door handmatig laden met vol vermogen (dat de planner niet plant) en door een *Doel netvermogen* van 40 W (waar de
planner geen rekening mee hield). Op de dagen met grote prijsverschillen haalde de accu 89 tot 92 % van het plan.

* **Gepland tegenover werkelijk slaat handmatige kwartieren over.** Een kwartier telt aan geen van beide kanten mee als
  daarin de EMS-modus of de eigen modus van een set op *Laden (vol vermogen)* of *Ontladen (vol vermogen)* stond, of als
  een van die modi in dat kwartier veranderde. De planner rekent zolang niet met die set, dus de kosten zeiden niets
  over het plan. Nieuwe attributen `overgeslagen_vandaag` en `overgeslagen_maand` tellen de overgeslagen kwartieren.
  Zie [Gepland tegenover werkelijk](#gepland-tegenover-werkelijk).
* **De planner rekent met *Doel netvermogen*.** De regeling houdt het net op het doel, dus bij een doel van 40 W dekt de
  accu 40 W minder van het huis (en laadt hij bij zon 40 W extra uit het net). De planner gebruikt nu hetzelfde
  verbruik per kwartier: de verwachte laadtoestand klopt beter en de geplande besparing ligt niet meer te hoog. Bij
  0 W (standaard) verandert er niets. Zie [De planner](#de-planner-per-kwartier), punt 3.
* **Nieuw veld *Doel netvermogen na salderen*** (Instellingen → *Regeling (geavanceerd)*, standaard 20 W). Staat
  *Salderen* op *Automatisch (t/m 2026)*, dan zet de nieuwe automatisering *doel netvermogen na het einde van salderen*
  op 1 januari 2027 eenmalig *Doel netvermogen* op die waarde, met een melding. Tot en met 2026 kost teruglevering
  niets (salderen) en is een doel van 0 W het voordeligst; daarna levert teruglevering alleen de lagere
  terugleverprijs op, en houdt een klein doel boven 0 de accu aan de afnamekant. Zie
  [Teruglevering na salderen](#teruglevering-na-salderen).
* **Tip bij een opgebouwde correctie:** zet *Minimale winst bijleren* uit, wacht tot het volgende kwartier voorbij is
  (de correctie wordt elk kwartier 40 s na het begin berekend en staat dan op 0, reden *Uit*) en zet hem weer aan.
  Oude dagen met handmatig laden blijven tot 14 dagen in de geschiedenis staan.
* **Bijwerken:** vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml`
  opnieuw in de Raw-configuratie-editor (nieuw veld). Het nieuwe veld krijgt bij de update eenmalig 20 W.
  `zendure_ems_recorder.yaml` is niet veranderd. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.22.2: snellere planner

Alleen de planner rekent sneller; **de planning zelf is precies gelijk** aan die van 1.22.1. Instellingen, regeling
en dashboard zijn niet veranderd.

* **Waarom:** de planner (`sensor.zendure_ems_prijsactie`) rekent elke 5 minuten en bij elke wijziging van een
  instelling alle kwartieren door, tot 36 uur vooruit. Zolang een template rekent, wacht de rest van Home Assistant.
  Op een Raspberry Pi of HA Green merk je dat het eerst.
* **Wat er sneller is:**
  * gemiddeld ongeveer **31 %** minder rekentijd over 480 testscenario's, en **42 %** in het zwaarste scenario
    (36 uur kwartierprijzen, verkopen en terugkopen aan);
  * de meeste tijd ging naar het lezen van tussenwaarden via de beveiligde template-omgeving van Home Assistant. De
    planner leest die nu één keer per stap in plaats van meerdere keren, en gebruikt de lijst met kwartieren onder
    één eigen naam;
  * bij het oplossen van een tekort wordt alleen het stuk van de verwachte laadtoestand opnieuw opgebouwd dat echt
    verandert, in plaats van de hele lijst voor elk kwartier;
  * de uurtabel voor *Uurprijzen vandaag en morgen* stopt per kwartier met zoeken zodra het juiste prijsblok gevonden
    is.
* **Zelfde planning:** in alle 480 scenario's is de volledige uitkomst van de planner (acties, vermogens, kwartieren,
  uurtabel, redenen) teken voor teken gelijk aan 1.22.1. De test `tests/test_1222.py` controleert dat voor 40
  scenario's.
* **Bijwerken:** vervang `packages/zendure_ems.yaml` en herstart Home Assistant. Het dashboard hoef je niet opnieuw te
  plakken (alleen het versienummer is veranderd). Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.22.1: verbeteringen na een review

Kleine verbeteringen in de regeling, de planner en het dashboard. Er zijn geen nieuwe instellingen.

* **Minimale winst bijleren blijft niet meer hangen.** De geleerde correctie gaat nu al omlaag als de werkelijke
  besparing **90 %** of meer van het plan haalt (was: meer dan 100 %). Tussen 80 en 90 % blijft hij gelijk, onder
  80 % gaat hij omhoog. Wordt er in 14 dagen minder dan € 0,50 gepland, dan zakt de correctie elke dag 0,005 €/kWh:
  een hoge correctie kan zelf de reden zijn dat er weinig gepland wordt, en bleef dan voorheen staan. Zie
  [De planner](#de-planner-per-kwartier), punt 4.
* **Snel terugregelen reageert direct op kleine teruglevering.** Een nieuwe meterwaarde laat de regeling meteen rekenen
  vanaf 10 W teruglevering tijdens ontladen, net als de regeling zelf. Voorheen wachtte een verandering kleiner dan de
  dode zone op de controle die elke 5 s loopt.
* **Snel terugregelen schiet niet meer door.** De snelle stap corrigeert de hele fout al en laat de *Kd*-term nu weg.
  Met *Kd* boven 0 ging de accu na het uitvallen van een grote verbruiker eerst bijna naar 0 W en daarna weer omhoog.
  Met *Kd* 0 (standaard) verandert er niets.
* **Laden van het net zonder netmeting.** Is *Max netafname bij netladen* 0 (uit), dan gaat laden van het net door als
  de netmeting even wegvalt. De status toont dan *(zonder netmeting)*. Een set in de eigen modus *Laden (vol
  vermogen)* deed dat al. Met *Max netafname* ingevuld, en bij nul op de meter, verkopen en vasthouden, gaan de sets
  zonder verse meting nog steeds naar 0 W.
* **Lichtere grafieken.** *Accu gemeten* en *Zon gemeten* op Statistieken gebruiken de gemiddelden per 5 minuten uit de
  statistieken in plaats van elke losse meting. De grafiek laadt daardoor sneller, vooral op een telefoon. De lijn
  houdt tot 5 minuten voor *Nu* op.
* **Achter de schermen:** reservewaarden voor de dode zone, *Kp*, *Kd* en het minimale vermogen zijn gelijk aan de
  standaardwaarden van de velden (35 W, 0,6, 0 en 100 W). De versiecontrole van de updatemelding gebruikt geen
  `\d` meer in Jinja-teksten, wat in nieuwere Python-versies een waarschuwing gaf.
* **Bijwerken:** vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml`
  opnieuw in de Raw-configuratie-editor. `zendure_ems_recorder.yaml` is niet veranderd. Zie
  [CHANGELOG.md](CHANGELOG.md).

## Versie 1.22.0: grafieken met Plotly Graph Card

Alleen het dashboard; de regeling, de planner en het package zijn niet veranderd (op de updatemelding na).

* **Alle grafieken op Statistieken** gebruiken nu de HACS-kaart [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card): *Prijs, laden en ontladen* en *Verbruik, zon en
  laadtoestand* (Plan over de dag), *Vandaag* en *Morgen* (Uurprijzen vandaag en morgen), het *Verbruiksprofiel*
  (Geleerd verbruik) en per set *Relaisschakelingen per dag* en *Kalibraties* (Relais en kalibratie).
* **Waarom:** de vorige grafiekkaart wordt niet meer onderhouden, omdat de grafiekbibliotheek eronder een betaalde
  licentie kreeg. Plotly Graph Card en Plotly.js vallen onder de MIT-licentie en worden wel onderhouden.
* **Wat er hetzelfde blijft:** dezelfde reeksen, kleuren, schakelaars en zichtbaarheid per set. De gegevens komen nog
  steeds uit de planning (`sensor.zendure_ems_planning`), de uurprijzen, het verbruiksprofiel en de statistieken.
* **Wat er anders is:**
  * de legenda staat onder de grafiek, in twee kolommen; de tijdas toont alleen de tijd (bij 36 uur met de dag);
  * *Plan over de dag* toont 16 uur terug en 20 uur vooruit vanaf nu, in plaats van vanaf middernacht;
  * de geplande balken vullen elk kwartier, laden boven en ontladen/verkopen onder de nullijn;
  * accu, zon en huisverbruik komen uit de gewone geschiedenis in plaats van zelf gemaakte kwartiergemiddelden
    (vanaf 1.22.1 accu en zon uit de gemiddelden per 5 minuten);
  * de stippellijn op 100 bij *Relaisschakelingen per dag* werkt nu wel (die werd eerder niet getekend);
  * elke reeks heeft een vaste as (links kW of W, rechts €/kWh of SOC %). Zie
    [Grafieken op Statistieken](#grafieken-op-statistieken).
* **Bijwerken:** installeer **Plotly Graph Card** via HACS of de Marketplace, ververs de browser (Ctrl+F5; in de Companion-app:
  *Frontendcache resetten* bij de instellingen van de app) en plak `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor.
  Gebruik je de oude grafiekkaart nergens anders, dan kun je hem daarna verwijderen. `packages/zendure_ems.yaml`
  vervangen en herstarten is alleen nodig voor de nieuwe updatemelding. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.21.10: snel terugregelen bij teruglevering

Een wijziging in de regeling; de planner is niet veranderd. Aanleiding: bij *nul op de meter* leverde het huis af en
toe even terug, vooral als een waterkoker, oven of droger uitging terwijl de accu ontlaadde.

* **Nieuwe schakelaar *Snel terugregelen bij teruglevering (asymmetrisch)*** op Instellingen → *Regeling
  (geavanceerd)*. Staat aan na de update. Levert het huis terug terwijl de accu ontlaadt, dan neemt de regeling het
  ontlaadvermogen in één keer terug, al vanaf 10 W teruglevering, en hooguit tot 0 W. Bij afname blijft de regeling
  even rustig als voorheen.
* In een simulatie met veel aan- en uitschakelende apparaten gaat er zo ongeveer een kwart minder naar het net,
  vooral samen met een *Doel netvermogen* van 40 W. Zie
  [Snel terugregelen bij teruglevering (asymmetrisch)](#snel-terugregelen-bij-teruglevering-asymmetrisch), met tips om
  teruglevering bij nul op de meter verder te beperken.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.21.9: Dagplanning met de juiste dag, alleen laden met zon bij Bloktarief

Alleen het dashboard en de documentatie; de regeling en de planner zijn niet veranderd. Aanleiding: een gebruiker met
Eneco VoordeelMomenten (Bloktarief) zag *duurste uur: morgen 21:00* terwijl het om 19:00 vandaag even duur was.

* **Duurste uur: het eerste van de even dure uren.** Bij Bloktarief zijn alle piekuren even duur. De kaart
  *Dagplanning* (Statistieken) toonde dan het laatste, dus altijd een uur van morgen. Nu het eerste, bijvoorbeeld
  *19:00* vandaag. Hetzelfde voor het pijltje ⬆ in de plannertabel op het Overzicht.
* **Eindtijden met de dag erbij.** Een blok dat over middernacht loopt, stond als *18:00–00:00* in de tabel, ook als het
  pas aan het eind van morgen stopte (30 uur, met een hoog kWh-getal). Nu: *18:00–morgen 24:00*. Middernacht is
  24:00 van de dag ervoor; *Plan tot morgen 24:00* betekent tot het eind van morgen.
* **Overmorgen** heet nu ook zo (in de *Dagplanning* en als dagkop in de plannertabel), in plaats van *morgen*.
* **De waarschuwing onder de Dagplanning** (in een andere modus dan *Prijsgestuurd*) zei *met Slim laden aan*. Het
  plan werkt ook met alleen *Slim ontladen* (vasthouden); de tekst noemt nu *Slim laden of Slim ontladen*.
* **Nieuw in de documentatie:** [Bloktarief: alleen laden met zon, accu bewaren voor de piek](#bloktarief-alleen-laden-met-zon-accu-bewaren-voor-de-piek).
* Vervang `packages/zendure_ems.yaml` (alleen de updatemelding is veranderd), herstart Home Assistant en plak
  `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.21.8: dashboard opgeruimd

Alleen het dashboard en een nieuwe hulpschakelaar; de regeling en de planner zijn niet veranderd.

* **Geen schakelaar meer in de kop van de kaarten *Set 1* en *Grenzen set 1*.** Die schakelaar zette Home Assistant er
  zelf bij. Hij zette twee rijen tegelijk om: *Laden toegestaan* en *Ontladen toegestaan*, of *Geen diepe standby* en
  *Laden beperken bij kou*. Bij set 2 t/m 4 stond hij er niet. Nu zien alle sets er hetzelfde uit; zet de rijen apart
  aan of uit.
* **Eigen groep *Overige apparaten niet uit de accu*** op het tabblad **Instellingen**, onder *EV laden*. Het veld
  *Niet uit de accu* (Quooker, airco en dergelijke) stond in de groep EV laden, maar heeft niets met de auto te maken.
  Wat je had ingevuld blijft staan. Zie [Andere apparaten niet uit de accu](#andere-apparaten-niet-uit-de-accu).
* **Overzicht:** *Kalibratie (100 %)* staat nu in de middelste kolom onder *Sets*.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.21.7: één set laden met vol vermogen

* **Nieuwe eigen modus per set: *Laden (vol vermogen)*** (op de setkaart en bij *Grenzen set N*). Die set laadt van
  het net op zijn *Max laadvermogen* tot zijn *Max SOC*, wat de EMS-modus ook is. De andere sets volgen gewoon de
  EMS-modus, zoals nul op de meter of de prijsacties; je hoeft niets uit te zetten. Is de set 2 minuten vol, dan springt
  alleen die set terug naar *Volgt EMS-modus* en krijg je een melding. Zie
  [Eén set laden met vol vermogen](#eén-set-laden-met-vol-vermogen).
* **Capaciteit: advies na de herkenning uit het packtype.** Had je *Accucapaciteit* per set zelf ingevuld en is
  *Capaciteit herkend uit packtype* gelijk, dan kun je het veld op 0 zetten. Zie [Diagnose per set](#diagnose-per-set).
* Nieuwe automatisering *set na laden met vol vermogen terug naar Volgt EMS-modus* (nu 18).
* **Recorderpakket:** Gebruik je het recorderpakket `zendure_ems_recorder.yaml` (vanaf 1.21.6) nog niet, zet het dan nu ook in `config/packages/` en haal de Zendure-regels uit het `recorder:`-blok in `configuration.yaml` (eigen regels, zoals voor HomeWizard Instant, laten staan). Gebruik je het al: vervang het door de versie uit deze zip; de inhoud is niet veranderd. Zie [Installatie](#installatie), stap 3.
* Vervang `packages/zendure_ems.yaml` (en `zendure_ems_recorder.yaml`), herstart Home Assistant en plak
  `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.21.6: andere apparaten niet uit de accu, afschalen via een script, recorderpakket

Vier ideeën uit *Zendure zenSDK + Forecasting* (een uitbreiding op Gielz) die de EMS nog niet had.

* **Andere apparaten niet uit de accu.** Wat de EMS al voor de auto deed, kan nu ook voor andere verbruikers: een
  Quooker, airco, waterkoker of warmtepompboiler. Vul bij *EV laden: ook andere apparaten niet uit de accu* hun
  vermogenssensoren in, gescheiden door komma's, eventueel met een drempel: `sensor.quooker_vermogen>1500,
  sensor.airco_vermogen`. Hun vermogen gaat uit de meting waarop de sets regelen (de accu ontlaadt er niet voor) en uit
  het huisverbruik en het verbruiksprofiel (de planner houdt er geen accu voor vast). Zie
  [Andere apparaten niet uit de accu](#andere-apparaten-niet-uit-de-accu).
* **Afschalen via een script.** Het veld *Limiter-schakelaar of script* accepteert nu ook een `script.*`. Bij een
  negatieve prijs start de EMS het script met de variabele `blokkeren: true`, en bij het terugzetten met `blokkeren:
  false`. Zo werken ook omvormers zonder eenvoudige limiet-entiteit, zoals Huawei of Sofar, of een Modbus-register.
  Zie [Afschalen via een script](#afschalen-via-een-script).
* **Recorderpakket** `packages/zendure_ems_recorder.yaml`: zet het naast `zendure_ems.yaml`, dan blijven de sensoren
  die elke paar seconden veranderen uit de database. Je hoeft niets meer in `configuration.yaml` te zetten. Zie
  [Installatie](#installatie), stap 3.
* **Invoervelden opschonen**: de nieuwe automatisering zet een ingevulde entiteit om naar kleine letters zonder
  spaties. Op een telefoon maakt autocorrectie er snel *Sensor .solcast_…* van; zo'n veld werd dan niet herkend.
* Vervang `packages/zendure_ems.yaml`, zet eventueel `packages/zendure_ems_recorder.yaml` erbij, herstart Home
  Assistant en plak `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor. Zie
  [CHANGELOG.md](CHANGELOG.md).

## Versie 1.21.5: diagnose per set en bewaking (overgenomen van Gielz)

Een paar nuttige onderdelen uit de zenSDK-configuratie van Gielz zitten nu ook in de EMS. Alles staat op het tabblad
**Instellingen**, onder *Grenzen per set*. Zie [Diagnose per set](#diagnose-per-set).

* **Celbalans per accupack** (`sensor.zendure_setN_celbalans`): het verschil tussen de hoogste en laagste celspanning
  per pack, het slechtste pack telt. *Uitstekend* tot 20 mV, *Goed* tot 50 mV, *Lichte onbalans* tot 80 mV, daarboven
  *Onbalans*.
* **Tabel per accupack** (kaart *Grenzen set N: accupacks*): per pack de SOC, temperatuur, het celverschil, de
  celbalans en het packtype.
* **Capaciteit herkend uit het packtype** (`sensor.zendure_setN_capaciteit_herkend`). Staat het veld
  *Accucapaciteit* van een set op 0, dan rekent de EMS voortaan met deze waarde (bijvoorbeeld 2,40 + 4 × 2,88 =
  13,92 kWh voor een 2400 AC+ met 4 × AB3000X). Pas als een packtype onbekend is, valt hij terug op *packs × capaciteit
  per accupack*. Een ingevulde *Accucapaciteit* gaat altijd voor.
* **SOC-grens van de firmware** (`sensor.zendure_setN_socgrens`): *Normale werking*, *Laadgrens bereikt* of
  *Ontlaadgrens bereikt*. Verklaart waarom een set niet verder laadt of ontlaadt, wat de EMS ook vraagt.
* **Firmwarefout** (`sensor.zendure_setN_firmwarefout`): *Geen meldingen* of *Zie Zendure-app*.
* **WiFi-signaal** (`sensor.zendure_setN_wifi`): *Uitstekend*, *Goed*, *Zwak* of *Slecht*, met de waarde in dBm.
* **Hartslag regeling** (`sensor.zendure_ems_hartslag`, kaart *Aansluiting*): *OK* als de automatisering *regeling* in
  de laatste 2 minuten liep, anders *Gestopt*, *Uitgeschakeld* of *Niet aansturen*.
* **Nieuwe automatisering *bewaking***: een melding in Home Assistant bij een firmwarefout, bij 30 minuten *Onbalans*,
  en als de regeling niet meer loopt. Is het probleem weg, dan verdwijnt de melding vanzelf.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie ook [CHANGELOG.md](CHANGELOG.md).

## Versie 1.21.4: waarschuwing voor het offgrid-stopcontact

> **⚠️ Waarschuwing: het offgrid-stopcontact kost stroom, ook als er niets in zit.**
> Staat het offgrid-stopcontact van een set aan (*Normaal* of *Eco* in de Zendure-app), dan houdt de set dat
> stopcontact steeds onder spanning. Dat kost energie, ook zonder aangesloten apparaat:
> * **zonder standby** (smartMode 1) komt die stroom uit de **accu**: gemeten ongeveer 7 W. De EMS ziet dat niet in
>   het vermogen van de set; de SOC zakt langzaam;
> * **in diepe standby** (smartMode 0, beide limieten 0) komt die stroom uit het **net**: gemeten ongeveer **30 W**,
>   de hele nacht door. Dat is ruim 0,7 kWh per dag, ongeveer 20 kWh per maand.
>
> Gebruik je het offgrid-stopcontact niet, **zet offgrid dan uit in de Zendure-app**. Dat is ook wat de ~30 W uit
> versie 1.21.3 veroorzaakte: het lag niet aan het model (2400 AC tegenover 2400 AC+), maar aan offgrid op *Eco*.
> Met offgrid uit bleef dezelfde 2400 AC in diepe standby op 0 W.

* **Nieuwe sensor per set: Offgrid-stopcontact** (`sensor.zendure_setN_offgrid`), op de kaart *Grenzen set N*. Toont
  *Uit*, *Eco* of *Normaal*; het attribuut `vermogen` is wat het stopcontact nu vraagt (`gridOffPower`).
* **Standby terugdraaien bij netverbruik** noemt nu de oorzaak. Staat offgrid aan bij een set die in standby stroom uit
  het net neemt, dan zegt het logboek dat, en verschijnt er een melding in Home Assistant met wat je kunt doen.
* **Standby na inactiviteit wacht op een kalibratie.** Is de firmware een set aan het kalibreren (`socStatus` 1), dan
  zet de EMS die set niet in standby (zoals Gielz in zijn zenSDK-automatisering).
* **Wat te doen als je offgrid niet gebruikt:** zet offgrid uit in de Zendure-app en zet daarna *Geen diepe standby*
  van die set weer uit (kaart *Grenzen set N*). De set gaat dan weer in standby, zonder netverbruik.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [Offgrid-stopcontact en energieverbruik](#offgrid-stopcontact-en-energieverbruik) en
  [CHANGELOG.md](CHANGELOG.md).

## Versie 1.21.3: geen standby meer voor een set die dan stroom uit het net neemt

* Een **SolarFlow 2400 AC** nam in de *standby na inactiviteit* ongeveer **30 W uit het net**, terwijl hij zonder
  standby op 0 W stond. Die stroom ging niet in de accu: de SOC bleef gelijk. Op het dashboard stond de set dan op
  *Opladen*. De 2400 AC+ heeft dit niet. *(Vanaf 1.21.4 weten we de oorzaak: het offgrid-stopcontact stond op Eco.
  Zie [Offgrid-stopcontact en energieverbruik](#offgrid-stopcontact-en-energieverbruik).)*
* De nieuwe automatisering **Standby terugdraaien bij netverbruik** ziet dit binnen ongeveer een minuut. De set krijgt
  dan smartMode 1 terug (met limiet 0, dus 0 W), en de nieuwe schakelaar **Geen diepe standby** gaat aan op de kaart
  *Grenzen set N*. Daarna gaat die set niet meer in standby.
* Je hoeft niets in te stellen: de schakelaar staat na de update uit en gaat vanzelf aan bij een set die het probleem
  heeft. Wil je het later opnieuw proberen (bijvoorbeeld na een firmware-update), zet hem dan uit.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [Standby na inactiviteit](#standby-na-inactiviteit) en [CHANGELOG.md](CHANGELOG.md).

## Versie 1.21.2: vaste vergoeding alleen overdag (Zonnebonus 2027)

* Nieuwe schakelaar bij **Instellingen → Teruglevering**: *Vaste vergoeding alleen overdag*. Staat hij aan, dan telt
  de EMS de *Vaste vergoeding* op teruglevering alleen tussen zonsopkomst en zonsondergang, net als de bonus bij
  *Bonus alleen overdag*. 's Avonds en 's nachts is de terugleverprijs dan de kale prijs (met btw).
* Waarom: Zonneplan maakt vanaf 1 januari 2027 de inkoopvergoeding op teruglevering (0,02 €/kWh) onderdeel van de
  Zonnebonus. Die krijg je, net als de 10 % bonus, voor stroom die je tijdens zonuren teruglevert.
* De schakelaar staat na de update **uit**: er verandert niets tot je hem aanzet. Bij *Prijsbron* *Bloktarief* doet
  hij niets, omdat de vaste vergoeding daar de hele terugleverprijs is.
* Werkt in de planner, in de kolom *Terug* van de plannertabel, in `sensor.zendure_ems_terugleverprijs` en in de
  grafiek *Uurprijzen vandaag en morgen*. In de opbouw staat dan bijvoorbeeld *+ 0.02 €/kWh overdag*.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [Teruglevering na salderen](#teruglevering-na-salderen) en
  [CHANGELOG.md](CHANGELOG.md).

## Versie 1.21.1: kwartierprijs bij laden in de plannertabel

* In de plannertabel (Overzicht → Planner) staat bij elke laadactie de **kwartierprijs** waarvoor geladen wordt,
  bijvoorbeeld *🔌 laden 0.2 05:15–05:30 à 0.335*. De kolom *Prijs* blijft het gemiddelde van het uur.
* Waarom dat nodig is: de planner kiest per kwartier. Een uur met een hoger gemiddelde kan het goedkoopste kwartier
  hebben, en bij een gelijke prijs kiest de planner het laatste kwartier. Zie
  [De planner (per kwartier)](#de-planner-per-kwartier).
* De planner zelf is ongewijzigd. Plak `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor. Zie
  [CHANGELOG.md](CHANGELOG.md).

## Versie 1.21.0: uurprijzen vandaag en morgen

* Op **Statistieken** staat een nieuw blok **Uurprijzen vandaag en morgen**, direct onder *Plan over de dag*. Het klapt
  in en uit met de kop, zoals de andere blokken. Er staan twee staafgrafieken in, *Vandaag* en *Morgen*, met per uur de
  inkoopprijs en de verkoopprijs. Elk uur is het gemiddelde van zijn kwartieren.
* Tot en met 2026 heten de reeksen *Inkoop 2026 en 2027 / verkoop 2026* en *Verkoop 2027*. Door salderen levert
  teruglevering in 2026 hetzelfde op als de inkoopprijs. *Verkoop 2027* laat zien wat dezelfde uren zonder salderen
  opleveren, met je instellingen bij *Instellingen → Teruglevering*.
* Vanaf 2027 dragen de reeksen het lopende jaar: *Inkoop 2027* en *Verkoop 2027*, in 2028 *Inkoop 2028* en
  *Verkoop 2028*, enzovoort.
* Zolang de prijzen van morgen er nog niet zijn (meestal tot rond 13:00), blijft de grafiek *Morgen* leeg.
* Nieuwe sensor `sensor.zendure_ems_uurprijzen`. Zie [Uurprijzen vandaag en morgen](#uurprijzen-vandaag-en-morgen).
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.20.2: na een herstart meteen een juist plan

* De planner rekent opnieuw zodra een set na een herstart (of na een korte storing) weer bereikbaar is. Eerder kon de
  plannertabel tot 5 minuten een plan zonder accu tonen: overal *SOC 0 %* en *🏠 net*.
* Vervang `packages/zendure_ems.yaml` en herstart Home Assistant. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.20.1: terugleverprijs in de plannertabel

* De plannertabel (Overzicht → Planner) heeft een kolom **Terug**: de terugleverprijs per uur, met een eigen
  kleurschaal (groen = laagste, rood = hoogste terugleverprijs in de tabel). Daarmee zie je na het einde van salderen
  waarom de planner wel of niet verkoopt.
* De kolom verschijnt alleen als de terugleverprijs afwijkt van de prijs: vanaf 2027 (*Salderen* op *Automatisch*) of
  met *Salderen* op *Uit*. Zolang je saldeert, blijft de tabel zoals hij was.
* Onder de kop staat hoe de terugleverprijs is opgebouwd, bijvoorbeeld *Nordpool (kale prijs), btw, + 0.02 €/kWh,
  bonus 10 % overdag*.
* Op **Statistieken** toont de *Dagplanning* nu ook de verkoopmomenten (eerder stond verkopen daar als *Accu levert aan
  huis*), na salderen met een kolom *Gem. terug*. De grafiek *Prijs, laden en ontladen* heeft twee nieuwe reeksen:
  *Terugleverprijs (plan)* en *Verkopen gepland (−)*.
* Plak `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor en vervang `packages/zendure_ems.yaml`.
  Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.20.0: rendement per set zelf meten (van vol tot vol)

* De EMS meet het **rendement heen en terug per set** nu zelf, zonder de Zendure-integratie. Elke keer dat een set
  **100 %** bereikt, zit er evenveel energie in als bij de vorige keer 100 %. *Energie ontladen ÷ energie geladen*
  (AC-zijde, de eigen tellers van die set) over die periode is dan het echte rendement, inclusief stand-by- en
  omvormerverlies. Er zit geen schatting van de lading in.
* Een periode telt pas als er minstens **de helft van de capaciteit** van de set is geladen; een kort bijladen van
  97 naar 100 % loopt door tot de volgende keer 100 %. Een uitkomst buiten **60 tot 97 %** (bijvoorbeeld een teller
  die even niet telde) telt niet mee. Het gemeten rendement is het gemiddelde van de cycli; vanaf de 4e cyclus telt de nieuwste voor 30 %.
* Vanaf **2 geldige cycli** gebruiken planner en regeling die waarde per set, met *Gemeten rendement per set
  gebruiken* aan. Een meting van de Zendure-integratie (`…_roundtrip_efficiency`) gaat voor; zonder meting telt het
  vaste *Rendement heen en terug*. Met meerdere sets rekent de planner met het capaciteitsgewogen gemiddelde, en laat de
  regeling bij gelijke lading de zuinigste set eerst laden en ontladen (zoals sinds 1.12.8 met de integratie).
* Op de setkaart: *Gemeten van vol tot vol* en *Meting* (start van de lopende periode en wat er bij de laatste 100 %
  gebeurde). Opnieuw beginnen: maak het veld *Zendure setN rendement van vol tot vol (meting)* leeg.
* Komt een set nooit op 100 % (max SOC lager), dan meet hij alleen bij de kalibratie.
* Nieuw per set: `sensor.zendure_setN_laadvermogen` en `…_ontlaadvermogen` (W) en `sensor.zendure_setN_energie_geladen`
  en `…_energie_ontladen` (kWh). Ze tellen vanaf de update; de eerste meting volgt dus na de tweede keer 100 %.
  De twee vermogenssensoren mogen in de recorder-exclude.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.19.2: geen "onbekende attributen" meer (Spook)

* *Werkdag of vrij* en *Zon per kwartier* worden nu altijd bijgewerkt, ook als de functie uit staat of de integratie
  ontbreekt; alleen de aanroep van Workday of Forecast.Solar gebeurt dan niet. Daardoor bestaan hun attributen altijd
  en meldt Spook ze niet meer als onbekend. Staat de functie uit, dan toont *Werkdag of vrij* **Uit**.
  Nodig: Home Assistant 2025.4 of nieuwer voor deze twee functies.
* Bij *Laden beperken bij kou* toont de kaart *Grenzen set N* nu de temperatuursensor van de set (per accupack in de
  details), zodat het dashboard geen attribuut leest van sets zonder IP-adres.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.19.1: geen "onbekende actie" zonder Workday of Forecast.Solar

* Zonder de Workday-integratie meldde Spook `workday.check_date` als onbekende actie in
  `sensor.zendure_ems_werkdagen`. Dat was onschuldig, maar is nu opgelost: de actienamen van de optionele integraties
  Workday en Forecast.Solar staan er als template in en worden pas ingevuld als de actie echt draait.
* Vervang `packages/zendure_ems.yaml` en herstart Home Assistant. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.19.0: zon per uur, minimale winst bijleren, feestdagen, kou

Vier nieuwe mogelijkheden, elk met een eigen schakelaar:

* **Zonneverwachting per uur** (*Planner*, staat na de update aan): de planner gebruikt de uurverwachting van
  Forecast.Solar in plaats van een vaste zonneboog over het dagtotaal. Er hoeft niets ingesteld te worden: de
  Forecast.Solar-integratie wordt vanzelf gevonden (ook twee koppelingen, bv. twee daken). Open-Meteo Solar Forecast
  (HACS) werkt ook: vul de sensor met het attribuut `watts` in bij *Zonneverwachting vandaag/morgen*.
* **Minimale winst bijleren** (*Prijssturing*, staat uit): valt de werkelijke besparing over 14 dagen onder 80 % van
  gepland, dan verhoogt de EMS de minimale winst elke dag met 0,005 €/kWh (tot 0,05); valt hij hoger uit, dan gaat
  hij weer omlaag. Je eigen waarde, het profiel en het seizoen blijven staan; de correctie komt erbovenop.
* **Feestdagen als weekend** (*Aansluiting*, alleen bij Bloktarief, staat uit): installeer de integratie
  *Workday* (Instellingen → Apparaten & diensten → Integratie toevoegen → Workday, land Nederland) en vul de
  binary_sensor in. Op een feestdag geldt dan de regel *Bloktarief weekend* (die moet dus ingevuld zijn). Stap voor
  stap: [Feestdagen als weekend](#feestdagen-als-weekend-vanaf-1190).
* **Laden beperken bij kou** (*Grenzen set N*, per set, staat uit): voor sets op een koude plek. Het laadvermogen
  volgt de koudste accupack: 100 % vanaf 10 °C, lineair omlaag tot 30 % bij 0 °C en kouder (beide instelbaar).
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.18.1: zuiniger uitlezen, rustigere status

* **Gepland tegenover werkelijk** telt nu aan beide kanten precies dezelfde kwartieren. In 1.18.0 telde werkelijk
  de hele maand mee, ook van vóór de update. Na deze update beginnen beide voor deze maand opnieuw bij 0; de kaart
  toont vanaf wanneer er geteld wordt.
* **Sets zonder IP-adres** maken geen verzoeken meer elke 5 s; alleen sets met een IP-adres worden uitgelezen.
* **Netmeter-bron** wordt elke 30 s bijgewerkt in plaats van elke seconde (de P1 zelf blijft elke seconde).
* **Status zonder aftellers**: *Minimale looptijd* en *Rusttijd na stoppen* zonder seconden in de tekst; de
  resterende tijd staat onder Status op het dashboard (attribuut `nog_seconden` van de regelaar).
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.18.0: verkopen en terugkopen, ruimte voor goedkoop laden, lerende zonmarge

* **Verkopen en later goedkoper terugkopen** (bij *Verkopen plannen*). De planner verkoopt nu ook voorraad die
  later nog nodig is, als hij die tussendoor goedkoper kan terugkopen. Voorbeeld: volle accu, ochtendpiek
  € 0,38, 's middags een negatieve prijs, 's avonds € 0,40. Hij verkoopt 's ochtends, vult de accu 's middags
  tegen de negatieve prijs en heeft 's avonds weer genoeg. Reden op het dashboard: *Terugkopen na verkoop*.
* **Ruimte voor laden bij een lage of negatieve prijs**, ook zonder *Verkopen plannen*. De planner rekent nu mee
  dat de sets bij een negatieve prijs (of onder *Laden van het net onder*) op vol vermogen laden. *Slim ontladen*
  houdt de accu daardoor 's ochtends niet meer vast als hij 's middags toch goedkoop wordt gevuld.
* **Lerende veiligheidsmarge op de zonneverwachting**: in plaats van vast 75 % leert de planner uit de
  zonnecorrectie hoe betrouwbaar de verwachting is (tussen 50 en 90 %). Zie *De planner*, punt 7.
* **Gepland tegenover werkelijk**: op het tabblad Statistieken zie je per dag en per maand wat de planner
  verwachtte te besparen naast wat de accu echt bespaarde, met de laatste 12 maanden. Zie
  *Gepland tegenover werkelijk* verderop.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Er zijn geen nieuwe instellingen. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.17.1: grafieken alleen met de sets die je gebruikt

De grafieken *Laadtoestand (24 uur)* en *Vermogen (laatste 3 uur)* op Overzicht tonen nu alleen de sets waarvan
een IP-adres is ingevuld. Ongebruikte sets staan niet meer als *Niet beschikbaar* in de legenda. Dat werkt voor
elke combinatie van sets (ook set 1 en 3 zonder set 2). Plak `dashboards/dashboard.yaml` opnieuw in de
Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.17.0: prijsbron Bloktarief

Heb je een contract met vaste prijzen in tijdsblokken, zoals Eneco *VoordeelMomenten* (dal 10–17 en 22–05 uur)?
Kies dan op **Instellingen → Aansluiting** bij *Prijsbron* **Bloktarief** en vul de blokken in:

```
05:00=0,35; 10:00=0,27; 17:00=0,35; 22:00=0,27
```

Per blok staat de begintijd en de prijs die je per kWh betaalt, inclusief belastingen. Een blok loopt tot het
volgende begint. Daarna rekent de planner er gewoon mee, en hij kent de prijzen van morgen meteen. Alles staat in
[Bloktarief (vaste prijzen in tijdsblokken)](#bloktarief-vaste-prijzen-in-tijdsblokken).
Na de update staat de prijsbron op *Prijssensor*: er verandert niets. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.16.1: profielen Snel laden en Snel ontladen

In *Profiel activeren* staan twee nieuwe profielen:

* **Snel laden** zet de modus op *Laden (vol vermogen)*: alle sets laden van het net, elk op zijn eigen
  *Max laden*.
* **Snel ontladen** zet de modus op *Ontladen (vol vermogen)*: alle sets ontladen naar het net, elk op zijn eigen
  *Max ontladen*.

*Systeem max laden / ontladen* (als die niet 0 is), *Laden / Ontladen toegestaan* en de SOC-grenzen per set
blijven gelden. Is de accu vol of leeg, dan gaat de modus terug naar de modus van daarvoor. Andere instellingen
veranderen niet. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.16.0: seizoensinstelling

Kies een profiel, bijvoorbeeld *Dynamisch NOM*, en combineer het met een **seizoen**. Het profiel bepaalt de
strategie. Het seizoen bepaalt alleen hoe gevoelig de planner is: *Minimale winst per kWh* en *Slijtagekosten per kWh*.

* **In de winter** zijn de prijsverschillen klein en vult de zon de accu niet. Met lage drempels (standaard
  0,02 en 0,01 €/kWh) laadt de planner dan vaker goedkoop van het net en is de accu vaker vol voor de dure uren.
* **In de zomer** vult de zon de accu. Hogere drempels (standaard 0,05 en 0,03 €/kWh) voorkomen dat de accu voor
  een paar cent extra cycli maakt.
* **Automatisch**: elke dag om 20:00 kiest de EMS zelf winter of zomer. Dat gaat op het verwachte zonoverschot
  morgen, in procent van je eigen accu. Daardoor werkt het bij een kleine en een grote installatie.
* Op **Overzicht** staat de keuzelijst *Seizoen* tussen *Modus* en *Profiel activeren*. Onder *Actief profiel*
  staat nu *Profiel + seizoen*, bijvoorbeeld *Dynamisch NOM · Winter (automatisch)*.
* Op **Instellingen** staat een nieuwe kaart *Seizoen (minimale winst en slijtage)*, direct onder *Prijssturing*.
* Na de update staat het seizoen op **Uit**: er verandert niets tot je het aanzet.

Alles over de werking, de instellingen en de keuze van de grenzen staat in het hoofdstuk
[Seizoen (winter en zomer)](#seizoen-winter-en-zomer).

* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).
* Heb je de seizoensfunctie eerder als losse helpers aangemaakt? Lees dan eerst
  [Overstappen van losse helpers](#overstappen-van-losse-helpers).

## Versie 1.15.5: slimmer verdienmodel in de prijsplanner

Drie verbeteringen in de planner van de modus *Prijsgestuurd*. Ze leveren vooral iets op op zonnige dagen waarop
de accu vol raakt en de rest van de zon het net op gaat, en dat wordt belangrijker nu salderen op 1 januari 2027
stopt.

* **Zon slim verdelen** (nieuwe schakelaar, staat na de update aan). Verwacht de planner dat de accu vol raakt en
  de rest van de zon het net op gaat, dan kijkt hij naar de terugleverprijs. Is die nu duidelijk hoger dan op het
  moment dat de accu vol zou raken, dan levert hij de zon nu terug en vult hij de accu later met het overschot.
  Er gaat evenveel zon de accu in en het net op, maar het teruggeleverde deel brengt meer op.
  Voorbeeld: om 9:00 levert terugleveren 0,35 €/kWh op, rond het middaguur 0,05 €/kWh. 5 kWh eerder terugleveren
  levert dan ≈ € 1,50 extra op, en de accu is 's middags toch vol. De prijsactie heet dan
  *Zon terugleveren, accu later vullen*. De sets laden in dat kwartier hooguit het geplande vermogen en blijven
  gewoon ontladen als het huis stroom vraagt.
* **Verkopen telt de zon mee** (bij *Verkopen plannen*, profielen *Dynamisch Handelen*). Verkopen uit de accu
  in een ochtendpiek kan nu ook als de accu 's avonds anders leeg zou raken, mits de zon hem ertussen weer vult met
  overschot dat anders het net op zou gaan. Dat bijvullen kost wat die zon op het net zou hebben opgebracht, en dat
  telt de planner als kosten. Andersom verkoopt hij niet meer terwijl de zon nog volop schijnt: elke verkochte kWh
  wordt dan meteen met zon bijgevuld die anders tegen dezelfde prijs het net op was gegaan.
* **Eigen minimale winst voor vasthouden** (nieuw veld *Minimale winst bij vasthouden en zon verdelen*, standaard
  0,02 €/kWh). Vasthouden (*Slim ontladen*) en zon verdelen kosten geen extra laadcyclus en geen extra
  rendementsverlies: dezelfde kWh wordt alleen op een duurder moment gebruikt. Daardoor hoeft het verschil niet
  meer de volle *Minimale winst per kWh* (standaard 0,05 €/kWh) te zijn. Prijsverschillen van 2 tot 5 cent, die in
  de winter heel gewoon zijn, worden nu ook benut. Laden van het net en verkopen houden *Minimale winst per kWh*.
* **Veiligheidsmarge:** van het verwachte overschot telt de planner hooguit **75 %** mee (voor zon verdelen en
  verkopen samen). Valt de zon tegen, dan raakt de accu toch nog vol.
* Op het dashboard: in de planner *☀️ terugleveren* per uur, in de kop de verwachte extra opbrengst, en op het
  tabblad Statistieken de regel *Zon terugleveren, accu later vullen*. Op Instellingen → Prijssturing staan de
  nieuwe schakelaar en het nieuwe veld.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.15.4: lichter voor Home Assistant en de database, HomeWizard Instant

* **Snellere kwartierplanner.** Met *Slim laden* of *Slim ontladen* aan was de planner het zwaarste deel van het
  package: elke 5 minuten honderden milliseconden rekenen, op een Raspberry Pi of HA Green langer. Zolang een template
  rekent, wacht de rest van Home Assistant. De zoekloop stopt nu zodra geen eerder kwartier nog goedkoper of de moeite
  waard kan zijn, of zodra de accu ertussen vol zou raken. Gemiddeld ongeveer 15 % en in het zwaarste geval ongeveer
  25 % sneller, met **precies dezelfde planning** (getest in 144 scenario's tegen 1.15.3).
* **Kwartiergemiddelde huisverbruik** gebruikt nu de rustige 5-s-sensor `sensor.zendure_ems_grafiek_huisverbruik`
  in plaats van de sensor die met een snelle P1 elke seconde verandert. Dat is tot 5× minder schrijven naar de
  database, en omdat die bron wel bewaard wordt, is het gemiddelde na een herstart meteen gevuld.
* **kWh-tellers afgerond op 10 Wh** (was 1 Wh). Ze werkten bijna elke 5 s een nieuwe waarde bij; nu veel minder vaak.
  De totalen en de statistieken blijven exact, alleen de weergegeven stap is 0,01 kWh.
* **Recorder-exclude uitgebreid (aanbevolen):** het event `zendure_ems_regelaar` en `automation.zendure_ems_regeling`
  veranderen bij elke regelstap (tot elke seconde). Zie stap 3 van *Installatie*.
* **HomeWizard Instant als aanbevolen netmeter.** Deze HACS-integratie (domein `homewizard_instant`) geeft elke
  seconde een nieuwe meterwaarde van de P1; de officiële integratie elke 5 s. Vul de vermogensensor ervan in als *Netmeter-sensor*; *Netmeter-bron* toont dan
  *HomeWizard Instant (elke seconde)*. Het veld *P1 IP-adres* is alleen nog nodig zonder HomeWizard Instant (zie
  *Vereisten*). Op het tabblad Instellingen heten de twee velden nu *Netmeter-sensor (bv. HomeWizard Instant, elke
  seconde)* en *HomeWizard P1 IP-adres (alleen zonder HomeWizard Instant)*.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (twee veldnamen op Instellingen zijn gewijzigd). Zie [CHANGELOG.md](CHANGELOG.md).

## Versie 1.15.3: Nordpool-prijssensor zonder `end`

* De planner werkt nu ook met een prijssensor waarvan de blokken in `raw_today` / `raw_tomorrow` alleen `start` en
  `value` hebben, zonder `end`. Dat is bijvoorbeeld zo bij een template-sensor die de officiële *Nord Pool*-integratie
  omzet naar de vorm van de HACS-integratie, en `end` weglaat om onder de recorderlimiet van 16 KB te blijven.
  Eerder bleef de prijsactie dan op *Geen prijsdata* staan.
* Een blok zonder `end` loopt tot het volgende begint (binnen 2 uur); het laatste blok duurt even lang als het blok
  ervoor. Met `end` verandert er niets. Zie [CHANGELOG.md](CHANGELOG.md).
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (alleen het versienummer is gewijzigd).

## Versie 1.15.2: max vermogen per set boven 2400 W

* *Max laadvermogen* en *Max ontlaadvermogen* per set (tabblad Instellingen, kaart *Grenzen set N*) kunnen nu tot
  **8000 W** (was 2400 W), voor nieuwere sets zoals de SolarFlow 4000 Mix. De standaardwaarde blijft 2400 W en je
  eigen waarde blijft bij elke update bewaard.
* Het werkelijke vermogen is per set het laagste van dit veld en wat de set zelf rapporteert (`chargeMaxLimit` /
  `inverseMaxPower`). Een 2400 W-set blijft dus op 2400 W, ook als je een hogere waarde invult.
* Wil je meer dan 2400 W per set, verhoog dan ook *Max stap per cyclus* (en eventueel *Systeem max laden/ontladen*).

## Versie 1.15.1: kalibratie dichter bij het gekozen aantal weken

* Bij *Wekelijks*, *Elke 2 weken* en *Elke 3 weken* is een set op de gekozen dag nu pas aan de beurt na minstens
  **6, 13 of 20 dagen** zonder 100 % (was 3, 10 of 17). Bij *Elke 3 weken* laadt een set dus niet meer al na
  17 dagen opnieuw vol. Eén dag marge blijft, omdat een kalibratie vaak pas in de nacht na de gekozen dag klaar is.
* De gekozen dag valt nooit meer op of na *Uiterlijk na*: zou de volgende gekozen dag te laat zijn, dan doet de set al
  mee op de laatste gekozen dag daarvoor. Zie [Kalibratie: een set haalt tussendoor al 100 %](#kalibratie-een-set-haalt-tussendoor-al-100-).
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (alleen het versienummer is gewijzigd).

## Versie 1.15.0: per set de volgende kalibratie

* **Per set zie je nu wanneer hij weer naar 100 % gaat.** De kaart *Kalibratie (volladen naar 100 %)* (tabblad
  Instellingen) heeft per set een regel *Set N volgende 100 %*, bijvoorbeeld *zo 06-12 (over 21 dagen)*, *Bezig*
  of *Uit*. De gezamenlijke *Status* blijft de eerstvolgende datum van alle sets samen tonen.
* Elke set telt vanaf zijn eigen *laatst 100 %*. Haalt een set tussendoor al 100 %, dan schuift alleen zijn eigen
  ronde op. Zie [Kalibratie: een set haalt tussendoor al 100 %](#kalibratie-een-set-haalt-tussendoor-al-100-).
* Nieuwe sensoren `sensor.zendure_setN_volgende_kalibratie`; aan de regeling en de planner is niets gewijzigd.
  Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## Versie 1.14.5: geen laad- of verkoopactie meer voor een paar Wh

* **Een set schakelde soms om voor bijna niets.** Bij *Verkoop plannen* verdeelt de planner de inkoop over de
  goedkoopste kwartieren. Een restje van bijvoorbeeld 0,01 kWh kon zo in een eigen kwartier terechtkomen. De
  prijsactie werd dan *Laden van het net* (of *Verkopen aan het net*) met het minimum van 200 W, en de set
  schakelde twee keer om (ontladen → laden → ontladen) voor een paar Wh.
* **Een nieuwe laad- of verkoopactie start nu pas vanaf 0,05 kWh in het kwartier**, het minimum van 200 W
  gedurende een heel kwartier. Een actie die al loopt gaat gewoon door zolang er nog iets gepland staat, zodat hij
  niet aan het eind van een kwartier wordt afgebroken en een kwartier later weer gestart.
* Bij het plannen van inkoop voor verkoop komt een restje onder 0,05 kWh niet meer in een kwartier dat nog niet laadt.
  *Laadmomenten* en *Verkoopmomenten* tonen alleen nog kwartieren met minstens 0,05 kWh.
* Alleen de prijsplanner is gewijzigd; nieuwe helpers en instellingen zijn er niet. Vervang
  `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (alleen het versienummer is gewijzigd).

## Versie 1.14.4: standby na inactiviteit werkt nu altijd

* **Een set in rust ging vaak niet in standby.** Een set telde alleen als inactief als de laadlimiet én de
  ontlaadlimiet allebei 0 waren. Bij het stoppen zet de regeling alleen de limiet van de huidige richting op 0, en de
  set blijft de oude limiet van de andere richting melden. Een set die eerder had geladen en daarna ontladen (of
  andersom) bleef daardoor aan staan in plaats van na *Standby na inactiviteit* in standby te gaan.
* Nu telt alleen de limiet van de richting waarin de set staat (laden of ontladen). De limiet van de andere richting
  doet in die stand niets en telt niet meer mee.
* Alleen de sensoren *Zendure setN inactief* zijn gewijzigd; nieuwe helpers en instellingen zijn er niet. Vervang
  `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (alleen het versienummer is gewijzigd).

## Versie 1.14.3: na verkopen of netladen meteen terug naar nul op de meter

* **Na een kwartier verkopen of laden van het net gaan de sets meteen terug naar het huisverbruik.** Voorheen zag
  *Korte dips negeren* het einde van het verkopen aan als een korte dip, waardoor de sets nog tot de dip-tijd (bijvoorbeeld
  30 s) op vol vermogen bleven terugleveren.
* *Korte dips negeren* geldt nu alleen nog tijdens nul op de meter, en het vermogen springt na verkopen of netladen in
  één stap naar wat het huis nodig heeft in plaats van in stappen van *Max stap per cyclus*.
* Alleen de regeling is gewijzigd. Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak
  `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor (alleen het versienummer is gewijzigd).

## Versie 1.14.2: Modus en profiel inklapbaar, nieuwe kaart Energie vandaag

* Op het tabblad Overzicht staan **Modus, Profiel activeren en Actief profiel** nu in een eigen inklapbare groep
  **Modus en profiel**, net als *Laadtoestand per set*. Tik op de kop om in of uit te klappen; na de update staat de
  groep open. Status en de regel met Net, Accu's, SOC, Opgeslagen en Prijs blijven altijd zichtbaar.
* Nieuwe kaart **Energie vandaag** (ook inklapbaar): geladen, ontladen, zon, huis, net ingevoerd, net teruggeleverd en
  verwacht verbruik in kWh, met een gekleurde balk per regel. De nieuwe dagtellers beginnen bij de update op 0.
* De kaart **Energiestroom** heeft geen kop meer: de tekening begint bovenaan de kaart.
* De **Planner (per kwartier)** staat nu bovenaan de rechterkolom van Overzicht.
* EMS op een **wandtablet** of als extra tab in een bestaand dashboard (bijvoorbeeld Kiosk): zie hoofdstuk 5.4 van de
  handleiding. Kort: voeg in dat dashboard een tab toe met één Webpagina-kaart (type `panel`, kaart `iframe`) met als
  adres `/dashboard-ems/overzicht?hide_sidebar`.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## Versie 1.14.1: zonnecorrectie leert ook bij een late Forecast.Solar-update

* **De lerende zonnecorrectie sloeg de meeste dagen over.** De verwachting voor de dag werd alleen om 00:10
  onthouden, maar Forecast.Solar ververst na middernacht op een wisselend moment (bijvoorbeeld 00:07, 00:19 of
  00:54). Was dat na 00:10, dan werd 0 kWh onthouden en werd de dag om 23:50 overgeslagen.
* Nu wordt **tussen 00:00 en 05:00 elke 10 minuten** de nieuwste verwachting onthouden. Een tijdelijke 0 of
  `unavailable` overschrijft een al onthouden waarde niet. De vergelijking om 23:50 is ongewijzigd.
* Je geleerde correctie en historie blijven bewaard. Plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (alleen het versienummer is gewijzigd).

## Versie 1.14.0: ondersteuning voor 4 sets

* **Eén package en één dashboard voor 1, 2, 3 of 4 sets.** Set 4 heeft alles wat sets 1 tot 3 hebben: IP-adres,
  min/max SOC, max laad- en ontlaadvermogen, capaciteit, reserve, laden/ontladen toegestaan, eigen modus,
  kalibratie (laatst 100 %), relaisschakelingen, rendement en een eigen kaart op Overzicht, Instellingen en
  Statistieken. Bijschakelen (*Volgende set inzetten vanaf*), minimale aan- en uittijd, planner, kalibratie,
  standby en de modi Alleen slim opladen/ontladen werken met 4 sets precies zoals met 3.
* Vul alleen de IP-adressen in van de sets die je hebt: een set zonder IP-adres wordt niet aangestuurd en niet getoond.
* **De opdrachten aan de sets gaan tegelijk de deur uit** in plaats van na elkaar. Een extra set, of een set die even
  niet antwoordt (tot 4 s time-out), houdt de andere sets daardoor niet meer op: de regelcyclus is met 4 sets niet
  trager dan voorheen met 3, en met een haperende set juist sneller.
* *Max stap per cyclus* kan nu tot 9600 W (4 × 2400 W; was 7200 W). De standaardwaarde blijft 1500 W en wordt bij
  de update niet aangepast: **met 4 sets ben je zelf verantwoordelijk voor de juiste instelling** van *Max stap per
  cyclus* en, als je die gebruikt, *Systeem max laden* en *Systeem max ontladen* (maximaal 4 × 2400 = 9600 W, of
  lager als je aansluiting of groepen dat vragen).
* Energiestroom-tekening: vier vaste plekken voor de accutorens, met de omvormer boven de vierde toren.
* Na de update krijgen de velden van set 4 eenmalig hun standaardwaarde (max SOC 100 %, 2400 W, laden en ontladen
  toegestaan). Je bestaande instellingen van sets 1 tot 3 blijven ongewijzigd.
* Plak `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor.

## Eerdere versies

Alle wijzigingen per versie staan in [CHANGELOG.md](CHANGELOG.md).

## Inhoud

| Bestand | Wat |
|---|---|
| `packages/zendure_ems.yaml` | Package voor 1, 2, 3 of 4 sets |
| `packages/zendure_ems_recorder.yaml` | Aanbevolen recorderpakket: houdt snel veranderende sensoren uit de database |
| `packages/zendure_ems_prijsverwachting.yaml` | Optioneel (vanaf 1.23.0): haalt een prijsverwachting op voor de planner |
| `dashboards/dashboard.yaml` | Dashboard voor 1, 2, 3 of 4 sets |
| `Zendure-EMS-handleiding.docx` | Volledige handleiding met alle velden |
| `CHANGELOG.md` | Alle wijzigingen per versie |
| `docs/` | Afbeeldingen bij deze LEESMIJ |

Vul alleen de IP-adressen in van de sets die je hebt: een set zonder IP-adres wordt niet aangestuurd en niet getoond.

## Vereisten

* Home Assistant **2025.1 of nieuwer**.
* Voor de grafieken op het tabblad **Statistieken** (onder meer *Plan over de dag* en *Uurprijzen vandaag en morgen*)
  de HACS-kaart [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card) (vanaf 1.22.0). Installeer hem via HACS of, vanaf Home Assistant 2026.11, via
  *Instellingen → Marketplace*: zoek op *Plotly Graph Card*. Zonder die kaart werkt het package gewoon; alleen die
  grafieken tonen dan *Custom element doesn't exist: plotly-graph*.
* Elke SolarFlow is lokaal bereikbaar. Test dit in je browser: `http://IP-VAN-DE-SET/properties/report`
  moet JSON tonen met `"properties"`. Geef elke set een **vast IP-adres** (DHCP-reservering in je router).
* In de Zendure-app staat **HEMS UIT** op elke set. Met HEMS aan overschrijft de set de opdrachten na ~10 s.
* **Eén** sensor voor het netvermogen in W of kW, met positief = afname en negatief = teruglevering.
  Voorbeelden: HomeWizard P1 `sensor.p1_meter_power`, of een eigen template (zie hieronder).
  **Heb je een HomeWizard P1, gebruik dan bij voorkeur de HACS-integratie
  [HomeWizard Instant](https://github.com/taurgis/homeassistant-homewizard-instant)** (domein `homewizard_instant`).
  Die geeft elke seconde een nieuwe meterwaarde in plaats van elke 5 s, zonder dat het package de P1 zelf hoeft uit te
  lezen. Vul de vermogensensor ervan in als *Netmeter-sensor* (de sensor met het totale
  vermogen, niet die per fase) en laat het *P1 IP-adres* leeg. *Netmeter-bron* toont dan
  *HomeWizard Instant (elke seconde)*. De officiële HomeWizard-integratie kan ernaast blijven draaien.
  Zonder HomeWizard Instant kun je het **IP-adres van de P1** invullen: het package leest hem dan zelf uit
  (zie versie 1.12.2 in [CHANGELOG.md](CHANGELOG.md)).
  Kan het nettovermogen alleen omgekeerd worden gemeten? Zet dan *Netmeter omkeren* aan.
* Voor de prijssturing: een prijssensor met de prijzen als attributen:
  * **Nordpool (HACS)**: attributen `raw_today` / `raw_tomorrow`, elk blok met `start`, `value` en meestal `end`
  * **Zonneplan ONE**: attribuut `forecast` (bv. `sensor.zonneplan_current_electricity_tariff`)
  * **ENTSO-e**: attributen `prices_today` / `prices_tomorrow`

  De officiële *Nord Pool*-integratie van HA heeft die attributen niet en werkt daarom niet direct. Wel werkt een
  **template-sensor** die met de actie `nordpool.get_prices_for_date` dezelfde attributen `raw_today` /
  `raw_tomorrow` opbouwt (elk blok met `start` als ISO-tijd en `value` in €/kWh). `end` mag daarbij ontbreken
  (vanaf 1.15.3): een blok loopt dan tot het volgende begint. Laat je `end` weg, dan blijven de attributen met
  kwartierprijzen onder de recorderlimiet van 16 KB.
  Kwartierprijzen en uurprijzen werken allebei; uurprijzen worden in vier kwartieren gesplitst.

  Heb je geen dynamisch contract maar **vaste prijzen in tijdsblokken**? Dan heb je geen prijssensor nodig: zie
  [Bloktarief](#bloktarief-vaste-prijzen-in-tijdsblokken).
* Optioneel voor de planner: een **zonneverwachting** via de integratie **Forecast.Solar**
  (*Instellingen → Apparaten & diensten → Integratie toevoegen → Forecast.Solar*). De planner gebruikt:
  * `sensor.energy_production_today_remaining`: verwachte opbrengst voor de rest van vandaag (kWh)
  * `sensor.energy_production_tomorrow`: verwachte opbrengst morgen (kWh)

  Bestaan die sensoren bij de eerste start, dan worden ze automatisch ingevuld. Die sensoren geven
  dagtotalen; die gebruikt de zonnecorrectie. Voor de verdeling over de kwartieren haalt de EMS vanaf 1.19.0
  zelf de uurverwachting op met de actie `forecast_solar.get_forecast` (*Zonneverwachting per uur*, zie
  [De planner](#de-planner-per-kwartier), punt 2). Staat die uit of lukt dat niet, dan verdeelt de planner het
  dagtotaal over de kwartieren tussen zonsopkomst en zonsondergang (uit `sun.sun`), met een zonneboog die rond
  het middaguur het hoogst is.

  **Twee of meer panelenvelden** (bv. oost en west) geven aparte sensoren (`..._2`). Maak dan per dag één som-sensor
  met de helper *Combineer de status van verschillende sensoren* (type *Som*), of met deze template, en vul die in:
  ```yaml
  template:
    - sensor:
        - name: "Zon resterend vandaag totaal"
          unit_of_measurement: "kWh"
          state: >-
            {{ states('sensor.energy_production_today_remaining') | float(0)
             + states('sensor.energy_production_today_remaining_2') | float(0) }}
        - name: "Zon morgen totaal"
          unit_of_measurement: "kWh"
          state: >-
            {{ states('sensor.energy_production_tomorrow') | float(0)
             + states('sensor.energy_production_tomorrow_2') | float(0) }}
  ```
  Solcast werkt ook: de verwachting per halfuur (`detailedForecast`) wordt dan automatisch herkend.

### Netsensor maken uit DSMR (afname en teruglevering apart)

Zet dit in `configuration.yaml` (namen aanpassen aan jouw sensoren) en gebruik daarna `sensor.netvermogen`:

```yaml
template:
  - sensor:
      - name: "Netvermogen"
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        state: >-
          {{ ((states('sensor.electricity_meter_power_consumption') | float(0))
            - (states('sensor.electricity_meter_power_production') | float(0))) * 1000 }}
```

Een snelle meter (1 seconde) werkt het best. Een meter die maar elke 10 s bijwerkt, werkt ook, maar reageert trager.

## Installatie

1. Zet in `configuration.yaml` (als dat er nog niet staat):
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. Kopieer uit de map `packages` van de zip naar `config/packages/`:
   * `zendure_ems.yaml`: het package zelf (**verplicht**);
   * `zendure_ems_recorder.yaml`: houdt snel veranderende sensoren uit de database (**aanbevolen**, zie stap 3);
   * `zendure_ems_prijsverwachting.yaml`: alleen als je de prijsverwachting in de planner wilt gebruiken
     (**optioneel**, zie *Prijsverwachting: verder vooruitkijken*).

   Staat daar nog `zendure_ems_2sets.yaml` of `zendure_ems_3sets.yaml` van een oudere versie, verwijder die dan.
3. **Aanbevolen:** houd de grote rapport-sensoren en de regelaar uit de database (die veranderen elke 5 s).
   **Makkelijkst (vanaf 1.21.6):** kopieer ook `zendure_ems_recorder.yaml` naar `config/packages/`. Home Assistant
   voegt de lijsten daarin samen met een eigen `recorder:`-blok in `configuration.yaml`; zet in dat pakket geen losse
   sleutels zoals `purge_keep_days`. Het pakket sluit ook `sensor.zendure_ems_hartslag` en de laad- en
   ontlaadvermogens per set uit. Liever zelf? Voeg dan in `configuration.yaml` toe (of vul je bestaande
   `recorder:`-blok aan):
   ```yaml
   recorder:
     exclude:
       event_types:
         - zendure_ems_regelaar
       entity_globs:
         - sensor.zendure_set*_rapport
         - sensor.zendure_ems_weergave_*
         - sensor.zendure_set*_laadvermogen
         - sensor.zendure_set*_ontlaadvermogen
       entities:
         - automation.zendure_ems_regeling
         - sensor.zendure_ems_regelaar
         - sensor.zendure_ems_planning
         - sensor.zendure_ems_netmeting
         - sensor.zendure_ems_p1_vermogen
         - sensor.zendure_ems_netvermogen
         - sensor.zendure_ems_huisverbruik
         - sensor.zendure_ems_hartslag
         - sensor.zendure_ems_planner_met_verwachting
   ```
   Dat is dezelfde lijst als in `zendure_ems_recorder.yaml`.
   (Het event `zendure_ems_regelaar` en `automation.zendure_ems_regeling` veranderen bij elke regelstap, tot elke
   seconde; sinds 1.15.4 in deze lijst. Het dashboard heeft van de automatisering alleen de aan/uit-stand nodig.
   Gebruik je HomeWizard Instant én de officiële HomeWizard-integratie, dan kun je ook de vermogensensoren van
   HomeWizard Instant (totaal en per fase) hier toevoegen: die veranderen elke seconde, en de officiële integratie
   bewaart hetzelfde vermogen al elke 5 s. Het package gebruikt de waarde live en heeft geen geschiedenis nodig.
   `sensor.zendure_ems_netmeting` is een kopie van je P1-meter die elke seconde verandert; de P1-meter zelf wordt al
   bewaard. `sensor.zendure_ems_p1_vermogen` is de P1 die het package zelf elke seconde uitleest
   (alleen als je het IP-adres van de P1 invult). `sensor.zendure_ems_netvermogen` en `sensor.zendure_ems_huisverbruik`
   veranderen met een snelle meter ook elke seconde; de grafieken gebruiken sinds 1.12.3 de rustige kopieën
   `sensor.zendure_ems_grafiek_net` en `_huis` (elke 5 s), die wel bewaard blijven. `sensor.zendure_ems_planning` heeft de hele kwartierplanning als attribuut. Vanaf 1.8.2 staat die niet meer
   in `sensor.zendure_ems_stroomprijs`; die blijft bewaard voor de grafieken op het tabblad Statistieken.
   Had je `sensor.zendure_ems_stroomprijs` in de exclude staan, vervang hem dan door `sensor.zendure_ems_planning`.)
4. Controleer de configuratie (*Ontwikkelaarshulpmiddelen → YAML → Configuratie controleren*) en **herstart** Home Assistant.
5. Na de herstart zet het package alle instellingen eenmalig op hun standaardwaarde. De modus staat dan op **Niet aansturen**.
   Vanaf 1.25.0 zoekt de EMS daarna zelf je netmeter, prijssensor en zonneverwachting (zie stap 8).
6. Installeer de kaart **Plotly Graph Card** (HACS of *Instellingen → Marketplace*, zoek op *Plotly Graph Card*) voor
   de grafieken op het tabblad Statistieken. Ververs daarna de browser.
7. Dashboard: *Instellingen → Dashboards → Dashboard toevoegen → Nieuw dashboard*. Open het, kies het potlood →
   ⋮ → *Raw-configuratie-editor* en plak de inhoud van `dashboard.yaml`.
8. **Vanaf 1.25.0, de snelle weg:** vul op het tabblad **Instellingen → Aansluiting** alleen het IP-adres van elke set
   in. Kijk dan bovenaan het **Overzicht** in het blok **Installatie**: tik op **Voorstellen overnemen** of meteen op
   **Aanbevolen instellingen toepassen**. Zie
   [Installatiecheck en aanbevolen instellingen](#installatiecheck-en-aanbevolen-instellingen). Wordt iets niet
   gevonden, of wil je het zelf doen, vul dan op het tabblad **Instellingen** van het dashboard in:
   * het IP-adres van elke set
   * de netmeter-sensor, bijvoorbeeld `sensor.p1_meter_power`
   * de prijssensor (optioneel), of bij *Prijsbron* **Bloktarief** met je blokken
   * de capaciteit per accupack (AB3000 = 2,88 kWh; het aantal packs leest het package zelf uit). Vanaf 1.21.5
     herkent het package de capaciteit meestal zelf uit het packtype; dit veld is dan alleen een terugval
   * optioneel: de zonneverwachting voor vandaag en morgen, en een zonneproductie-sensor

Tot de IP-adressen zijn ingevuld, meldt het logboek dat de rapporten niet opgehaald kunnen worden. Dat is normaal.

## Bijwerken naar een nieuwe versie

1. Vervang in `config/packages/` de bestanden uit de nieuwe zip: `zendure_ems.yaml` altijd, en
   `zendure_ems_recorder.yaml` en `zendure_ems_prijsverwachting.yaml` als je die gebruikt (ook daar komen soms regels
   bij, zoals in 1.23.0 de proefplanner in het recorderpakket). Houd dezelfde bestandsnamen.
2. Controleer de configuratie en herstart Home Assistant. Nieuwe velden krijgen eenmalig hun standaardwaarde; je
   eigen instellingen blijven staan. Een melding zegt wat er nieuw is.
3. Plak `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor en ververs de browser (Ctrl+F5; in de
   Companion-app: frontend-cache resetten). Eigen wijzigingen in dit dashboard worden daarbij overschreven: zet eigen
   kaarten op een ander dashboard.
4. Bovenaan *Instellingen* staan de versies van dashboard en package. Zijn ze verschillend, dan is een van de twee
   niet bijgewerkt.

Wat er per versie verandert, en of je zelf iets moet doen, staat in [CHANGELOG.md](CHANGELOG.md).

## Installatiecheck en aanbevolen instellingen

Vanaf 1.25.0. De EMS controleert wat er voor een werkende installatie nodig is, zoekt wat er ontbreekt zelf op, en
stelt het voor. Overnemen doe je zelf, met een knop.

**Waar:** bij een nieuwe installatie bovenaan het *Overzicht* (blok **Installatie**, zolang *Installatie voltooid*
uit staat), en altijd op *Instellingen* in de eerste groep **Installatiecheck**. De sensor is
`sensor.zendure_ems_installatie`: *In orde* of *N punten open*, met de attributen `punten` en `voorstellen`. Hij
rekent bij het starten, elke 5 minuten en zodra je een veld wijzigt.

**Wat er gecontroleerd wordt:**

| Onderdeel | In orde als | Voorstel uit |
|---|---|---|
| **Sets** | Elke set met een IP-adres antwoordt | Geen: het IP-adres vul je zelf in (Zendure-app → apparaat → netwerk). Een set die niet antwoordt, wordt genoemd |
| **Netmeter** | De *Netmeter-sensor* geeft een getal, of de P1 wordt via zijn IP-adres gelezen | HomeWizard Instant, dan de officiële HomeWizard-integratie, dan een andere `*p1*_power`-sensor. Sensoren per fase worden overgeslagen |
| **Prijzen** | De *Prijssensor* heeft prijzen (`raw_today`, `forecast` of `prices_today`); bij *Bloktarief*: er zijn blokken ingevuld | Nordpool of een eigen template met `raw_today`, dan Zonneplan ONE, dan ENTSO-e |
| **Zonneverwachting** (aanbevolen) | Beide velden verwijzen naar een bestaande sensor | Forecast.Solar, Open-Meteo Solar Forecast, Solcast |
| **Prijsverwachting** (alleen als hij aan staat) | Het veld verwijst naar een bestaande sensor | `sensor.epex_prijsverwachting`, dan EPEX Spot |
| **Werkdag-sensor** (alleen bij *Bloktarief* met feestdagen) | Het veld verwijst naar een bestaande sensor | `binary_sensor.workday_sensor`, dan Workday |
| **EV-lader** (optioneel) | Ingevuld | Geen: alleen ter informatie |
| **Accucapaciteit** (vanaf 1.26.0, alleen bij packtype 70) | Minstens 5 kWh per pack herkend, of *Accucapaciteit* zelf ingevuld | Geen: waarschuwing *Controleer Accucapaciteit* |
| **Veiligheidsbewaking** (vanaf 1.26.0, alleen als hij aan staat) | Volgorde van de accupacks ingevuld, type set bekend (of stroomgrens zelf ingevuld), elke herstelgrens onder zijn alarmgrens | Geen: waarschuwing met wat er niet klopt |

Symbolen: ✅ in orde, 💡 gevonden en voorgesteld, ❌ ontbreekt en niets gevonden, ⚪ optioneel, ⚠️ waarschuwing (vanaf
1.26.0; telt niet als open punt, de status zegt dan bijvoorbeeld *In orde (1 waarschuwing)*). Een veld dat werkt,
krijgt nooit een voorstel. Zijn er meer kandidaten, dan staan de volgende erbij als *ook gevonden*: klopt het voorstel
niet, vul dan zelf een andere in.

**Voorstellen overnemen** (`script.zendure_ems_voorstellen_overnemen`) vult alleen de voorgestelde velden in.

**Aanbevolen instellingen toepassen** (op het Overzicht) of **Terugzetten naar aanbevolen** (op Instellingen)
starten `script.zendure_ems_aanbevolen_instellen`. Na een bevestiging doet het in deze volgorde:

1. Je huidige instellingen (modus, profielwaarden zoals slim laden, drempels, minimale winst, slijtage en
   afschalen) bewaren als profiel **Vorige instellingen (voor aanbevolen)**. Terug kan altijd: kies dat profiel bij
   *Profiel activeren*.
2. De voorstellen overnemen.
3. Het aanbevolen profiel activeren: **Dynamisch NOM** als er een bruikbare prijssensor is, anders (*Bloktarief* of
   geen prijzen) **Nul op de meter**.
4. Het verbruiksprofiel opbouwen uit 28 dagen historie (*startprofiel*), maar alleen als er nog minder dan 48
   kwartieren geleerd zijn. Een geleerd profiel blijft staan.
5. *Seizoen* op **Automatisch**.
6. **Veilig starten:** de modus op **Nul op de meter**, ook na *Dynamisch NOM* (dat zet anders *Prijsgestuurd*).
   De planner rekent wel al, maar laadt nog niet van het net.
7. *Installatie voltooid* aan; het blok op het Overzicht verdwijnt. Een melding zegt wat er is gezet.

**Daarna:** kijk een dag of het netvermogen rond 0 W blijft. Gaat dat goed en heb je een dynamisch contract, kies dan
op het Overzicht de modus **Prijsgestuurd**: de planner laadt dan ook van het net bij lage prijzen.

**Bestaande installaties** gelden na de update naar 1.25.0 als voltooid: het blok verschijnt niet op het Overzicht
en er verandert niets. De checklist staat wel bij *Instellingen → Installatiecheck*. Wil je het blok weer zien, zet
dan *Installatie voltooid* uit.

## Zonnepanelen: op de set, op een eigen omvormer of allebei

Vanaf 1.25.8 beschreven. Zonnepanelen kunnen op twee manieren aangesloten zijn, en veel installaties hebben allebei:

* **Op de zonne-ingangen van een set** (PV-ingangen of MPPT), bijvoorbeeld bij een SolarFlow 2400 Pro, 800 Pro of
  Hyper 2000. De set meldt die opbrengst zelf in zijn rapport (`solarInputPower`); de stroom gaat in de set naar de
  accu of naar het huis.
* **Op een eigen omvormer**, bijvoorbeeld SolarEdge, Enphase, GoodWe of Growatt. Die levert op het huisnet; de EMS
  ziet de opbrengst alleen als je de vermogenssensor van die omvormer invult.

### Wat je waar invult

| Situatie | *Zonneproductie-sensor* | *Zonneverwachting vandaag / morgen* | Forecast.Solar |
|---|---|---|---|
| **A. Alleen panelen op de set(s)** | Leeg laten: de EMS telt de zonne-ingangen van alle sets zelf | De Forecast.Solar-sensoren van die panelen, of een som-sensor bij twee velden | Eén koppeling per panelenveld op de set |
| **B. Alleen een eigen omvormer** | De vermogenssensor van de omvormer, bijvoorbeeld `sensor.solaredge_current_power` | De Forecast.Solar-sensoren, of een som-sensor | Eén koppeling per panelenveld op het dak |
| **C. Allebei** | Alleen de sensor van de **eigen omvormer**. Nooit een sensor die de panelen op de set al meetelt (zoals een zelfgemaakte totaal-sensor van alle panelen): die telt ze dubbel | Een som-sensor van **alle** koppelingen: dak plus de panelen op de set | Een koppeling voor het dak en een voor de panelen op de set; let op de grens van twee (hieronder) |
| **D. Eigen omvormer zonder sensor** | Leeg; zet *Zonneverwachting meetellen voor* op ongeveer 30 % | Zoals bij B | Zoals bij B |

De som-sensor maak je zoals beschreven bij [Vereisten](#vereisten) (*Twee of meer panelenvelden*).

### Wat de EMS zelf doet

* **Regeling (nul op de meter):** stuurt op de netmeter. Zon van welke panelen ook zie je daar als minder afname of
  als teruglevering; daarvoor hoef je niets in te vullen.
* **Zonneproductie nu** (`sensor.zendure_ems_zonneproductie`) = de *Zonneproductie-sensor* plus `solarInputPower` van
  alle sets. Daarmee rekent de EMS het huisverbruik uit (*netmeter − accu + zonneproductie*); het verbruiksprofiel
  leert van dat huisverbruik.
* **Zonnecorrectie:** vergelijkt elke avond de gemeten opbrengst (dezelfde zonneproductie) met de verwachting uit
  *Zonneverwachting vandaag*. Die verwachting moet dus dezelfde panelen bevatten als de meting. Ontbreken de panelen
  op de set in de verwachting, dan leert de correctie een te hoge factor; ontbreken ze in de meting, een te lage.
* **Afschalen bij negatieve prijs:** werkt alleen op de omvormer, limiter of het script bij *Zonnepanelen afschalen*.
  Panelen op de zonne-ingangen van een set vallen daar niet onder.

### Forecast.Solar en de grens van twee koppelingen

Maak in Forecast.Solar per panelenveld een eigen koppeling: elk veld met een andere richting of helling, en de
panelen op een set als eigen veld. Elke koppeling geeft eigen sensoren (de tweede met `_2`).

* **Zonneverwachting per uur** (standaard aan) haalt de uurverwachting op van **hoogstens twee**
  Forecast.Solar-koppelingen en telt die op. Werkt dat, dan rekent de planner alleen met die twee; *Zonneverwachting
  vandaag* en *morgen* gebruikt hij dan alleen voor de zonnecorrectie en als terugval.
* **Drie of meer velden:** voeg velden met ongeveer dezelfde richting en helling samen tot één koppeling (tel de kWp
  op), zodat je op twee uitkomt. Lukt dat niet, zet dan *Zonneverwachting per uur* uit: de planner verdeelt dan het
  dagtotaal van je som-sensoren over een zonneboog, en alle velden tellen mee.
* Welke verdeling de planner gebruikt, zie je bij *Zonbron van de planner* (attribuut `zonbron` van
  `sensor.zendure_ems_prijsactie`). Met twee koppelingen staat daar *Forecast.Solar per uur (2 koppelingen)*.

### Zonneverwachting per kwartier uit een eigen sensor

Vanaf 1.26.0. Heb je zelf een sensor die de zonneverwachting per kwartier geeft, bijvoorbeeld een combinatie van
Forecast.Solar, Open-Meteo en Solcast, dan kan de planner die gebruiken in plaats van Forecast.Solar. Vul de sensor in
bij *Planner (zon en verbruik)* → *Per kwartier uit eigen sensor* (zichtbaar als *Zonneverwachting per uur* aan staat).

* De sensor heeft een attribuut `kwartieren`: `{"<begin van het kwartier in epoch-seconden>": kWh}`, hetzelfde formaat
  als `sensor.zendure_ems_zon_per_kwartier`. De toestand is de verwachting voor de rest van vandaag (kWh), een
  attribuut `morgen_kwh` mag erbij.
* *Zonbron van de planner* toont dan *Extern: sensor.…*.
* Een eigen bron is meestal al gecorrigeerd. De geleerde zonnecorrectie van de EMS (die op Forecast.Solar is geleerd)
  komt er dan niet bovenop; alleen *Zonneverwachting meetellen voor* telt nog. Zet die op 100 % als je bron al zelf
  bijstuurt.
* Leeg laten = Forecast.Solar, zoals altijd.

### Controleren

* Vergelijk rond het middaguur *Zonneproductie* op het dashboard met de Zendure-app plus de app van je omvormer. Is
  de EMS-waarde ongeveer het dubbele van de panelen op de set, dan telt de *Zonneproductie-sensor* die panelen ook
  mee: vul de sensor van alleen de omvormer in.
* Vergelijk de som van je verwachting-sensoren met de verwachting per koppeling in Forecast.Solar: alle velden moeten
  erin zitten.
* Panelen bijgeplaatst, een set met panelen toegevoegd of velden veranderd? Druk op *Zonnecorrectie opnieuw leren*.

### Voorbeeld: SolarFlow 2400 Pro met panelen en SolarEdge op het dak

| Veld | Waarde |
|---|---|
| Sets | Set 1: SolarFlow 2400 Pro met 4 panelen (1,8 kWp, west) op de zonne-ingangen; set 2: SolarFlow 2400 AC |
| Forecast.Solar | Koppeling 1: dak, 5,2 kWp, zuid (SolarEdge). Koppeling 2: panelen op de Pro, 1,8 kWp, west |
| *Zonneproductie-sensor* | `sensor.solaredge_current_power` (alleen het dak) |
| *Zonneverwachting vandaag / morgen* | `sensor.zon_resterend_vandaag_totaal` / `sensor.zon_morgen_totaal` (som van beide koppelingen) |
| *Zonneverwachting per uur* | Aan (twee koppelingen: beide tellen mee) |
| *Zonneverwachting meetellen voor* | 80 % |
| *Zonnepanelen afschalen* | De exportlimiet van de SolarEdge (alleen het dak wordt afgeschaald) |

Zou je bij *Zonneproductie-sensor* een totaal-sensor van alle panelen invullen, dan tellen de panelen op de Pro
dubbel: het huisverbruik lijkt overdag te hoog en de zonnecorrectie leert een te hoge factor.

## Modi

| Modus | Wat er gebeurt |
|---|---|
| **Niet aansturen** | Het package stuurt niets. Bij het kiezen van deze modus krijgen alle sets eenmalig 0 W. Wil je de EMS laten meerekenen zonder te sturen, gebruik dan de [schaduwmodus](#schaduwmodus-niets-aansturen). |
| **Uit (stand-by)** | Alle sets op 0 W. |
| **Nul op de meter** | De sets laden van zonne-overschot en ontladen voor eigen verbruik, zodat het net rond 0 W blijft. |
| **Prijsgestuurd** | Als nul op de meter, maar met prijsacties (zie hieronder). |
| **Alleen slim opladen** | Nul op de meter zonder ontladen: alleen zonne-overschot laden. |
| **Alleen slim ontladen** | Nul op de meter zonder laden: alleen ontladen voor eigen verbruik. |
| **Laden / Ontladen (vol vermogen)** | Alle sets laden van of ontladen naar het net op hun eigen *Max laden* / *Max ontladen*. Met één keuze: profiel *Snel laden* of *Snel ontladen*. |

Per set kun je ook een **eigen modus** kiezen (*Alleen slim opladen*, *Alleen slim ontladen* of, vanaf 1.21.7,
*Laden (vol vermogen)*, op de setkaart); *Volgt EMS-modus* = de set doet wat de modus hierboven zegt. Zie versie
1.13.0 in [CHANGELOG.md](CHANGELOG.md) en [Eén set laden met vol vermogen](#eén-set-laden-met-vol-vermogen).

### Eén set laden met vol vermogen

Wil je één set van het net vol laden, terwijl de andere sets gewoon doorgaan? Kies dan bij die set de **eigen modus
*Laden (vol vermogen)*** (vanaf 1.21.7).

| | Wat er gebeurt |
|---|---|
| **Deze set** | Laadt van het net op zijn *Max laadvermogen*, tot zijn *Max SOC*. Ontlaadt niet. Doet ook mee in *Uit (stand-by)*; alleen in *Niet aansturen* gebeurt er niets, want dan regelt de EMS niet. |
| **De andere sets** | Volgen de EMS-modus. Bij nul op de meter dekken ze alleen het huis: wat deze set uit het net haalt, telt voor hen niet mee. Zo laadt de ene accu niet uit de andere. |
| **Hoofdzekering en *Systeem max laden*** | Gelden ook voor deze set. Met *Max netafname* ingevuld laadt hij hooguit wat er naast het huis nog past; zonder verse netmeting wacht hij dan. |
| **Vol** | Staat de set 2 minuten op zijn *Max SOC*, dan zet de automatisering *set na laden met vol vermogen terug naar Volgt EMS-modus* alleen deze set terug op *Volgt EMS-modus*, met een melding. |

* **Minder vermogen?** Verlaag tijdelijk *Max laadvermogen* bij *Grenzen set N*.
* **Niet tot 100 %?** Zet *Max SOC* van die set tijdelijk lager; hij stopt daar en springt dan terug.
* **Eerder stoppen?** Kies zelf weer *Volgt EMS-modus*.
* *Laden toegestaan* moet aan staan; staat die uit, dan laadt de set niet.
* De planner rekent zolang niet met deze set (hij laadt toch al). Wil je **alle** sets vol laden, gebruik dan de modus
  *Laden (vol vermogen)* of het profiel *Snel laden*.

### Minimale laadstand bewaken

Vanaf 1.23.2. De EMS schrijft *Min SOC* van elke set naar de set zelf; de set stopt daar met ontladen. Maar in rust
verbruikt een set zelf ook een beetje, en de firmware laadt dan **niet** zelf bij. Een set kan zo langzaam onder zijn
minimum zakken. De EMS bewaakt dat:

| | Wat er gebeurt |
|---|---|
| **Wanneer** | De set staat **2 % of meer** onder *Min SOC* (zonder *Reserve*) en blijft daar **10 minuten**. Eén procent eronder (afronding rond de grens, bijvoorbeeld 9 en 10 % om en om) start niets, zodat de set niet steeds aan en uit schakelt. |
| **Hoe** | Van het net laden met ongeveer **300 W** (hooguit *Max laadvermogen*), binnen *Max netafname* en *Systeem max laden*. |
| **Tot** | **1 % boven** *Min SOC*. Daarna weer gewoon. |
| **Modus** | Altijd, ook in *Uit (stand-by)* en bij een set op *Alleen slim ontladen*: het is een beveiliging. Alleen in *Niet aansturen* gebeurt niets, want dan regelt de EMS niet. In de schaduwmodus wordt het alleen getoond. |
| **De andere sets** | Dekken zolang alleen het huis: wat deze set uit het net haalt, telt voor hen niet mee. |

De status zegt dan bijvoorbeeld *Set 2 onder minimale laadstand: bijladen · In rust*. De regelaar
(`sensor.zendure_ems_regelaar`) heeft de attributen `onder_min_sinds` (sinds wanneer een set 2 % te laag staat) en
`bijladen_min_soc` (welke sets nu bijladen).

### Schaduwmodus (niets aansturen)

Vanaf 1.23.2. Schakelaar *Schaduwmodus (niets aansturen)* onder *Modus* op het Overzicht
(`input_boolean.zendure_ems_schaduw`). Hij werkt naast elke modus: kies bijvoorbeeld *Prijsgestuurd* en zet de
schaduwmodus aan.

* **Wat de EMS dan doet:** alles uitrekenen zoals altijd: het plan, de prijsactie, de status en het vermogen per set.
  Op het Overzicht staat wat hij nu zou sturen, en de status begint met *Schaduw:*. De grafieken en *Gepland tegenover
  werkelijk* vergelijken het plan met wat de sets echt doen.
* **Wat hij niet doet:** niets naar de sets schrijven. Geen vermogen, geen *Min/Max SOC*, geen kalibratie, geen standby,
  geen smartMode, en bij het stoppen van Home Assistant of bij *Niet aansturen* ook geen 0 W. Aan- of uitzetten
  verandert zelf ook niets aan de sets.
* **Nul op de meter is een schatting.** Normaal past de regeling het vermogen stap voor stap aan op wat de meter na
  elke stap doet. In de schaduwmodus volgen de sets niet, dus rekent hij elke keer opnieuw vanaf het gemeten vermogen
  van de sets: *wat zou de meter op 0 W brengen?* De keuze wanneer er geladen of ontladen wordt, klopt wel volledig.
* **Gebruik:** een nieuwe versie of instelling veilig meekijken, of de EMS vergelijken met de Zendure-app of een ander
  systeem dat de sets aanstuurt.
* **Weer aansturen:** zet de schakelaar uit. De regeling pakt het binnen enkele seconden op.

### Waarom dit plan

Vanaf 1.24.0 staat op het *Overzicht*, in de groep *Planner (per kwartier)* direct onder de huidige actie, een uitleg
van het plan in gewone taal (klap de groep open als je hem niet ziet), ook als attribuut
`uitleg` van `sensor.zendure_ems_prijsactie`. Bijvoorbeeld:

> Nu: Nul op de meter. Laden van het net: 8.0 kWh tussen ma 05:45 en ma 07:00, gemiddeld 0.1 €/kWh. De accu levert
> 7.3 kWh aan het huis, gemiddeld bij 0.301 €/kWh; de duurste momenten: ma 16:00, ma 16:15, ma 16:30. Na 85 %
> rendement kost geladen stroom 0.118 €/kWh; dat scheelt 0.184 €/kWh met de prijs waarop de accu levert. 2.6 kWh komt
> van het net omdat de accu dan leeg is.

Laadt hij niet van het net, dan staat er waarom. Vanaf 1.24.1 noemt hij het beste moment om te laden met een later,
duurder moment om te gebruiken, en de drempel die de planner hanteert (*laadprijs ÷ rendement + slijtage + minimale
winst*), bijvoorbeeld: *Geen netladen: het beste is laden vr 02:45 voor 0.291 en gebruiken za 15:45 voor 0.389 €/kWh.
Met 84 % rendement, 0.01 slijtage en 0.035 minimale winst moet het duurste moment minstens 0.391 €/kWh zijn: het
verschil is te klein.* Is de accu vol, dan staat dat er. Komen er prijzen uit de
prijsverwachting in het plan, dan staat erbij vanaf wanneer. De uitleg wordt bij elke planning (elke 5 minuten)
opnieuw gemaakt.

### Andere sturing herkennen

Vanaf 1.24.0. Twee dingen die dezelfde set aansturen, werken elkaar tegen: de EMS zet een vermogen, iets anders zet
een ander, en de set springt heen en weer. De EMS let daarom op wat de set meldt.

| | Wat er gebeurt |
|---|---|
| **Herkennen** | Elke set meldt zijn ingestelde laad- of ontlaadlimiet. Die moet gelijk zijn (binnen 50 W) aan een waarde die de EMS er de laatste 30 seconden naartoe schreef (of aan een van zijn laatste 3 opdrachten; de melding van de set loopt een paar seconden achter). Zo niet, dan telt dat als een *vreemde wijziging*, hooguit één per 15 seconden. |
| **Melden** | Bij **3 vreemde wijzigingen in 10 minuten** geeft de automatisering *andere sturing op een set melden* een melding met welke set het is. Zodra er 10 minuten geen meer bij komen, verdwijnt de melding. |
| **Wat de EMS doet** | Hij zet zijn eigen waarde terug, zoals altijd. De melding is er om je te laten weten dat er iets dubbel stuurt. |
| **Niet** | In de schaduwmodus (dan stuurt iets anders juist wel) en bij *Niet aansturen*. |

Mogelijke oorzaken: een eigen modus of tijdschema in de Zendure-app, een andere integratie (bijvoorbeeld de
Zendure-integratie met een eigen regeling), een automatisering die de set een vermogen geeft, of een set die de
opdrachten van de EMS niet aanneemt. De attributen `vreemde_wijzigingen`, `andere_sturing` en `laatst_geschreven` van
`sensor.zendure_ems_regelaar` laten zien wat er gebeurde.

### Bloktarief (vaste prijzen in tijdsblokken)

Sommige leveranciers hebben een vast contract met een goedkoop en een duur tarief in vaste blokken. Een voorbeeld
is Eneco *VoordeelMomenten*: dal van 10:00 tot 17:00 en van 22:00 tot 05:00, de rest normaal. Kies daarvoor op
**Instellingen → Aansluiting** bij *Prijsbron* **Bloktarief**.

| Veld | Voorbeeld | Betekenis |
|---|---|---|
| **Bloktarief** | `05:00=0,35; 10:00=0,27; 17:00=0,35; 22:00=0,27` | Per blok begintijd=prijs, gescheiden door `;`. De prijs is wat je per kWh betaalt, inclusief belastingen. Komma of punt; 2 of meer telt als cent (`27` = 0,27). |
| **Bloktarief weekend** | `00:00=0,27` | Eigen blokken voor zaterdag en zondag, hier de hele dag dal. Leeg = zoals werkdagen. |
| **Bloktarief nu** | *Nu 0.27 €/kWh tot 17:00, daarna 0.35 €/kWh* | Controle: het blok van nu en het volgende. Bij een tikfout: *Geen geldige blokken ingevuld*. |

* Een blok loopt tot de volgende begintijd. Het laatste blok van de dag (bij Eneco 22:00) loopt door tot het eerste
  blok van de volgende dag (05:00). De volgorde waarin je ze typt maakt niet uit.
* De planner werkt er precies zo mee als met dynamische prijzen. Hij kent de prijzen van morgen meteen en kijkt
  vooruit tot het eind van morgen (hooguit 36 uur). Op de *Dagplanning* staat dan *Plan tot morgen 24:00*.
* **Wat de accu doet**: hij ontlaadt voor het huis, zoals bij nul op de meter. Met *Slim ontladen* aan (bijvoorbeeld
  profiel *Dynamisch NOM (Duur)*) houdt hij in het dal de lading vast als die anders niet tot het eind van de
  volgende piek reikt. Je gebruikt dan in het dal stroom van het net en de accu in de piek (*minimale winst bij
  vasthouden*). Is er genoeg lading, dan hoeft dat niet. Laden van het net in het dal gebeurt alleen als het loont: *dalprijs ÷ rendement + slijtage + minimale winst* moet onder de piekprijs
  liggen. Bij 0,27 en 0,35 €/kWh met 85 % rendement is dat 0,318 + slijtage + minimale winst. Met de winterwaarden
  van het [seizoen](#seizoen-winter-en-zomer) (0,02 + 0,01) loont het net, met de zomerwaarden (0,05 + 0,03) niet.
  Op een zonnige dag vult de zon de accu toch al.
* **Teruglevering**: zolang je saldeert, is de terugleverprijs gelijk aan de blokprijs. Daarna (*Salderen* op
  *Uit* of *Automatisch* vanaf 2027) is hij bij Bloktarief de **vaste vergoeding** op de kaart *Teruglevering*,
  bijvoorbeeld 0,06 €/kWh, of negatief bij terugleverkosten.
* Wisselen van contract? Zet *Prijsbron* terug op *Prijssensor*; de ingevulde blokken blijven bewaard.

#### Bloktarief: alleen laden met zon, accu bewaren voor de piek

Wil je de accu **nooit van het net laden**, maar wel de lading **bewaren voor de dure blokken** (bij Eneco 17:00–22:00
en 05:00–10:00)? In de modus *Nul op de meter* ontlaadt de accu ook in het dal zodra het huis stroom vraagt. In de
winter is hij dan vaak al leeg als om 17:00 de piek begint (op de *Dagplanning*: *Laagste SOC* = je min SOC om
17:00 of 18:00, en daarna *Huis van het net*). Zo stel je het in:

1. Kies het profiel **Dynamisch NOM (Duur)** (modus *Prijsgestuurd*, *Slim ontladen* aan).
2. Zet daarna **Slim laden uit** (*Prijssturing*). Het profiel zet die aan; uit = nooit laden van het net.
3. Laat *Laden van het net onder* op uit staan (−0,5, de standaard).

| | Wat de accu doet |
|---|---|
| Zonne-overschot | Gaat de accu in, zoals altijd. |
| Dal (10:00–17:00, 22:00–05:00) | Houdt de lading vast als die anders niet tot het eind van de volgende piek reikt; het huis gebruikt dan stroom van het net tegen de dalprijs. Is er lading genoeg, dan levert hij gewoon. |
| Piek (17:00–22:00, 05:00–10:00) | Levert aan het huis. |
| Laden van het net | Nooit. |

* Het is geen vaste klok (*laden tot 17:00, daarna ontladen*), maar met vaste blokken komt het daarop neer. Vasthouden
  gebeurt alleen als *dalprijs + minimale winst bij vasthouden* ≤ piekprijs: bij 0,27 en 0,35 €/kWh is het verschil
  0,08, ruim boven de standaard 0,02.
* Kies je later opnieuw een profiel, dan zet dat *Slim laden* weer aan. Zet hem daarna opnieuw uit, of bewaar deze
  instelling met *Opslaan als mijn profiel* als *Mijn profiel 1*; dat verschilt van *Dynamisch NOM (Duur)* (Slim laden
  uit), dus *Actief profiel* toont het goed (zie [Mijn profiel 1 en 2 met het seizoen](#mijn-profiel-1-en-2-met-het-seizoen)).
* In de winter is er weinig zon: de accu laadt dan maar een beetje en de besparing is klein. Op een zonnige dag vult de
  zon de accu overdag en gaat de lading de avondpiek in.

#### Feestdagen als weekend (vanaf 1.19.0)

Zonder deze instelling is een feestdag op een werkdag (bijvoorbeeld eerste kerstdag op een vrijdag) voor de planner
een gewone werkdag: hij rekent met de werkdagblokken. Rekent je leverancier op feestdagen het weekendtarief (vraag dat
na, dat verschilt per contract), zet dan deze instelling aan. De EMS gebruikt daarvoor de integratie **Workday** van
Home Assistant, die weet welke dagen in Nederland feestdagen zijn.

**Instellen, stap voor stap**

1. **Weekendregel invullen.** Vul op **Instellingen → Aansluiting** het veld *Bloktarief weekend* in, bijvoorbeeld
   `00:00=0,27`. Een feestdag krijgt precies deze regel. Is het veld leeg, dan gelden in het weekend en op feestdagen
   de werkdagblokken en heeft deze instelling geen effect.
2. **Workday-integratie toevoegen.** Ga naar *Instellingen → Apparaten & diensten → Integratie toevoegen*, zoek
   **Workday** en kies:
   * *Land*: **Nederland** (NL);
   * *Werkdagen*: maandag tot en met vrijdag;
   * *Uitsluiten*: zaterdag, zondag en **Feestdagen** (standaard al zo).

   Home Assistant maakt dan een binary_sensor, meestal `binary_sensor.workday_sensor`. Die staat *Aan* op een werkdag
   en *Uit* in het weekend en op een feestdag. Wil je een dag extra vrij of juist niet, dan kun je dat in de opties van
   Workday aanpassen (*Feestdagen toevoegen* / *verwijderen*).
3. **Koppelen aan de EMS.** Zet op **Instellingen → Aansluiting** (zichtbaar zodra *Prijsbron* op *Bloktarief* staat)
   **Feestdagen als weekend (Workday-integratie)** aan. Er verschijnt het veld **Werkdag-sensor**: vul daar de
   binary_sensor uit stap 2 in, bijvoorbeeld `binary_sensor.workday_sensor`.
4. **Controleren.** De regel *Werkdag of vrij* (`sensor.zendure_ems_werkdagen`) toont *Vandaag werkdag* of
   *Vandaag vrij* (*Uit* zolang de schakelaar uit staat). In het attribuut `vrij` staan gisteren, vandaag en morgen, bijvoorbeeld
   `{'2026-12-24': false, '2026-12-25': true}`. Staat er *Onbekend*, controleer dan de naam van de binary_sensor.

**Hoe het werkt**

* Elk uur (en bij de start of na een wijziging) vraagt `sensor.zendure_ems_werkdagen` met de actie
  `workday.check_date` aan Workday of gisteren, vandaag en morgen werkdagen zijn. Gisteren is nodig omdat het laatste
  blok van een dag doorloopt tot het eerste blok van de volgende dag.
* Een dag die Workday *vrij* noemt, gebruikt de regel *Bloktarief weekend*, net als een zaterdag of zondag.
* Is de informatie ouder dan 26 uur (bijvoorbeeld omdat Workday is verwijderd), dan negeert de planner haar en gelden
  weer de gewone regels: werkdagblokken op maandag tot en met vrijdag.
* Uitzetten kan altijd: met de schakelaar uit rekent de planner weer zoals vóór 1.19.0.
* Dit geldt alleen voor de prijsbron *Bloktarief*. Bij een dynamische prijssensor staat de feestdag al in de prijzen.

### Prijsacties (modus Prijsgestuurd)

Het package kiest elke minuut één actie, in deze volgorde:

1. **Verkopen aan het net**: als de prijs ≥ *Verkopen aan het net boven* (1,00 = uit). Alle sets op vol vermogen ontladen.
2. **Laden van het net**:
   * bij een negatieve prijs (schakelaar *Laden bij negatieve prijs*), of
   * als de prijs ≤ *Laden van het net onder* (‑0,50 = uit), of
   * in een kwartier dat de **planner** heeft gekozen (schakelaar *Slim laden*, zie hieronder), ook om terug
     te kopen na een verkoop (vanaf 1.18.0, bij *Verkopen plannen*).
3. **Accu vasthouden** (niet ontladen, wel zonne-overschot laden):
   * als de prijs < *Alleen ontladen boven* (‑0,50 = altijd ontladen), of
   * in een kwartier waarin de planner de energie bewaart voor een duurder kwartier (*Slim laden* of *Slim ontladen*).
4. **Zon terugleveren, accu later vullen** (vanaf 1.15.5, schakelaar *Zon slim verdelen*): in een kwartier waarin
   de planner de zon liever nu teruglevert en de accu later met overschot vult. De sets laden hooguit het geplande
   vermogen (onder het *Minimaal vermogen per set*: niet) en ontladen gewoon voor het huis.
5. Anders: **nul op de meter**.

### De planner (per kwartier)

Elke 5 minuten (en bij elke wijziging van een instelling) rekent de planner alle kwartieren door waarvoor
prijzen bekend zijn (tot maximaal 36 uur vooruit; met een [prijsverwachting](#prijsverwachting-verder-vooruitkijken)
vanaf 1.23.0 tot 120 uur). Sinds 1.22.2 doet hij dat ongeveer een derde sneller, met
dezelfde uitkomst:

1. **Verbruik per kwartier**: uit het **geleerde verbruiksprofiel**, apart voor werkdagen en weekend (elk
   96 kwartierwaarden). Het profiel leert elk kwartier van het gemeten huisverbruik. Een nieuw kwartier
   leert snel, daarna weegt elke dag voor 15 % mee. Een nog niet geleerd kwartier neemt de waarde uit het
   andere profiel, en anders *Verwacht verbruik*.
2. **Zon per kwartier**: uit de zonneverwachting, vermenigvuldigd met de geleerde zonnecorrectie (of, de
   eerste 3 dagen en zonder leren, *Zonneverwachting meetellen voor*, standaard 80 %). De correctie leert
   elke dag: tussen 00:00 en 05:00 wordt de verwachting voor de hele dag onthouden, om 23:50 vergeleken met
   de gemeten opbrengst. Hoe de verwachting over de kwartieren wordt verdeeld, hangt af van de bron
   (attribuut `zonbron` van `sensor.zendure_ems_prijsactie`, op het dashboard *Zonbron van de planner*):
   * **Forecast.Solar per uur** (vanaf 1.19.0, *Zonneverwachting per uur* aan, standaard na de update): de sensor
     `sensor.zendure_ems_zon_per_kwartier` haalt elke 15 minuten met de actie `forecast_solar.get_forecast` de
     uurverwachting op (per kwartier met een betaald Forecast.Solar-account) en verdeelt elk uur over zijn
     kwartieren. Je hoeft niets in te vullen: alle geladen Forecast.Solar-koppelingen worden vanzelf gevonden en
     opgeteld (hoogstens twee, bijvoorbeeld een dak en de panelen op een set; bij meer velden zie
     [Zonnepanelen](#forecastsolar-en-de-grens-van-twee-koppelingen)). Zijn de gegevens ouder dan 3 uur (Forecast.Solar niet
     geladen), dan valt de planner terug op de verdeling hieronder.
   * **Open-Meteo (watts)** (vanaf 1.19.0): staat bij *Zonneverwachting vandaag/morgen* een sensor van de
     HACS-integratie Open-Meteo Solar Forecast met het attribuut `watts`, dan gebruikt de planner die
     kwartierwaarden (alleen die van de dag van de sensor).
   * **Solcast (detail)**: een Solcast-sensor met `detailedForecast` (per half uur) of `detailedHourly`.
   * **Totaal per dag (sinusverdeling)**: alleen een dagtotaal (bijvoorbeeld de gewone Forecast.Solar-sensoren,
     of *Zonneverwachting per uur* uit): verdeeld over een zonneboog tussen zonsopkomst en zonsondergang.
3. **Simulatie**: de opgeslagen energie wordt kwartier voor kwartier doorgerekend. Het verbruik min de zon wordt eerst
   verminderd met *Doel netvermogen* (vanaf 1.22.3), want zoveel laat de regeling bewust aan het net; bij zon komt het
   doel juist bij het laden erbij. Zonne-overschot laadt
   de accu (tot de max SOC), verbruik trekt hem leeg (tot de min SOC). Rendementsverlies telt mee: met het
   gemeten rendement per set (capaciteitsgewogen, zie hieronder), of met het vaste *Rendement heen en terug*.
   **Laden bij een lage prijs** (vanaf 1.18.0): in een kwartier met een negatieve prijs (*Laden bij negatieve
   prijs* aan) of een prijs onder *Laden van het net onder* laden de sets in de simulatie op vol vermogen tot
   de accu vol is, en voedt het net het huis. Zo weet de planner dat de accu daar toch wordt gevuld: hij houdt
   hem ervoor niet vast, en verkopen ervoor kan daar worden teruggekocht.
4. **Tekort oplossen op de goedkoopste manier**: raakt de accu in een kwartier te kort, dan kiest de planner
   uit alle eerdere kwartieren de goedkoopste oplossing:
   * **vasthouden** (*Slim ontladen*): in een goedkoper kwartier ontlaadt de accu niet, het net voedt daar het
     huis en de energie blijft bewaard. Loont als *prijs dan + minimale winst bij vasthouden* ≤ prijs van het
     tekortkwartier (vanaf 1.15.5; daarvoor gold de gewone *minimale winst*).
   * **laden van het net** (*Slim laden*): loont als *prijs dan ÷ rendement + slijtagekosten + minimale winst*
     ≤ prijs van het tekortkwartier.

   **Minimale winst bijleren** (vanaf 1.19.0, *Prijssturing*, staat uit): met deze schakelaar aan telt de planner
   een geleerde correctie op bij beide minimale winsten (netladen/verkopen en vasthouden/zon verdelen). Eén keer
   per dag, net na middernacht, bekijkt de EMS de laatste 14 dagen van
   [Gepland tegenover werkelijk](#gepland-tegenover-werkelijk):
   * werkelijk minder dan 80 % van gepland: de correctie gaat 0,005 €/kWh omhoog;
   * werkelijk 90 % of meer van gepland: de correctie gaat 0,005 €/kWh omlaag (vanaf 1.22.1; daarvoor pas boven
     100 %);
   * daartussen (80 tot 90 %): ongewijzigd.

   De correctie blijft tussen 0 en 0,05 €/kWh. Er is pas iets te leren met minstens 7 dagen en samen minstens
   € 0,50 gepland. Is er minder gepland, dan zakt een correctie boven 0 vanaf 1.22.1 elke dag 0,005 €/kWh, omdat een
   hoge correctie zelf de oorzaak kan zijn dat er weinig gepland wordt. Je eigen *Minimale winst*, het profiel en het
   seizoen worden niet overschreven: de correctie komt er alleen bovenop, en met de schakelaar uit is ze 0. Op het dashboard staan *Geleerde extra minimale winst*
   en *Laatste aanpassing* (attributen `drempel_correctie` en `drempel_reden`).

   **Rendement:** met *Gemeten rendement per set gebruiken* aan neemt de planner het capaciteitsgewogen gemiddelde
   van de retourrendementen per set (`sensor.zendure_ems_rendement`): de meting van de Zendure-integratie, of anders
   (vanaf 1.20.0) de eigen meting van vol tot vol, vanaf 2 geldige cycli. De energie wordt in de planning over de sets
   verdeeld naar hun capaciteit, dus dat gemiddelde is het verlies van een gemiddelde kWh. Een set zonder geldige
   meting telt met het vaste *Rendement heen en terug*.

   De energie moet tussen bron- en tekortkwartier in de accu passen: vult de zon de accu toch al, dan wordt
   er niet van het net geladen. Bij gelijke kosten kiest hij het laatste kwartier. Goedkope kwartieren
   daartussen waarin de accu leeg zou zijn, worden ook vastgehouden.
5. **Zon slim verdelen** (vanaf 1.15.5): de simulatie houdt per kwartier bij hoeveel zon er niet meer in de accu
   past en het net op gaat (*overschot*). Bij een overschot in kwartier B kijkt de planner naar eerdere kwartieren A
   waarin de accu zon opslaat. Is *terugleverprijs A − terugleverprijs B* ≥ *minimale winst bij vasthouden*, dan levert
   hij in A terug en slaat hij in B op. De beste paren komen eerst. De accu mag tussen A en B niet leeg raken, en
   bij gelijke prijzen begint het opslaan bij het eerste kwartier met overschot. Ligt er tussen A en B een
   overschotkwartier met een nog lagere prijs, dan slaat hij juist daar op.
6. **Verkopen plannen** (*Verkopen plannen* aan): verkopen in de duurste kwartieren (terugleverprijs ≥
   *Verkopen aan het net boven*), alleen als het loont: *terugleverprijs × √rendement − slijtage − minimale winst*
   moet hoger zijn dan wat die kWh anders kost. Voor voorraad die later niet nodig is, is dat de goedkoopste latere
   prijs ÷ √rendement. Voor energie die eerst wordt ingekocht, is het de inkoopprijs ÷ √rendement. Voor voorraad die
   de zon later weer bijvult (vanaf 1.15.5) is het de terugleverprijs van het overschotkwartier ÷ √rendement.
   **Verkopen en terugkopen** (vanaf 1.18.0): voorraad die later nog nodig is, mag ook weg als hij in een later,
   goedkoper kwartier wordt teruggekocht vóór hij nodig is. Dan is het de terugkoopprijs ÷ √rendement. Tussen
   verkoop en terugkoop mag de accu niet leeg raken. Eerder inkopen en later terugkopen worden samen afgewogen,
   goedkoopste kwartier eerst, en in één kwartier wordt nooit tegelijk ingekocht en verkocht. De planner bekijkt
   de 32 duurste kwartieren om te verkopen.
7. **Veiligheidsmarge** (vanaf 1.15.5, lerend vanaf 1.18.0): voor zon verdelen en verkopen samen telt de planner
   maar een deel van het verwachte overschot mee. Wat overblijft is het overschot aan het eind van de zonnige uren,
   en dat vangt een tegenvallende zon op. Met *Zonnecorrectie leren* aan en minstens 5 bruikbare dagen in de
   historie (dagen met minstens 1 kWh verwacht) leert de planner die marge: per dag *gemeten ÷ (verwacht ×
   correctie)*, en de marge is het gemiddelde min één standaardafwijking, tussen 50 en 90 %. Anders is het 75 %.
   De actuele marge staat in de attributen `zonmarge` en `zonmarge_bron` van `sensor.zendure_ems_prijsactie`.
8. Het resultaat is een vast plan per kwartier (laden, vasthouden of accu laten leveren), dus geen
   heen-en-weer schakelen. Het laadvermogen wordt zo gekozen dat precies de geplande kWh geladen wordt
   (minstens 200 W).
9. **Minimum per kwartier** (vanaf 1.14.5): een nieuwe laad- of verkoopactie start pas als er in het kwartier
   minstens 0,05 kWh gepland staat (200 W gedurende een kwartier). Een kleiner restje laat de sets op nul op de
   meter, zodat ze niet twee keer omschakelen voor een paar Wh. Een actie die al loopt, gaat door zolang er nog
   iets gepland staat.

De tabel **Planner** op het dashboard laat per uur zien: prijs, verwachte zon, verwacht verbruik, verwachte SOC
aan het eind van het uur, en het plan (🔌 laden, 💶 verkopen, ⏸ vasthouden, ☀️ terugleveren, 🔋 accu levert,
🏠 net levert). Wijkt de terugleverprijs af van de prijs (na salderen, vanaf 1.20.1), dan staat hij in een eigen kolom
**Terug**, met een eigen kleurschaal; onder de kop staat hoe hij is opgebouwd.

**Uurprijs en kwartierprijs** (vanaf 1.21.1). De kolom *Prijs* is het gemiddelde van de vier kwartieren van het uur;
de kleur en de balkjes volgen dat gemiddelde. De planner rekent per kwartier, dus het goedkoopste kwartier kan in een
uur liggen dat gemiddeld duurder is. Bij *🔌 laden* staat daarom achter de tijden de kwartierprijs (*à 0.335*), het
gemiddelde van de kwartieren waarin geladen wordt, gewogen naar de geladen kWh. Kosten twee kwartieren evenveel, dan
kiest de planner het **laatste**: de energie staat dan zo kort mogelijk in de accu en de planner kan nog bijsturen als
de prijzen of de verwachting veranderen. Voorbeeld: de kwartieren 00:00, 05:00 en 05:15 kosten alle drie 0,335 €/kWh;
de planner laadt om 05:15, ook al is het uur 00:00 gemiddeld goedkoper (0,339 tegen 0,343).

Voor een goed verbruiksprofiel moet het huisverbruik kloppen: *huisverbruik = netmeter − accu + zonneproductie*.
Heb je zonnepanelen die niet via de Zendure lopen? Vul dan bij *Zonneproductie-sensor* de omvormer-sensor in. Panelen
op de zonne-ingangen van een set telt de EMS zelf; zie [Zonnepanelen: op de set, op een eigen omvormer of allebei](#zonnepanelen-op-de-set-op-een-eigen-omvormer-of-allebei).
Zonder die sensor leert het profiel overdag het verbruik **na aftrek van de zon**. Zet dan
*Zonneverwachting meetellen voor* lager (bv. 30 %), of laat de zonneverwachting leeg.

Met *Max netafname bij netladen* bescherm je je hoofdzekering: tijdens netladen wordt het laadvermogen
verlaagd zodra huis + laden boven deze waarde komt (bijvoorbeeld 3 × 25 A ≈ 17.000 W, of lager voor 1-fase).

## Seizoen (winter en zomer)

Vanaf versie 1.16.0.

### Waarom een seizoen

Twee instellingen op *Prijssturing* bepalen hoe snel de planner iets doet:

* **Minimale winst per kWh**: zoveel moet laden van het net (of verkopen) per kWh minimaal opleveren.
* **Slijtagekosten per kWh**: zoveel kost een kWh door de accu aan slijtage.

De planner laadt in een goedkoop kwartier van het net voor een duurder kwartier als:

> prijs goedkoop ÷ rendement + slijtage + minimale winst ≤ prijs duur

Met 85 % rendement, 0,03 slijtage en 0,05 minimale winst moet het prijsverschil al snel 10 tot 13 cent zijn. In de
winter is dat zelden zo, en dan blijft de accu half leeg terwijl er wel wat te verdienen was. Met 0,01 slijtage en
0,02 minimale winst is ongeveer 6 cent genoeg. In de zomer is het omgekeerd: de zon vult de accu toch al, en met lage
drempels kan de accu voor een paar cent extra cycli maken. Met de seizoensinstelling hoef je dat niet twee keer per
jaar met de hand te veranderen.

### Seizoen en profiel

Het seizoen is een **laag bovenop elk profiel**:

| | Bepaalt | Voorbeelden |
|---|---|---|
| **Profiel** | De strategie | Modus, slim laden/ontladen, verkopen plannen, prijsdrempels |
| **Seizoen** | Hoe gevoelig de planner is | Minimale winst per kWh, slijtagekosten per kWh |

De ingebouwde profielen raken minimale winst en slijtage niet aan. Je kunt dus elk profiel met elk seizoen combineren:
*Dynamisch NOM · Winter*, *Dynamisch Handelen + NOM · Zomer*, enzovoort. Onder *Actief profiel* zie je de
combinatie op de regel **Profiel + seizoen**, bijvoorbeeld *Dynamisch NOM · Winter (automatisch)*.

### De keuzelijst Seizoen

Je vindt de keuzelijst op **Overzicht** (tussen *Modus* en *Profiel activeren*) en op **Instellingen** → *Seizoen*.

| Stand | Wat er gebeurt |
|---|---|
| **Uit** | Het seizoen doet niets. Minimale winst en slijtage blijven zoals je ze op *Prijssturing* zet. Dit is de standaard na een installatie of update. |
| **Automatisch** | Elke dag op de controletijd kiest de EMS winter of zomer met het verwachte zonoverschot morgen (zie hieronder). |
| **Winter** | Altijd de winterwaarden. |
| **Zomer** | Altijd de zomerwaarden. |

Kies je *Automatisch*, dan beslist de EMS meteen en daarna elke dag op de controletijd.

### De instellingen (Instellingen → Seizoen)

| Veld | Standaard | Betekenis |
|---|---|---|
| **Seizoen** | Uit | Zie hierboven. |
| **Actief seizoen** | Winter | Het seizoen waarvan de waarden nu gelden. De automatisering zet dit veld; je hoeft het niet zelf te veranderen. |
| **Profiel + seizoen** | – | Het actieve profiel met het seizoen, bijvoorbeeld *Dynamisch NOM · Winter (automatisch)*. |
| Winter: **Minimale winst per kWh** | 0,02 €/kWh | Wordt *Minimale winst per kWh* in de winter. |
| Winter: **Slijtagekosten per kWh** | 0,01 €/kWh | Wordt *Slijtagekosten per kWh* in de winter. |
| Zomer: **Minimale winst per kWh** | 0,05 €/kWh | Wordt *Minimale winst per kWh* in de zomer (gelijk aan de gewone standaardwaarde). |
| Zomer: **Slijtagekosten per kWh** | 0,03 €/kWh | Wordt *Slijtagekosten per kWh* in de zomer (gelijk aan de gewone standaardwaarde). |
| **Dagelijks controleren om** | 20:00 | Wanneer *Automatisch* beslist. Om 20:00 heeft Forecast.Solar de verwachting voor morgen al. |
| **Winter als zonoverschot onder** | 0 % | Onder deze waarde wordt het winter. |
| **Zomer als zonoverschot boven** | 50 % | Boven deze waarde wordt het zomer. |
| **Verwacht zonoverschot morgen** | – | De berekende waarde (zie hieronder). |
| **Automatisering seizoen** | aan | De aan/uit-schakelaar van de automatisering *Zendure EMS: seizoen*. |

Verander je een winter- of zomerwaarde terwijl dat seizoen actief is, dan geldt de nieuwe waarde meteen.

### Automatisch: het verwachte zonoverschot morgen

De sensor `sensor.zendure_ems_zonoverschot_morgen` rekent uit hoeveel de zon de accu morgen kan vullen, in procent
van de bruikbare accucapaciteit:

> zonoverschot = (zonneverwachting morgen × zonnecorrectie − verbruik overdag) ÷ bruikbare capaciteit × 100 %

* **Zonneverwachting morgen**: het veld *Zonneverwachting morgen* (Forecast.Solar of Solcast, kWh of Wh).
* **Zonnecorrectie**: dezelfde factor die de planner gebruikt. Dat is de geleerde zonnecorrectie (na minstens 3 dagen
  leren), anders *Zonneverwachting meetellen voor*.
* **Verbruik overdag**: het geleerde verbruiksprofiel (werkdag of weekend, afhankelijk van morgen), opgeteld van
  zonsopkomst tot zonsondergang (uit `sun.sun`). Is het profiel nog niet geleerd, dan telt *Verwacht verbruik*.
* **Bruikbare capaciteit**: per set die meedoet capaciteit × (max SOC − min SOC). Een set die uit staat of niet
  bereikbaar is, telt niet mee.

Wat de uitkomst betekent:

| Zonoverschot | Betekenis | Seizoen (standaard) |
|---|---|---|
| onder 0 % | De zon dekt overdag niet eens het verbruik. De accu moet van het net komen. | Winter |
| 0 – 50 % | De zon vult de accu deels. | Blijft wat het was |
| boven 50 % | Het overschot vult minstens de halve accu. | Zomer |
| 100 % of meer | De zon kan de hele accu vullen. | Zomer |

**Voorbeeld:** morgen 2,3 kWh zon (na correctie), 3,7 kWh verbruik tussen zonsopkomst en zonsondergang en 11,8 kWh
bruikbare accu geven (2,3 − 3,7) ÷ 11,8 = **−12 %**, dus winter. Een zonnige meidag met 13 kWh zon en 6,8 kWh verbruik
geeft (13 − 6,8) ÷ 11,8 = **53 %**, dus zomer.

**Waarom een percentage en geen kWh?** Of de zon de accu vult, hangt af van je panelen, je verbruik én de grootte
van je accu. 8 kWh zon is veel voor 2 kWp met een kleine accu, en weinig voor 10 kWp met een grote. In procent van je
eigen accu werken dezelfde grenzen overal.

**Waarom 0 en 50 %?** Met een jaar meetgegevens van een installatie met 11,8 kWh bruikbare accu gaven deze grenzen:
van april tot en met augustus vrijwel elke dag zomer, in maart en september een paar zomerdagen, en van oktober tot en
met februari steeds winter, met ongeveer 22 wissels per jaar. Strengere grenzen (bijvoorbeeld 30/80 %) gaven midden in
de zomer steeds winterdagen. Wissel je naar jouw smaak te vaak, maak het gat tussen de grenzen dan groter
(bijvoorbeeld −10 % en 60 %).

**Daartussen blijft het staan.** Ligt het zonoverschot tussen de twee grenzen, dan blijft het huidige seizoen staan.
Zo wisselt het niet bij elke wolk. Is er geen zonneverwachting (sensor *niet beschikbaar*), dan blijft het seizoen ook
staan.

### Wanneer de waarden gezet worden

De automatisering **Zendure EMS: seizoen** zet *Minimale winst per kWh* en *Slijtagekosten per kWh* op de waarden van
het actieve seizoen:

* als je een andere stand kiest in *Seizoen*;
* elke dag op de controletijd;
* als je een winter- of zomerwaarde verandert;
* nadat je een profiel hebt geactiveerd;
* bij het starten van Home Assistant.

Alleen bij een andere keuze en op de controletijd kan het seizoen zelf wisselen. Bij de andere drie worden alleen de
waarden van het actieve seizoen opnieuw gezet. De automatisering schrijft alleen als de waarde echt anders is. Een
wissel van seizoen zie je in het logboek, bijvoorbeeld *Seizoen Zomer (automatisch, zonoverschot morgen 63 %):
minimale winst 0.05 en slijtage 0.03 €/kWh*.

### Mijn profiel 1 en 2 met het seizoen

Een eigen profiel (*Opslaan als mijn profiel*) bewaart ook minimale winst en slijtage. Staat het seizoen aan, dan
zet de EMS direct na het activeren van een eigen profiel de seizoenswaarden terug. Met het seizoen aan bepaalt dus
het seizoen deze twee waarden, ook bij een eigen profiel.

Let op bij een eigen profiel dat dezelfde strategie heeft als een ingebouwd profiel, plus de minimale winst en
slijtage van het seizoen. Dan past het eigen profiel precies op je instellingen, en *Actief profiel* toont dan
*Mijn profiel 1* in plaats van bijvoorbeeld *Dynamisch NOM (Duur)*: de EMS vergelijkt eerst met de eigen profielen.
Met het seizoen heb je zo'n eigen profiel niet meer nodig. Maak een eigen profiel daarom echt anders dan de ingebouwde,
of laat het leeg.

### Zelf minimale winst of slijtage veranderen

Staat het seizoen aan, dan kun je *Minimale winst per kWh* en *Slijtagekosten per kWh* op *Prijssturing* nog steeds
veranderen. Bij de volgende controle (of na het activeren van een profiel) zet de EMS ze terug op de seizoenswaarde.
Wil je een andere vaste waarde, verander dan de winter- of zomerwaarde op de kaart *Seizoen*, of zet het seizoen op
*Uit*.

### Overstappen van losse helpers

Heb je de seizoensfunctie al eerder zelf (of met hulp) als helpers en automatisering in de UI aangemaakt, met
dezelfde namen als in deze versie? Verwijder die dan **vóór** je het nieuwe package installeert. Anders bestaan de
ID's twee keer en geeft Home Assistant een fout of maakt het een tweede helper met `_2` erachter.

1. Noteer je eigen waarden (winter/zomer, grenzen, tijd).
2. Verwijder onder *Instellingen → Apparaten & diensten → Helpers*: *Zendure EMS seizoen*, *seizoen actief*,
   *seizoen controletijd*, *seizoen winter als overschot onder*, *seizoen zomer als overschot boven*,
   *winter minimale winst*, *winter slijtage*, *zomer minimale winst*, *zomer slijtage*, *toon seizoen*,
   *profiel en seizoen* en *zonoverschot morgen*.
3. Verwijder onder *Instellingen → Automatiseringen* je eigen seizoensautomatisering.
4. Installeer het package, herstart Home Assistant en plak het dashboard opnieuw.
5. Zet je waarden terug en kies *Seizoen* → *Automatisch* (de update zet het seizoen op *Uit*).

## Hoe de regeling werkt

* De automatisering **Zendure EMS: regeling** rekent het totale vermogen uit met een PD-regelaar op de
  netmeter (*Kp*, *Kd*, *dode zone*, *max stap*): bij elke nieuwe meterwaarde en in elk geval elke 5 s.
  Een Zendure voert een opdracht pas na ~2,5 s uit, en een netmeter laat het effect pas bij zijn volgende meting
  zien; daarom wacht de regeling na een opdracht eerst. Met *Wachttijd automatisch* (standaard aan) volgt die
  wachttijd uit het gemeten meterinterval: 2,5 s + 0,7 × interval, minimaal 3 s, hoogstens 10 s. Anders geldt
  *Wachttijd na opdracht* (standaard 3 s). Een snelle voorcontrole zorgt dat er alleen gerekend wordt
  als de meter echt iets nieuws laat zien: de fout moet meer dan de *dode zone* veranderd zijn, of (vanaf 1.22.1, met
  *Snel terugregelen* aan) meer dan 10 W bij teruglevering terwijl de sets ontladen.
* **Minimaal vermogen per set** (standaard 100 W): kleinere vragen laat de regeling aan het net. Is de vraag
  groot genoeg (minimaal vermogen − dode zone, dus standaard 65 W, twee metingen op rij), dan start een set direct op
  het minimum en blijft daar rustig staan.
* **Verdeling:** bij weinig vermogen werkt één set (bij ontladen de volste, bij laden de leegste; een set die al in
  de goede richting staat krijgt voorrang tot 15 % SOC-verschil, zodat er geen acMode naar het flashgeheugen hoeft). Een
  volgende set doet mee zodra de vraag boven *Volgende set inzetten vanaf* (standaard 60 %) van de actieve sets komt.
  0 % = altijd alle sets. Tussen actieve sets wordt zo verdeeld dat hun SOC naar elkaar toe groeit.
  Een bijgeschakelde set blijft minstens 2 minuten meedoen (zolang de richting gelijk blijft) en een afgevallen set
  komt pas na 1 minuut terug, tenzij de andere sets de vraag niet aankunnen. Zo gaat een set niet steeds aan en uit
  als de vraag rond de drempel schommelt (sinds 1.13.1).
* **Rendement bij de keuze van de set:** met een gemeten rendement per set (Zendure-integratie of, vanaf 1.20.0, de eigen
  meting van vol tot vol; *Gemeten rendement per set gebruiken*) krijgt de zuinigere set voorrang: per % rendement boven het gemiddelde van de sets die mogen meedoen
  telt hij alsof hij 2 SOC-punten voller (bij ontladen) of leger (bij laden) is, hoogstens 10. Bij een klein
  SOC-verschil doet dus de zuinige set het werk; bij een groter verschil beslist de SOC, zodat de sets niet uit elkaar
  lopen. Zonder meting, of met maar één gemeten set, verandert er niets.
* Een set die vol, leeg, uitgeschakeld of onbereikbaar is, doet niet mee. De rest neemt het over.
* **Snel terugregelen bij teruglevering** (vanaf 1.21.10, standaard aan): levert het huis terug terwijl de sets
  ontladen, dan neemt de regeling het ontlaadvermogen in één stap terug, al vanaf 10 W en hooguit tot 0 W. Zie
  [Snel terugregelen bij teruglevering (asymmetrisch)](#snel-terugregelen-bij-teruglevering-asymmetrisch).
* **Minimale looptijd en rusttijd:** de status toont dan *Minimale looptijd* of *Rusttijd na stoppen*; de
  resterende seconden staan sinds 1.18.1 in het attribuut `nog_seconden` van `sensor.zendure_ems_regelaar` en op
  het dashboard onder Status (*Nog*). Zo verandert de status niet elke seconde.
* **Laden beperken bij kou** (vanaf 1.19.0, per set op de kaart *Grenzen set N*, staat uit): voor sets op een
  koude plek (schuur, garage). Het maximale laadvermogen van die set volgt de koudste accupack (`maxTemp` in het
  rapport; zonder packgegevens de temperatuur van de hub):
  * vanaf *Volle laadkracht vanaf* (standaard 10 °C): 100 %;
  * daaronder lineair omlaag naar *Laadvermogen bij 0 °C* (standaard 30 %);
  * bij 0 °C en kouder: dat minimum.

  Voorbeeld met de standaardwaarden: bij 5 °C laadt een set van 2400 W met hoogstens 1560 W (65 %). Het geldt voor
  de regeling én de planner, die dan minder snel laden van het net plant. Ontladen wordt niet beperkt. Welke sets
  beperkt worden staat in het attribuut `koudebeperking` van `sensor.zendure_ems_prijsactie`, bijvoorbeeld
  *Set 1: 65 % (5.0 °C)*. De twee temperatuurgrenzen gelden voor alle sets met de schakelaar aan.
* Opdrachten gaan alleen naar een set als zijn vermogen meer dan 15 W moet veranderen, en worden
  in het RAM gezet (`smartMode=1`): dat geeft geen slijtage van het flashgeheugen.
* **Min/max SOC** per set wordt ook in de set zelf opgeslagen (minSoc 5–50 %, socSet 70–100 %), maar alleen als
  de waarde afwijkt.
* De set-eigen grenzen uit de Zendure-app (max uitgangsvermogen, max laadvermogen) blijven gelden:
  het package neemt steeds de laagste van die grenzen en de grenzen in het dashboard.
* **Veiligheid:** is de netmeter weg of al meer dan 60 s niet bijgewerkt, dan gaan alle sets naar 0 W. Eén
  uitzondering (vanaf 1.22.1): laden van het net zonder *Max netafname bij netladen* heeft de meter niet nodig en gaat
  door; de status toont dan *(zonder netmeting)*. Met *Max netafname* ingevuld wacht ook laden op een verse meting.
  Bij het afsluiten van Home Assistant krijgen alle sets 0 W.

### Snel terugregelen bij teruglevering (asymmetrisch)

Vanaf 1.21.10. Schakelaar op Instellingen → *Regeling (geavanceerd)*: *Snel terugregelen bij teruglevering
(asymmetrisch)*. Staat standaard aan.

**Waarom.** De gewone regeling is symmetrisch: een afwijking van 100 W afname en 100 W teruglevering worden op dezelfde
manier behandeld. Hij doet niets binnen de *dode zone* (standaard 35 W) en corrigeert per stap een deel van de fout
(*Kp*, standaard 0,6), zodat hij niet gaat slingeren. Dat is rustig, maar bij teruglevering ongunstig: gaat de
waterkoker uit terwijl de accu 2000 W ontlaadt, dan neemt de regeling het vermogen in een paar stappen terug, en al die
tijd gaat er stroom het net op. Na het einde van salderen (2027) krijg je voor die stroom alleen de terugleverprijs,
terwijl je hem later duur moet terugkopen.

**Wat de schakelaar verandert.** Alleen in deze situatie: *de sets ontladen en het netvermogen ligt onder het doel*
(het huis levert terug):

| | Gewone regeling | Snel terugregelen |
|---|---|---|
| Reageert vanaf | buiten de dode zone (35 W) | 10 W teruglevering (of de dode zone, als die kleiner is) |
| Correctie per stap | *Kp* × fout (60 %) | de hele fout (Kp 1), zonder *Kd*-term (vanaf 1.22.1) |
| Nieuwe meterwaarde | rekent als de fout meer dan de dode zone veranderde | rekent al bij 10 W verandering (vanaf 1.22.1) |
| Ondergrens | mag omslaan naar laden (na twee metingen op rij) | hooguit tot 0 W; laden gaat daarna de gewone weg |

Bij afname, bij laden van zon, bij verkopen en bij netladen verandert er niets. Met de schakelaar uit werkt de regeling
precies zoals in 1.21.9.

**Voorbeeld.** Het huis gebruikt 2000 W (waterkoker aan), de sets ontladen 2000 W. De waterkoker gaat uit, er blijft
300 W over, de meter toont −1700 W.

* Gewoon: eerste stap 0,6 × 1700 = 1020 W terug (ontladen 980 W, nog 680 W terug), tweede stap 408 W terug (nog
  272 W), derde stap 163 W terug (nog 109 W), en na nog twee stappen binnen de dode zone. Elke stap kost de
  reactietijd van de Zendure plus de wachttijd, samen al gauw 15 tot 25 s teruglevering.
* Snel terugregelen: in één stap naar 300 W ontladen. Daarna blijft de gewone regeling het fijnregelen doen.

**Wat het niet oplost.** Een Zendure voert een opdracht pas na ongeveer 2,5 s uit, en de meter laat het effect pas bij
zijn volgende meting zien. Die eerste seconden teruglevering na het uitgaan van een grote verbruiker blijven. Hoe
sneller de meter, hoe korter (zie hieronder).

**Effect in een simulatie** (testsimulator: 2 sets, 30 minuten ontladen, huis ongeveer 300 W met elke 20 tot 90 s een
waterkoker, oven of droger van 800 tot 2000 W die 5 tot 60 s aan staat; *Kp* 0,6, dode zone 35 W, minimale looptijd
10 s). Een huis met minder schakelende apparaten levert sowieso minder terug; de verhouding blijft ongeveer gelijk.

| Snel terugregelen | Doel netvermogen | Teruglevering | Afname |
|---|---|---|---|
| Uit | 0 W | 74,5 Wh | 66,7 Wh |
| Uit | 40 W | 67,1 Wh | 80,0 Wh |
| Aan | 0 W | 59,9 Wh | 82,7 Wh |
| Aan | 40 W | 54,6 Wh | 96,7 Wh |

Je ruilt teruglevering in voor iets meer afname. Na salderen is dat gunstig zolang de terugleverprijs lager is dan de
inkoopprijs, wat bijna altijd zo is.

**Teruglevering bij nul op de meter verder beperken:**

1. **Doel netvermogen iets boven de dode zone**, bijvoorbeeld 40 W bij een dode zone van 35 W. Dan ligt het hele gebied
   waarin de regeling niets doet aan de afnamekant (5 tot 75 W afname). Kost ongeveer 1 kWh per dag extra afname.
   **Dit loont pas na salderen.** Tot en met 2026 kost teruglevering niets; dan is 0 W voordeliger. Met *Doel
   netvermogen na salderen* (vanaf 1.22.3) zet de EMS het doel op 1 januari 2027 vanzelf hoger.
2. **Een snelle meter:** HomeWizard Instant of het IP-adres van de P1 (meting elke seconde), en *Wachttijd automatisch*
   aan. *Netmeter-bron* moet *elke seconde* tonen.
3. ***Korte dips negeren* uit**, of *Korte dips negeren tot* kort (5 tot 10 s). Deze optie laat de accu een plotseling
   overschot juist even negeren, en levert dan dus terug. Met snel terugregelen aan geldt *Korte dips negeren* nog
   steeds eerst: zolang een dip genegeerd wordt, regelt de EMS niet terug.
4. ***Minimale looptijd bij klein vermogen* kort** (0 tot 20 s). Een set die net gestart is, blijft anders tot die tijd
   op het minimum (standaard 100 W) ontladen, ook als de vraag wegvalt.
5. **Wil je liever geen relaisklikken**, zet dan de schakelaar uit: snel terugregelen zet een set vaker even op 0 W.

### Standby na inactiviteit

* Staat een set langer dan *Standby na inactiviteit* (standaard 5 minuten, *Instellingen → Regeling*, 0 = uit) op 0 W,
  dan zet de automatisering **sets in standby na inactiviteit** hem eenmalig in standby: smartMode 0 met beide limieten
  op 0. Vraagt de regeling weer vermogen, dan gaat de set met smartMode 1 (RAM) weer aan. Een set telt als inactief
  als de limiet van zijn huidige richting 0 is (`binary_sensor.zendure_setN_inactief`).
* **Neemt een set in standby stroom uit het net** (vanaf 1.21.3): bij een SolarFlow 2400 AC is dat ongeveer 30 W,
  uren achter elkaar, terwijl hij zonder standby (smartMode 1, limiet 0) niets neemt. De set staat dan op *Opladen*,
  maar de SOC stijgt niet. De automatisering **standby terugdraaien bij netverbruik** kijkt of een set in standby
  langer dan een minuut meer dan 15 W opneemt, en controleert daarnaast elke 5 minuten. Is dat zo, dan:
  1. krijgt de set smartMode 1 terug (zijn limiet blijft 0, dus 0 W);
  2. gaat bij die set **Geen diepe standby** aan (kaart *Grenzen set N*);
  3. komt er een regel in het logboek, bijvoorbeeld *Set 2 nam in standby 30 W uit het net …*.

  Daarna slaat de standby die set over: hij blijft na het stoppen gewoon op 0 W staan. Bij een set die het probleem
  niet heeft (zoals de 2400 AC+) blijft de schakelaar uit en verandert er niets.
* **Geen diepe standby** kun je ook zelf aan- en uitzetten. Zet je hem uit (bijvoorbeeld na een firmware-update), dan
  gaat de set weer in standby. Neemt hij dan weer stroom uit het net, dan gaat de schakelaar binnen een minuut weer
  aan.
* Met *Limieten naar flash schrijven* aan, of in de modus *Niet aansturen*, doet de automatisering niets.
* Is de firmware een set aan het kalibreren (`socStatus` 1), dan gaat die set niet in standby (vanaf 1.21.4).

### Offgrid-stopcontact en energieverbruik

> **⚠️ Let op:** een offgrid-stopcontact dat aan staat (*Normaal* of *Eco*) kost altijd stroom, ook als er niets in
> zit. Gebruik je het niet, zet het dan uit in de Zendure-app.

* De SolarFlow 2400 AC heeft een offgrid-stopcontact. Staat dat aan, dan houdt de set het onder spanning. Dat vraagt
  energie, ook zonder aangesloten apparaat.
* **Waar die energie vandaan komt** hangt af van de stand van de set:

  | Stand van de set | Bron | Gemeten (2400 AC, niets aangesloten) | Wat je ziet |
  |---|---|---|---|
  | Diepe standby (smartMode 0, beide limieten 0) | Net | ongeveer 30 W | Set staat op *Opladen*, SOC stijgt niet; telt mee in *Energie geladen* en drukt het gemeten rendement |
  | Zonder standby (smartMode 1, limiet 0) | Accu | ongeveer 7 W | Vermogen van de set blijft 0 W; de SOC zakt langzaam |
  | Offgrid uit | – | 0 W | Niets |

* **Kosten:** 30 W dag en nacht is ongeveer 0,7 kWh per dag, ruim 20 kWh per maand. 7 W uit de accu is ongeveer
  0,17 kWh per dag, en die accu-energie moet je ook weer laden (met verlies).
* **Het vermogen van de set telt het offgrid-stopcontact niet mee.** De EMS rekent met `gridInputPower −
  outputHomePower`. Wat de accu aan het offgrid-stopcontact geeft, zie je daar niet in. Kijk daarvoor naar de sensor
  **Offgrid-stopcontact** (`sensor.zendure_setN_offgrid`, attribuut `vermogen`) op de kaart *Grenzen set N*.
* **Wat de EMS doet:** neemt een set in standby meer dan 15 W uit het net, dan draait *standby terugdraaien bij
  netverbruik* de standby terug en zet *Geen diepe standby* aan (zie hierboven). Staat offgrid aan, dan komt er ook een
  melding in Home Assistant met de oorzaak. De EMS zet offgrid **niet** zelf uit: misschien gebruik je het stopcontact
  als noodstroom.
* **Wat jij doet als je het stopcontact niet gebruikt:**
  1. zet offgrid uit in de Zendure-app (de sensor *Offgrid-stopcontact* wordt *Uit*);
  2. zet *Geen diepe standby* van die set uit (kaart *Grenzen set N*);
  3. de set gaat na de volgende inactieve periode weer in standby, nu op 0 W.
* **Gebruik je het stopcontact wel** (bijvoorbeeld als noodstroom), laat offgrid dan aan en *Geen diepe standby*
  ook. De set voedt het stopcontact dan uit de accu (een paar watt), in plaats van 30 W uit het net.

### Diagnose per set

Op het tabblad **Instellingen**, onder *Grenzen per set*, staan per set deze sensoren (vanaf 1.21.5). Ze lezen alleen
uit wat de set zelf meldt in zijn rapport; de EMS stuurt er niets mee aan, behalve de herkende capaciteit.

| Sensor | Waarden | Wat het zegt |
|---|---|---|
| Celbalans (slechtste pack) `sensor.zendure_setN_celbalans` | *Uitstekend* (tot 20 mV), *Goed* (tot 50 mV), *Lichte onbalans* (tot 80 mV), *Onbalans* | Het grootste verschil tussen de hoogste en laagste celspanning in een accupack (`maxVol − minVol`). Attributen: `max_verschil_mv` en `per_pack`. Bij een lage of hoge SOC en tijdens hard laden of ontladen is het verschil vanzelf wat groter; een volle lading tot 100 % laat de cellen weer bijtrekken. |
| Capaciteit herkend uit packtype `sensor.zendure_setN_capaciteit_herkend` | kWh, of 0 | De som van de packs volgens hun packtype (tabel van Gielz: 5, 280 en 350 = 2,88 kWh; 500 = 2,40 kWh; 240 en 300 = 1,92 kWh; 250 = 0,96 kWh; 70 = 1,92 kWh, of 8,00 kWh bij een set met *Mix* in de productnaam). Vanaf 1.26.0 telt een pack dat zelf zijn nominale energie meldt (`batRateEngkWh`, nieuwere firmware) met die waarde. 0 als een packtype onbekend is. |
| Firmware `sensor.zendure_setN_firmware` | *BMS v1.1.3 · API 4* | Vanaf 1.26.0: de BMS-firmware van de accupacks (`softVersion`, als hexadecimaal getal gelezen: 4355 = 0x1103 = v1.1.3) en de API-versie van de set (`version`). Attribuut `bms_per_pack` per plek. De firmware van de omvormer zelf geeft de lokale API niet; die staat in de Zendure-app. |
| Teruggeregeld `sensor.zendure_setN_teruggeregeld` | *Nee*, *Ja* | Vanaf 1.26.0: de set meldt zelf dat hij minder levert dan gevraagd (`derateFlag`), bijvoorbeeld bij een warme omvormer. De regeling geeft het tekort dan meteen aan de andere sets. |
| Gezondheid accupacks `sensor.zendure_setN_gezondheid` | *Niet gemeld*, *In orde*, *Let op* | Vanaf 1.26.0, alleen voor packs met nieuwere firmware (bijvoorbeeld 2.2.0 van de 3000 Mix): cycli, totaal geladen plus ontladen, resterende capaciteit tegenover de nominale en de tellers voor diep ontladen, overladen en tijd buiten het temperatuurbereik (attribuut `per_pack`). *Let op* als een teller boven 0 staat; loopt een teller op, dan volgt een melding. Het rendement uit die velden (`batRemRtePct`) wordt niet gebruikt, omdat de waarden nog niet met elkaar kloppen. |
| SOC-grens firmware `sensor.zendure_setN_socgrens` | *Normale werking*, *Laadgrens bereikt*, *Ontlaadgrens bereikt* | De grens volgens de firmware (`socLimit`). Bij *Laadgrens bereikt* laadt de set niet verder, wat de EMS ook vraagt. |
| Firmwarefout `sensor.zendure_setN_firmwarefout` | *Geen meldingen*, *Zie Zendure-app* | De set meldt een fout (`is_error`). De foutcode en wat je moet doen staan in de Zendure-app. |
| WiFi-signaal `sensor.zendure_setN_wifi` | *Uitstekend* (vanaf −60 dBm), *Goed* (vanaf −70), *Zwak* (vanaf −80), *Slecht* | Signaalsterkte (`rssi`, attribuut `rssi_dbm`). Bij *Zwak* of *Slecht* valt het rapport makkelijker weg. |

**Tabel per accupack.** In de groep *Accupacks per set* (onder *Grenzen per set*, vanaf 1.25.5 apart uitklapbaar)
staat per set de kaart *Grenzen set N: accupacks*. Daarin staat per pack de SOC, de temperatuur, het celverschil in mV,
de celbalans, het packtype en (vanaf 1.26.0) de BMS-versie, met daaronder de herkende capaciteit. Sturen de packs de
gezondheidsvelden van nieuwere firmware mee, dan staat daaronder ook een tabel *Gezondheid*. De uitleg van celverschil en celbalans staat één
keer onderaan de groep.

### Fysieke volgorde van de accupacks

Vanaf 1.25.7. Een set meldt zijn accupacks in zijn eigen volgorde (de volgorde van `packData` in het rapport). Die
hoeft niet gelijk te zijn aan hoe de packs gestapeld staan. Daarom vul je per set zelf de volgorde in, met de
serienummers van boven naar onder:

```
Omvormer (SolarFlow)
  accu 1   ← het eerste serienummer in het veld
  accu 2
  accu 3
  …
```

1. Open Instellingen → *Accupacks per set*. De tabel van elke set toont in de kolom *Serienr.* de laatste 5 tekens
   van elk pack. Het volledige serienummer staat op de sticker van het pack en in de details van
   `sensor.zendure_setN_temperatuur` (attribuut `accupacks`).
2. Kijk bij de set welk pack direct onder de omvormer staat, welk daaronder, enzovoort.
3. Vul onder *Fysieke volgorde accupacks* bij *Volgorde set N* de serienummers in die volgorde in, bijvoorbeeld
   `0311, 4485, 5739, 4576, 5734`. Scheiden mag met een komma, puntkomma of spatie. De laatste 4 of 5 tekens zijn
   genoeg, zolang ze binnen de set uniek zijn; het hele serienummer mag ook. Hoofd- of kleine letters maakt niet uit.

Daarna:

| Waar | Wat je ziet |
|---|---|
| Tabel *Grenzen set N: accupacks* | Bovenaan *Omvormer ↓*, dan de packs als *Accu 1*, *Accu 2*, … in die volgorde. Een pack dat niet in de lijst staat, komt onderaan met *?*. Een ingevuld nummer dat de set niet meldt, staat erbij met *(niet gevonden)*. |
| `sensor.zendure_setN_celbalans`, attribuut `per_pack` | Bijvoorbeeld *accu 1: 10 mV (Uitstekend); accu 2: 90 mV (Onbalans)*, gesorteerd op plek. Een pack buiten de lijst heet *pack ? (…00311)*. Is het veld leeg, dan *pack 1*, *pack 2*, … in de volgorde van het rapport, zoals vóór 1.25.7. |
| `sensor.zendure_setN_celbalans`, attribuut `volgorde` | *compleet*, *niet ingevuld (volgorde van het rapport)*, of wat er niet klopt, bijvoorbeeld *1 pack(s) niet in de lijst; niet gevonden: 99999*. |
| Melding *celbalans Onbalans* | Noemt de packs met hun plek en zegt erbij dat accu 1 direct onder de omvormer staat. |
| `sensor.zendure_setN_temperatuur`, attribuut `accupacks` | Per pack ook `plek` (*accu 2*, *?* of zonder ingevulde volgorde *pack 2*). |

Plaats je een pack bij, haal je er een weg of wissel je packs om, pas dan het veld aan. Klopt het niet meer, dan zie
je dat aan *?* of *(niet gevonden)* in de tabel, en aan het attribuut `volgorde`. De volgorde verandert niets aan
de regeling; ze is alleen voor de weergave en de meldingen.

**Capaciteit.** De EMS rekent met de capaciteit van een set in deze volgorde: het veld *Accucapaciteit* als dat boven
0 staat; anders de herkende capaciteit; anders *aantal packs × capaciteit per accupack*. Klopt de herkende waarde
niet, vul dan *Accucapaciteit* zelf in.

**Had je *Accucapaciteit* al zelf ingevuld?** Vergelijk het dan met *Capaciteit herkend uit packtype* op de kaart
*Grenzen set N*. Zijn ze gelijk, zet dan *Accucapaciteit* op 0: de EMS rekent dan met de herkende waarde, en die past
zich vanzelf aan als je een accupack bijplaatst of weghaalt. Laat je je eigen waarde staan, dan gaat die altijd voor,
en moet je hem zelf bijwerken bij een ander aantal packs. *Capaciteit per accupack* (standaard 2,88 kWh) kun je laten
staan: die is alleen nog een terugval voor een packtype dat de EMS niet kent.

**Hartslag regeling** (`sensor.zendure_ems_hartslag`, kaart *Aansluiting*):

| Waarde | Betekenis |
|---|---|
| *OK* | De automatisering *regeling* liep in de laatste 2 minuten. |
| *Gestopt* | Ze liep langer dan 2 minuten niet, terwijl ze zou moeten regelen. |
| *Uitgeschakeld* | De automatisering staat uit. |
| *Niet aansturen* | De modus is *Niet aansturen*, of de standaardwaarden zijn nog niet ingesteld: de regeling hoeft niet te lopen. |

Attributen: `laatst_gelopen` en `seconden_geleden`.

**Meldingen (automatisering *bewaking*).** Je krijgt een melding in Home Assistant (de bel) als:

* een set een firmwarefout meldt (melding `zendure_ems_fout_setN`);
* de celbalans van een set al 30 minuten op *Onbalans* staat (`zendure_ems_celbalans_setN`). Laad de set een keer
  tot 100 % zodat de cellen bijtrekken. Blijft het zo, neem dan contact op met Zendure;
* de hartslag *Gestopt* of *Uitgeschakeld* is (`zendure_ems_hartslag`).

Is het probleem weg, dan verdwijnt de melding vanzelf. Na het starten van Home Assistant wacht de bewaking 2 minuten,
zodat de rapporten eerst binnen zijn.

### Andere apparaten niet uit de accu

> **Kort:** de accu voedt deze apparaten niet; ze krijgen hun stroom uit het net (of uit de zon). Zo jaagt de accu
> niet achter korte pieken aan, en blijft de lading over voor de rest van het huis.

* **Waar:** tabblad **Instellingen → Overige apparaten niet uit de accu** (vanaf 1.21.8 een eigen groep; tot en met
  1.21.7 de kaart *EV laden: ook andere apparaten niet uit de accu* in de groep EV laden), veld *Niet uit de accu*
  (`input_text.zendure_ems_niet_uit_accu`, vanaf 1.21.6).
* **Invullen:** vermogenssensoren (W of kW), gescheiden door komma's (of puntkomma's). Achter een sensor mag een drempel
  in watt: `>1500` betekent dat het apparaat alleen boven 1500 W niet uit de accu gaat. Daaronder dekt de accu het
  gewoon.

  | Voorbeeld | Betekenis |
  |---|---|
  | `sensor.quooker_vermogen>1500` | Alleen de kookpieken van de Quooker (boven 1500 W); het warmhouden mag uit de accu |
  | `sensor.airco_vermogen` | De airco nooit uit de accu |
  | `sensor.quooker_vermogen>1500, sensor.airco_vermogen` | Allebei |

* **Wat de EMS ermee doet** (net als met de auto bij *EV laden van het net*):
  1. **Regeling:** het vermogen gaat uit de meting waarop de sets regelen (`sensor.zendure_ems_netvermogen`). De accu
     ontlaadt er dus niet voor. De ruwe meting (`sensor.zendure_ems_netmeting`) blijft gelijk.
  2. **Huisverbruik en verbruiksprofiel:** het gaat ook uit `sensor.zendure_ems_huisverbruik`, dus het profiel en de
     planner rekenen er niet mee. De planner houdt geen accu vast voor iets dat de accu toch niet voedt.
  3. **Startprofiel uit historie:** de nieuwe sensor *Nu niet uit de accu* (`sensor.zendure_ems_niet_uit_accu`) wordt
     bewaard en telt mee zodra er statistieken van zijn.
* **Let op bij zon:** draait zo'n apparaat terwijl er zonne-overschot is, dan ziet de regeling dat overschot alsof het
  apparaat er niet is. De sets laden dan wat meer, en het apparaat neemt die stroom uit het net. Dat is hetzelfde als
  bij de auto. Gebruik voor apparaten die vooral op zon draaien liever een drempel, of laat ze weg.
* **Sensor niet beschikbaar:** dan telt hij niet mee (0 W), en voedt de accu het apparaat gewoon.

### Afschalen via een script

Bij **Zonnepanelen afschalen** (tabblad Instellingen) kan het veld *Limiter-schakelaar of script*
(`input_text.zendure_ems_export_schakelaar`) vanaf 1.21.6 ook een script zijn. Bij afschalen start de EMS het script
met `blokkeren: true`, bij terugzetten met `blokkeren: false`. Hij start het alleen als de stand verandert (en één keer
na een herstart van Home Assistant), dus niet elke minuut. Voorbeeld voor een Huawei-omvormer (controleer de velden
bij *Ontwikkelhulpmiddelen → Acties*):

```yaml
script:
  huawei_export_negatieve_prijs:
    fields:
      blokkeren:
        description: true = afschalen, false = terugzetten
    sequence:
      - if: "{{ blokkeren }}"
        then:
          - action: huawei_solar.set_maximum_feed_grid_power
            data: { device_id: <jouw omvormer>, power: 0 }
        else:
          - action: huawei_solar.reset_maximum_feed_grid_power
            data: { device_id: <jouw omvormer> }
```

Vul daarna `script.huawei_export_negatieve_prijs` in bij *Limiter-schakelaar of script*. Een schakelaar
(`switch.*` of `input_boolean.*`) werkt zoals voorheen; de exportlimiet-entiteit en het extra apparaat ook.

## Kalibratie: daarna vol houden

Vanaf 1.24.3. Bij 100 % trekt het BMS de cellen van een accupack gelijk: een cel die achterloopt, haalt dan de
andere in. Dat gebeurt bij volle spanning en kost tijd. Daarom blijft een set na zijn kalibratie een tijd vol.

| Instelling | Standaard | Betekenis |
|---|---|---|
| *Daarna vol houden* | 2 uur | 0 tot 6 uur (stap 0,5). 0 = uit: de set doet direct weer mee |

**Zo werkt het:**

1. **De planner laadt eerder vol.** De laadkwartieren van een kalibratie liggen vóór *Klaar om − daarna vol
   houden*. Met *Klaar om* 07:00 en 2 uur is de set uiterlijk om 05:00 vol; om 07:00 is hij weer beschikbaar, op tijd
   voor een dure ochtend. Het attribuut `kalibratie_klaar_om` van `sensor.zendure_ems_prijsactie` toont dat moment.
2. **Bij 100 % begint het vasthouden.** De automatisering *100 % bereikt bijhouden* ziet dat de set 100 % haalt
   terwijl zijn kalibratie *Bezig* is, en zet `input_datetime.zendure_setN_vol_houden_tot` op nu + de ingestelde tijd.
3. **Tot die tijd ontlaadt de set niet,** in geen enkele modus waarin de EMS de sets aanstuurt. De andere sets dekken
   het huis; is dat te weinig, dan komt de rest van het net. Laden blijft toegestaan (de set is vol). De set gaat ook niet in diepe
   standby, zodat het BMS wakker blijft.
4. **Daarna doet hij weer gewoon mee.**

**Lukt eerder vol niet?** Is het al minder dan 30 minuten voor het eerdere moment, of is de set dan nog niet vol, dan
laadt hij door tot *Klaar om*. Het vasthouden begint vanaf het moment dat hij vol is, ook als dat in de ochtendpiek
valt: daar is de kalibratie voor.

**Alleen na een kalibratie.** Wordt een set tussendoor vol, bijvoorbeeld door de zon, dan doet hij gewoon mee. Een
zonnige dag trekt de cellen toch al gelijk.

**Te zien:** op Instellingen → Kalibratie toont *Set N volgende 100 %* dan *Vol houden tot 07:00 (cellen
gelijktrekken)* en de *Status* *Vol houden: set 2 tot 07:00*. *Waarom dit plan* (Overzicht, groep Planner) noemt de
kalibratie en de set die wordt vastgehouden.

**Eerder stoppen:** zet `input_datetime.zendure_setN_vol_houden_tot` (in Instellingen → Apparaten en diensten →
Entiteiten) op een tijd in het verleden.

**Wanneer is het nuttig?** Kijk bij *Grenzen set N: accupacks* naar het celverschil. Loopt één pack bij een lage
laadstand steeds verder op (*Lichte onbalans* of *Onbalans*), dan helpt een volle lading met rust erna. Blijft het
verschil ook vlak na een volle lading groot, dan is het pack zelf waarschijnlijk niet in orde.

## Kalibratie: een set haalt tussendoor al 100 %

Met *Volladen naar 100 %* kies je wanneer de sets naar 100 % laden, zodat het BMS zijn SOC kan ijken. Elke set wordt
apart bekeken, met zijn eigen datum *Set N laatst 100 %*. Bij *Wekelijks*, *Elke 2 weken* of *Elke 3 weken* is een set
op de gekozen dag aan de beurt als hij minstens 7 × aantal weken − 1 dag geen 100 % heeft gehaald (6, 13 of 20
dagen). Die ene dag marge is er omdat een kalibratie vaak pas in de nacht na de gekozen dag klaar is (tot *Klaar om*):
zo blijft een vaste ronde precies 1, 2 of 3 weken. Het aantal dagen telt tot het begin van die dag en wordt naar boven
afgerond. De gekozen dag valt nooit op of na *Uiterlijk na* (standaard 28 dagen): zou de volgende gekozen dag te laat
zijn, dan doet de set al mee op de laatste gekozen dag daarvoor. *Uiterlijk na* blijft het vangnet als een kalibratie
mislukt.

**Voorbeeld:** *Elke 3 weken* op *zondag*, *Uiterlijk na* 28 dagen. Beide sets waren op vrijdag 13 november voor het
laatst vol. Set 2 haalt op woensdag 2 december door de zon al 100 %.

![Tijdlijn: set 2 haalt op 2 december 100 % door de zon, slaat daardoor de kalibratie van 6 december over en doet op 27 december weer mee](docs/kalibratie-voorbeeld.png)

* **Set 1** volgt het schema. Op 15, 22 en 29 november is hij te vroeg (2, 9 en 16 dagen). Op zondag 6 december zijn
  het 23 dagen: hij laadt naar 100 % en is in de nacht naar maandag 7 december klaar. Daarna is hij op 13 en
  20 december te vroeg (6 en 13 dagen) en op 27 december (20 dagen) weer aan de beurt.
* **Set 2** haalt op 2 december 100 %. De automatisering *100 % bereikt bijhouden* zet *Set 2 laatst 100 %* binnen
  2 minuten op 2 december; het maakt niet uit hoe de 100 % ontstond. Dat telt als kalibratie. Op 6 december zijn het
  pas 4 dagen: set 2 slaat deze ronde over en alleen set 1 laadt. Op 13 en 20 december zijn het 11 en 18 dagen (te
  weinig), op 27 december 25 dagen: dan is set 2 aan de beurt, nog voor *Uiterlijk na* (28 dagen).
* **Gevolg:** set 2 slaat één ronde over en loopt op 27 december weer gelijk met set 1. De *Status* toont steeds de
  eerstvolgende datum van alle sets samen (hier *Volgende: zo 06-12*). Per set staat het op de regel
  *Set N volgende 100 %*: op 2 december *zo 06-12 (over 4 dagen)* voor set 1 en *zo 27-12 (over 25 dagen)* voor set 2.
* **Toch op 6 december laten meedoen:** zet *Set 2 laatst 100 %* met de hand terug op 13 november. Dan doet set 2 op
  6 december weer mee (hij is dan al bijna vol, dus dat kost weinig).
* **Waar ligt de grens?** Een set doet mee op de eerste gekozen dag die minstens 20 dagen na zijn laatste 100 % ligt.
  Vol op maandag 16 november of eerder (bijvoorbeeld de kalibratie van zondag 15 november, klaar om 04:46):
  6 december. Vol tussen 17 en 23 november: 13 december. Vol tussen 24 en 30 november: 20 december.

## Kalibratie: één set apart

Vanaf 1.26.0. Soms wil je één set eerder vol hebben dan het schema, bijvoorbeeld omdat één accupack een groot
celverschil heeft. Dat kan zonder de andere sets mee te nemen:

* **Knop *Set N kalibreren vannacht*** (Overzicht → *Kalibratie* en Instellingen → *Kalibratie*): zet de eigen
  kalibratiedatum van die set op vandaag. De planner laadt de set in de goedkoopste momenten van vandaag en de nacht
  erna naar 100 %, uiterlijk tot *Klaar om*. Daarna geldt *Daarna vol houden* zoals bij elke kalibratie.
* **Eigen datum** *Set N eigen kalibratiedatum*: kies een dag vooruit. *Set N volgende 100 %* toont dan
  *(eigen datum)*.
  De datum 1-1-2000 betekent *geen eigen datum*; daar zet de EMS het veld na de installatie of update op.
* Dit werkt ook als *Volladen naar 100 %* op *Uit* staat. Haalt de set die dag al 100 %, dan is hij klaar.
* Na de kalibratie telt de set gewoon weer mee in het schema, met de nieuwe datum *Set N laatst 100 %*.

## Veiligheidsbewaking

Vanaf 1.26.0, gebaseerd op *Centraal Alarm: Zendure Veiligheid* van het forum. De bewaking leest alleen het rapport
van elke set en de [fysieke volgorde van de accupacks](#fysieke-volgorde-van-de-accupacks); ze stuurt niets aan.

### Wat er gecontroleerd wordt

| Controle | Wat er gemeten wordt | Alarm / herstel (standaard) |
|---|---|---|
| Stroom onder accu 1 | De stroom door de eerste verbinding onder accu 1: de som van de stroom van alle packs eronder | Per set, standaard per type (zie hieronder) |
| Spanningsval | Het spanningsverschil tussen twee packs naast elkaar, min het verschil dat in rust is geleerd; telt alleen boven *Spanningsval telt vanaf* (12 A) | 0,4 / 0,3 V |
| Temperatuurverschil accu 1 | Accu 1 tegenover het koudste andere pack | 7 / 5 °C |
| Temperatuurverschil overige packs | Warmste min koudste van de andere packs (zonder volgorde: alle packs, met de grens van accu 1) | 5 / 3,5 °C |
| Warmste pack | De hoogste packtemperatuur | 42 / 38 °C |
| Omvormer | De temperatuur van de omvormer (`hyperTmp`) | 60 / 55 °C |
| Celdelta | Het grootste verschil tussen de hoogste en laagste cel in een pack | 140 / 110 mV |

**Stroomgrens per type.** Laat je de stroomgrens van een set op 0 staan, dan gebruikt de EMS de standaard voor dat
type: **2400 AC** 60 / 55 A (Zendure: 60 A laden, 54,17 A ontladen); **2400 AC+** en **2400 Pro** 45 / 40 A: daar is accu 1
de ingebouwde accu en loopt de stroom eronder door de uitbreidingspoort (maximaal 1.920 W, ongeveer 40 A bij 48 V en
45 A bij 42 V). Een ander type (bijvoorbeeld een Mix) krijgt 60 / 55 A en een waarschuwing in de installatiecheck: vul
dan zelf een grens in. Een set met één pack heeft geen verbinding onder accu 1; daar doet deze controle niets.

### Status, alarm en herstel

Per set is er een sensor `sensor.zendure_setN_veiligheid`:

* **OK**: alle waarden onder de herstelgrenzen.
* **Verhoogd**: onder de alarmgrenzen, maar een waarde zit nog boven zijn herstelgrens.
* **Alarm**: een waarde boven zijn alarmgrens (attribuut `oorzaken`).
* **Uit**, **Niet ingesteld** (geen IP-adres) of **Geen gegevens**.

Staat een set langer dan *Alarm na* (standaard 10 minuten) op *Alarm*, dan volgt een melding in Home Assistant en, als
ingevuld, op je telefoon (op een iPhone als tijdgevoelige melding). De oorzaak komt ook in *Laatste oorzaak*. De melding
verdwijnt als de set langer dan *Herstel na* (standaard 5 minuten) op *OK* staat. Doordat de herstelgrenzen lager
liggen, gaat een melding niet steeds aan en uit rond één waarde.

### Instellen (Instellingen → Veiligheid)

* **Veiligheidsbewaking**: de hele bewaking aan of uit (standaard aan). Uit = geen controles, geen leerstap, geen meldingen.
* **Meldingen naar telefoon**: de notify-dienst van de Companion-app, bijvoorbeeld `notify.mobile_app_telefoon`
  (zonder `notify.` mag ook). Leeg = alleen een melding in Home Assistant. Met *Testmelding* krijg je meteen een
  melding met de actuele waarden van elke set.
* **Bewaking set N**: per set aan of uit, met de status en de actuele waarden eronder.
* **Controles**: elke controle apart aan of uit, voor alle sets samen.
* **Grenzen (alle sets)**: alarm- en herstelgrens per controle, *Spanningsval telt vanaf* en de wachttijden.
* **Stroomgrens per set**: alarm en herstel; 0 = standaard voor het type. Daaronder de grens die nu geldt.

### Spanningsval leren

Twee packs naast elkaar hebben ook zonder stroom een klein spanningsverschil, door meetafwijkingen en kleine
SOC-verschillen. De automatisering *veiligheid, spanningsverschil in rust leren* legt dat elke 5 minuten vast als alle
packs van een set (bijna) geen stroom voeren, als lopend gemiddelde. Pas als een set een keer 5 minuten stil heeft
gestaan, wordt de spanningsval gecontroleerd; tot die tijd staat bij de waarden *nog niet geleerd*. Zonder ingevulde
volgorde van de accupacks worden stroom en spanningsval niet gecontroleerd (de installatiecheck waarschuwt dan); de
temperatuur- en celcontroles werken wel.

## Automatiseringen in het package

`packages/zendure_ems.yaml` maakt de volgende 24 automatiseringen aan. Je vindt ze onder
*Instellingen → Automatiseringen en scènes*; ze beginnen allemaal met *Zendure EMS:*. Omdat ze in het package
staan, kun je ze daar niet bewerken (wel aan- en uitzetten en de traces bekijken). Dit overzicht staat ook in hoofdstuk 13 van de handleiding.

| Automatisering | Wanneer | Wat ze doet |
|---|---|---|
| **regeling** | Bij elke nieuwe meterwaarde en in elk geval elke 5 s | Het hart van het package: rekent met de PD-regelaar het vermogen per set uit (nul op de meter en prijsacties) en stuurt de opdrachten naar de sets. |
| **andere sturing op een set melden** | Als de regeling bij een set een limiet ziet die hij niet zelf schreef | Telt hoe vaak een andere sturing (Zendure-app, andere integratie) een set aanstuurt; vanaf 3 keer in 10 minuten een melding, die vanzelf verdwijnt (vanaf 1.24.0). |
| **sets op 0 W bij vrijgeven of afsluiten** | Modus wordt *Niet aansturen*, of Home Assistant stopt | Geeft alle sets eenmalig 0 W, zodat ze niet op het laatste vermogen blijven doorlopen. |
| **SOC-grenzen naar de sets schrijven** | 5 s na het wijzigen van een min/max SOC, en elke 10 min | Schrijft min/max SOC naar de sets zelf (blijft bewaard na een herstart), alleen als de waarde in de set afwijkt. |
| **standaardwaarden instellen** | Bij het starten van Home Assistant, of als je *standaardwaarden ingesteld* uitzet | Zet bij de eerste installatie eenmalig alle instellingen op hun standaardwaarde. Uitzetten van de schakelaar = opnieuw beginnen. |
| **velden na een update instellen** | Bij het starten van Home Assistant en elke 10 min | Geeft na een update alleen de nieuwe velden eenmalig hun standaardwaarde en toont een melding met de wijzigingen. Bestaande instellingen blijven ongewijzigd. |
| **modus vóór laden/ontladen met vol vermogen onthouden** | Modus wordt *Laden (vol vermogen)* of *Ontladen (vol vermogen)* | Onthoudt de modus van daarvoor, zodat het package daar later naar terug kan. |
| **na laden/ontladen met vol vermogen terug naar de vorige modus** | Accu 2 minuten vol (bij laden) of leeg tot min SOC + reserve (bij ontladen) | Zet de modus terug op de onthouden modus, of op *Nul op de meter*. |
| **100 % bereikt bijhouden** | Elke 2 min | Legt per set de datum vast waarop de accu voor het laatst 100 % bereikte (BMS-kalibratie). Je kunt de datum ook zelf invullen. Vanaf 1.24.3: was het een kalibratie, dan zet hij ook *vol houden tot* (nu + *Daarna vol houden*). |
| **rendement meten van vol tot vol** | Een set bereikt 100 % (vanaf een geldige SOC onder 100 %) | Rekent het rendement heen en terug van die set uit over de periode sinds de vorige keer 100 % (energie ontladen ÷ geladen) en houdt het gemiddelde bij (vanaf 1.20.0). Zie [Nieuw in versie 1.20.0](#nieuw-in-versie-1200-rendement-per-set-zelf-meten-van-vol-tot-vol). |
| **smartMode (RAM) bewaken** | Elke minuut, en als *limieten naar flash schrijven* uitgaat | Zet smartMode weer op 1 als de firmware hem op 0 heeft gezet terwijl de regeling actief is, zodat limieten naar het RAM gaan en niet naar het flashgeheugen. |
| **sets in standby na inactiviteit** | Een set staat langer dan *standby na inactiviteit* (minuten) op 0 W (de limiet van zijn huidige richting is 0) | Zet die set eenmalig in standby (smartMode 0, beide limieten 0) zodat hij minder verbruikt. Vraagt de regeling weer vermogen, dan gaat de set met smartMode 1 weer aan. Slaat sets met *Geen diepe standby* aan over (vanaf 1.21.3) en sets die de firmware aan het kalibreren is (vanaf 1.21.4). |
| **standby terugdraaien bij netverbruik** | Een set neemt langer dan een minuut meer dan 15 W op, en elke 5 min | Staat die set in standby (smartMode 0, beide limieten 0), dan krijgt hij smartMode 1 terug en gaat *Geen diepe standby* aan, zodat hij voortaan zonder standby op 0 W blijft (vanaf 1.21.3). Staat het offgrid-stopcontact aan, dan noemt ze dat als oorzaak in het logboek en een melding (vanaf 1.21.4). Zie [Offgrid-stopcontact en energieverbruik](#offgrid-stopcontact-en-energieverbruik). |
| **bewaking (firmwarefout, celbalans, hartslag)** | Bij het starten van Home Assistant, als de firmwarefout of de hartslag verandert, en als de celbalans 30 minuten op *Onbalans* staat | Maakt een melding bij een firmwarefout, bij langdurige onbalans van de cellen en als de regeling niet meer loopt; haalt die weg zodra het probleem weg is (vanaf 1.21.5). Zie [Diagnose per set](#diagnose-per-set). |
| **invoervelden opschonen** | Je vult een veld met een entiteit in (netmeter, prijs, zon, EV, niet uit de accu, afschalen, historie, werkdag) | Zet de inhoud om naar kleine letters zonder spaties als dat nodig is, bijvoorbeeld *Sensor .solcast_pv* → *sensor.solcast_pv*, en zet een regel in het logboek (vanaf 1.21.6). |
| **lege invoervelden leeg tonen** | Bij het starten van Home Assistant | Maakt een tekstveld dat nooit is ingevuld (toestand `unknown`) echt leeg, zodat er geen *unknown* in het veld staat (vanaf 1.24.2). |
| **set na laden met vol vermogen terug naar Volgt EMS-modus** | Een set in de eigen modus *Laden (vol vermogen)* staat 2 minuten op zijn *Max SOC* | Zet alleen die set terug op *Volgt EMS-modus* en maakt een melding (vanaf 1.21.7). Zie [Eén set laden met vol vermogen](#eén-set-laden-met-vol-vermogen). |
| **profiel activeren** | Je kiest een profiel in de keuzelijst | Zet de instellingen van dat profiel (modus, slim laden/ontladen, prijsdrempels, minimale winst, slijtage, afschalen; een eigen profiel ook *minimale winst bij vasthouden* en *zon slim verdelen*) en zet de keuzelijst terug op *Kies een profiel*. |
| **zonnepanelen afschalen bij negatieve prijs** | Bij wijziging van terugleverprijs, gemiddelde SOC of afschaalinstellingen, elke minuut en bij het starten | Schaalt bij een negatieve prijs de omvormer af naar het huisverbruik en zet een extra apparaat op zijn afgeschaalde limiet (direct, of pas als alle sets vol zijn). Zet alles terug zodra de prijs weer boven de drempel komt. |
| **doel netvermogen na het einde van salderen** | Op 1 januari 2027 om middernacht (en bij het starten van Home Assistant in 2027) | Zet eenmalig *Doel netvermogen* op *Doel netvermogen na salderen* (standaard 20 W) en maakt een melding, alleen als *Salderen* op *Automatisch (t/m 2026)* staat. Daarna doet ze niets meer (vanaf 1.22.3). Zie [Teruglevering na salderen](#teruglevering-na-salderen). |
| **veiligheid, spanningsverschil in rust leren** | Elke 5 min, als de veiligheidsbewaking aan staat | Leert per set het spanningsverschil tussen twee packs naast elkaar als de packs geen stroom voeren (vanaf 1.26.0). Zie [Veiligheidsbewaking](#veiligheidsbewaking). |
| **veiligheidsalarm** | Een set staat langer dan *Alarm na* op *Alarm*, of langer dan *Herstel na* weer op *OK* | Maakt de melding (Home Assistant en telefoon) en haalt hem weer weg (vanaf 1.26.0). |
| **accupack meldt misbruik** | De tellers voor diep ontladen, overladen of tijd buiten het temperatuurbereik van een set lopen op | Maakt een melding met de waarden per pack; alleen packs met nieuwere firmware sturen die tellers mee (vanaf 1.26.0). |
| **seizoen** | Bij een andere keuze in *Seizoen*, dagelijks op de controletijd (standaard 20:00), na het activeren van een profiel, bij een gewijzigde seizoenswaarde en bij het starten | Zet *Minimale winst per kWh* en *Slijtagekosten per kWh* op de waarden van het actieve seizoen. Op *Automatisch* kiest ze winter of zomer met het verwachte zonoverschot morgen. Doet niets als *Seizoen* op *Uit* staat. Zie [Seizoen (winter en zomer)](#seizoen-winter-en-zomer). |

Daarnaast zijn er 7 scripts (*Instellingen → Automatiseringen en scènes → Scripts*), te starten met de knoppen op het
dashboard:

| Script | Knop | Wat het doet |
|---|---|---|
| **huidige instellingen opslaan als mijn profiel** | *Opslaan als mijn profiel 1 / 2* (Modus en profiel) | Bewaart modus en profielwaarden in *Mijn profiel 1* of *2* |
| **startprofiel uit historie opbouwen** | *Startprofiel uit historie opbouwen* (Planner) | Bouwt het verbruiksprofiel uit de statistiek van Home Assistant (standaard 28 dagen) |
| **zonnecorrectie opnieuw leren** | *Zonnecorrectie opnieuw leren* (Zonnecorrectie) | Begint het leren van de zonnecorrectie opnieuw |
| **voorstellen van de installatiecheck overnemen** | *Voorstellen overnemen* (Installatie) | Vult de gevonden sensoren in, alleen in velden die leeg zijn of niet werken (vanaf 1.25.0) |
| **aanbevolen instellingen toepassen** | *Aanbevolen instellingen toepassen* / *Terugzetten naar aanbevolen* | Zie [Installatiecheck en aanbevolen instellingen](#installatiecheck-en-aanbevolen-instellingen) (vanaf 1.25.0) |
| **één set kalibreren** | *Set N kalibreren vannacht* (Kalibratie) | Zet de eigen kalibratiedatum van die set op vandaag (vanaf 1.26.0). Zie [Kalibratie: één set apart](#kalibratie-één-set-apart) |
| **veiligheid testmelding** | *Testmelding* (Veiligheid) | Stuurt een melding met de actuele waarden van elke set, in Home Assistant en naar de telefoon (vanaf 1.26.0) |

Zet je een van deze automatiseringen uit, dan valt de bijbehorende functie weg. Zet **regeling** alleen uit als je
de sets tijdelijk helemaal niet wilt aansturen; de modus *Niet aansturen* is daarvoor meestal de betere keuze.

## Eerste keer testen

1. Laat de modus op **Niet aansturen** en vul de IP-adressen van de sets in. Loop de *Installatiecheck* na (blok
   *Installatie* op het Overzicht of *Instellingen → Installatiecheck*) en neem de voorstellen over, of vul de velden
   zelf in. Gebruik hier nog **niet** *Aanbevolen instellingen toepassen*: die zet de modus meteen op *Nul op de
   meter*, en je wilt eerst met lage vermogens testen. Controleer op het dashboard dat SOC, vermogen en temperatuur
   van elke set kloppen.
2. Zet bij elke set *Max laadvermogen* en *Max ontlaadvermogen* op bijvoorbeeld 300 W.
3. Kies **Nul op de meter** en kijk een paar minuten naar de grafiek *Vermogen*: het netvermogen moet
   rond 0 W gaan liggen en de status moet kloppen.
4. Verhoog daarna stap voor stap de vermogens. Slingert het netvermogen? Verlaag dan *Kp*
   (bijvoorbeeld 0,5), of zet *Wachttijd automatisch* uit en verhoog *Wachttijd na opdracht* (bijvoorbeeld 6 s).
   Reageert het te traag? Verhoog *Kp* (max ~0,8).
5. Pas daarna **Prijsgestuurd** inschakelen (of nu *Aanbevolen instellingen toepassen*, en na een dag
   *Prijsgestuurd*). De groep *Planner (per kwartier)* op het Overzicht toont per uur de prijs en de geplande acties,
   met *Waarom dit plan* erbij.

Klopt het teken van de netmeter niet (de accu ontlaadt bij teruglevering)? Zet dan direct de modus op
**Uit (stand-by)** en schakel *Netmeter omkeren* in.

## Teruglevering na salderen

Op 1 januari 2027 stopt salderen. Vanaf dan rekent de EMS met een eigen **terugleverprijs**: wat je per kWh krijgt
voor stroom die je aan het net levert. De planner gebruikt die prijs om te kiezen tussen zon opslaan, zon
terugleveren en verkopen uit de accu. De instellingen staan op **Instellingen → Teruglevering**.

| Instelling | Betekenis |
|---|---|
| *Salderen* | *Automatisch (t/m 2026)*: salderen tot en met 2026, daarna de terugleverprijs. *Aan*: altijd salderen (terugleverprijs = afnameprijs). *Uit*: nu al de terugleverprijs |
| *Kale-prijssensor* | Sensor met de kale beursprijs, bijvoorbeeld `sensor.nordpool_kwh_nl_eur_3_10_0`. Leeg: de EMS rekent de kale prijs terug uit de afnameprijs met *Energiebelasting* en *Inkoopvergoeding* |
| *Btw over terugleververgoeding* | De kale prijs × 1,21 |
| *Vaste vergoeding* | Vast bedrag per kWh erbij (bijvoorbeeld de inkoopvergoeding van Zonneplan, 0,02), of eraf met een negatief getal bij terugleverkosten. Bij *Bloktarief* is dit de hele terugleverprijs |
| *Vaste vergoeding alleen overdag* (vanaf 1.21.2) | De vaste vergoeding alleen tussen zonsopkomst en zonsondergang. Doet niets bij *Bloktarief* |
| *Terugleverbonus* | Percentage erbij, alleen als de prijs positief is (Zonneplan: 10 %) |
| *Bonus alleen overdag* | De bonus alleen tussen zonsopkomst en zonsondergang |

**De berekening per kwartier:**

1. de kale prijs (uit de *Kale-prijssensor*, of teruggerekend uit de afnameprijs; bij *Bloktarief* 0);
2. × 1,21 als *Btw over terugleververgoeding* aan staat;
3. plus de *Vaste vergoeding*, met *Vaste vergoeding alleen overdag* aan alleen overdag;
4. × (1 + *Terugleverbonus*), alleen als het resultaat positief is, met *Bonus alleen overdag* aan alleen overdag.

*Overdag* is van zonsopkomst tot zonsondergang (`sun.sun`), per kwartier bepaald op het midden van het kwartier.

**Voorbeeld Zonneplan vanaf 2027** (marktprijs + Zonnebonus, geen terugleverkosten): kale-prijssensor ingevuld, *Btw*
aan, *Vaste vergoeding* 0,02, *Vaste vergoeding alleen overdag* aan, *Terugleverbonus* 10 %, *Bonus alleen overdag*
aan. Bij een kale prijs van 0,12 €/kWh:

| Moment | Berekening | Terugleverprijs |
|---|---|---|
| 15:00 (zon op) | (0,12 × 1,21 + 0,02) × 1,10 | 0,182 €/kWh |
| 20:00 (zon onder) | 0,12 × 1,21 | 0,145 €/kWh |
| 20:00, schakelaar uit | 0,12 × 1,21 + 0,02 | 0,165 €/kWh |

Niet meegenomen: het maximum van 7.500 kWh per jaar waarover Zonneplan de Zonnebonus betaalt. Daarboven telt de EMS
de bonus nog steeds mee; bij een gewone thuisinstallatie kom je daar niet aan.

**Doel netvermogen na salderen** (vanaf 1.22.3, Instellingen → *Regeling (geavanceerd)*, standaard 20 W). Tijdens
salderen is een *Doel netvermogen* van 0 W het voordeligst: een beetje teruglevering kost niets, en de accu dekt het
hele huis. Na salderen levert teruglevering alleen de terugleverprijs op, en is een klein doel boven 0 beter (met
*Snel terugregelen* aan 10 tot 20 W, zonder 40 W bij een dode zone van 35 W). Staat *Salderen* op *Automatisch (t/m
2026)*, dan zet de automatisering *doel netvermogen na het einde van salderen* op 1 januari 2027 om middernacht
eenmalig *Doel netvermogen* op deze waarde en maakt ze een melding. Was Home Assistant toen uit, dan gebeurt het bij
de eerste start in 2027. Daarna kun je *Doel netvermogen* weer vrij aanpassen; de automatisering doet het niet nog
eens. Met *Salderen* op *Aan* of *Uit* verandert er niets.

**Controleren:** het attribuut `opbouw` van `sensor.zendure_ems_terugleverprijs` laat zien hoe de prijs is opgebouwd,
bijvoorbeeld *Nordpool (kale prijs), btw, + 0.02 €/kWh overdag, bonus 10 % overdag*. Hetzelfde staat onder de kop
van de plannertabel.

## Grafieken op Statistieken

Vanaf 1.22.0 tekent het dashboard alle grafieken op het tabblad **Statistieken** met de HACS-kaart [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card)
(`type: custom:plotly-graph`). De kaart is open source (MIT) en gebruikt de grafiekbibliotheek Plotly.js.

| Blok | Grafiek | Wat je ziet |
|---|---|---|
| Plan over de dag | *Prijs, laden en ontladen* | Links in kW: geplande balken per kwartier (netladen groen boven de nullijn, accu ontladen oranje en verkopen paars eronder) en het gemeten accuvermogen (gemiddelde per 5 minuten, vanaf 1.22.1). Rechts in €/kWh: de gemeten prijs, de prijs uit het plan en de terugleverprijs. 16 uur terug en 20 uur vooruit, met een rode streep op *Nu* |
| Plan over de dag | *Verbruik, zon en laadtoestand* | Links in W: verwacht verbruik en verwachte zon (vlakken) met het gemeten huisverbruik en de gemeten zon (gemiddelde per 5 minuten, vanaf 1.22.1). Rechts: de verwachte en gemeten SOC in % |
| Uurprijzen vandaag en morgen | *Vandaag*, *Morgen* | Zie [Uurprijzen vandaag en morgen](#uurprijzen-vandaag-en-morgen) |
| Geleerd verbruik | *Verbruiksprofiel* | Het geleerde werkdag- en weekendprofiel per kwartier, met het gemeten kwartiergemiddelde van vandaag als grijze staven |
| Prijsverwachting | *Prijsverwachting (72 uur)* | Links in €/kWh de bekende prijs en de verwachting; de geplande laadmomenten als lichte groene banden over de volle hoogte (in de stand *Alleen tonen* ook *Zou laden* in blauw). Vanaf 1.26.0 zonder kW-as rechts |
| Relais en kalibratie | *Relaisschakelingen per dag*, *Kalibraties* | Per set uit de statistieken (hoogste waarde per dag, 60 dagen): schakelingen met een stippellijn op 100, en de hoogste SOC per dag (groen bij 100 %) |

**Zelf aanpassen:** de grafieken staan in `dashboards/dashboard.yaml` (bron: `generator/statistieken.yaml` en, voor
de uurprijzen, `generator/dashboard.py`). Let bij een eigen grafiek op:

* **Geef elke reeks een vaste as**, `yaxis: y` (links) of `yaxis: y2` (rechts, met `overlaying: y` in de layout).
  Zonder vaste as zet Plotly Graph Card elke eenheid op een eigen as. Dan kan de hele grafiek leeg blijven.
* Gegevens uit een attribuut (bijvoorbeeld de planning) haal je op met een filter `fn`, dat `xs` en `ys` teruggeeft.
  De huidige attributen staan in `meta`:
  ```yaml
  - entity: sensor.zendure_ems_planning
    name: Prijs (plan)
    yaxis: y2
    line:
      shape: hv
    filters:
      - fn: |-
          ({ meta }) => {
            const k = (meta && meta.komende) || [];
            return { xs: k.map(q => new Date(q.s * 1000)), ys: k.map(q => q.p) };
          }
  ```
* Een sensor die elke paar seconden verandert, laad je sneller uit de statistieken: `statistic: mean` en
  `period: 5minute` bij de reeks (de sensor moet `state_class: measurement` hebben). Zo doen *Accu gemeten* en
  *Zon gemeten* het sinds 1.22.1.
* De streep *Nu* is een eigen reeks zonder entiteit (`entity: ''`) op een verborgen as `y9`.
* Schrijf `'y'` in YAML met aanhalingstekens: zonder leest Home Assistant `y` als *true*.

Meer opties staan in de documentatie van [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card).

## Uurprijzen vandaag en morgen

Vanaf 1.21.0 staat op het tabblad **Statistieken** het blok *Uurprijzen vandaag en morgen*, direct onder
*Plan over de dag*. Tik op de kop om het open of dicht te klappen. Na de update naar 1.21.0 staat het één keer open.

* **Twee staafgrafieken:** *Vandaag* (met een streep op *Nu*) en *Morgen*. Per uur staan er twee staven: de
  inkoopprijs (oranje) en de verkoopprijs (paars). Elk uur is het gemiddelde van de kwartieren van dat uur.
* **Omschrijving tot en met 2026:**
  * *Inkoop*: de prijs die je betaalt. Zolang je saldeert, levert teruglevering precies hetzelfde op, dus dit is ook je
    verkoopprijs in 2026 (tot 1.24.1 heette deze reeks *Inkoop 2026 en 2027 / verkoop 2026*).
  * *Verkoop 2027*: wat teruglevering in dezelfde uren zou opleveren zonder salderen. Zo zie je nu al hoeveel minder
    terugleveren vanaf 2027 oplevert.
* **Omschrijving vanaf 2027:** *Inkoop* en *Verkoop* met het lopende jaar erachter (*Inkoop 2027*, *Verkoop 2027*;
  in 2028 *Inkoop 2028*, *Verkoop 2028*, enzovoort). Het dashboard wisselt vanzelf op 1 januari.
* **Hoe de verkoopprijs berekend wordt:** met dezelfde regel als de planner na het einde van salderen, en met je
  instellingen bij *Instellingen → Teruglevering*:
  1. de kale prijs uit de *Kale-prijssensor*. Zonder die sensor rekent de EMS hem terug uit de
     afnameprijs: (prijs − energiebelasting − inkoopvergoeding) ÷ 1,21. Met *Prijsbron* *Bloktarief* is de kale
     prijs 0, zodat alleen de vaste vergoeding telt;
  2. × 1,21 als *Btw over terugleververgoeding* aan staat;
  3. plus de *Vaste vergoeding* (of min de terugleverkosten), met *Vaste vergoeding alleen overdag* aan (vanaf
     1.21.2) alleen tussen zonsopkomst en zonsondergang;
  4. plus de *Terugleverbonus* in procent, alleen als het resultaat positief is, en met *Bonus alleen overdag* aan
     alleen tussen zonsopkomst en zonsondergang.

  Zie ook [Teruglevering na salderen](#teruglevering-na-salderen).

  Staat *Salderen* vanaf 2027 op *Aan*, dan is de verkoopprijs gelijk aan de inkoopprijs, net als in de planner.
* **Morgen leeg:** de prijzen van morgen worden meestal rond 13:00 bekend. Tot dan blijft *Morgen* leeg en staat onder
  de grafieken *De prijzen van morgen zijn er nog niet*.
* **Sensor `sensor.zendure_ems_uurprijzen`:** wordt elke 5 minuten bijgewerkt, samen met de planner. De toestand is
  het huidige jaar (daarmee kiest het dashboard de omschrijving). Het attribuut `uren` bevat per uur van vandaag en
  morgen, ook de uren die al voorbij zijn:

  | Veld | Betekenis |
  |---|---|
  | `t` | begin van het uur (Unix-tijd in seconden) |
  | `p` | inkoopprijs in €/kWh |
  | `x` | verkoopprijs zonder salderen in €/kWh |

  Een uur zonder prijs ontbreekt. De sensor werkt met elke prijsbron: Nordpool, Zonneplan, ENTSO-e en Bloktarief.
  Je kunt hem ook in eigen kaarten of automatiseringen gebruiken, bijvoorbeeld
  `{{ state_attr('sensor.zendure_ems_uurprijzen', 'uren') | map(attribute='x') | max }}` voor de hoogste
  verkoopprijs van vandaag en morgen.

## Prijsverwachting: verder vooruitkijken

Vanaf 1.23.0. De day-ahead-prijzen voor morgen komen rond 13:00. Daarvoor weet de planner niets van morgen, en hij kan
dus ook niet vooruit plannen voor een dure ochtend of avond morgen. Met een verwachting van de day-ahead-prijs kijkt hij
standaard 72 uur vooruit.

**1. Een verwachting ophalen.** Zet `packages/zendure_ems_prijsverwachting.yaml` naast `zendure_ems.yaml` in
`config/packages/` en herstart Home Assistant. Het maakt `sensor.epex_prijsverwachting`, die elk uur de verwachting
van EPEX Predictor (gratis, geen account) ophaalt: per kwartier de kale prijs in €/kWh, tot 120 uur vooruit. Voor een
andere marktzone verander je `region=NL` (bijvoorbeeld `BE`). Liever een andere bron? De HACS-integratie *EPEX Spot*
(bijvoorbeeld met energyforecast.de) werkt ook: vul dan de sensor van die integratie in.

**2. Instellen** (Instellingen → *Prijssturing*):

| Instelling | Standaard | Betekenis |
|---|---|---|
| *Prijsverwachting in de planner* | Uit | *Uit*, *Alleen tonen* (proef, de regeling gebruikt hem niet) of *Gebruiken* |
| *Prijsverwachting-sensor* | leeg | Bijvoorbeeld `sensor.epex_prijsverwachting` |
| *Vooruitkijken tot* | 72 uur | 36 tot 120 uur. Verder vooruit kost meer rekenwerk en de verwachting wordt onzekerder |
| *Vertrouwen in de verwachting* | 70 % | Hoeveel van de verwachte schommeling de planner gelooft: 100 % = de verwachting zoals hij is, 0 % = alleen het gemiddelde |

**3. Eerst meekijken.** Zet de stand op *Alleen tonen*. Elk kwartier rekent *Zendure EMS planner met verwachting*
(`sensor.zendure_ems_planner_met_verwachting`) het plan met de verwachting uit: status = de actie die hij nu zou doen,
attributen `reden`, `laadmomenten`, `gepland_netladen_kwh`, `verkoopmomenten`, `zelfde_actie` (gelijk aan de echte
prijsactie?) en `laadmomenten_nu` (die van het echte plan). Vergelijk een paar dagen. Ziet het er goed uit, zet dan de
stand op *Gebruiken*. Zet `sensor.zendure_ems_planner_met_verwachting` in de recorder-exclude (het recorderpakket doet
dat al).

**De grafiek *Prijsverwachting (72 uur)*** (Statistieken) volgt de stand (vanaf 1.24.2). Bij *Alleen tonen* staan
de proefreeksen erin: *Prijs (verwachting, proef)* en *Zou laden (proef)*, naast het echte plan. Bij *Gebruiken* zit
de verwachting in het plan zelf en staan er alleen *Prijs (bekend)*, *Prijs (verwachting)* en *Laden (plan)*.

**Hoe de planner de verwachting gebruikt:**

* **Na de bekende prijzen.** Alleen kwartieren waarvan de echte prijs nog niet bekend is, krijgen een verwachte prijs.
  Bekende prijzen gaan altijd voor; om 13:00 vervangen de echte prijzen van morgen de verwachting vanzelf.
* **Omrekenen naar wat je betaalt.** De verwachting is een kale beursprijs. De EMS vergelijkt hem met de kwartieren
  waarvan de echte prijs al bekend is en kiest *prijs = 1,21 × kaal + opslag* (of *1 × kaal + opslag* als je
  prijssensor geen btw rekent), met de opslag die daar het best past. Is er geen overlap, dan neemt hij
  *Energiebelasting* + *Inkoopvergoeding*. Het resultaat staat in het attribuut `verwachting` van
  `sensor.zendure_ems_prijsactie`: bron, aantal kwartieren, tot wanneer, factor, opslag en hoe goed de ijking paste.
* **Vertrouwen** (vanaf 1.23.2 alleen voor dure uren). Een verwachte prijs **boven** het gemiddelde wordt
  *gemiddelde + vertrouwen × (prijs − gemiddelde)*: een verwachte piek van € 0,30 boven het gemiddelde telt bij 70 % als
  € 0,21. Zo laadt de planner alleen bij voor een verwachte piek als het verschil ook na die demping de minimale winst,
  het rendementsverlies en de slijtage dekt. Een verwachte prijs **onder** het gemiddelde blijft zoals hij is: een
  goedkope nacht wordt niet duurder gemaakt dan verwacht.
* **Zon.** Voor een dag zonder zonneverwachting neemt de planner de zon van hetzelfde kwartier een dag (of twee)
  eerder.
* **Herkennen in het plan.** In de planning (`sensor.zendure_ems_planning`, attribuut `komende`) hebben verwachte
  kwartieren `f: true`. Houdt de accu lading vast voor een verwacht duur kwartier, dan zegt de reden
  *Accu bewaard voor … (verwachte prijs)*.
* **Niet bij Bloktarief:** daar zijn de prijzen al vast.

**Rekenwerk.** Met 72 uur vooruit rekent de planner ongeveer vier keer zoveel als zonder verwachting. In de
testsimulator is dat ongeveer 0,2 s per keer, maar in Home Assistant zelf (met de beveiligde template-omgeving) ruim
**1 s** op een snelle machine en meer op een Raspberry Pi of HA Green. Hij rekent elke 5 minuten; in de stand *Alleen
tonen* rekent de proefsensor daarnaast elk kwartier. Is je systeem traag, kies dan 48 uur. Controleren: kijk in
*Instellingen → Systeem → Logboeken* of er geen meldingen over trage templates staan.

**Hoe goed is de verwachting?** In de proef van 7 tot 9 december 2026 klopte de vorm van de dag goed (welke uren
goedkoop en duur zijn). Het niveau week per dag af: gemiddeld € 0,03 tot € 0,12 per kWh. Dat komt van de verwachting
zelf, niet van het omrekenen: de opslag kwam elke dag op ongeveer € 0,13 uit. Daarom gaat de planner voorzichtig om
met verwachte pieken (*Vertrouwen*), en vervangen de echte prijzen de verwachting zodra ze er zijn.

## Gepland tegenover werkelijk

Vanaf 1.18.0 houdt `sensor.zendure_ems_gepland_tegenover_werkelijk` bij wat de planner verwachtte te besparen,
naast wat de accu echt bespaarde. Elk kwartier, 40 seconden na het begin, telt hij de
geplande waarde van dat kwartier op: wat de accu volgens het plan aan het huis geeft (tegen de afnameprijs) en
verkoopt (tegen de terugleverprijs), min wat laden van het net (afnameprijs) en laden met zon (terugleverprijs)
kost. Dat is dezelfde weging als de besparingsteller. Werkelijk is (vanaf 1.18.1) wat de besparingsteller in
precies die kwartieren veranderde; een kwartier zonder plan, of dat door een herstart niet afgesloten kon worden,
telt aan geen van beide kanten mee.

**Overgeslagen kwartieren** (vanaf 1.22.3). Een kwartier telt ook niet mee als daarin de EMS-modus of de eigen modus van
een set op *Laden (vol vermogen)* of *Ontladen (vol vermogen)* stond, of als een van die modi in dat kwartier veranderde.
Zulk laden of ontladen heeft de planner niet gepland (hij rekent zolang niet met die set), dus het zegt niets over
het plan, en *Minimale winst bijleren* zou er anders ten onrechte van leren. Het aantal staat in `overgeslagen_vandaag`
en `overgeslagen_maand`. Ook het kwartier na een herstart van Home Assistant kan als gewisseld meetellen en wordt dan
overgeslagen.

* Status: de geplande besparing deze maand. Attributen: `gepland_vandaag`, `werkelijk_vandaag`, `gepland_maand`,
  `werkelijk_maand`, `verschil_maand`, `werkelijk_in_procent_van_gepland`, `maanden` (de laatste 12 maanden),
  `sinds` (vanaf 1.18.1), `dagen` (de laatste 14 dagen, vanaf 1.19.0) en `overgeslagen_vandaag` /
  `overgeslagen_maand` (vanaf 1.22.3). Met *Minimale winst bijleren* aan
  gebruikt de EMS die 14 dagen om de minimale winst bij te stellen (zie [De planner](#de-planner-per-kwartier),
  punt 4); `drempel_correctie` en `drempel_reden` laten zien wat hij deed.
* Op het tabblad Statistieken, onder *Besparing door de accu*, staat de kaart *Gepland tegenover werkelijk*.
* Valt werkelijk steeds lager uit dan gepland, dan staat *Minimale winst* of *Slijtagekosten* waarschijnlijk te
  laag, of kloppen de verbruiks- of zonverwachting niet. Valt werkelijk hoger uit, dan rekent de planner te
  voorzichtig. Een paar dagen verschil is normaal: het weer en het verbruik wijken altijd wat af.
* De telling begint opnieuw bij de installatie van 1.18.1, ook in de lopende maand (attribuut `sinds`; de kaart
  toont dan *Deze maand geteld vanaf …*).

## Energiedashboard

`sensor.zendure_ems_energie_geladen` en `sensor.zendure_ems_energie_ontladen` (kWh) kun je bij
*Instellingen → Dashboards → Energie → Thuisbatterij* toevoegen.

## Problemen

| Symptoom | Oorzaak / oplossing |
|---|---|
| Rapport-sensor blijft *onbekend* | IP klopt niet, of de lokale API is niet bereikbaar: test `http://IP/properties/report` |
| Set volgt opdrachten na 10 s niet meer | HEMS staat nog aan in de Zendure-app |
| Status *Geen (verse) netmeting* | Verkeerde netsensor-naam, of de sensor werkt niet meer bij |
| Status *Laden van het net (zonder netmeting)* | De netmeter werkt even niet bij, maar laden van het net gaat door omdat *Max netafname bij netladen* op 0 staat (vanaf 1.22.1). Controleer de netsensor; wil je dat laden dan stopt, vul *Max netafname* in |
| Werkelijk blijft ver onder gepland en de minimale winst loopt op | Laad je wel eens handmatig met vol vermogen, of staat *Doel netvermogen* boven 0? Vanaf 1.22.3 tellen handmatige kwartieren niet mee en rekent de planner met het doel. Zet daarna *Minimale winst bijleren* uit, wacht een kwartier en zet hem weer aan om de correctie op 0 te zetten. Zie [Gepland tegenover werkelijk](#gepland-tegenover-werkelijk) |
| *Doel netvermogen* veranderde op 1 januari 2027 | De automatisering *doel netvermogen na het einde van salderen* zette het eenmalig op *Doel netvermogen na salderen* (vanaf 1.22.3). Pas het gerust weer aan; dit gebeurt maar één keer |
| Planner met verwachting blijft op *uit* staan | De stand staat niet op *Alleen tonen*, of de *Prijsverwachting-sensor* is leeg of heeft geen attributen `s` en `t` (of `data`). Kijk bij Ontwikkelaarshulpmiddelen → Toestanden naar `sensor.epex_prijsverwachting` |
| De verwachting ligt steeds hoger of lager dan de echte prijs | Kijk in het attribuut `verwachting` van `sensor.zendure_ems_prijsactie` bij `ijking`. Zonder overlap gebruikt de EMS *Energiebelasting* + *Inkoopvergoeding*; klopt dat niet met je contract, pas die dan aan. Verlaag anders *Vertrouwen in de verwachting* |
| Ontladen blijft steken op 800 W | Max uitgangsvermogen staat in de Zendure-app op 800 W |
| Een set in *Laden (vol vermogen)* laadt niet | *Laden toegestaan* staat uit, de set zit al op zijn *Max SOC*, of de modus is *Niet aansturen*. Met *Max netafname* ingevuld: kijk of het huis al tegen de hoofdzekering zit. Zie [Eén set laden met vol vermogen](#eén-set-laden-met-vol-vermogen) |
| Accu ontlaadt bij elke Quooker- of waterkokerpiek | Vul het apparaat in bij *Niet uit de accu*, eventueel met een drempel (`sensor.quooker_vermogen>1500`). Zie [Andere apparaten niet uit de accu](#andere-apparaten-niet-uit-de-accu) |
| Een sensorveld werkt niet, er staat een hoofdletter of spatie in | Vanaf 1.21.6 schoont de automatisering *invoervelden opschonen* het veld zelf op. Staat die uit, verbeter het dan zelf (kleine letters, geen spaties) |
| Omvormer schaalt niet af met een script | Kijk in het logboek en in de traces van het script of het met `blokkeren: true` gestart werd. Zie [Afschalen via een script](#afschalen-via-een-script) |
| Set laadt niet verder terwijl de SOC onder de max SOC zit | Kijk naar *SOC-grens firmware*: bij *Laadgrens bereikt* houdt de firmware de set tegen. Zie [Diagnose per set](#diagnose-per-set) |
| Rapport van een set valt af en toe weg | Kijk naar *WiFi-signaal*: bij *Zwak* of *Slecht* de set dichter bij de router zetten of een access point plaatsen |
| Veiligheid: bij de waarden staat *volgorde accupacks niet ingevuld* | Vul bij *Accupacks per set* de serienummers in van de omvormer naar beneden; pas dan worden stroom en spanningsval gecontroleerd (vanaf 1.26.0) |
| Veiligheid: *nog niet geleerd* blijft staan | De packs van die set voeren nooit 5 minuten lang (bijna) geen stroom. Zet de set even op 0 W, bijvoorbeeld met *Laden toegestaan* en *Ontladen toegestaan* uit |
| Geen melding op de telefoon | Kijk of de notify-dienst klopt (Ontwikkelaarshulpmiddelen → Acties, `notify.mobile_app_…`) en druk op *Testmelding* |
| Installatiecheck: *Controleer Accucapaciteit* | Een set met packtype 70 meldt een productnaam zonder *Mix*. Vul bij *Grenzen set N* de *Accucapaciteit* in: 8,00 kWh per pack (vanaf 1.26.0) |
| Kalibratie van één set start niet | Kijk of de eigen kalibratiedatum vandaag is en de set niet op *Alleen slim ontladen* staat; een set die vandaag al 100 % haalde, is klaar |
| Melding *celbalans Onbalans* | De celspanningen van een pack lopen meer dan 80 mV uiteen. Laad de set een keer tot 100 %; blijft het zo, neem contact op met Zendure. De kaart *Grenzen set N: accupacks* toont welk pack het is; met een ingevulde *Volgorde set N* (vanaf 1.25.7) ook waar het staat (accu 1 = direct onder de omvormer) |
| Melding *regeling loopt niet* | De automatisering *regeling* staat uit of hangt. Kijk bij *Instellingen → Automatiseringen* en in het logboek; herstart zo nodig Home Assistant |
| Opgeslagen energie of planner rekent met een verkeerde capaciteit | Kijk naar *Capaciteit herkend uit packtype*. Klopt die niet, vul dan *Accucapaciteit* van de set zelf in |
| Prijsactie blijft *Geen prijsdata* | Prijssensor heeft geen `raw_today`, `forecast` of `prices_today`-attribuut. Met een versie vóór 1.15.3 ook als de blokken in `raw_today` geen `end` hebben (log: *has no attribute 'end'*): werk bij naar 1.15.3. Bij *Prijsbron* *Bloktarief*: de regel *Bloktarief* is leeg of onleesbaar (*Bloktarief nu* toont *Geen geldige blokken ingevuld*) |
| Log: *State attributes … exceed maximum size of 16384 bytes* voor de prijssensor | Onschuldig: alleen de attributen worden dan niet in de database bewaard. Bij een eigen template-sensor kun je `end` weglaten (werkt vanaf 1.15.3) |
| Accu laadt 's ochtends geen zon, terwijl er overschot is | Bedoeld als de prijsactie *Zon terugleveren, accu later vullen* is: de planner levert nu terug tegen een betere prijs en vult de accu later. Wil je dat niet, zet dan *Zon slim verdelen* uit (Instellingen → Prijssturing) |
| Planner houdt de accu vast voor een klein prijsverschil | Verhoog *Minimale winst bij vasthouden en zon verdelen* (standaard 0,02 €/kWh) |
| Planner laadt in een later uur, terwijl een eerder uur goedkoper lijkt | De kolom *Prijs* is een uurgemiddelde; de planner kiest per kwartier en bij een gelijke prijs het laatste kwartier. Kijk naar de kwartierprijs achter *🔌 laden* (vanaf 1.21.1). Zie [De planner (per kwartier)](#de-planner-per-kwartier) |
| Planner laadt nooit van het net | *Slim laden* staat uit, de prijsverschillen zijn kleiner dan *minimale winst* plus verlies en slijtage, of de zon dekt het tekort |
| Set staat 's nachts uren op *Opladen* met ongeveer 30 W, maar de SOC stijgt niet | Het offgrid-stopcontact staat aan (*Eco* of *Normaal*) en de set voedt het in standby uit het net, ook als er niets in zit. Zet offgrid uit in de Zendure-app als je het niet gebruikt, en zet daarna *Geen diepe standby* weer uit. Vanaf 1.21.3 draait de EMS de standby zelf terug. Zie [Offgrid-stopcontact en energieverbruik](#offgrid-stopcontact-en-energieverbruik) |
| SOC zakt langzaam terwijl de set op 0 W staat | Het offgrid-stopcontact staat aan en de accu voedt het (een paar watt, ook zonder apparaat). Zie [Offgrid-stopcontact en energieverbruik](#offgrid-stopcontact-en-energieverbruik) |
| Set springt bij heel kleine vraag aan en uit | Verhoog *Minimaal vermogen per set* of de *dode zone* |
| Bij nul op de meter gaat er af en toe even stroom het net op (vooral als de waterkoker of droger uitgaat) | Zet *Snel terugregelen bij teruglevering* aan (vanaf 1.21.10), zet *Doel netvermogen* op ongeveer 40 W en zet *Korte dips negeren* uit. Zie [Snel terugregelen bij teruglevering (asymmetrisch)](#snel-terugregelen-bij-teruglevering-asymmetrisch) |
| Veel relaisschakelingen bij een waterkoker of droger | Zet *Korte dips negeren* aan (bijvoorbeeld 30 s); vanaf 1.13.1 schakelt een extra set ook niet meer steeds bij en af. Verhoog eventueel *Volgende set inzetten vanaf* |
| *Zonneproductie* is overdag veel hoger dan wat je panelen leveren | De *Zonneproductie-sensor* telt ook de panelen op de zonne-ingangen van een set, die de EMS zelf al optelt. Vul de sensor van alleen je eigen omvormer in, of laat het veld leeg als al je panelen op de sets zitten. Druk daarna op *Zonnecorrectie opnieuw leren* |
| Planner rekent met te weinig zon sinds er panelen op een set zitten | De panelen op de set staan niet in Forecast.Solar of niet in je som-sensoren. Maak er een eigen koppeling voor en tel die mee. Meer dan twee koppelingen: zie [de grens van twee koppelingen](#forecastsolar-en-de-grens-van-twee-koppelingen) |
| Planner laadt terwijl de zon het zou doen | Controleer *zonbron* in de prijsactie-attributen; staat *Zonneverwachting meetellen voor* niet te laag? |
| *Minimale winst* of *Slijtagekosten* springt terug na een wijziging | Het seizoen staat aan en zet de seizoenswaarde terug. Verander de winter- of zomerwaarde op *Instellingen → Seizoen*, of zet *Seizoen* op *Uit* |
| *Actief profiel* toont *Mijn profiel 1* terwijl je een ingebouwd profiel koos | Je eigen profiel heeft dezelfde strategie en dezelfde minimale winst en slijtage als het seizoen. De EMS vergelijkt eerst met de eigen profielen. Maak het eigen profiel anders of laat het leeg (zie [Mijn profiel 1 en 2 met het seizoen](#mijn-profiel-1-en-2-met-het-seizoen)) |
| Seizoen wisselt niet op *Automatisch* | Kijk naar *Verwacht zonoverschot morgen*: is die *niet beschikbaar*, controleer dan *Zonneverwachting morgen* bij Aansluiting. Ligt de waarde tussen de twee grenzen, dan blijft het seizoen bewust staan. Staat de *Automatisering seizoen* aan? |
| Seizoen wisselt te vaak | Maak het gat tussen *Winter als zonoverschot onder* en *Zomer als zonoverschot boven* groter, bijvoorbeeld −10 % en 60 % |
| Na de update dubbele seizoenshelpers (`_2`) of een fout over dubbele ID's | De seizoensfunctie bestond al als losse helpers. Zie [Overstappen van losse helpers](#overstappen-van-losse-helpers) |
| Melding over te grote attributen in het log | Zet `sensor.zendure_ems_planning` in de recorder-exclude (zie installatie) |
| Grafiek *Morgen* bij *Uurprijzen vandaag en morgen* is leeg | Normaal vóór ongeveer 13:00: de prijzen van morgen zijn er nog niet. Blijft hij leeg, kijk dan of je prijssensor `raw_tomorrow` (Nordpool), `prices_tomorrow` (ENTSO-e) of een `forecast` voor morgen heeft |
| *Uurprijzen vandaag en morgen* toont geen grafieken | Het blok is dichtgeklapt (tik op de kop), Plotly Graph Card ontbreekt (HACS of Marketplace), of `sensor.zendure_ems_uurprijzen` is nog *onbekend*: herstart Home Assistant na het vervangen van het package |
| *Custom element doesn't exist: plotly-graph* op Statistieken | Plotly Graph Card is niet geïnstalleerd, of de browser gebruikt nog een oude versie van de pagina. Installeer de kaart via HACS of de Marketplace en ververs met Ctrl+F5 (in de Companion-app: *Frontendcache resetten* bij de instellingen van de app) |
| Een grafiek op Statistieken blijft leeg, alleen de streep *Nu* staat er | Meestal een zelf aangepaste grafiek waarin een reeks geen `yaxis` heeft: Plotly Graph Card geeft dan elke eenheid een eigen as, en die botsen. Geef elke reeks `yaxis: y` (links) of `yaxis: y2` (rechts), zie [Grafieken op Statistieken](#grafieken-op-statistieken). Met het meegeleverde dashboard: plak `dashboard.yaml` opnieuw |
| De grafiek *Plan over de dag* toont de geplande balken niet | De planner heeft nog geen plan (zie *Dagplanning*), of er is in de komende 20 uur niets gepland (alleen accu levert aan huis zonder netladen of verkopen geeft alleen oranje balken) |
| *Verkoop 2027* lijkt niet te kloppen | Controleer *Instellingen → Teruglevering*: *Kale-prijssensor*, *Btw over terugleververgoeding*, *Vaste vergoeding*, *Vaste vergoeding alleen overdag* en *Terugleverbonus*. Hoe de terugleverprijs is opgebouwd, staat in het attribuut `opbouw` van `sensor.zendure_ems_terugleverprijs` |
| Terugleverprijs 's avonds 0,02 lager dan overdag zonder bonus | Bedoeld met *Vaste vergoeding alleen overdag* aan (vanaf 1.21.2): de vaste vergoeding telt dan alleen tussen zonsopkomst en zonsondergang. Krijg je hem bij je leverancier altijd, zet de schakelaar dan uit |
