# Zendure EMS voor Home Assistant (v1.26.0)

Nul op de meter en sturing op dynamische prijzen voor **1 tot 4 Zendure SolarFlow-sets**,
volledig in YAML: geen Python en geen extra integraties. Alleen de grafieken op het tabblad Statistieken gebruiken de HACS-kaart [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card).

## Mogelijkheden

- **Nul op de meter**: sets laden van zonne-overschot en ontladen voor eigen verbruik (PD-regelaar, reageert op elke meterwaarde). Vanaf 1.21.10 asymmetrisch: teruglevering tijdens ontladen wordt in één stap teruggeregeld, afname blijft rustig (schakelbaar). Vanaf 1.22.1 reageert die snelle stap direct op elke nieuwe meterwaarde vanaf 10 W en schiet hij niet meer door.
- **1, 2, 3 of 4 sets** tegelijk, met een eigen modus per set.
- **Installatiecheck en aanbevolen instellingen** (vanaf 1.25.0): de EMS zoekt je netmeter, prijssensor en zonneverwachting zelf en stelt ze voor. Met één knop neem je de voorstellen over, activeer je het aanbevolen profiel en start je veilig op nul op de meter.
- **Minimale laadstand bewaakt** (vanaf 1.23.2): een set die door eigen verbruik 2 % onder zijn minimum zakt, wordt rustig bijgeladen tot 1 % erboven.
- **Schaduwmodus** (vanaf 1.23.2): de EMS rekent alles uit maar stuurt niets naar de sets, om veilig mee te kijken.
- **Andere sturing herkennen** (vanaf 1.24.0): een melding als een set door iets anders (Zendure-app, andere integratie) wordt aangestuurd.
- **Waarom dit plan** (vanaf 1.24.0): de planning in gewone taal op het Overzicht (groep Planner): waarom de EMS laadt of niet, en wat het oplevert.
- **Zeven modi**: Niet aansturen, Uit (stand-by), Nul op de meter, Prijsgestuurd, Alleen slim opladen, Alleen slim ontladen, Laden/Ontladen met vol vermogen.
- **Prijsgestuurd**: verkopen aan het net bij hoge prijs, laden van het net bij lage of negatieve prijs, accu vasthouden voor een duurder moment.
- **Prijsverwachting** (vanaf 1.23.0, schakelbaar): met een gratis verwachting van de day-ahead-prijs (EPEX Predictor of de integratie EPEX Spot) kijkt de planner tot 72 uur vooruit, met een proefstand om eerst mee te kijken. Vanaf 1.23.2 worden alleen verwachte dure uren voorzichtig gedempt, met een eigen grafiek op Statistieken.
- **Planner per kwartier** (vanaf 1.22.2 ongeveer een derde sneller, met dezelfde planning): kiest de beste laad- en ontlaadkwartieren op basis van dynamische prijzen (Nordpool via HACS of een template-sensor op de officiële Nord Pool-integratie, Zonneplan ONE of ENTSO-e), verwacht verbruik en zonneverwachting.
- **Slim verdienmodel**: zon terugleveren als dat meer oplevert en de accu later vullen met overschot, verkopen die rekening houden met zon die de accu weer bijvult, en een eigen (lagere) minimale winst voor vasthouden. Vanaf 1.18.0 ook verkopen en later goedkoper terugkopen, ruimte maken voor laden bij een negatieve prijs, en een veiligheidsmarge op de zonneverwachting die zich aanpast aan hoe betrouwbaar de verwachting is.
- **Terugleverprijs in de planner** (vanaf 1.20.1): na het einde van salderen een eigen kolom met de terugleverprijs per uur.
- **Uurprijzen vandaag en morgen** (vanaf 1.21.0): staafgrafieken op Statistieken met per uur de inkoop- en verkoopprijs van vandaag en morgen. Tot en met 2026 met daarnaast wat dezelfde uren zonder salderen (2027) opleveren, daarna met het lopende jaar.
- **Grafieken met Plotly Graph Card** (vanaf 1.22.0): alle grafieken op Statistieken (plan over de dag, uurprijzen, verbruiksprofiel, relais en kalibratie) gebruiken de open-source kaart Plotly Graph Card (MIT-licentie, actief onderhouden), met vaste assen per reeks, een streep op *Nu* en een legenda onder de grafiek.
- **Kwartierprijs bij laden** (vanaf 1.21.1): de plannertabel toont per uur de gemiddelde prijs en bij elke laadactie de kwartierprijs waarvoor de planner laadt.
- **Doel netvermogen na salderen** (vanaf 1.22.3): tot en met 2026 is 0 W het voordeligst; op 1 januari 2027 zet de EMS het doel eenmalig op een eigen waarde (standaard 20 W). De planner rekent met het doel netvermogen.
- **Terugleverprijs na salderen** (vanaf 2027): kale prijs, btw, vaste vergoeding en bonus naar keuze, zoals Zonneplans marktprijs + Zonnebonus. Vanaf 1.21.2 kan de vaste vergoeding, net als de bonus, alleen overdag gelden.
- **Gepland tegenover werkelijk** (vanaf 1.18.0): per dag en per maand wat de planner verwachtte te besparen naast wat de accu echt bespaarde, met de laatste 12 maanden. Vanaf 1.22.3 tellen kwartieren met handmatig laden of ontladen op vol vermogen niet mee.
- **Bloktarief** (vanaf 1.17.0): vaste prijzen in tijdsblokken, zoals Eneco VoordeelMomenten, als prijsbron voor de planner, zonder prijssensor.
- **Lerende zonnecorrectie** op de Forecast.Solar-verwachting.
- **Zonneverwachting per uur** (vanaf 1.19.0): de uurverwachting van Forecast.Solar (of de kwartierwaarden van Open-Meteo) in plaats van een vaste zonneboog over het dagtotaal.
- **Minimale winst bijleren** (vanaf 1.19.0, schakelbaar): valt de werkelijke besparing structureel lager uit dan gepland, dan verhoogt de EMS zelf de minimale winst. Vanaf 1.22.1 zakt de correctie weer vanaf 90 % van het plan, en ook als er te weinig gepland wordt, zodat hij niet blijft hangen.
- **Feestdagen in het bloktarief** (vanaf 1.19.0, schakelbaar): via de Workday-integratie gebruikt een feestdag het weekendrooster.
- **Laden beperken bij kou** (vanaf 1.19.0, per set schakelbaar): lager laadvermogen als de koudste accupack koud is.
- **Zonnepanelen afschalen** bij een negatieve terugleverprijs.
- **Profielen**: sla instellingen op en activeer ze met één keuze; met *Snel laden* en *Snel ontladen* (vanaf 1.16.1) laden of ontladen alle sets direct op hun eigen max vermogen.
- **Seizoen** (vanaf 1.16.0): winter- en zomerwaarden voor minimale winst en slijtage bovenop elk profiel, bijvoorbeeld *Dynamisch NOM · Winter*. Op *Automatisch* kiest de EMS elke dag zelf, op basis van het verwachte zonoverschot in procent van je eigen accu.
- **Standby na inactiviteit**: een set zonder werk gaat vanzelf in standby om stroom te besparen. Neemt een set in standby juist stroom uit het net (gezien bij de SolarFlow 2400 AC), dan draait de EMS dat vanaf 1.21.3 vanzelf terug en slaat de standby voor die set voortaan over.
- **Eén set laden met vol vermogen** (vanaf 1.21.7): eigen modus per set *Laden (vol vermogen)*; de andere sets volgen de EMS-modus, en na vol springt de set vanzelf terug.
- **Andere apparaten niet uit de accu** (vanaf 1.21.6): naast de auto ook bijvoorbeeld een Quooker of airco, eventueel alleen boven een drempel; vanaf 1.21.8 in een eigen groep op Instellingen. Verder afschalen via een script (Huawei, Sofar) en een los recorderpakket `zendure_ems_recorder.yaml`.
- **Diagnose per set** (vanaf 1.21.5): celbalans per accupack, een tabel per pack, capaciteit herkend uit het packtype, SOC-grens van de firmware, firmwarefout, WiFi-signaal en een hartslag van de regeling, met meldingen bij problemen (deels overgenomen van Gielz). Vanaf 1.25.7 vul je per set de serienummers van de packs in van de omvormer naar beneden, zodat tabel, celbalans en meldingen de fysieke plek noemen (accu 1, accu 2, …). De LEESMIJ en de handleiding beschrijven vanaf 1.25.8 per situatie wat je invult bij zonnepanelen op de zonne-ingangen van een set (bijvoorbeeld een SolarFlow 2400 Pro), op een eigen omvormer (bijvoorbeeld SolarEdge) of allebei.
- **⚠️ Offgrid-stopcontact** (vanaf 1.21.4): een offgrid-stopcontact dat aan staat kost stroom, ook als er niets in zit (gemeten bij een 2400 AC: ongeveer 30 W uit het net in standby, 7 W uit de accu zonder standby). De EMS toont per set of offgrid aan staat en waarschuwt als het in standby stroom kost. Gebruik je het niet, zet offgrid dan uit in de Zendure-app.
- **SOC-grenzen** (min/max) per set, geschreven naar de set zelf.
- **Beveiligingen**: sets op 0 W zonder verse netmeting (laden van het net zonder hoofdzekeringsgrens gaat vanaf 1.22.1 door), bij vrijgeven of afsluiten, bewaking van smartMode (RAM, spaart het flashgeheugen), automatische terugkeer naar de vorige modus na vol laden of ontladen.
- **Rendement per set zelf meten** (vanaf 1.20.0): van vol tot vol, zonder extra integratie; planner en regeling rekenen per set met het gemeten rendement en laten bij gelijke lading de zuinigste set eerst werken.
- **Veiligheidsbewaking** (vanaf 1.26.0): per set de stroom onder accu 1, de spanningsval tussen de packs, de temperaturen en de celdelta, met alarm- en herstelgrenzen, meldingen in Home Assistant en op de telefoon, en alles in te stellen en per set of per controle aan of uit te zetten op Instellingen (groep *Veiligheid*).
- **Firmware en gezondheid per accupack** (vanaf 1.26.0): de BMS-versie per pack, de API-versie per set en, bij packs met nieuwere firmware, cycli, totaal geladen en ontladen, gezondheid en tellers voor misbruik. Een set die zelf terugregelt (`derateFlag`) wordt meteen opgevangen door de andere sets.
- **BMS-kalibratie**: houdt per set bij wanneer de accu voor het laatst 100 % bereikte en laat per set zien wanneer de volgende keer volladen is. Vanaf 1.24.3 blijft een set na de kalibratie een instelbare tijd vol (standaard 2 uur), zodat het BMS de cellen gelijk kan trekken; de planner laadt daarvoor zoveel eerder vol. Vanaf 1.26.0 kun je één set apart kalibreren (knop *Set N kalibreren vannacht* of een eigen datum).
- **Dashboard** met overzicht, energiestroom, planner, laadtoestand per set en energie van vandaag; ook bruikbaar op een wandtablet. Alleen de sets met een IP-adres verschijnen, ook in de grafieken (vanaf 1.17.1).
- **Energiedashboard-integratie**, 24 automatiseringen en 7 scripts, allemaal met het voorvoegsel *Zendure EMS:*.
- **Updatemelding** met wat er nieuw is; bestaande instellingen blijven bij een update behouden.

## Inhoud van het pakket

| Bestand | Doel |
|---|---|
| `packages/zendure_ems.yaml` | Het package zelf (in `config/packages/` plaatsen) |
| `packages/zendure_ems_recorder.yaml` | Aanbevolen recorderpakket (vanaf 1.21.6): houdt snel veranderende sensoren uit de database. Ook in `config/packages/` plaatsen |
| `packages/zendure_ems_prijsverwachting.yaml` | Optioneel (vanaf 1.23.0): haalt elk uur een prijsverwachting op voor de planner. Ook in `config/packages/` plaatsen |
| `dashboards/dashboard.yaml` | Dashboard (plakken in de Raw-configuratie-editor) |
| `LEESMIJ.md` | Installatie, modi, werking en problemen |
| `Zendure-EMS-handleiding.docx` | Volledige handleiding |
| `CHANGELOG.md` | Wijzigingen per versie |

## Snel starten

1. Zet `zendure_ems.yaml` en `zendure_ems_recorder.yaml` in `config/packages/` (en zet `packages:` aan in `configuration.yaml`).
   Wil je de prijsverwachting gebruiken (optioneel, vanaf 1.23.0), zet dan ook `zendure_ems_prijsverwachting.yaml` in `config/packages/`.
2. Installeer de kaart [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card) via HACS of de Marketplace (voor de grafieken op Statistieken).
3. Herstart Home Assistant.
4. Plak `dashboards/dashboard.yaml` in een nieuw dashboard (Raw-configuratie-editor).
5. Vul bij *Instellingen → Aansluiting* het IP-adres van elke set in. Het blok *Installatie* bovenaan het Overzicht
   stelt de andere sensoren voor (vanaf 1.25.0).
6. Begin met lage vermogens, zie *Eerste keer testen* in `LEESMIJ.md`.

> **Let op:** dit package stuurt het laad- en ontlaadvermogen van je batterijen. Gebruik het op eigen risico.

Gebaseerd op [Omnibattery](https://github.com/ffunes/omnibattery)  en GielZ. Licentie: GPL-3.0.
