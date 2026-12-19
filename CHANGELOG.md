# Changelog

Alle noemenswaardige wijzigingen in Zendure EMS staan in dit bestand, de nieuwste bovenaan.
Versienummers volgen het schema `MAJOR.MINOR.PATCH`.

**Na elke update:** vervang `packages/zendure_ems.yaml` (en `zendure_ems_recorder.yaml` en
`zendure_ems_prijsverwachting.yaml` als je die gebruikt), herstart Home Assistant en plak
`dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor van je dashboard.
Je bestaande instellingen blijven bewaard.

## [1.26.0] – Veiligheidsbewaking, kalibratie per set, firmware en gezondheid per accupack

* **Veiligheidsbewaking** (nieuw, standaard aan), gebaseerd op *Centraal Alarm: Zendure Veiligheid* van het forum.
  Per set zeven controles: stroom door de verbinding onder accu 1, spanningsval tussen twee packs naast elkaar
  (gecorrigeerd voor het verschil in rust, dat de EMS zelf leert), temperatuurverschil accu 1, temperatuurverschil
  overige packs, warmste pack, omvormer en celdelta. Elke controle heeft een alarm- en een lagere herstelgrens.
  * Nieuwe sensor per set `sensor.zendure_setN_veiligheid`: *OK*, *Verhoogd*, *Alarm*, *Uit*, *Niet ingesteld* of
    *Geen gegevens*, met de oorzaken, de actuele waarden (`regel`) en de stroomgrens die geldt.
  * Melding na *Alarm na* (standaard 10 min) in Home Assistant en, als ingevuld, op de telefoon (veld *Meldingen naar
    telefoon*, een notify-dienst; iPhone: tijdgevoelig). Weg na *Herstel na* (standaard 5 min) op *OK*. Knop
    *Testmelding* met de actuele waarden. *Laatste oorzaak* blijft staan.
  * Alles op Instellingen, nieuwe groep *Veiligheid*: hoofdschakelaar, schakelaar per set, elke controle apart aan of
    uit, alle grenzen en de wachttijden. Standaardwaarden: spanningsval 0,4 / 0,3 V (telt vanaf 12 A),
    temperatuurverschil accu 1 7 / 5 °C, overige packs 5 / 3,5 °C, warmste pack 42 / 38 °C, omvormer 60 / 55 °C,
    celdelta 140 / 110 mV.
  * **Stroomgrens per set** met een standaard per type (veld op 0): 2400 AC 60 / 55 A (spec 60 A laden, 54,17 A
    ontladen), 2400 AC+ en 2400 Pro 45 / 40 A (stroom door de uitbreidingspoort, max 1.920 W). Een onbekend type
    krijgt 60 / 55 A en een waarschuwing in de installatiecheck.
  * Status per set op de kaart *Set N* (Overzicht).
  * Stroom en spanningsval werken alleen met de fysieke volgorde van de accupacks (1.25.7); de installatiecheck
    waarschuwt als die ontbreekt of als een herstelgrens niet onder de alarmgrens ligt.
  * Nieuwe automatiseringen *veiligheid, spanningsverschil in rust leren* en *veiligheidsalarm*, nieuw script
    *veiligheid testmelding*.
* **Kalibratie per set:** knop *Set N kalibreren vannacht* (nieuw script *één set kalibreren*) en een eigen
  kalibratiedatum per set (`input_datetime.zendure_setN_kalibratie_datum`). Die set laadt in de goedkoopste momenten
  van die dag en de nacht erna naar 100 %, ook als *Volladen naar 100 %* op *Uit* staat; de andere sets blijven op
  hun schema. *Set N volgende 100 %* en de *Status* tonen de eigen datum.
  De knoppen staan op het Overzicht (kaart *Kalibratie (100 %)*) en bij Instellingen → Kalibratie. Bij installatie
  en update zet het package elke eigen datum op 1-1-2000 (= geen eigen datum); zonder dat begon een nieuwe
  datumhelper op de dag van vandaag en ging een set onbedoeld kalibreren.
* **Handleiding:** nieuwe schermafdrukken van versie 1.26.0 (Overzicht, kaart van een set, Kalibratie op het
  Overzicht, Instellingen, groep Kalibratie, Grenzen set 1 en de nieuwe groep Veiligheid).
* **Teruggeregelde set (`derateFlag`):** nieuwe sensor `sensor.zendure_setN_teruggeregeld`. Meldt een set zelf dat
  hij minder levert, dan gaat de regeling meteen verder vanaf de meting (was: na 15 s) en telt voor die set het
  vermogen dat hij nu levert als grens, zodat de andere sets het tekort overnemen.
* **Firmware:** nieuwe sensor `sensor.zendure_setN_firmware` met de BMS-versie per accupack (`softVersion` als
  hexadecimaal getal: 4355 = v1.1.3) en de API-versie van de set (`version`, nu ook bewaard in het rapport). Kolom
  *BMS* in de tabel per accupack. De firmware van de omvormer zelf geeft de lokale API niet.
* **Gezondheid van de accupacks** (nieuwere firmware, bijvoorbeeld 2.2.0 van de 3000 Mix): nieuwe sensor
  `sensor.zendure_setN_gezondheid` met per pack cycli, totaal geladen plus ontladen, gezondheid (resterende tegenover
  nominale capaciteit) en de tellers voor diep ontladen, overladen en tijd buiten het temperatuurbereik; een tabel
  *Gezondheid* onder de tabel per accupack, en de automatisering *accupack meldt misbruik* als zo'n teller oploopt.
  Het rendement uit die velden wordt niet gebruikt (de waarden kloppen nog niet met elkaar).
* **3000/4000 Mix:** packtype 70 telt als 8,00 kWh bij elke productnaam met *Mix* (was: drie vaste namen). Meldt een
  pack zelf zijn nominale energie (`batRateEngkWh`), dan telt die waarde. Nieuw punt in de installatiecheck:
  *Controleer Accucapaciteit* bij packtype 70 met minder dan 5 kWh per pack herkend.
* **Installatiecheck:** nieuwe stand ⚠️ *waarschuwing* (telt niet als open punt; de status zegt bijvoorbeeld
  *In orde (1 waarschuwing)*).
* **Zonneverwachting per kwartier uit een eigen sensor** (optioneel, veld *Per kwartier uit eigen sensor*): een sensor
  met het attribuut `kwartieren` (zelfde formaat) vervangt Forecast.Solar in `sensor.zendure_ems_zon_per_kwartier`;
  *Zonbron* toont *Extern: …*. De geleerde zonnecorrectie komt daar niet bovenop.
* **Prijsverwachting (72 uur):** de rechteras in kW is weg (zonder laadmomenten bleef een lege as staan met een
  zinloze schaal). Laadmomenten staan als lichte banden over de volle hoogte.
* Na de update staat de bewaking aan met de standaardgrenzen; bestaande instellingen blijven behouden.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw. Vul daarna
  bij *Accupacks per set* de volgorde van de packs in (als dat nog niet gebeurd is) en eventueel je telefoon bij
  *Veiligheid*.

## [1.25.8] – Documentatie: zonnepanelen op de set, op een eigen omvormer of allebei

Alleen documentatie en de updatemelding; regeling, planner en dashboard werken hetzelfde als in 1.25.7.

* **Nieuw hoofdstuk** in de LEESMIJ en de handleiding (4.5): *Zonnepanelen: op de set, op een eigen omvormer of
  allebei*. Per situatie (A. alleen panelen op de zonne-ingangen van een set, zoals een SolarFlow 2400 Pro; B. alleen
  een eigen omvormer, zoals SolarEdge; C. allebei; D. eigen omvormer zonder sensor) staat wat je invult bij
  *Zonneproductie-sensor*, *Zonneverwachting vandaag / morgen* en in Forecast.Solar.
* **Uitgelegd wat de EMS zelf doet:** de zonne-ingangen van alle sets (`solarInputPower`) tellen altijd mee in
  *Zonneproductie*; een *Zonneproductie-sensor* die die panelen ook bevat, telt ze dubbel. De zonnecorrectie heeft een
  verwachting nodig met dezelfde panelen als de meting. Afschalen bij een negatieve prijs werkt alleen op een eigen
  omvormer, niet op panelen op een set.
* **Grens van twee koppelingen:** *Zonneverwachting per uur* leest hoogstens twee Forecast.Solar-koppelingen; werkt
  dat, dan rekent de planner alleen met die twee. Beschreven wat je doet bij drie of meer velden (samenvoegen, of de
  uurverwachting uitzetten).
* **Scenario 6** (SolarFlow 2400 Pro met panelen, SolarEdge op het dak), aanvullingen bij de velden
  *Zonneproductie-sensor*, *Zonneverwachting vandaag*, *Zonneverwachting per uur*, *Zonneverwachting meetellen voor*
  en bijlage B, en twee nieuwe regels bij Problemen oplossen.
* De handleiding (.docx) is bijgewerkt tot 1.25.8.
* Bijwerken: vervang `packages/zendure_ems.yaml` (alleen het versienummer en de updatemelding zijn veranderd),
  herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw (alleen het versienummer is gewijzigd).

## [1.25.7] – Fysieke volgorde van de accupacks

* **Waar staat welk pack?** Een set meldt zijn accupacks in een eigen volgorde, en die is niet altijd de volgorde
  waarin ze gestapeld staan. Nu vul je per set de serienummers in van de omvormer naar beneden: eerst het pack direct
  onder de omvormer (*accu 1*), dan *accu 2*, enzovoort. Zo werkte het ook bij Gielz. Het veld staat op Instellingen,
  groep *Accupacks per set*, kaart *Fysieke volgorde accupacks* (*Volgorde set N*). De serienummers staan op de
  sticker van elk pack en in de tabel; de laatste 4 of 5 tekens zijn genoeg. Scheiden met een komma, puntkomma of
  spatie; hoofd- of kleine letters maakt niet uit.
* **Tabel *Grenzen set N: accupacks*** in de fysieke volgorde, met bovenaan *Omvormer ↓*. Nieuwe kolommen *Plek*
  (*Accu 1*, *Accu 2*, …) en *Serienr.* (laatste 5 tekens). Een pack dat niet in de lijst staat, komt onderaan met
  *?*; een ingevuld nummer dat de set niet meldt, krijgt *(niet gevonden)*, zodat je een verwisseld pack of een
  typfout meteen ziet. Is het veld leeg, dan blijft alles zoals het was (volgorde van het rapport).
* **Celbalans en meldingen op de juiste plek.** Het attribuut `per_pack` van `sensor.zendure_setN_celbalans` noemt
  nu *accu 1*, *accu 2*, … en staat in die volgorde. De melding *celbalans Onbalans* gebruikt dat attribuut en zegt
  er dan bij dat accu 1 direct onder de omvormer staat. Nieuw attribuut `volgorde`: *compleet*, *niet ingevuld* of
  wat er niet klopt (packs die niet in de lijst staan, nummers die niet gevonden worden).
* **Temperatuur per accupack** (attribuut `accupacks` van `sensor.zendure_setN_temperatuur`) heeft een veld `plek`.
* Nieuwe tekstvelden `input_text.zendure_set1_pack_volgorde` t/m `set4` (maximaal 255 tekens). Ze worden bij het
  starten leeggemaakt als ze *unknown* zijn, net als de andere tekstvelden.
* De regeling verandert niet: de volgorde is alleen voor weergave en meldingen.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw. Vul daarna
  per set de serienummers in.

## [1.25.6] – Geen Spook-melding over het verbruiksprofiel

* **Spook meldde onbekende attributen** in *Zendure EMS verbruiksprofiel*: `kwartier` en `metingen` van
  `sensor.zendure_ems_verbruiksprofiel`. Dat zijn de attributen van het oude profiel uit versie 1.2; de template kijkt
  nog of ze er zijn om een oud profiel over te zetten naar werkdag en weekend. Bestaan ze niet (het normale geval),
  dan gebruikt hij gewoon de huidige lijsten. Spook leest elke letterlijke attribuutnaam als verwijzing; de namen
  worden nu uit twee delen samengesteld, net als in 1.25.3. Het profiel werkt precies hetzelfde.
* Vervang `packages/zendure_ems.yaml` en herlaad de template-entiteiten (Ontwikkelhulpmiddelen → YAML), of herstart
  Home Assistant. Plak `dashboards/dashboard.yaml` opnieuw (alleen het versienummer is anders). Verdwijnt de melding
  niet vanzelf, kies dan *Negeer*.

## [1.25.5] – Accupacks per set apart uitklapbaar

* **Eigen groep *Accupacks per set*** op het tabblad Instellingen, direct onder *Grenzen per set*. De tabellen
  *Grenzen set N: accupacks* stonden tussen de instellingen van elke set; nu klap je ze apart open en dicht. De groep
  staat na de update dicht, net als de andere groepen op Instellingen.
* **Uitleg één keer, onderaan.** De zin over celverschil en celbalans (tot 20 mV uitstekend, …) stond onder de tabel
  van elke set. Nu staat hij één keer onder de laatste tabel. De herkende capaciteit blijft per set onder zijn tabel.
* Nieuwe schakelaar `input_boolean.zendure_ems_toon_accupacks` (open/dicht van de groep).
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw.

## [1.25.4] – Uitleg onder Grenzen per set één keer

* **Dezelfde uitleg stond meerdere keren onder Grenzen per set.** Sinds 1.25.2 kreeg elke *Grenzen set N* een
  tekstblok met de toelichting op de korte veldnamen. Die is voor elke set gelijk, en voor sets zonder IP-adres
  (bij jou set 3 en 4) werd het blok niet verborgen, zodat het onder set 2 nog twee keer extra stond. Nu staat het
  één keer, onder *Grenzen set 1*. Geldt voor elk tekstblok dat in een groep woordelijk terugkomt, alleen met een
  ander setnummer.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw.

## [1.25.3] – Geen Spook-melding over de installatiecheck

* **Spook meldde een onbekende entiteit** in *Zendure EMS installatie*: `binary_sensor.workday_sensor`. De check
  kijkt alleen óf zo'n sensor (of een prijsverwachting of Forecast.Solar-sensor met de standaardnaam) bestaat, maar
  Spook leest elke letterlijke entiteitsnaam in een template als verwijzing. Die namen worden nu uit twee delen
  samengesteld, net als de actie `workday.check_date` sinds 1.19.1. Hetzelfde in de automatisering die de
  aanbevolen instellingen zet. De check werkt verder precies hetzelfde.
* Klik de melding in Herstellen weg met *Negeer* of wacht tot Spook opnieuw kijkt na de herstart.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw (alleen
  het versienummer is anders; anders meldt Instellingen dat dashboard en package verschillen).

## [1.25.2] – Installatiecheck zichtbaar op het dashboard

* **De lijst van de installatiecheck bleef op het dashboard leeg.** De markdown-kaart van Home Assistant rekent in een
  strenge stand: een onderdeel zonder voorstel (bijvoorbeeld *Netmeter ✅*) gaf daar een fout, en dan toont de kaart
  niets. Nu vraagt de kaart een voorstel alleen op als het er is. De sensor zelf werkte al sinds 1.25.1.
* **Knoppen leesbaar.** *Voorstellen overnemen* en *Aanbevolen instellingen toepassen* / *Terugzetten naar aanbevolen*
  staan nu als knoppenrij in een kaart (zoals *Opslaan als mijn profiel*); de grote knoppen kapten de naam af.
* **Ook de andere lange veldnamen op Instellingen** worden kort, zoals in 1.24.2 de tekstvelden: een naam met een
  toelichting tussen haakjes die Home Assistant anders afkapt met *…* (bij een getal of keuzelijst vanaf ongeveer
  30 tekens, bij een schakelaar of een waarde vanaf ongeveer 42). Bijvoorbeeld *Laden van het net onder (-0,50 = uit)*
  wordt *Laden van het net onder*; de toelichting staat in het tekstblok onder de kaart. *Daarna vol houden (cellen
  gelijktrekken)* heet nu *Daarna vol houden*.
* **Uitleg bovenaan Instellingen** noemt de Installatiecheck: vul de IP-adressen in, de check stelt de rest voor.
* **Sets na een herstart.** De check liep bij het starten van Home Assistant vóór de sets antwoordden en meldde dan
  tot 5 minuten *Sets niet bereikbaar*. Nu rekent hij opnieuw zodra een set weer antwoordt.
* De test van de checklist rekent nu in dezelfde strenge stand als het dashboard.
* **Handleiding met nieuwe schermafdrukken** van versie 1.25.2: het tabblad Instellingen, alle groepen (Aansluiting,
  Planner, Prijssturing, Teruglevering, Afschalen, EV laden, Grenzen, Regeling) en nieuw: Installatiecheck, het blok
  Installatie op het Overzicht, Kalibratie en Seizoen.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw.

## [1.25.1] – Installatiecheck bleef leeg

* **Fout in 1.25.0 hersteld.** `sensor.zendure_ems_installatie` toonde *punten open* zonder punten, en het blok
  *Installatie* en de groep *Installatiecheck* bleven leeg. De check gaf zijn uitkomst als JSON door; Home Assistant
  maakt van zo'n tussenresultaat alleen een lijst als het in Python-schrijfwijze staat (`True` in plaats van `true`).
  Nu werkt de check, ook de voorstellen en de knop *Voorstellen overnemen*.
* De test van de installatiecheck controleert nu ook dat Home Assistant de uitkomst als lijst leest.
* Vervang `packages/zendure_ems.yaml` en herstart Home Assistant. Het dashboard is gelijk aan 1.25.0 (alleen het
  versienummer); plak het opnieuw als je de versiewaarschuwing op *Instellingen* niet wilt zien.

## [1.25.0] – Installatiecheck en aanbevolen instellingen

Voor een nieuwe gebruiker: na de installatie hoeft hij alleen de IP-adressen van de sets in te vullen. De EMS zoekt de
andere sensoren zelf, stelt ze voor, en zet met één knop een werkende basisinstelling neer. Een bestaande gebruiker
krijgt een controlelijst; er verandert niets zonder dat hij erom vraagt.

* **Installatiecheck.** Nieuwe sensor `sensor.zendure_ems_installatie` (*In orde* of *N punten open*), bij het
  starten, elke 5 minuten en bij elke wijziging van een invoerveld. Attribuut `punten`: per onderdeel een status
  (✅ in orde, 💡 voorstel, ❌ ontbreekt, ⚪ optioneel) en een uitleg:
  * **Sets**: IP-adres ingevuld en bereikbaar (een set die niet antwoordt wordt genoemd, met zijn IP-adres).
  * **Netmeter**: werkt de ingevulde sensor (of de P1 via IP-adres)? Zo niet: voorstel uit HomeWizard Instant, dan de
    officiële HomeWizard-integratie, dan een andere `*p1*_power`-sensor; de sensoren per fase worden overgeslagen.
  * **Prijzen**: een prijssensor met `raw_today` (Nordpool of een eigen template), `forecast` (Zonneplan ONE) of
    `prices_today` (ENTSO-e); bij *Bloktarief* of er blokken zijn ingevuld.
  * **Zonneverwachting** (aanbevolen): Forecast.Solar, Open-Meteo Solar Forecast of Solcast.
  * Alleen als ze aan staan: **Prijsverwachting** (`sensor.epex_prijsverwachting` of EPEX Spot) en de
    **Werkdag-sensor** (Workday, bij Bloktarief met feestdagen).
  * **EV-lader** (optioneel, alleen ter informatie).
  Attribuut `voorstellen`: per leeg of niet werkend veld de gevonden sensor. Een veld dat al werkt, krijgt nooit een
  voorstel. Zijn er meer kandidaten, dan staan de volgende erbij (*ook gevonden*).
* **Voorstellen overnemen.** Nieuw script `script.zendure_ems_voorstellen_overnemen`: vult alleen de voorgestelde
  velden in.
* **Aanbevolen instellingen toepassen.** Nieuw script `script.zendure_ems_aanbevolen_instellen`, in deze volgorde:
  1. de huidige instellingen bewaren als profiel **Vorige instellingen (voor aanbevolen)** (nieuwe keuze bij
     *Profiel activeren*, opgeslagen in `input_text.zendure_ems_mijn_profiel_vorig`), zodat je altijd terug kunt;
  2. de voorstellen overnemen;
  3. het aanbevolen profiel activeren: **Dynamisch NOM** met een bruikbare prijssensor, **Nul op de meter** bij
     *Bloktarief* of zonder prijzen;
  4. het verbruiksprofiel opbouwen uit 28 dagen historie, alleen als er nog minder dan 48 kwartieren geleerd zijn;
  5. *Seizoen* op **Automatisch**;
  6. **veilig starten**: de modus op **Nul op de meter**, ook na Dynamisch NOM (dat zet anders Prijsgestuurd);
  7. *Installatie voltooid* aan, en een melding met wat er is gezet en de volgende stap (na een dag de modus
     *Prijsgestuurd* kiezen).
* **Dashboard.** Op het *Overzicht* staat bovenaan het blok **Installatie** (welkomsttekst, de checklist en de twee
  knoppen) zolang *Installatie voltooid* uit staat. Op *Instellingen* staat als eerste groep **Installatiecheck**, met
  de checklist, *Voorstellen overnemen*, **Terugzetten naar aanbevolen** (hetzelfde script) en de schakelaar
  *Installatie voltooid*. Beide knoppen vragen eerst om bevestiging.
* **Bestaande installaties** gelden na de update als voltooid: het blok op het Overzicht verschijnt niet, en er
  verandert niets aan je instellingen. Een nieuwe installatie begint zoals altijd in *Niet aansturen*.
* Nieuwe helpers: `input_boolean.zendure_ems_installatie_voltooid`, `input_boolean.zendure_ems_toon_installatie`,
  `input_text.zendure_ems_mijn_profiel_vorig`. Nieuwe tests in `tests/test_1250.py`; de testomgeving kent nu ook
  `states.sensor`.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## [1.24.3] – Na de kalibratie vol houden

Aanleiding: bij één gebruiker liep één accupack van een set bij een lage laadstand steeds verder achter (celverschil
van 40 mV op tot 220 mV in zes dagen). Een volle lading tot 100 % laat het BMS de cellen gelijktrekken, maar dat
gaat bij volle spanning en kost tijd. Tot nu toe deed een set direct na het bereiken van 100 % weer mee en begon hij
te ontladen zodra het huis stroom vroeg.

* **Daarna vol houden.** Nieuwe instelling *Kalibratie: daarna vol houden* (Instellingen → Kalibratie, 0 tot 6 uur,
  stap 0,5, standaard **2 uur**; 0 = uit). Haalt een set tijdens zijn kalibratie 100 %, dan ontlaadt hij zo lang niet.
  De andere sets leveren in die tijd aan het huis. Nieuwe helper per set: `input_datetime.zendure_setN_vol_houden_tot`.
  * Alleen na een kalibratie. Wordt een set tussendoor vol, bijvoorbeeld door de zon, dan doet hij gewoon mee.
  * De automatisering *100 % bereikt bijhouden* zet de tijd, op het moment dat de set 100 % haalt terwijl zijn status
    *Bezig* is. Omdat het een vaste tijd is, blijft het vasthouden goed na een herstart.
  * Geldt in elke modus waarin de EMS de sets aanstuurt, ook *Ontladen (vol vermogen)*; laden kan gewoon (de set is
    vol). Een set die wordt vastgehouden gaat niet in diepe standby, zodat het BMS wakker blijft.
  * Wil je het eerder stoppen, zet dan *Set N na kalibratie vol houden tot* op een tijd in het verleden.
* **Eerder vol, zodat de rust klaar is voor de ochtendpiek.** De planner kiest de laadkwartieren van een kalibratie nu
  vóór *Klaar om − daarna vol houden*: met *Klaar om* 07:00 en 2 uur vol houden is de set uiterlijk om 05:00 vol en om
  07:00 weer beschikbaar. Lukt dat niet (het is al minder dan 30 minuten voor dat eerdere moment, of de set is dan nog
  niet vol), dan laadt hij door tot *Klaar om*; het vasthouden begint dan vanaf het moment dat hij vol is. Het
  attribuut `kalibratie_klaar_om` van de prijsactie toont het eerdere moment.
* **Te zien op het dashboard en in de uitleg.** *Set N volgende 100 %* toont *Vol houden tot 07:00 (cellen
  gelijktrekken)*, de *Status* van de kalibratie *Vol houden: set 2 tot 07:00*. *Waarom dit plan* noemt de kalibratie
  (aantal kwartieren, vol uiterlijk, daarna vol houden) en elke set die wordt vastgehouden.
* Bestaande installaties krijgen na de update eenmalig 2 uur. Nieuwe tests in `tests/test_1243.py`; twee tests van de
  kalibratie verwachten nu *vol uiterlijk* 05:00 in plaats van 07:00.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## [1.24.2] – Dashboard: leesbare velden en legenda's

* **Tekstvelden op Instellingen met een korte naam.** Een veldnaam met een voorbeeld tussen haakjes, zoals
  *Zonneverwachting vandaag (sensor.energy_production_today_remaining)* of *Niet uit de accu (bv.
  sensor.quooker_vermogen>1500, sensor.airco_vermogen)*, liep over twee regels en dwars door de ingevulde waarde heen.
  Elk tekstveld met een naam van meer dan 40 tekens heeft nu alleen de korte naam. Het voorbeeld of de opmerking staat
  in een klein tekstblok direct onder de kaart (*Zonneverwachting vandaag:* bv. `sensor.energy_production_today_remaining`).
  Een veld dat alleen in een bepaalde stand zichtbaar is (bijvoorbeeld *Bloktarief* of *Prijsverwachting-sensor*),
  heeft zijn voorbeeld ook alleen in die stand. Het gaat om 16 velden, onder andere *Netmeter-sensor*, *Bloktarief*,
  *Zonneverwachting vandaag/morgen*, *Kale-prijssensor*, *Exportlimiet-entiteit*, de twee EV-velden en *Niet uit de accu*.
* **Lege tekstvelden tonen niet meer `unknown`.** Een tekstveld dat nooit is ingevuld, had na de installatie de toestand
  `unknown`, en dat woord stond in het veld. De nieuwe automatisering *Zendure EMS: lege invoervelden leeg tonen* maakt
  zo'n veld bij het starten van Home Assistant echt leeg. Een ingevulde waarde blijft staan; de regeling las `unknown`
  al als leeg, dus er verandert niets aan de werking.
* **Prijsverwachting (72 uur) per stand.** De grafiek toonde altijd ook de proefreeksen *Prijs (verwachting, proef)* en
  *Zou laden (proef)*, ook als de prijsverwachting op *Gebruiken* staat; die bleven dan leeg. Nu zijn er twee varianten:
  * *Alleen tonen* (proef): *Prijs (bekend)*, *Prijs (verwachting, proef)*, *Laden (plan)* en *Zou laden (proef)*.
  * *Gebruiken*: *Prijs (bekend)*, *Prijs (verwachting)* en *Laden (plan)*, zonder proefreeksen.
* **Uurprijzen vandaag en morgen: korte legenda.** *Inkoop 2026 en 2027 / verkoop 2026* werd afgekapt en liep in
  *Verkoop 2027* over. Tot en met 2026 heten de reeksen nu *Inkoop* en *Verkoop 2027*; de tekst onder de grafieken legt
  uit dat teruglevering in 2026 door salderen hetzelfde oplevert. Vanaf 2027 wisselt de legenda vanzelf naar *Inkoop
  2027* en *Verkoop 2027* (in 2028 *Inkoop 2028*, enzovoort), zoals sinds 1.22.0.
* Nieuwe tests in `tests/test_1242.py`. Planning en regeling zijn gelijk aan 1.24.1.
* Vervang `packages/zendure_ems.yaml` (voor de nieuwe automatisering), herstart Home Assistant en plak
  `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor.

## [1.24.1] – Waarom dit plan: juiste uitleg bij niet laden

* **Uitleg bij niet laden klopte niet altijd.** 1.24.0 vergeleek het goedkoopste en het duurste kwartier van het hele
  plan, ook als het goedkope kwartier pas ná het dure kwam (laden kan alleen vóór gebruiken), en zonder slijtage. Kwam
  dat verschil boven 0,05 €/kWh uit, dan zei de uitleg ten onrechte *de lading die er is dekt de dure momenten al*,
  terwijl de accu leeg was. Nu zoekt hij het beste paar waarin het laden vóór het gebruiken ligt, en rekent hij met
  dezelfde drempel als de planner: *laadprijs ÷ rendement + slijtage + minimale winst* (inclusief de geleerde
  drempelcorrectie). Voorbeeld: *Geen netladen: het beste is laden vr 02:45 voor 0.291 en gebruiken za 15:45 voor 0.389
  €/kWh. Met 84 % rendement, 0.01 slijtage en 0.035 minimale winst moet het duurste moment minstens 0.391 €/kWh zijn:
  het verschil is te klein.*
* De plek van *Waarom dit plan* in de documentatie verbeterd: het staat op het *Overzicht* in de groep *Planner (per
  kwartier)*, niet op *Dagplanning*.
* Alleen het attribuut `uitleg` verandert; planning en regeling zijn gelijk aan 1.24.0. Vervang `packages/zendure_ems.yaml`
  en herstart Home Assistant (het dashboard hoeft niet opnieuw).

## [1.24.0] – Andere sturing herkennen, uitleg bij het plan

Aanleiding: een vergelijking met andere Zendure-sturingen voor Home Assistant (Gielz, Omnibattery, Windsurf, ZenMaster,
ZEPHYR). Op *andere sturing op dezelfde set herkennen* en *uitleg bij het plan* scoorde de EMS *deels*.

* **Andere sturing herkennen.** De regeling onthoudt per set wat hij schreef (`laatst_geschreven`: de opdrachten van
  de laatste 30 s, en minstens de laatste 3, omdat het rapport van de set een paar seconden achterloopt). Meldt een set
  een laad- of ontlaadlimiet die minstens 50 W afwijkt van al die waarden, dan heeft iets anders hem ingesteld. Dat
  telt hooguit één keer per 15 s (`vreemde_wijzigingen`, laatste 10 minuten). Vanaf 3 staat de set in
  `andere_sturing` en geeft de nieuwe automatisering *Zendure EMS: andere sturing op een set melden* een melding; die
  verdwijnt vanzelf. Niet in de schaduwmodus en niet bij *Niet aansturen*. De regeling zelf verandert niet: hij zette
  zijn waarde al terug.
  * Getest met snelle lastwisselingen op 2, 3 en 4 sets (geen valse meldingen) en met een tweede regelaar die een set
    elke 40 s een eigen vermogen geeft (melding na de derde keer).
* **Waarom dit plan.** Nieuw attribuut `uitleg` van `sensor.zendure_ems_prijsactie`: het plan in gewone taal (wat nu en
  waarom, netladen met tijden, hoeveelheid en gemiddelde prijs, wanneer de accu levert en tegen welke prijs, wat het
  verschil na rendement oplevert, of waarom er niet geladen wordt, verkopen, tekort en vanaf wanneer de prijzen een
  verwachting zijn). Staat op het *Overzicht* in de groep *Planner (per kwartier)* als *Waarom dit plan*.
* Nieuwe tests in `tests/test_1240.py`. De planning en de regeling zelf zijn gelijk aan 1.23.2.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw.

## [1.23.2] – Minimale laadstand bewaken, schaduwmodus, verwachting alleen voor dure uren gedempt

Aanleiding: de proef met de prijsverwachting (7 tot 9 december 2026) en twee wensen van een gebruiker: een set die in
rust onder zijn minimale laadstand zakt, moet weer bijgeladen worden, en de EMS moet kunnen meerekenen zonder iets aan
te sturen.

* **Bewaking minimale laadstand.** Een set die **2 % of meer** onder zijn *Min SOC* zakt (zonder *Reserve*) en daar
  **10 minuten** blijft, laadt van het net met ongeveer **300 W** (hooguit *Max laadvermogen*, binnen *Max netafname*
  en *Systeem max laden*) tot **1 % boven** *Min SOC*. Werkt in elke modus en eigen modus, ook *Uit (stand-by)* en
  *Alleen slim ontladen*; niet in *Niet aansturen*. De bijladende set doet zolang niet mee met nul op de meter (zoals
  een set op *Laden (vol vermogen)*), zodat de andere sets alleen het huis dekken. Aanleiding: in de praktijk zakte een
  set in rust van 10 naar 9 % en de firmware laadde zelf niet bij. De marge van 2 % voorkomt aan- en uitschakelen
  door een SOC die rond de grens om en om 9 en 10 % meldt.
  * Nieuwe attributen van `sensor.zendure_ems_regelaar`: `onder_min_sinds` en `bijladen_min_soc`. De status begint
    dan met *Set N onder minimale laadstand: bijladen*.
* **Schaduwmodus.** Nieuwe schakelaar `input_boolean.zendure_ems_schaduw` (*Schaduwmodus (niets aansturen)*, onder
  *Modus* op het Overzicht). De EMS rekent alles uit maar schrijft niets naar de sets: de regeling stuurt geen
  vermogen, en *SOC-grenzen naar de sets schrijven*, *smartMode bewaken*, *standby na inactiviteit*, *standby
  terugdraaien* en *sets op 0 W bij vrijgeven of afsluiten* doen niets. Nul op de meter rekent in de schaduwmodus
  zonder terugkoppeling: elke stap vanaf het gemeten vermogen van de sets. De status begint met *Schaduw:*; het
  Overzicht toont wat de EMS per set zou sturen (attributen `setpoints`, `schaduw` en `zou_schrijven` van de
  regelaar). Werkt naast elke modus.
* **Prijsverwachting: demping alleen voor dure uren.** *Vertrouwen* trekt nu alleen verwachte prijzen boven het
  gemiddelde omlaag (`[prijs, gemiddelde + vertrouwen × (prijs − gemiddelde)] | min`); goedkope uren blijven zoals
  verwacht. Uit de proef (verwachting van de dag ervoor tegenover de echte prijzen):
  * gemiddelde afwijking dinsdag 0,116 → **0,105** €/kWh, woensdag 0,025 → **0,023** €/kWh; maandag ook beter;
  * maandag zou de planner met de oude demping 's middags voor 0,42 laden, met de nieuwe 's nachts voor 0,40 (zoals
    het echte plan deed).
  * De omrekening (opslag) bleek elke dag ongeveer 0,13 te zijn; de afwijkingen komen van de verwachting zelf. Daarom is
    de ijking niet veranderd.
* **Grafiek Prijsverwachting** bovenaan *Statistieken*, over de volle breedte en apart inklapbaar
  (`input_boolean.zendure_ems_toon_s_verwachting`), zichtbaar als de prijsverwachting niet op *Uit* staat. Daaronder
  *Dagplanning* over twee kolommen met *Besparing* ernaast.
* **Documentatie:** de rekentijd van de planner met 72 uur verwachting is in Home Assistant ruim 1 s per keer (niet
  0,2 s zoals in de testsimulator); LEESMIJ is daarop aangepast.
* Nieuwe tests in `tests/test_1232.py`. Zonder prijsverwachting en met alle sets boven hun minimum is de planning en
  regeling gelijk aan 1.23.1.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw.

## [1.23.1] – Planner houdt zich aan het max laad- en ontlaadvermogen

Aanleiding: een melding van een gebruiker met 1 set (SolarFlow 2400 AC, 3× AB3000X) op *Max ontlaadvermogen* 800 W.
Op een avond met 2,7 kW verbruik plande de EMS 0,73 kWh per kwartier (≈ 2,9 kW) uit de accu. In het plan was de accu
daardoor om 19:00 leeg, terwijl de regeling (die wel op 800 W begrenst) tot laat in de avond leverde. De keuze van de
dure kwartieren, de grafiek en *Gepland tegenover werkelijk* klopten daardoor niet.

* **Ontladen voor het huis:** per kwartier geeft de accu in het plan hoogstens wat de sets mogen leveren: de som van
  *Max ontlaadvermogen* van de sets die voor het huis mogen ontladen (ook in de eigen modus *Alleen slim ontladen*),
  begrensd door *Systeem max ontladen*. De rest komt van het net (`u` in `komende`), ook als de accu nog niet
  leeg is. Dat deel telt niet als tekort (`verwacht_tekort_kwh` blijft *accu leeg*) en maakt geen kwartier
  *vastgehouden*.
* **Laden met zon:** de accu neemt per kwartier hoogstens de som van *Max laadvermogen* van de sets die mogen laden (ook
  *Alleen slim opladen*), begrensd door *Systeem max laden*. De rest gaat naar het net. Het telt niet als
  overloop (`verwacht_overschot_naar_net_kwh` blijft *accu vol*), zodat *Zon slim verdelen* en *Gepland verkopen* er
  niet op rekenen.
* **Zon telt mee bij laden van het net:** in een kwartier waarin de zon al laadt, plant de EMS van het net hoogstens
  wat er onder het max laadvermogen nog bij past (gepland laden, verkopen met terugkopen, reserve en kalibratie).
  *Zon slim verdelen* en het bijvullen na een verkoop houden zich ook aan die grens.
* De grens hangt niet af van de SOC van nu: een set die nu leeg is, kan overdag door de zon geladen worden en 's avonds
  leveren. Een set die offline is of op *Laden (vol vermogen)* staat, telt niet mee.
* **Nieuwe attributen** van `sensor.zendure_ems_prijsactie`: `boven_max_ontladen_van_net_kwh` en
  `boven_max_laden_naar_net_kwh` (wat het plan door de grens van en naar het net laat gaan).
* Zolang de grens nergens bereikt wordt, is de planning gelijk aan 1.23.0. Van de 40 vaste scenario's van
  `tests/test_1222.py` verandert er één: daar viel de grens wel (15 kWh zon in het laatste uur daglicht). Nieuwe tests
  staan in `tests/test_1231.py`.
* Vervang `packages/zendure_ems.yaml` en herstart Home Assistant. Het dashboard verandert niet.

## [1.23.0] – Prijsverwachting in de planner

De planner kan verder vooruitkijken dan de bekende day-ahead-prijzen, met een verwachting van de kale beursprijs.
Standaard uit; zonder verwachting is de planning precies gelijk aan 1.22.3 (`tests/test_1222.py` en 480 scenario's
teken voor teken gelijk).

* **Nieuwe instellingen** (Instellingen → *Prijssturing*):
  * `input_select.zendure_ems_verwachting`: *Uit* (standaard), *Alleen tonen*, *Gebruiken*;
  * `input_text.zendure_ems_verwachting_sensor`: de sensor met de verwachting;
  * `input_number.zendure_ems_verwachting_horizon`: 36–120 uur, standaard 72;
  * `input_number.zendure_ems_verwachting_vertrouwen`: 0–100 %, standaard 70.
* **Bronnen:** EPEX Predictor (attributen `s` = begintijden, `t` = kale prijzen in €/kWh), of de HACS-integratie EPEX
  Spot (attribuut `data` met `start_time` en `price_per_kwh` of `price_ct_per_kwh`). Elk item loopt tot het volgende
  (hoogstens 1 uur) en wordt per kwartier verdeeld. Nieuw optioneel bestand `packages/zendure_ems_prijsverwachting.yaml`
  met een REST-sensor `sensor.epex_prijsverwachting` (EPEX Predictor, region NL, elk uur, 120 uur).
* **Planner** (`generator/templates.py`, blok `PRICE`): na het laatste bekende kwartier komen verwachte kwartieren tot
  *horizon* uur na nu. Omrekenen: prijs = a × kaal + b, met a = 1,21 of 1 (wat het best past) en b het gemiddelde
  verschil op de kwartieren waarvan de echte prijs al bekend is (minstens 4); anders b = energiebelasting +
  inkoopvergoeding. Daarna *gemiddelde + vertrouwen × (prijs − gemiddelde)* over de verwachte kwartieren. Een verwacht
  kwartier zonder zonneverwachting neemt de zon van een of twee dagen eerder. Niet bij Bloktarief.
* **Uitkomst:** attribuut `verwachting` van `sensor.zendure_ems_prijsactie` (bron, kwartieren, tot, gemiddeld, factor,
  opslag, ijking, modus), `f: true` bij verwachte kwartieren in `komende` van `sensor.zendure_ems_planning`, en de
  reden *Accu bewaard voor … (verwachte prijs)*. Alleen met de verwachting in gebruik; anders is de uitvoer gelijk.
* **Proefstand:** nieuwe sensor `sensor.zendure_ems_planner_met_verwachting` rekent in de stand *Alleen tonen* elk
  kwartier (en bij het starten of een gewijzigde instelling) hetzelfde planner-template met de verwachting
  (`fcshadow`). Status = de actie die hij zou doen; attributen reden, laadvermogen, laadmomenten,
  gepland_netladen_kwh, verkoopmomenten, gepland_verkopen_kwh, kwartieren_gepland, verwachting, zelfde_actie,
  laadmomenten_nu en komende. De regeling gebruikt hem niet. In de andere standen rekent hij niet.
* **Gemeten** (testsimulator): 72 uur vooruit ongeveer 0,19 s per berekening (zonder verwachting 0,05 s), 120 uur
  0,39 s.
* **Proef op echte gegevens** (6 december, 11:54, prijzen van maandag nog niet bekend): de ijking paste exact op 49
  bekende kwartieren (factor 1,21, opslag € 0,131); met de verwachting zou de planner tussen 11:45 en 14:15 ongeveer
  6 kWh bijladen tegen € 0,42 voor een verwachte maandagpiek van € 0,58–0,64, zonder verwachting alleen vasthouden.
* **Dashboard:** de vier instellingen en, afhankelijk van de stand, de verwachting in het plan of de proefsensor op de
  kaart *Prijssturing*.
* **Update:** horizon en vertrouwen krijgen eenmalig 72 uur en 70 %; de stand begint op *Uit*.
* **Recorderpakket:** `sensor.zendure_ems_planner_met_verwachting` erbij in de exclude.
* **Documentatie:** LEESMIJ (nieuw blok bovenaan, nieuw hoofdstuk *Prijsverwachting: verder vooruitkijken*, *De
  planner*, *Inhoud*, *Problemen*), README en handleiding.
* **Tests:** `tests/test_1230.py` (uit en proefstand ongewijzigd, ijking, langere horizon, laden voor een verwachte
  piek, vertrouwen 0 %, proefsensor, EPEX Spot-formaat, geen overlap, zon voor latere dagen, niet bij Bloktarief,
  instellingen, dashboard, update en bestanden). `tests/test_dashboard.py` kent de nieuwe voorwaardelijke rijen.
* **Bijwerken:** vervang `packages/zendure_ems.yaml` en `packages/zendure_ems_recorder.yaml`, zet eventueel
  `packages/zendure_ems_prijsverwachting.yaml` erbij, herstart Home Assistant en plak `dashboards/dashboard.yaml`
  opnieuw in de Raw-configuratie-editor.

## [1.22.3] – Gepland tegenover werkelijk zonder handmatige kwartieren, doel netvermogen in de planner en na salderen

Aanleiding: een analyse van de gegevens van een gebruiker. *Werkelijk* haalde 64 % van *gepland*, en *Minimale winst
bijleren* verhoogde de minimale winst daarom tot 0,03 €/kWh, waardoor de planner minder ging laden. Het verschil kwam
vooral door (1) handmatig laden met de eigen modus *Laden (vol vermogen)* (ongeveer € 5,70 in 12 dagen, buiten het plan;
op 1 december 16 kWh in de dure avonduren terwijl de planner vasthield) en (2) een *Doel netvermogen* van 40 W (de accu
laat bewust 40 W aan het net, de planner rekende met volledige dekking; ongeveer € 3). Op de dagen met een prijspiek
haalde de accu 89 en 92 % van het plan.

* **Gepland tegenover werkelijk** (`sensor.zendure_ems_gepland_tegenover_werkelijk`): een kwartier telt aan geen van
  beide kanten mee als de EMS-modus of de eigen modus van een set daarin op *Laden (vol vermogen)* of *Ontladen (vol
  vermogen)* stond, of als een van die modi in dat kwartier veranderde (`last_changed` na het begin van het kwartier).
  Een open kwartier wordt dan teruggenomen zoals bij een gemist kwartier; zolang er handmatig vol vermogen loopt, opent
  er geen nieuw kwartier. Nieuwe attributen `overgeslagen_vandaag` en `overgeslagen_maand`; `uitleg` noemt de regel.
* **Planner met *Doel netvermogen*:** het nettoverbruik per kwartier (verbruik − zon) gaat eerst min het doel (W × duur),
  begrensd op 0 W: bij afname dekt de accu het verbruik min het doel, bij zonne-overschot laadt hij het overschot plus
  het doel. Dat is wat de regeling doet. Het veld zit in de triggers van de planner. Bij 0 W is de planning precies
  gelijk aan 1.22.2 (de controle van `tests/test_1222.py` blijft gelden).
* **Nieuw veld *Doel netvermogen na salderen*** (`input_number.zendure_ems_doel_net_na_salderen`, −500 tot 500 W,
  standaard 20 W, Instellingen → *Regeling (geavanceerd)*), en een nieuwe automatisering **Zendure EMS: doel
  netvermogen na het einde van salderen** (`zendure_ems_doel_na_salderen`). Met *Salderen* op *Automatisch (t/m 2026)*
  zet ze op 1 januari 2027 om middernacht (template-trigger `now().year > 2026`, en bij het starten van Home Assistant)
  eenmalig *Doel netvermogen* op die waarde en maakt een melding. Eenmalig: alleen zolang de automatisering niet al in
  2027 of later is uitgevoerd (`last_triggered`). Met *Salderen* op *Aan* of *Uit* doet ze niets.
* **Update:** het nieuwe veld krijgt eenmalig 20 W (versie onder 1.22.3). Bestaande waarden blijven staan.
* **Documentatie:** LEESMIJ (nieuw blok bovenaan, *De planner* punt 3, *Snel terugregelen*, *Teruglevering na
  salderen*, *Gepland tegenover werkelijk*, automatiseringen (nu 19), *Problemen*), README en handleiding bijgewerkt.
* **Tests:** `tests/test_1223.py` (overgeslagen kwartieren, planner met doel, eenmalige omschakeling op 1 januari
  2027, nieuw veld, update en dashboard). `tests/test_1180.py` zet de modi in zijn hulpfunctie op een tijd vóór het eerste kwartier.
* **Bijwerken:** vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml`
  opnieuw in de Raw-configuratie-editor. `zendure_ems_recorder.yaml` is niet veranderd.

## [1.22.2] – Snellere planner, zelfde planning

Alleen de planner (`sensor.zendure_ems_prijsactie`, template in `generator/templates.py`, blok `PRICE`) is veranderd,
en alleen in hoe hij rekent: de uitkomst is gelijk aan 1.22.1. Geen nieuwe instellingen; dashboard alleen met het
nieuwe versienummer.

* **Gemeten** in de testsimulator (zelfde Jinja-sandbox als Home Assistant): gemiddeld 64 → 44 ms per berekening over
  480 scenario's (−31 %), en 152 → 88 ms in het zwaarste scenario (36 uur kwartierprijzen met verkopen en
  terugkopen, −42 %). Op een Raspberry Pi of HA Green is de absolute winst groter.
* **Waar de tijd zat:** een profiel liet zien dat het grootste deel van de rekentijd naar het lezen van
  namespace-waarden via de template-sandbox ging (elke lezing controleert of het attribuut veilig is). Aanpassingen:
  * de kwartierlijst `bk.list` wordt na het opbouwen één keer als `BK` bewaard; 49 lezingen in lussen gebruiken die
    naam;
  * in de zoekloop voor een tekort wordt `best.cost` één keer per kwartier gelezen en het lopende maximum van de
    laadtoestand met `[traj[j], rm.m] | max` bijgehouden (één lezing in plaats van twee). Zelfde vergelijkingen, in
    dezelfde volgorde;
  * na het vullen van een tekort wordt alleen het gewijzigde stuk (kwartier j0 tot i) van laadtoestand, vasthouden en
    vasthouden-voor opnieuw opgebouwd, als één lijst van drietallen, en daarna één keer samengevoegd. Voorheen werden
    drie volledige lijsten voor elk kwartier van het stuk gekopieerd;
  * de uurtabel (*Uurprijzen vandaag en morgen*) telt de prijsblokken één keer en stopt het zoeken per kwartier zodra
    geen van beide indexen meer opschuift (was: altijd 8 stappen).
* **Controle:** de volledige uitkomst van de planner is in 480 scenario's (vier prijsvormen plus willekeurige prijzen,
  acht tijdstippen, drie SOC-niveaus, met en zonder verkopen, geforceerd laden en zon verdelen) teken voor teken gelijk
  aan 1.22.1. `tests/test_1222.py` legt dat vast voor 40 scenario's (SHA-256 van de uitkomst van 1.22.1 in
  `tests/data/planner_1221.json`) en controleert het aantal sandbox-lezingen (was ~52.800, nu ~40.000). `tests/test_1154.py` volgt de nieuwe schrijfwijze van de zoekloop.
* **Bijwerken:** vervang `packages/zendure_ems.yaml` en herstart Home Assistant. Het dashboard opnieuw plakken is niet
  nodig. `zendure_ems_recorder.yaml` is niet veranderd.

## [1.22.1] – Verbeteringen na een review

Kleine verbeteringen in de regeling, de planner (minimale winst bijleren) en het dashboard. Geen nieuwe instellingen of
helpers.

* **Minimale winst bijleren** (`sensor.zendure_ems_gepland_tegenover_werkelijk`, attribuut `drempel_correctie`):
  * de correctie gaat omlaag vanaf **90 %** werkelijk van gepland (was: boven 100 %); 80–90 % = ongewijzigd, onder
    80 % = omhoog, zoals voorheen;
  * met minder dan € 0,50 gepland in 14 dagen zakt een correctie boven 0 elke dag 0,005 €/kWh (reden *Te weinig
    gepland in 14 dagen (…): verlaagd*). Voorheen bleef hij dan staan, terwijl een hoge correctie zelf de reden kan
    zijn dat er weinig gepland wordt.
* **Snel terugregelen bij teruglevering:**
  * de voorcontrole van de automatisering *Zendure EMS: regeling* laat een nieuwe meterwaarde nu al rekenen bij 10 W
    verandering (teruglevering terwijl de sets ontladen; of de dode zone als die kleiner is), net als de regeling zelf.
    Voorheen gold daar de dode zone en wachtte zo'n kleine verandering op de controle van elke 5 s;
  * de snelle stap (Kp 1) laat de *Kd*-term weg. Met *Kd* > 0 schoot hij door: in de testsimulator ging de accu na
    het uitvallen van een waterkoker eerst naar ongeveer −40 W in plaats van rond −300 W te blijven. Met *Kd* 0
    (standaard) verandert er niets.
* **Laden van het net zonder netmeting:** met *Max netafname bij netladen* op 0 gaat laden van het net (prijsactie
  *Laden van het net*, modus *Laden (vol vermogen)*) door als de netmeting wegvalt of verouderd is; de status krijgt
  *(zonder netmeting)*. Dit was al zo voor een set in de eigen modus *Laden (vol vermogen)*. Met *Max netafname*
  ingevuld, en voor alle andere acties, blijft het oude gedrag: zonder verse meting 0 W.
* **Dashboard:** *Accu gemeten* (`sensor.zendure_ems_accuvermogen`) en *Zon gemeten* (`sensor.zendure_ems_zonneproductie`)
  op Statistieken gebruiken `statistic: mean` en `period: 5minute` in plaats van de ruwe geschiedenis. Minder data in
  de browser; de lijn eindigt tot 5 minuten voor *Nu*.
* **Opgeruimd:**
  * de reservewaarden in de regeling (als een veld nog geen waarde heeft) zijn gelijk aan de standaardwaarden: dode zone
    35 W (was 25), *Kp* 0,6 (was 0,7), *Kd* 0 (was 0,15), minimaal vermogen 100 W (was 50);
  * de versiecontrole van de updatemelding gebruikt `[0-9]` en `[.]` in plaats van `\d` en `\.` in Jinja-teksten.
    Python 3.12 en nieuwer geven bij `\d` een *DeprecationWarning*, en een latere versie kan het weigeren.
* **Documentatie:** LEESMIJ (nieuw blok bovenaan, *De planner*, *Hoe de regeling werkt*, *Snel terugregelen*,
  *Grafieken op Statistieken*, *Problemen*), README en handleiding bijgewerkt.
* **Tests:** `tests/test_1221.py`; `tests/test_1190.py` aangepast aan het doel van 90 %. Alle tests draaien zonder
  *DeprecationWarning*.
* **Bijwerken:** vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml`
  opnieuw in de Raw-configuratie-editor. `zendure_ems_recorder.yaml` is niet veranderd.

## [1.22.0] – Grafieken met Plotly Graph Card

Alleen het dashboard, de updatemelding en de documentatie; de regeling en de planner zijn niet veranderd. Aanleiding:
de HACS-grafiekkaart die het tabblad Statistieken gebruikte, is op 4 december 2026 gearchiveerd en wordt niet meer
onderhouden: de grafiekbibliotheek eronder kreeg een licentie die voor zo'n communitykaart een betaalde
OEM-licentie vraagt.

* **Alle 15 grafieken op Statistieken** gebruiken nu de HACS-kaart
  [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card) (`custom:plotly-graph`, MIT-licentie,
  Plotly.js): *Prijs, laden en ontladen* en *Verbruik, zon en laadtoestand*, de vier grafieken van *Uurprijzen vandaag
  en morgen*, het *Verbruiksprofiel* en per set *Relaisschakelingen per dag* en *Kalibraties*. Getest op een
  installatie met 4 sets.
* **Zelfde inhoud:** dezelfde reeksen, kleuren, inklapbare blokken, de jaarwissel bij de uurprijzen (vanaf 2027 de
  legenda met het lopende jaar, nu met een `$ex`-naam) en de zichtbaarheid per set met IP-adres.
* **Vaste assen:** elke reeks heeft `yaxis: y` of `yaxis: y2`. Zonder vaste as geeft Plotly Graph Card elke eenheid een
  eigen as; bij *Prijs, laden en ontladen* (kW, €/kWh en reeksen zonder eenheid door elkaar) bleef de grafiek daardoor
  leeg.
* **Indeling:** de legenda staat onder de grafiek in twee kolommen; de tijdas toont alleen de tijd (36 uur: met de
  dag, relais en kalibratie: dag en maand). *Plan over de dag* toont 16 uur terug en 20 uur vooruit vanaf nu (was:
  vanaf middernacht 36 uur). De geplande balken vullen elk kwartier en staan boven of onder de nullijn
  (`barmode: relative`). De streep *Nu* is een reeks zonder entiteit op een verborgen as.
* **Gemeten lijnen:** accuvermogen, zon en huisverbruik komen uit de gewone geschiedenis (eerder een zelf berekend
  kwartiergemiddelde). Relais en kalibratie blijven uit de statistieken komen (hoogste waarde per dag, 60 dagen).
* **Opgelost:** de stippellijn op 100 bij *Relaisschakelingen per dag* werd niet getekend: YAML 1.1 las de sleutel `y`
  als `true`. Het dashboard zet `y`, `n`, `yes`, `no`, `on` en `off` nu altijd tussen aanhalingstekens, en schrijft
  geen YAML-ankers (`&id001`) meer.
* **Documentatie:** README en LEESMIJ noemen Plotly Graph Card bij de vereisten en de installatie; LEESMIJ heeft een
  nieuw hoofdstuk *Grafieken op Statistieken* (met tips voor eigen grafieken) en drie nieuwe regels bij *Problemen*.
  De handleiding is bijgewerkt.
* **Tests:** `tests/test_1220.py`; `tests/test_1210.py` controleert de uurprijsgrafieken nu als Plotly-kaarten.
* **Bijwerken:** installeer **Plotly Graph Card** via HACS of de Marketplace, ververs de browser (Ctrl+F5) en plak
  `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor. De oude grafiekkaart kun je daarna verwijderen
  als je hem nergens anders gebruikt. Vervang `packages/zendure_ems.yaml` en herstart voor de nieuwe updatemelding; het
  package is verder niet veranderd. `zendure_ems_recorder.yaml` is niet veranderd.

## [1.21.10] – Snel terugregelen bij teruglevering (asymmetrische regeling)

Een wijziging in de regeling, plus een nieuwe schakelaar; de planner is niet veranderd. Aanleiding: bij *nul op de
meter* leverde het huis af en toe even terug, vooral als een waterkoker, oven of droger uitging terwijl de accu
ontlaadde. Na het einde van salderen (2027) kost elke kWh die zo het net op gaat het verschil tussen inkoop- en
terugleverprijs.

* **Nieuwe schakelaar *Snel terugregelen bij teruglevering (asymmetrisch)*** (`input_boolean.zendure_ems_snel_terugregelen`,
  Instellingen → *Regeling (geavanceerd)*). Staat aan bij een nieuwe installatie en na de update.
* **Wat hij doet:** ontladen de sets en levert het huis terug (netvermogen onder het doel), dan
  * reageert de regeling al vanaf **10 W** teruglevering (of de dode zone, als die kleiner is), in plaats van pas
    buiten de dode zone (standaard 35 W);
  * corrigeert hij de hele fout in **één stap** (Kp 1), in plaats van 60 % per stap (Kp 0,6);
  * gaat die snelle stap **hooguit tot 0 W**. Omschakelen naar laden (zon) gaat op de bestaande, rustige manier, met
    twee metingen op rij.
* **Wat gelijk blijft:** bij afname (netvermogen boven het doel), bij laden, verkopen en netladen, de dode zone voor
  afname, *Kp*, *Kd*, *max stap*, het minimaal vermogen en de minimale looptijd. Met de schakelaar uit werkt de
  regeling precies als in 1.21.9.
* **Effect** (simulatie met de testsimulator: 2 sets, 30 minuten ontladen, huis ongeveer 300 W met elke 20–90 s een
  waterkoker, oven of droger van 800–2000 W die 5–60 s aan staat; *Kp* 0,6, dode zone 35 W, minimale looptijd 10 s):

  | | Teruglevering | Afname |
  |---|---|---|
  | Uit, doel 0 W | 74,5 Wh | 66,7 Wh |
  | Uit, doel 40 W | 67,1 Wh | 80,0 Wh |
  | Aan, doel 0 W | 59,9 Wh | 82,7 Wh |
  | Aan, doel 40 W | 54,6 Wh | 96,7 Wh |

  Met de schakelaar aan en *Doel netvermogen* 40 W ongeveer 27 % minder teruglevering; de rest is de reactietijd van
  de Zendure (~2,5 s) plus de meter en is met de regeling niet weg te krijgen.
* **Documentatie:** LEESMIJ en handleiding: nieuw stuk *Snel terugregelen bij teruglevering (asymmetrisch)* onder *Hoe
  de regeling werkt*, met tips om teruglevering bij nul op de meter te beperken, en een regel bij *Problemen*.
* **Tests:** `tests/test_12110.py`.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. `zendure_ems_recorder.yaml` is niet veranderd.

## [1.21.9] – Dagplanning: de juiste dag bij tijden, duurste uur het eerste; Bloktarief alleen met zon

Alleen het dashboard, de updatemelding en de documentatie; de regeling en de planner zijn niet veranderd. Aanleiding:
een gebruiker met Bloktarief (Eneco VoordeelMomenten) zag op de *Dagplanning* *duurste uur: morgen 21:00*, terwijl
19:00–22:00 vandaag even duur was, en een regel *18:00–00:00 Huis van het net 38,9 kWh* die tot het eind van morgen liep.

* **Duurste uur = het eerste van de even dure uren** (`sort(attribute='p', reverse=true) | first`; was `| last`). Bij
  Bloktarief zijn alle piekuren even duur, dus stond er altijd een uur van morgen. Ook het pijltje ⬆ in de plannertabel
  op het Overzicht (`kmax`). Het goedkoopste uur was al het eerste.
* **Dagen bij tijden:** de macro `tijd` in de *Dagplanning* kende alleen vandaag en *morgen* (alles wat niet vandaag
  was). Nu ook *overmorgen* (en verder `dd-mm`), vergeleken op de volledige datum.
* **Eindtijden** (nieuwe macro `eind(s, e)`) in de laadmomenten, de verkoopmomenten, de tabel en *Plan tot*:
  middernacht is 24:00 van de dag ervoor, en de dag staat erbij als die anders is dan bij het begin. Dus
  *18:00–morgen 24:00* in plaats van *18:00–00:00*, en *Plan tot morgen 24:00* in plaats van *Plan tot morgen 00:00*.
* **Plannertabel op het Overzicht:** een derde dag heet *Overmorgen* (was *Morgen*).
* **Waarschuwing onder de Dagplanning** buiten *Prijsgestuurd*: *met Slim laden of Slim ontladen aan* (was *met Slim
  laden aan*, terwijl vasthouden ook zonder Slim laden werkt).
* **Documentatie:** LEESMIJ en handleiding: nieuw stuk *Bloktarief: alleen laden met zon, accu bewaren voor de piek*
  (profiel *Dynamisch NOM (Duur)* en daarna *Slim laden* uit); bij Bloktarief staat nu dat de planner vooruitkijkt tot
  het eind van morgen (hooguit 36 uur); de *Dagplanning* in de handleiding uitgelegd met de nieuwe tijden.
* **Tests:** `tests/test_1219.py`.
* Vervang `packages/zendure_ems.yaml` (alleen de updatemelding), herstart Home Assistant en plak
  `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor. `zendure_ems_recorder.yaml` is niet veranderd.

## [1.21.8] – Dashboard: Overige apparaten apart, Kalibratie onder Sets, geen kopschakelaar meer

Alleen het dashboard en een nieuwe hulpschakelaar; de regeling en de planner zijn niet veranderd.

* **Geen schakelaar meer in de kop van *Set N* en *Grenzen set N*.** Home Assistant zet zelf een schakelaar in de kop
  van een kaart met een titel en minstens twee gewone aan/uit-rijen. Bij *Set 1* zette die *Laden toegestaan* en
  *Ontladen toegestaan* tegelijk om, bij *Grenzen set 1* *Geen diepe standby* en *Laden beperken bij kou*: twee
  instellingen die niets met elkaar te maken hebben. Bij set 2 t/m 4 stond hij er niet (hun rijen zijn voorwaardelijk).
  Nu hebben alle setkaarten `show_header_toggle: false`; schakel de rijen apart.
* **Eigen inklapbare groep *Overige apparaten niet uit de accu*** op het tabblad Instellingen, direct onder
  *EV laden*. Het veld *Niet uit de accu* (`input_text.zendure_ems_niet_uit_accu`) en *Nu niet uit de accu* stonden
  op de kaart *EV laden: ook andere apparaten niet uit de accu* in de groep EV laden, maar hebben niets met de auto te
  maken. Nieuwe hulpschakelaar `input_boolean.zendure_ems_toon_overig` (groep dicht, zoals de andere groepen op
  Instellingen). Wat je had ingevuld blijft staan.
* **Overzicht: *Kalibratie (100 %)* staat in de middelste kolom onder *Sets*** (was onderaan de rechterkolom, onder
  *EV laden*).
* **Documentatie:** LEESMIJ (*Andere apparaten niet uit de accu*: nieuwe plek) en de handleiding bijgewerkt; in de
  README staat `zendure_ems_recorder.yaml` nu bij *Inhoud van het pakket* en *Snel starten*.
* **Tests:** `tests/test_1218.py`; `tests/test_dashboard.py` aangepast (12 groepen op Instellingen, nieuwe kolommen).
* Vervang `packages/zendure_ems.yaml` (voor de nieuwe hulpschakelaar), herstart Home Assistant en plak
  `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor. `zendure_ems_recorder.yaml` is niet veranderd.

## [1.21.7] – Eén set laden met vol vermogen

* **Nieuwe eigen modus per set *Laden (vol vermogen)*.** Die set laadt van het net op zijn *Max laadvermogen* tot zijn
  *Max SOC*, in elke EMS-modus behalve *Niet aansturen*, en ontlaadt niet. De andere sets volgen de EMS-modus: de regeling
  haalt wat deze set laadt uit de meting voor nul op de meter (`sensor.zendure_ems_regelaar` attribuut `setpoints`;
  het plan heeft nu ook `vol`), zodat de ene accu niet uit de andere laadt. De hoofdzekering (*Max netafname*) en
  *Systeem max laden* gelden ook voor deze set; met een hoofdzekeringsgrens en zonder verse netmeting wacht hij. De
  planner rekent zolang niet met deze set.
* **Nieuwe automatisering *set na laden met vol vermogen terug naar Volgt EMS-modus*:** staat de set 2 minuten op zijn
  *Max SOC*, dan gaat alleen die set terug op *Volgt EMS-modus*, met een melding (`zendure_ems_set_vol_N`). Nu 18
  automatiseringen.
* **Documentatie:** nieuw stuk *Eén set laden met vol vermogen* in de LEESMIJ en de handleiding; advies voor wie
  *Accucapaciteit* al had ingevuld (op 0 zetten als de herkende capaciteit gelijk is, anders zelf bijwerken bij een
  ander aantal packs); in de handleiding bij het veld *Accucapaciteit* het nieuwe *Hoe invullen*.
* **Tests:** `tests/test_1217.py`.
* **Recorderpakket:** Gebruik je het recorderpakket `zendure_ems_recorder.yaml` (vanaf 1.21.6) nog niet, zet het dan nu ook in `config/packages/` en haal de Zendure-regels uit het `recorder:`-blok in `configuration.yaml` (eigen regels, zoals voor HomeWizard Instant, laten staan). Gebruik je het al: vervang het door de versie uit deze zip; de inhoud is niet veranderd.
* Vervang `packages/zendure_ems.yaml` (en `zendure_ems_recorder.yaml`), herstart Home Assistant en plak
  `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor.

## [1.21.6] – Andere apparaten niet uit de accu, afschalen via een script, recorderpakket

Ideeën uit *Zendure zenSDK + Forecasting* (cardinal808, een uitbreiding op Gielz):

* **Andere apparaten niet uit de accu** (nieuw veld `input_text.zendure_ems_niet_uit_accu`, kaart *EV laden: ook
  andere apparaten niet uit de accu*): vermogenssensoren met komma's, elk eventueel met een drempel
  (`sensor.quooker_vermogen>1500`). Hun vermogen gaat, net als dat van de auto bij *EV laden van het net*, uit de
  meting waarop de sets regelen (`sensor.zendure_ems_netvermogen`), en altijd uit het huisverbruik, het
  verbruiksprofiel en het startprofiel uit historie. Nieuwe sensor `sensor.zendure_ems_niet_uit_accu` (W).
* **Afschalen via een script:** het veld *Limiter-schakelaar of script* mag een `script.*` zijn. De EMS start het
  met `blokkeren: true` bij afschalen en `blokkeren: false` bij terugzetten, alleen bij een wissel en één keer na een
  herstart.
* **Recorderpakket** `packages/zendure_ems_recorder.yaml`: de recorder-exclude uit de installatie als los pakket,
  aangevuld met `sensor.zendure_ems_hartslag` en de laad- en ontlaadvermogens per set.
* **Nieuwe automatisering *invoervelden opschonen*:** zet een ingevulde entiteit om naar kleine letters zonder
  spaties (autocorrectie op een telefoon). Nu 17 automatiseringen.
* **Documentatie:** nieuwe stukken *Andere apparaten niet uit de accu* en *Afschalen via een script* in de LEESMIJ en
  de handleiding, stap 3 van de installatie, en nieuwe regels in *Problemen* en de tabel met automatiseringen.
* **Tests:** `tests/test_1216.py`.
* Vervang `packages/zendure_ems.yaml`, zet eventueel `packages/zendure_ems_recorder.yaml` erbij, herstart Home
  Assistant en plak `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor.

## [1.21.5] – Diagnose per set en bewaking (overgenomen van Gielz)

Onderdelen uit de zenSDK-configuratie van Gielz (Zendure-HA-zenSDK) die de EMS nog niet had:

* **Celbalans per accupack** (`sensor.zendure_setN_celbalans`): grootste `maxVol − minVol` over de packs, met de
  grenzen van Gielz (tot 20 mV *Uitstekend*, tot 50 mV *Goed*, tot 80 mV *Lichte onbalans*, daarboven *Onbalans*).
  Attributen `max_verschil_mv` en `per_pack`.
* **Kaart *Grenzen set N: accupacks***: een tabel met per pack SOC, temperatuur, celverschil, celbalans en packtype.
* **Capaciteit herkend uit het packtype** (`sensor.zendure_setN_capaciteit_herkend`, tabel van Gielz). Wordt overal
  gebruikt waar de capaciteit telt (regeling, gemiddelde SOC, opgeslagen energie, zonoverschot, rendementsmeting) als
  het veld *Accucapaciteit* op 0 staat. Volgorde: eigen veld > herkend > packs × capaciteit per accupack. Bij een
  onbekend packtype is de herkende waarde 0, en dan geldt de oude berekening.
* **SOC-grens firmware** (`sensor.zendure_setN_socgrens`, uit `socLimit`), **firmwarefout**
  (`sensor.zendure_setN_firmwarefout`, uit `is_error`) en **WiFi-signaal** (`sensor.zendure_setN_wifi`, uit `rssi`).
* **Hartslag regeling** (`sensor.zendure_ems_hartslag`): *OK* als de automatisering *regeling* in de laatste 2
  minuten liep; anders *Gestopt*, *Uitgeschakeld* of *Niet aansturen*.
* **Nieuwe automatisering *bewaking (firmwarefout, celbalans, hartslag)***: meldingen
  `zendure_ems_fout_setN`, `zendure_ems_celbalans_setN` (na 30 minuten *Onbalans*) en `zendure_ems_hartslag`; ze
  verdwijnen vanzelf als het probleem weg is. Nu 16 automatiseringen.
* Het veld *Accucapaciteit* heet op het dashboard nu *Accucapaciteit (0 = herkend uit packtype)*.
* **Documentatie:** nieuw stuk *Diagnose per set* in de LEESMIJ en hoofdstuk 6.10 van de handleiding, nieuwe regels
  in *Problemen* en in de tabel met automatiseringen.
* **Tests:** `tests/test_1215.py`; de simulator houdt nu ook `last_changed` bij.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## [1.21.4] – Waarschuwing voor het offgrid-stopcontact

* **Oorzaak van de ~30 W uit 1.21.3 gevonden: het offgrid-stopcontact.** De SolarFlow 2400 AC met het probleem had
  offgrid op *Eco* (`gridOffMode` 1), de 2400 AC+ zonder probleem op *Uit* (`gridOffMode` 2). Er zat niets in het
  stopcontact. Toch meldde de set 7 W op het offgrid-stopcontact (`gridOffPower`), uit de accu (`packInputPower` 7 W),
  terwijl het vermogen van de set 0 W bleef. In diepe standby kwam die stroom uit het net: ongeveer 30 W. Met offgrid
  uit bleef dezelfde set in diepe standby op 0 W. Het lag dus niet aan het model.
* **⚠️ Waarschuwing in de documentatie:** een offgrid-stopcontact dat aan staat kost stroom, ook zonder aangesloten
  apparaat: in diepe standby uit het net (~30 W, ruim 20 kWh per maand), anders uit de accu (~7 W, niet zichtbaar in
  het vermogen van de set). Nieuw stuk *Offgrid-stopcontact en energieverbruik* in de LEESMIJ en de handleiding, met
  wat je moet doen; ook in de README en in de tabel *Problemen*.
* **Nieuwe sensor per set *Offgrid-stopcontact*** (`sensor.zendure_setN_offgrid`): *Uit*, *Eco* of *Normaal*, met
  attribuut `vermogen` (`gridOffPower`). Staat op de kaart *Grenzen set N*.
* ***Standby terugdraaien bij netverbruik* noemt de oorzaak.** Staat offgrid aan bij een set die in standby stroom uit
  het net neemt, dan staat dat in het logboek en komt er een melding in Home Assistant
  (`persistent_notification`, id `zendure_ems_offgrid_setN`) met het advies offgrid uit te zetten. De EMS zet offgrid
  niet zelf uit: het stopcontact kan als noodstroom bedoeld zijn.
* ***Sets in standby na inactiviteit* wacht op een kalibratie.** Een set die de firmware aan het kalibreren is
  (`socStatus` 1) gaat niet in standby, net als in de zenSDK-automatisering van Gielz.
* **Tests:** `tests/test_1214.py`.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## [1.21.3] – Geen standby meer voor een set die dan stroom uit het net neemt

* **Probleem:** een SolarFlow 2400 AC nam in de *standby na inactiviteit* ongeveer **30 W uit het net**, uren
  achter elkaar. Die standby (smartMode 0, beide limieten 0) is bedoeld om verbruik te sparen, maar deze set deed
  het tegenovergestelde. Gemeten bij een gebruiker met een 2400 AC (set 2) en een 2400 AC+ (set 1):
  * de 2400 AC stond na het stoppen op 0 W, zowel na laden als na ontladen. Precies op het moment dat de standby werd
    geschreven (5 minuten later) sprong hij naar 28–34 W en bleef daar, de hele nacht;
  * de SOC bleef 9 uur op 34 % staan: de stroom ging niet in de accu, het was eigen verbruik (in één nacht 0,28 kWh,
    ongeveer 0,1 € en ruim 3 € per maand);
  * de status op het dashboard was *Opladen*, en de geladen kWh telden mee in *Energie geladen*. Daardoor viel ook het
    gemeten rendement lager uit;
  * de 2400 AC+ bleef in dezelfde standby gewoon op 0 W.
* **Nieuwe automatisering *Zendure EMS: standby terugdraaien bij netverbruik*** (`automation.zendure_ems_standby_terugdraaien_bij_netverbruik`).
  Staat een set in standby (smartMode 0, beide limieten 0) en neemt hij langer dan een minuut meer dan 15 W uit het net,
  dan:
  * krijgt hij smartMode 1 (RAM) terug, met zijn limiet op 0. Daar nam de 2400 AC niets;
  * gaat bij die set de nieuwe schakelaar ***Geen diepe standby*** aan;
  * komt er een regel in het logboek met het gemeten vermogen.
  De automatisering kijkt bij elke stijging boven 15 W (na een minuut) en daarnaast elke 5 minuten. Ze doet niets met
  *Limieten naar flash schrijven* aan of in de modus *Niet aansturen*.
* **Nieuwe schakelaar per set *Geen diepe standby*** (`input_boolean.zendure_setN_geen_standby`, kaart *Grenzen set N*).
  Staat hij aan, dan slaat *sets in standby na inactiviteit* die set over: hij blijft na het stoppen gewoon op 0 W
  staan met smartMode 1. *smartMode (RAM) bewaken* zet zo'n set ook weer op smartMode 1 als hij toch op 0 staat. De
  schakelaar staat na de update **uit** en gaat vanzelf aan bij een set die het probleem heeft. Je kunt hem ook zelf
  aan- of uitzetten. Zet je hem uit, dan probeert de EMS de standby opnieuw en zet hem weer aan als het weer misgaat.
* Op *Instellingen → Regeling*, onder *Flashgeheugen sparen*, staat de nieuwe automatisering naast *smartMode bewaken*.
* **Flashgeheugen:** de standby schreef al smartMode 0 (flash). Er komt alleen bij een set met het probleem één
  schrijfactie bij (smartMode 1, RAM). Daarna schrijft de EMS voor die set minder vaak dan eerst, omdat de standby
  wegvalt.
* **Documentatie:** LEESMIJ heeft een nieuw stuk over standby bij *Hoe de regeling werkt*, de tabel *Automatiseringen in
  het package* (nu 15) is bijgewerkt en de tabel *Problemen* heeft een nieuwe regel. De handleiding
  (`Zendure-EMS-handleiding.docx`) is bijgewerkt.
* **Tests:** `tests/test_1213.py`.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## [1.21.2] – Vaste vergoeding alleen overdag (Zonnebonus 2027)

* **Nieuwe schakelaar *Vaste vergoeding alleen overdag*** (`input_boolean.zendure_ems_vast_overdag`, Instellingen →
  Teruglevering). Zonneplan maakt vanaf 1 januari 2027 de inkoopvergoeding op teruglevering (0,02 €/kWh) onderdeel
  van de Zonnebonus, die je net als de 10 % bonus krijgt voor stroom die je tijdens zonuren teruglevert. Met de
  schakelaar aan telt de EMS de *Vaste vergoeding* alleen tussen zonsopkomst en zonsondergang (het midden van het
  kwartier telt, net als bij *Bonus alleen overdag*). 's Avonds en 's nachts is de terugleverprijs dan de kale prijs,
  met btw als die aan staat.
  * Geldt overal waar de terugleverprijs gebruikt wordt: de planner (zon verdelen, verkopen, terugkopen), de kolom
    *Terug* in de plannertabel, `sensor.zendure_ems_terugleverprijs` en de *Verkoop*-reeks van *Uurprijzen vandaag en
    morgen* (`sensor.zendure_ems_uurprijzen`).
  * De opbouw van de terugleverprijs (attribuut `opbouw`, en onder de kop van de plannertabel) toont dan
    *+ 0.02 €/kWh overdag*.
  * Bij *Prijsbron* *Bloktarief* doet de schakelaar niets: daar is de vaste vergoeding de hele terugleverprijs.
  * De schakelaar staat na de update **uit**, dus er verandert niets tot je hem aanzet. De planner rekent direct
    opnieuw als je hem omzet.
  * Niet meegenomen: het maximum van 7.500 kWh per jaar waarover Zonneplan de Zonnebonus betaalt.
* **Documentatie:** LEESMIJ heeft een nieuw hoofdstuk *Teruglevering na salderen* met alle instellingen, de
  berekening per kwartier en een rekenvoorbeeld voor Zonneplan 2027; de tabel *Problemen* heeft een nieuwe regel. De
  handleiding (`Zendure-EMS-handleiding.docx`) is bijgewerkt.
* **Tests:** `tests/test_1212.py`.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## [1.21.1] – Kwartierprijs bij laden in de plannertabel

* **De plannertabel toont bij elke laadactie de kwartierprijs.** De kolom *Prijs* is het gemiddelde van de vier
  kwartieren van het uur, maar de planner kiest per kwartier. Daardoor kon de planner laden in een uur met een hoger
  gemiddelde, terwijl een ander uur goedkoper leek. Voorbeeld: uur 00:00 gemiddeld 0,339 en uur 05:00 gemiddeld 0,343,
  maar de kwartieren 00:00, 05:00 en 05:15 kosten alle drie 0,335. Bij een gelijke prijs kiest de planner het laatste
  kwartier (zo kort mogelijk energie vasthouden, en ruimte om bij te sturen als de prijzen of de verwachting
  veranderen), dus 05:15. Nu staat er *🔌 laden 0.2 05:15–05:30 à 0.335*: de gemiddelde kwartierprijs van wat in dat uur
  geladen wordt (gewogen naar de geladen kWh).
* Onder de kop van de tabel staat nu dat de prijs per uur een gemiddelde is en dat bij *🔌 laden* de kwartierprijs
  staat.
* **Documentatie:** LEESMIJ legt bij *De planner (per kwartier)* uit hoe de tabel uurprijzen en kwartierprijzen toont en
  hoe de planner bij een gelijke prijs kiest; de tabel *Problemen* heeft een nieuwe regel. De handleiding
  (`Zendure-EMS-handleiding.docx`) is bijgewerkt.
* De planner zelf is ongewijzigd. Plak `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor. Vervang
  ook `packages/zendure_ems.yaml` en herstart Home Assistant als je de updatemelding en het nieuwe versienummer wilt zien.

## [1.21.0] – Uurprijzen vandaag en morgen

* **Nieuw blok op Statistieken: *Uurprijzen vandaag en morgen*.** Twee staafgrafieken (*Vandaag* en *Morgen*) met per
  uur de inkoopprijs en de verkoopprijs, het gemiddelde van de kwartieren. Het blok klapt in en uit met de kop, zoals de
  andere blokken op Statistieken. Na de update staat het één keer open.
  * Tot en met 2026: *Inkoop 2026 en 2027 / verkoop 2026* (salderen: teruglevering = inkoopprijs) en *Verkoop 2027*,
    wat dezelfde uren opleveren zonder salderen. Dat rekent de EMS met dezelfde regel als de planner vanaf 2027: de
    kale prijs (tweede prijssensor, of afgeleid uit de afnameprijs), btw, vaste vergoeding en bonus overdag, zoals
    ingesteld bij *Instellingen → Teruglevering*.
  * Vanaf 2027: *Inkoop* en *Verkoop* met het lopende jaar erachter (*Inkoop 2027*, *Inkoop 2028*, …), in de legenda
    en in de tooltip. Met *Salderen* op *Aan* is de verkoopprijs dan gelijk aan de inkoopprijs, net als in de planner.
  * Een uur zonder prijs (morgen, voordat de prijzen bekend zijn) ontbreekt; onder de grafieken staat dan dat de prijzen
    van morgen er nog niet zijn.
* **Nieuwe sensor `sensor.zendure_ems_uurprijzen`**: toestand het huidige jaar (daarmee kiest het dashboard de
  omschrijving), attribuut `uren` met `t` (begin van het uur), `p` (inkoop) en `x` (verkoop zonder salderen) voor vandaag
  en morgen, ook de uren die al voorbij zijn. Werkt met elke prijsbron (Nordpool, Zonneplan, ENTSO-e, Bloktarief).
* **Documentatie:** LEESMIJ heeft een eigen hoofdstuk *Uurprijzen vandaag en morgen* (ook hoe de verkoopprijs
  berekend wordt en de velden van de sensor), de benodigde HACS-grafiekkaart staat nu bij de vereisten, en de tabel *Problemen* heeft
  drie nieuwe regels. De handleiding (`Zendure-EMS-handleiding.docx`) is bijgewerkt.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## [1.20.2] – Na een herstart meteen een juist plan

* **De planner rekent opnieuw zodra een set weer bereikbaar is** (de SOC-sensor van de set komt van *unavailable* of
  *unknown* terug). Bij het starten van Home Assistant rekende de planner meteen, vaak voordat de sets hun eerste
  rapport hadden gegeven. Hij plande dan zonder accu: in de plannertabel overal *SOC 0 %* en *🏠 net*, en in dat
  kwartier geen prijsacties, tot de volgende ronde (elke 5 minuten). Nu staat het juiste plan er een paar seconden na
  de herstart. Hetzelfde geldt als een set even wegvalt en terugkomt.
* Vervang `packages/zendure_ems.yaml` en herstart Home Assistant. Het dashboard is ongewijzigd (alleen het
  versienummer); opnieuw plakken mag maar hoeft niet.

## [1.20.1] – Terugleverprijs in de plannertabel

* **Nieuwe kolom *Terug* in de plannertabel** (Overzicht → Planner): de terugleverprijs per uur, het gemiddelde van
  de kwartieren, met een eigen kleurschaal (groen = laagste, rood = hoogste terugleverprijs in de tabel). Zo zie je na
  het einde van salderen direct waarom de planner wel of niet verkoopt: een verkoop loont alleen als de terugleverprijs
  hoog genoeg is tegenover de (terug)koopprijs.
  * De kolom verschijnt alleen als de terugleverprijs in minstens één uur afwijkt van de prijs: vanaf 2027 (*Salderen*
    op *Automatisch*) of met *Salderen* op *Uit*. Zolang je saldeert, zijn ze gelijk en blijft de tabel zoals hij was.
  * Een uur zonder terugleverprijs toont *–*.
* **Onder de kop van de planner** staat nu hoe de terugleverprijs is opgebouwd (attribuut `opbouw` van
  `sensor.zendure_ems_terugleverprijs`), bijvoorbeeld *gelijk aan afnameprijs (salderen)* of *Nordpool (kale prijs),
  btw, + 0.02 €/kWh, bonus 10 % overdag*.
* **Statistieken → Dagplanning:**
  * de verkoopmomenten staan er nu ook in: als regel *💶 Verkopen aan het net* in de tabel en als lijst onder de
    laadmomenten, met de gemiddelde terugleverprijs. Tot nu toe stond een verkoopkwartier in de dagplanning als
    *Accu levert aan huis*;
  * na het einde van salderen een kolom *Gem. terug* (gemiddelde terugleverprijs per blok), op dezelfde voorwaarde als
    de kolom *Terug* in de planner.
* **Statistieken → Prijs, laden en ontladen:** twee nieuwe reeksen, *Terugleverprijs (plan)* (paarse stippellijn; zolang
  je saldeert valt hij samen met *Prijs (plan)*) en *Verkopen gepland (−)* (paarse kolommen).
* Alleen het dashboard is gewijzigd (en het versienummer van het package). Plak `dashboards/dashboard.yaml` opnieuw in
  de Raw-configuratie-editor en vervang `packages/zendure_ems.yaml` (voor de versie en de updatemelding).

## [1.20.0] – Rendement per set zelf meten (van vol tot vol)

* **Nieuw: rendement heen en terug per set, gemeten van vol tot vol.** De automatisering *Zendure EMS: rendement
  meten van vol tot vol* draait elke keer dat een set 100 % bereikt (vanaf een geldige SOC onder 100 %, dus niet na
  een herstart). Omdat de accu dan even vol is als bij de vorige keer 100 %, is *energie ontladen ÷ energie geladen*
  (AC-zijde, eigen tellers per set) over die periode het echte rendement, stand-by- en omvormerverlies inbegrepen.
  * Een periode telt pas met minstens de helft van de capaciteit van de set geladen (minstens 1 kWh); anders loopt
    hij door tot de volgende keer 100 %.
  * Een uitkomst buiten 60–97 % telt niet mee en start een nieuwe periode (bv. een laadteller die een tijd niet
    telde: 14,8 kWh geladen tegen 20,0 kWh ontladen = 135 %). Een teller die opnieuw bij 0 begint, start ook opnieuw.
  * Het gemeten rendement is het gemiddelde van de cycli; vanaf de 4e cyclus telt de nieuwste voor 30 %. Opgeslagen in
    `input_text.zendure_setN_rendement_meting` (JSON); leegmaken = opnieuw beginnen.
* **`sensor.zendure_ems_rendement` gebruikt de eigen meting** per set vanaf 2 geldige cycli, als de Zendure-integratie
  voor die set geen geldige meting heeft en *Gemeten rendement per set gebruiken* aan staat. Daarmee rekenen de planner
  (capaciteitsgewogen gemiddelde) en de regeling (bij gelijke lading eerst de zuinigste set) per set met het
  gemeten rendement. Attribuut `bron` per set: *van vol tot vol (n cycli)*, of de reden waarom het vaste getal telt.
* Nieuw per set: `sensor.zendure_setN_laadvermogen` / `_ontlaadvermogen` (W, AC-zijde),
  `sensor.zendure_setN_energie_geladen` / `_ontladen` (kWh) en `sensor.zendure_setN_rendement_vol_tot_vol`
  (met `cycli`, `laatste_cyclus` en `status`). Op de setkaart: *Gemeten van vol tot vol* en *Meting*.
* De schakelaar heet nu *Gemeten rendement per set gebruiken (Zendure-integratie of van vol tot vol)*; zijn entity-id
  blijft gelijk.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. De tellers beginnen bij de update; de eerste meting volgt na de tweede keer 100 %.

## [1.19.2] – Geen "onbekende attributen" meer (Spook)

* **`vrij` en `bijgewerkt` van `sensor.zendure_ems_werkdagen`** meldde Spook als onbekende attributen in
  `sensor.zendure_ems_prijsactie`. Zonder Workday-integratie werd die sensor nooit bijgewerkt en had hij dus geen
  attributen. Nu draaien de blokken van *Werkdag of vrij* en *Zon per kwartier* altijd; alleen de aanroep van
  Workday of Forecast.Solar zit in een `if` (schakelaar aan en integratie geladen). De attributen bestaan daardoor
  altijd: leeg als de functie uit staat (*Werkdag of vrij* toont dan *Uit*, *Zon per kwartier* bron *Uit*). Lukt een
  aanroep van Forecast.Solar niet, dan blijven de laatste kwartierwaarden staan (de planner gebruikt ze hooguit 3 uur).
  * De antwoorden van die acties worden met een `variables`-actie uit de `if` gehaald. Dat werkt vanaf Home
    Assistant 2025.4; op een oudere versie krijgen deze twee functies geen gegevens en rekent de planner zoals zonder.
* **`accupacks` van `sensor.zendure_set3_temperatuur` / `set4`** meldde Spook als onbekend attribuut in het
  dashboard (sets zonder IP-adres worden nooit bijgewerkt). De kaart *Grenzen set N* toont bij *Laden beperken bij
  kou* nu de temperatuursensor zelf; de temperatuur per accupack staat in de details van die sensor.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Kies daarna bij de twee meldingen van Spook *Negeer* als ze niet vanzelf verdwijnen.

## [1.19.1] – Geen "onbekende actie" meer zonder Workday of Forecast.Solar

* **Spook meldde `workday.check_date` als onbekende actie** in `sensor.zendure_ems_werkdagen` als de
  Workday-integratie niet geïnstalleerd is. Dat was onschuldig (de actie draait alleen met *Feestdagen als weekend*
  aan en een ingevulde Workday-sensor), maar een configuratie hoort niet te verwijzen naar acties die er niet zijn.
  De actienamen van de optionele integraties (`workday.check_date` en `forecast_solar.get_forecast`) zijn nu
  templates; ze worden pas ingevuld als de actie echt draait. Verder verandert er niets.
* Na de update: herstart Home Assistant; de melding van Spook verdwijnt dan vanzelf (of kies *Negeer*).
* Vervang `packages/zendure_ems.yaml` en herstart Home Assistant. Het dashboard is ongewijzigd (alleen het
  versienummer); opnieuw plakken mag maar hoeft niet.

## [1.19.0] – Zon per uur, minimale winst bijleren, feestdagen in het bloktarief, laden beperken bij kou

Vier nieuwe mogelijkheden, elk met een eigen schakelaar.

* **Zonneverwachting per uur (Forecast.Solar)** – `input_boolean.zendure_ems_zon_per_uur`, staat na de update aan.
  De planner verdeelde het dagtotaal van Forecast.Solar over een vaste zonneboog (sinus tussen zonsopkomst en
  -ondergang). Nu haalt de nieuwe sensor `sensor.zendure_ems_zon_per_kwartier` elke 15 minuten de uurverwachting op
  met de actie `forecast_solar.get_forecast` (Forecast.Solar-integratie, `wh_period`; per kwartier met een betaald
  account) en zet die per kwartier klaar. Twee Forecast.Solar-koppelingen (bijvoorbeeld twee daken) worden opgeteld.
  * De planner gebruikt deze verdeling als de schakelaar aan staat en de gegevens hooguit 3 uur oud zijn; anders het
    dagtotaal zoals voorheen. *Zonneverwachting meetellen* en de geleerde zonnecorrectie blijven gelden.
  * **Open-Meteo Solar Forecast** (HACS): staat in *Zonneverwachting vandaag/morgen* een sensor met het attribuut
    `watts`, dan gebruikt de planner die kwartierwaarden ook (alleen de waarden van de dag van die sensor).
  * Solcast (`detailedForecast`) werkte al per half uur; dat blijft zo.
  * Zonbron op het dashboard: *Forecast.Solar per uur*, *Open-Meteo (watts)*, *Solcast (detail)* of
    *Totaal per dag (sinusverdeling)*.
* **Minimale winst bijleren** – `input_boolean.zendure_ems_drempels_leren`, staat uit. Eén keer per dag kijkt de EMS
  naar de laatste 14 dagen van *Gepland tegenover werkelijk*. Is werkelijk minder dan 80 % van gepland, dan komt er
  0,005 €/kWh bij op de minimale winst (netladen/verkopen én vasthouden/zon verdelen); is werkelijk meer dan gepland,
  dan gaat er weer 0,005 af. De correctie blijft tussen 0 en 0,05 €/kWh en staat bovenop je eigen waarde, het profiel
  en het seizoen (die worden niet overschreven). Nodig: 7 dagen en samen minstens € 0,50 gepland. Uit = correctie 0.
  * Nieuwe attributen van `sensor.zendure_ems_gepland_tegenover_werkelijk`: `dagen` (laatste 14 dagen),
    `drempel_correctie` en `drempel_reden`. Prijsactie: `drempel_correctie`.
* **Feestdagen als weekend (bloktarief)** – `input_boolean.zendure_ems_feestdagen`, staat uit, en
  `input_text.zendure_ems_werkdag_sensor`. Met de Workday-integratie van Home Assistant (binary_sensor, bijvoorbeeld
  land NL) vraagt de nieuwe sensor `sensor.zendure_ems_werkdagen` elk uur met `workday.check_date` op of gisteren,
  vandaag en morgen werkdagen zijn. Een vrije dag gebruikt dan de regel *Bloktarief weekend*. Een weekendregel is dus
  nodig; zonder weekendregel verandert er niets.
* **Laden beperken bij kou** – per set `input_boolean.zendure_setN_koude`, staat uit. Voor sets die op een koude plek staan. Het laadvermogen volgt de
  koudste accupack (`maxTemp` in het rapport): 100 % vanaf *Volle laadkracht vanaf* (`input_number.zendure_ems_koude_grens`,
  standaard 10 °C), lineair omlaag naar *Laadvermogen bij 0 °C* (`input_number.zendure_ems_koude_min`, standaard
  30 %) en daaronder. Geldt voor de regeling én de planner (die plant dan minder snel laden van het net). Prijsactie:
  attribuut `koudebeperking`, bijvoorbeeld *Set 1: 65 % (5.0 °C)*.
* Dashboard: de schakelaars staan bij *Planner* (zon per uur), *Prijssturing* (minimale winst bijleren),
  *Aansluiting* (feestdagen, alleen bij Bloktarief) en *Grenzen set N* (kou).
* Tests: `tests/test_1190.py` (15 tests).
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Bestaande instellingen blijven bewaard.

## [1.18.1] – Zuiniger uitlezen, rustigere status, gepland tegenover werkelijk klopt vanaf de start

* **Gepland tegenover werkelijk telt nu dezelfde kwartieren aan beide kanten.** In 1.18.0 begon *gepland* bij de
  installatie, maar kwam *werkelijk* uit de maandteller van de besparing. In de eerste maand stond werkelijk daardoor
  veel te hoog (alles van vóór de update telde mee), en die scheve maand kwam ook in de historie.
  * Werkelijk is nu per kwartier wat de besparingsteller (waarde ontladen − kosten laden) in dat kwartier veranderde,
    alleen voor kwartieren waarvoor ook een plan is meegeteld. De volgende run, een kwartier later, telt het
    werkelijke deel van het vorige kwartier op.
  * Mist een run (Home Assistant gestopt), dan wordt de geplande waarde van dat kwartier teruggenomen: het telt aan
    geen van beide kanten mee.
  * Na de update beginnen gepland en werkelijk voor deze maand opnieuw bij 0. Nieuw attribuut `sinds`; de kaart op
    Statistieken toont *Deze maand geteld vanaf …* als de telling later in de maand begon.
  * Nieuwe attributen voor de telling zelf: `open_kwartier`, `open_gepland`, `teller`, `teller_kwartier`.
* **Sets zonder IP-adres maken geen verzoeken meer.** De rapporten van de sets werden elk 5 s opgehaald, ook voor
  sets zonder IP-adres (die vroegen elke 5 s `manifest.json` aan Home Assistant zelf: bij 1 set ruim 50.000
  verzoeken per dag). Nu leest het blok van de grafieksensoren elke 5 s alleen de sets met een IP-adres uit via
  `homeassistant.update_entity`; de REST-bronnen zelf vragen nog maar eens per uur.
* **Netmeter-bron niet meer elke seconde uitgerekend.** De P1 wordt nog steeds elke seconde gelezen, maar de tekst van
  `sensor.zendure_ems_netmeter_bron` (met een zoekactie in het entiteitenregister) wordt nu elke 30 s, bij de start en
  bij een wijziging van *Netmeter-sensor* of *P1 IP-adres* bijgewerkt.
* **Status zonder aftellers.** *Minimale looptijd (nog 12 s)* en *Rusttijd na stoppen (nog 7 s)* gaven elke seconde
  een nieuwe status: tientallen verschillende toestanden per dag in de recorder, het logboek en de tijdlijn. De status
  is nu kortweg *Minimale looptijd* of *Rusttijd na stoppen*; de resterende tijd staat in het nieuwe attribuut
  `nog_seconden` van `sensor.zendure_ems_regelaar` (die al buiten de recorder blijft). Het dashboard toont hem onder
  Status zolang een van die twee actief is.
* **Tests** draaien nu ook op een schone checkout: `tests/conftest.py` genereert `out/` aan het begin van elke
  testrun. Nieuwe tests in `tests/test_1180.py`.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Er zijn geen nieuwe instellingen.

## [1.18.0] – Verkopen en terugkopen, ruimte voor goedkoop laden, lerende zonmarge, gepland tegenover werkelijk

* **Verkopen en later goedkoper terugkopen** (bij *Verkopen plannen*, profielen *Dynamisch Handelen*). Tot nu toe
  verkocht de planner alleen voorraad die later niet meer nodig was, of energie die hij eerst had ingekocht. Nu
  verkoopt hij ook voorraad die later wél nodig is, als hij die tussendoor goedkoper kan terugkopen. Voorbeeld: volle
  accu, ochtendpiek € 0,38, 's middags een negatieve prijs, 's avonds € 0,40. De planner verkoopt nu 's ochtends,
  vult de accu 's middags tegen de negatieve prijs en heeft 's avonds weer genoeg. In de test met 3 sets verkocht
  hij zo ruim 11 kWh extra in de ochtendpiek, die eerder in de accu bleef staan.
  * Dezelfde regel als bij inkopen: *terugleverprijs × √rendement − slijtage − minimale winst* moet minstens
    *terugkoopprijs ÷ √rendement* zijn. Tussen verkoop en terugkoop mag de accu niet leeg raken; na het terugkopen
    is de voorraad weer zoals gepland.
  * Eerder inkopen en later terugkopen worden samen afgewogen, goedkoopste kwartier eerst.
  * De planner bekijkt nu de 32 duurste kwartieren om te verkopen (was 16), zodat ook een ochtendpiek die iets
    goedkoper is dan de avondpiek meedoet.
  * In één kwartier wordt nooit tegelijk ingekocht en verkocht.
  * Reden op het dashboard: *Terugkopen na verkoop*. Nieuw attribuut `terugkopen_na_verkoop_kwh`.
* **Ruimte voor laden bij een lage of negatieve prijs**, ook zonder *Verkopen plannen*. Laden bij een negatieve prijs
  (*Laden bij negatieve prijs*) of onder *Laden van het net onder* gebeurde al, maar de planner rekende er niet mee.
  Nu wel: in zo'n kwartier laden de sets in de planning op vol vermogen tot de accu vol is, en voedt het net het
  huis. Daardoor houdt *Slim ontladen* de accu 's ochtends niet meer vast voor de avond als hij 's middags toch
  goedkoop wordt gevuld: de accu levert 's ochtends gewoon aan het huis en maakt zo ruimte. De geplande lading staat
  in het plan (🔌) en in de nieuwe attributen `laden_lage_prijs_kwh` en `laden_lage_prijs_momenten`.
* **Lerende veiligheidsmarge op de zonneverwachting.** Voor zon verdelen en verkopen telde de planner vast hooguit
  75 % van het verwachte overschot mee. Nu leert hij die marge uit de historie van de zonnecorrectie (tot 14 dagen
  verwacht en gemeten): per dag *gemeten ÷ (verwacht × correctie)*, en de marge is het gemiddelde min één
  standaardafwijking, tussen 50 en 90 %. Een betrouwbare verwachting geeft dus meer ruimte, een wisselvallige
  minder. Nodig: *Zonnecorrectie leren* aan en minstens 5 bruikbare dagen; anders blijft het 75 %. Nieuwe
  attributen `zonmarge` en `zonmarge_bron`.
* **Gepland tegenover werkelijk.** Nieuwe sensor `sensor.zendure_ems_gepland_tegenover_werkelijk`: elk kwartier telt
  hij op wat de planner aan het begin van dat kwartier verwachtte te besparen, en zet dat naast de besparingsteller,
  voor vandaag en deze maand. De laatste 12 maanden blijven bewaard. Op het tabblad Statistieken staat onder
  *Besparing door de accu* de nieuwe kaart *Gepland tegenover werkelijk*. Valt werkelijk steeds lager uit, dan staan
  minimale winst of slijtage waarschijnlijk te laag, of kloppen de verbruiks- of zonverwachting niet.
  * Gepland weegt hetzelfde als de besparingsteller: accu naar het huis tegen de afnameprijs, verkopen tegen de
    terugleverprijs, min laden van het net tegen de afnameprijs en laden met zon tegen de terugleverprijs.
  * Nieuw attribuut `kwartierplan` op `sensor.zendure_ems_prijsactie` (de geplande waarde van het huidige kwartier).
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor. Bestaande instellingen blijven bewaard; er zijn geen nieuwe instellingen.

## [1.17.1] – Grafieken tonen alleen de sets die je gebruikt

* **Geen lege sets meer in de grafieken.** *Laadtoestand (24 uur)* en *Vermogen (laatste 3 uur)* op Overzicht
  toonden altijd Set 1 tot en met 4, ook als je minder sets hebt: de ongebruikte sets stonden in de legenda als
  *Niet beschikbaar*. Nu staan er alleen lijnen in voor sets met een IP-adres. Dat werkt voor elke combinatie,
  dus ook met bijvoorbeeld set 1 en 3 zonder set 2. Een set met een IP-adres die even offline is, blijft gewoon
  in de grafiek staan.
  * Home Assistant kan in een grafiek geen losse lijn verbergen. Het dashboard heeft daarom per grafiek een
    versie voor elke combinatie van sets; alleen de versie die bij jouw ingevulde IP-adressen past is zichtbaar.
  * Meters, setkaarten, *Grenzen set N* en de kaarten per set op Statistieken werden al verborgen zonder
    IP-adres; dat blijft zo. De IP-velden zelf blijven altijd zichtbaar, zodat je een set kunt toevoegen.
* Alleen het dashboard is gewijzigd. Vervang ook `packages/zendure_ems.yaml` (alleen het versienummer en de
  updatemelding zijn anders) en plak `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor.
* README en LEESMIJ verwijzen niet meer naar de generator.

## [1.17.0] – Prijsbron Bloktarief: vaste prijzen in tijdsblokken

* **Nieuwe prijsbron Bloktarief** voor contracten met vaste prijzen in tijdsblokken, zoals Eneco *VoordeelMomenten*
  (dal 10–17 en 22–05 uur, de rest normaal). Keuze `input_select.zendure_ems_prijsbron`: *Prijssensor*
  (standaard, zoals tot nu toe) of *Bloktarief*.
  * De blokken staan in één regel, `input_text.zendure_ems_bloktarief`: per blok begintijd=prijs, gescheiden door
    `;`, bijvoorbeeld `05:00=0,35; 10:00=0,27; 17:00=0,35; 22:00=0,27`. De prijs is wat je per kWh betaalt, inclusief
    belastingen. Een komma of een punt mag, en een waarde van 2 of meer telt als cent (`27` = 0,27 €/kWh). Een blok
    loopt tot de volgende begintijd, het laatste blok van de dag loopt door tot het eerste van de volgende dag.
    Onleesbare delen worden overgeslagen.
  * Optioneel een eigen regel voor het weekend (`input_text.zendure_ems_bloktarief_weekend`), bijvoorbeeld
    `00:00=0,27` voor een klassiek dubbeltarief met de hele zaterdag en zondag dal. Leeg = zoals werkdagen.
  * De planner krijgt de blokken als gewone prijsblokken voor vandaag en morgen (tot middernacht na morgen, binnen
    zijn horizon van 36 uur). Slim laden, slim ontladen, vasthouden, minimale winst, slijtage en het seizoen werken
    dus ongewijzigd. Met dezelfde prijzen als Nordpool-sensor maakt de planner precies dezelfde planning (test).
  * Of laden in het dal loont, rekent de planner zoals altijd uit: dalprijs ÷ rendement + slijtage + minimale winst
    moet onder de piekprijs liggen. Bij 0,27 en 0,35 €/kWh en 85 % rendement lukt dat met de winterwaarden
    (0,02 en 0,01), niet met de zomerwaarden (0,05 en 0,03). Met *Slim ontladen* aan (profiel
    *Dynamisch NOM (Duur)*) houdt de accu in het dal de lading vast als die anders niet tot het eind van de piek
    reikt, met de lagere *minimale winst bij vasthouden*.
  * **Teruglevering**: na salderen is de terugleverprijs bij Bloktarief de *vaste vergoeding*
    (`input_number.zendure_ems_teruglever_vast`, eventueel met bonus). Een kale-prijssensor gaat voor als die is
    ingevuld. Tijdens salderen is de terugleverprijs gelijk aan de blokprijs.
  * Nieuw attribuut `bloktarief` op `sensor.zendure_ems_prijsactie`, bijvoorbeeld *Nu 0.27 €/kWh tot 17:00, daarna
    0.35 €/kWh*, of *Geen geldige blokken ingevuld*. `prijsbron` toont *Bloktarief*.
  * Feestdagen kent het bloktarief niet apart.
* **Dashboard**, Instellingen → Aansluiting: de keuze *Prijsbron*. Bij *Bloktarief* staan daar de twee regels en
  *Bloktarief nu*, en de prijssensor verdwijnt uit beeld. Op de kaart *Teruglevering* zegt het label van de vaste
  vergoeding dat die bij Bloktarief de hele terugleverprijs is.
* Na de update staat de prijsbron op *Prijssensor*: er verandert niets tot je hem omzet.
* Tests: `tests/test_bloktarief.py` (9 tests).

## [1.16.1] – Profielen Snel laden en Snel ontladen

* **Twee nieuwe profielen** in *Profiel activeren* (`input_select.zendure_ems_profiel`): **Snel laden** en
  **Snel ontladen**. Ze zetten alleen de modus, op *Laden (vol vermogen)* of *Ontladen (vol vermogen)*:
  * elke set laadt of ontlaadt op zijn eigen *Max laden* / *Max ontladen* (`input_number.zendure_setN_max_laden` /
    `…_max_ontladen`), samen begrensd door *Systeem max laden* / *Systeem max ontladen* (als die niet 0 is);
  * *Laden toegestaan*, *Ontladen toegestaan*, de SOC-grenzen en de eigen modus per set blijven gelden;
  * is de accu vol (Snel laden) of leeg tot min SOC + reserve (Snel ontladen), dan gaat de modus na 2 minuten terug
    naar de modus van daarvoor, net als bij het zelf kiezen van die modi;
  * overige instellingen (slim laden/ontladen, prijsdrempels, minimale winst, slijtage, seizoen) blijven ongemoeid.
* *Actief profiel* toont *Snel laden* of *Snel ontladen* zolang die modus aan staat.
* Dashboard: de uitleg bij de modi noemt de twee profielen.
* Tests: drie nieuwe tests in `tests/test_profiles.py`, waaronder een simulatie met verschillende max per set.

## [1.16.0] – Seizoensinstelling: winter- en zomerwaarden bovenop elk profiel

* **Nieuw: Seizoen** (`input_select.zendure_ems_seizoen`: *Uit*, *Automatisch*, *Winter*, *Zomer*). Het seizoen is
  een laag bovenop elk profiel. Het profiel (bijvoorbeeld *Dynamisch NOM*) bepaalt de strategie: modus, slim laden en
  ontladen, verkopen en drempels. Het seizoen bepaalt alleen hoe gevoelig de planner is: *Minimale winst per kWh*
  (`input_number.zendure_ems_min_spread`) en *Slijtagekosten per kWh* (`input_number.zendure_ems_slijtage`).
  * Waarom: in de winter zijn de prijsverschillen klein en vult de zon de accu niet. Met lage drempels laadt de
    planner dan vaker goedkoop van het net. In de zomer vult de zon de accu en voorkomen hogere drempels laadcycli voor
    een paar cent.
  * Eigen waarden per seizoen: `input_number.zendure_ems_winter_minimale_winst` (standaard 0,02 €/kWh),
    `…_winter_slijtage` (0,01), `…_zomer_minimale_winst` (0,05) en `…_zomer_slijtage` (0,03).
  * *Winter* en *Zomer* zetten het seizoen vast. *Uit* verandert niets.
  * **Automatisch** kiest elke dag op de controletijd (`input_datetime.zendure_ems_seizoen_controletijd`,
    standaard 20:00, als Forecast.Solar morgen al kent) met het **verwachte zonoverschot morgen**. Onder
    *Winter als zonoverschot onder* (standaard 0 %) wordt het winter, boven *Zomer als zonoverschot boven*
    (standaard 50 %) zomer. Daartussen blijft het huidige seizoen staan, zodat het niet elke dag wisselt.
* **Nieuwe sensor `sensor.zendure_ems_zonoverschot_morgen`** (%): (zonneverwachting morgen × zonnecorrectie − verbruik
  tussen zonsopkomst en zonsondergang uit het geleerde verbruiksprofiel) ÷ bruikbare accucapaciteit. De bruikbare
  capaciteit is per set die meedoet capaciteit × (max SOC − min SOC). Omdat het een percentage van je eigen accu is,
  werken dezelfde grenzen bij een kleine en een grote installatie. Een set die uit staat of niet bereikbaar is, telt
  niet mee. Zonder zonneverwachting is de sensor *niet beschikbaar* en blijft het seizoen staan.
  * Onderbouwing van 0 en 50 %: met een jaar meetgegevens van een installatie met 11,8 kWh bruikbare accu werd
    het van april tot en met augustus vrijwel elke dag zomer, in maart en september een paar dagen, en van oktober
    tot februari steeds winter, met ongeveer 22 wissels per jaar. Strengere grenzen (30/80 %) gaven midden in de
    zomer steeds winterdagen.
* **Nieuwe sensor `sensor.zendure_ems_profiel_en_seizoen`**, bijvoorbeeld *Dynamisch NOM · Winter (automatisch)*,
  *… · Zomer (handmatig)* of *… · seizoen uit*.
* **Nieuwe automatisering *Zendure EMS: seizoen*** (`zendure_ems_seizoen`, de 13e). Ze kiest het seizoen bij een
  andere keuze en op de controletijd. Ze zet de waarden van het actieve seizoen ook opnieuw als je een profiel
  activeert (een *Mijn profiel* bevat zijn eigen minimale winst en slijtage), als je een seizoenswaarde wijzigt en
  bij het starten van Home Assistant. Ze schrijft alleen als de waarde echt anders is, en zet een regel in het
  logboek als het seizoen wisselt.
* **Dashboard**:
  * Overzicht: de keuzelijst *Seizoen* staat tussen *Modus* en *Profiel activeren*, en de regel *Profiel + seizoen*
    staat onder *Actief profiel*.
  * Instellingen: een nieuwe inklapbare kaart **Seizoen (minimale winst en slijtage)** direct onder *Prijssturing*,
    met de keuze, het actieve seizoen, de winter- en zomerwaarden, de controletijd, de twee grenzen, het verwachte
    zonoverschot en de aan/uit-schakelaar van de automatisering.
* **Standaard staat het seizoen op *Uit***, na een nieuwe installatie én na de update. Er verandert dus niets tot je
  het zelf aanzet. De nieuwe velden krijgen bij de update eenmalig hun standaardwaarde.
* **Heb je de seizoensfunctie al los aangemaakt** (als helpers en automatisering in de UI, met dezelfde namen)?
  Verwijder die dan vóór de update, anders geeft Home Assistant dubbele ID's. Zie *Seizoen* → *Overstappen van
  losse helpers* in LEESMIJ.md.
* Tests: `tests/test_seizoen.py` (23 tests). De testsimulator kent nu ook `as_datetime` en `as_local`.

## [1.15.5] – Slimmer verdienmodel: zon verdelen, verkopen met bijvullen door de zon, eigen drempel voor vasthouden

* **Zon slim verdelen** (nieuwe schakelaar `input_boolean.zendure_ems_zon_verdelen`, staat na de update aan).
  De simulatie van de planner houdt nu per kwartier bij hoeveel zon de accu in gaat (`ab`) en hoeveel er niet meer
  in past en het net op gaat (`spill`). Bij een verwacht overschot in kwartier B zoekt de planner een eerder kwartier
  A waarin de accu zon opslaat. Is *terugleverprijs A − terugleverprijs B* ≥ *minimale winst bij vasthouden*, dan
  levert hij de zon in A terug en vult hij de accu in B. Er gaat evenveel zon de accu in en het net op, maar het
  teruggeleverde deel brengt meer op. Het kost geen extra laadcyclus en geen rendementsverlies.
  * Paren met de grootste winst eerst. De accu mag tussen A en B niet leeg raken.
  * Een overschotkwartier tussen A en B levert dan ook terug en laadt alleen wat gepland is. Een paar wordt
    overgeslagen als zo'n tussenkwartier een lagere terugleverprijs heeft dan B, want dan is opslaan daar beter.
  * Nieuwe prijsactie `feed_in`: *Zon terugleveren, accu later vullen*. De regeling doet nul op de meter, maar de
    sets laden hooguit het geplande vermogen (attribuut `laadvermogen`; onder *Minimaal vermogen per set*: niet) en
    ontladen gewoon voor het huis. Status: *Zon terugleveren, accu later vullen* of *Zonne-overschot deels laden
    (max … W), rest terugleveren*.
  * Alleen in de modus *Prijsgestuurd*.
* **Verkopen telt de zon mee** (*Verkopen plannen*). Bij verkopen uit voorraad mocht de voorraad na de verkoop
  nergens onder 0 komen, terwijl de zon een uitverkochte accu vaak gewoon weer vult met overschot dat anders het net
  op gaat. Die verkopen bleven dus liggen. Nu verlaagt een verkoop de voorraad na elk overschotkwartier met wat dat
  overschot bijvult. Grens: *x ≤ voorraad[k] + bijvulling(na i … k)* voor elk later kwartier k.
  * Het bijgevulde deel kost wat die zon op het net zou hebben opgebracht. Het hoeft dus alleen
    *terugleverprijs × √rendement − slijtage − minimale winst ≥ terugleverprijs van het overschotkwartier ÷
    √rendement* te halen. Die gemiste teruglevering telt mee in `verwachte_handelswinst`.
  * Andersom verkoopt de planner niet meer terwijl de zon nog overschiet tegen bijna dezelfde prijs. Een verkoop zou
    die zon dan meteen in de accu laten lopen, en dat leverde in 1.15.4 een te rooskleurige planning op. Ook de
    verwachte SOC in de middag klopt daardoor beter.
  * In de testscenario's (ochtendpiek 0,45, middag 0,02, zonnige dag, verbruik 0,9–1,4 kW): 1,6 tot 4,2 kWh meer
    verkocht en € 0,5 tot € 1,6 per dag meer verwachte winst, zonder extra netafname voor het huis.
* **Eigen minimale winst voor vasthouden** (nieuw veld `input_number.zendure_ems_min_spread_vasthouden`,
  *Minimale winst bij vasthouden en zon verdelen*, standaard 0,02 €/kWh). Vasthouden (*Slim ontladen*) gebruikte
  dezelfde *Minimale winst per kWh* als laden van het net, terwijl vasthouden geen extra cyclus en geen extra verlies
  kost. Prijsverschillen onder 5 cent bleven daardoor liggen. Laden van het net en verkopen gebruiken nog steeds
  *Minimale winst per kWh*. De vroege stop van de zoekloop (1.15.4) gebruikt de laagste van de twee drempels en
  blijft exact.
* **Veiligheidsmarge op de zonneverwachting**: voor zon verdelen en verkopen samen telt de planner hooguit 75 % van het
  verwachte overschot mee.
* **Rekentijd**: de extra stappen kosten wat rekenwerk. Gemeten op een pc, 48 uur vooruit en een zonnige dag:
  * met alleen *Zon slim verdelen* ongeveer 29 ms per planning, tegen 21 ms in 1.15.4;
  * met *Verkopen plannen*, *Slim ontladen* en *Zon slim verdelen* samen ongeveer 48 ms, tegen 34 ms.

  De planner rekent elke 5 minuten. Op een Raspberry Pi of HA Green is het enkele keren zoveel, nog steeds ruim onder een
  seconde. De zoekloop van 1.15.4 is ongewijzigd snel.
* **Nieuwe attributen** op `sensor.zendure_ems_prijsactie`: `zon_verdelen`, `zon_verdelen_kwh`,
  `zon_verdelen_extra_opbrengst`, `zon_terugleveren_momenten`, `verwacht_overschot_naar_net_kwh` en
  `verkopen_bijgevuld_door_zon_kwh`. In `sensor.zendure_ems_planning` (attribuut `komende`) heeft elk kwartier
  `zx` (gepland terugleveren van zon, kWh).
* **Dashboard**: planner met *☀️ terugleveren* per uur en bij *Volgende*, kop met de verwachte extra opbrengst,
  tabblad Statistieken met de regel *Zon terugleveren, accu later vullen*. Instellingen → Prijssturing heeft de
  nieuwe schakelaar en het nieuwe veld.
* **Profielen**: *huidige instellingen opslaan als mijn profiel* bewaart ook `mh` (minimale winst bij vasthouden) en
  `zv` (zon slim verdelen). De vaste profielen zijn niet gewijzigd.
* **Update**: bij een update van een versie vóór 1.15.5 wordt *Minimale winst bij vasthouden* eenmalig op
  0,02 €/kWh gezet en *Zon slim verdelen* aangezet. Al je andere instellingen blijven bewaard.
* Nieuwe tests `tests/test_1155.py` (zon verdelen, marge, drempel, alleen bij overschot en in Prijsgestuurd,
  opslaan in de goedkoopste overschotkwartieren, regeling met begrensd laden, verkopen met bijvullen, geen verkoop
  tijdens zon tegen dezelfde prijs, eigen drempel voor vasthouden, netladen met de gewone drempel, update,
  profielen, dashboard). Alle bestaande tests slagen, ook met *Zon slim verdelen* aan.
* LEESMIJ, README en handleiding bijgewerkt.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (nieuwe velden en planningsregel).

## [1.15.4] – Lichter voor Home Assistant en de database, HomeWizard Instant

* **Snellere kwartierplanner, zelfde uitkomst.** Met *Slim laden* of *Slim ontladen* aan zocht de planner voor elk
  kwartier met een tekort alle eerdere kwartieren af (tot 4 keer). Dat kostte per keer rekenen honderden
  milliseconden, op een Raspberry Pi of HA Green langer, en Home Assistant wacht zolang een template rekent. De
  zoekloop haalt prijzen en uren nu uit gewone lijsten, rekent de laadkosten per kwartier één keer uit en stopt
  exact zodra (1) geen eerder kwartier nog goedkoper kan zijn dan het beste gevonden kwartier of nog de moeite waard
  is, of (2) de accu ergens tussen dat kwartier en nu vol zou raken. Gemiddeld ongeveer 15 % en in het zwaarste
  geval ongeveer 25 % sneller. In 144 scenario's (uur- en kwartierprijzen, verschillende SOC's, alle combinaties van
  slim laden/ontladen) is de uitkomst identiek aan 1.15.3.
* **Kwartiergemiddelde huisverbruik op de 5-s-sensor.** `sensor.zendure_ems_huisverbruik_kwartiergemiddelde`
  rekende met `sensor.zendure_ems_huisverbruik`, die met een snelle P1 elke seconde verandert, en schreef dus ook
  elke seconde naar de database. De bron is nu `sensor.zendure_ems_grafiek_huisverbruik` (elke 5 s, `sampling_size`
  1000). Omdat die bron wel in de database staat, is het gemiddelde na een herstart meteen weer gevuld.
* **kWh-tellers op 10 Wh** (`round: 2`, was 3) voor de zeven energiesensoren van het package (geladen, ontladen, huis,
  netafname, netteruglevering, zon, EV). Met 1 Wh kregen ze bijna elke 5 s een nieuwe waarde in de database. De
  integratie telt intern exact door, dus totalen, kosten en statistieken veranderen niet.
* **Recorder-exclude uitgebreid** (LEESMIJ, stap 3 van *Installatie*): `event_types: zendure_ems_regelaar` en
  `automation.zendure_ems_regeling`. Het event en het attribuut `last_triggered` van de automatisering veranderen bij
  elke regelstap; zonder exclude komen daar per dag tienduizenden rijen van in de database.
* **HomeWizard Instant als aanbevolen netmeter.** De HACS-integratie HomeWizard Instant (domein `homewizard_instant`)
  geeft elke seconde een nieuwe meterwaarde van de P1, terwijl de officiële integratie elke 5 s bijwerkt. Het
  package herkent elke integratie met dat domein.
  Gemeten op een echte installatie: 78 tegen 18 waarden in 2 minuten, en de regeling ziet dan een meterinterval van
  ~0,9 s. Vul de vermogensensor van HomeWizard Instant in als *Netmeter-sensor*:
  * *Netmeter-bron* herkent die sensor en toont *HomeWizard Instant (elke seconde): sensor.…*.
  * De velden op Instellingen heten nu *Netmeter-sensor (bv. HomeWizard Instant, elke seconde)* en
    *HomeWizard P1 IP-adres (alleen zonder HomeWizard Instant)*. Het package leest de P1 alleen nog zelf uit als het
    IP-adres is ingevuld; met HomeWizard Instant laat je dat leeg.
  * LEESMIJ (*Vereisten*, recorder-tip voor de vermogensensoren van HomeWizard Instant) en handleiding bijgewerkt.
* Nieuwe tests `tests/test_1154.py`.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (twee veldnamen op Instellingen zijn gewijzigd). Pas je `recorder:`-blok aan en herstart.

## [1.15.3] – Nordpool-prijssensor zonder `end`

* **De planner werkt nu ook als de prijsblokken geen `end` hebben.** De planner las van elke prijs in `raw_today` en
  `raw_tomorrow` zowel `start` als `end`. Een prijssensor die alleen `start` en `value` geeft, leverde daardoor
  0 prijsblokken op. De prijsactie bleef dan op *Geen prijsdata: nul op de meter*, de planner op het dashboard toonde
  *Geen prijsdata* en het log vulde zich met `Template variable warning: 'dict object' has no attribute 'end'`.
* **Waar dat voorkomt:** de officiële *Nord Pool*-integratie van Home Assistant heeft geen `raw_today`. Met een
  template-sensor kun je die attributen nabouwen onder de oude naam (bijvoorbeeld `sensor.nordpool_kwh_nl_eur_3_09_0`).
  Met kwartierprijzen worden de attributen dan al snel groter dan de recorderlimiet van 16 KB; door `end` weg te laten
  blijven ze eronder.
* **Hoe het nu werkt:** heeft een blok geen `end`, dan loopt het tot het volgende blok begint (als dat binnen 2 uur
  is). Het laatste blok duurt even lang als het blok ervoor; staat er maar één blok, dan 15 minuten. Een gat in de
  data (bijvoorbeeld morgen begint pas om 06:00) wordt niet overbrugd. Zo kloppen ook de dagen met de wisseling naar
  zomer- of wintertijd (92 of 100 kwartieren).
* **Met `end` verandert er niets:** de HACS-integratie Nordpool, Zonneplan ONE en ENTSO-e werken precies als voorheen.
  Hetzelfde geldt voor de optionele *Terugleverprijs-sensor* (kale prijs).
* Nieuwe tests `tests/test_nordpool_no_end.py` (kwartier- en uurprijzen zonder `end`, het laatste blok, een gat in de
  data, de terugleverprijs-sensor, en geen ontbrekende `end` meer in de template).
* LEESMIJ, README en handleiding: de officiële Nord Pool-integratie via een template-sensor staat nu bij de
  prijssensoren.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (alleen het versienummer is gewijzigd).

## [1.15.2] – Max laad-/ontlaadvermogen per set boven 2400 W

* **Max laadvermogen en Max ontlaadvermogen per set kunnen nu tot 8000 W** (was vast 2400 W). Nieuwere Zendure-sets,
  zoals de SolarFlow 4000 Mix (4000 W laden/ontladen), kun je zo volledig benutten. Je stelt het per set in op het
  tabblad Instellingen, kaart *Grenzen set N*. Dat is een gewone instelling, dus de waarde blijft bij elke update bewaard.
* **De standaardwaarde blijft 2400 W.** Bestaande installaties houden hun ingestelde waarde; er verandert niets tot je
  het veld zelf ophoogt.
* **De set begrenst zelf.** Het werkelijke vermogen is per set het laagste van jouw veld en wat de set zelf
  rapporteert (`chargeMaxLimit` bij laden, `inverseMaxPower` bij ontladen, zoals ingesteld in de Zendure-app). Een
  2400 W-set gaat dus nooit boven 2400 W, ook niet als je 8000 W invult.
* De bovengrens van *Max stap per cyclus*, *Systeem max laden* en *Systeem max ontladen* is meegegroeid naar
  4 × 8000 = 32000 W. De standaardwaarden zijn niet gewijzigd.
* Nieuwe tests `tests/test_set_max_power.py` (een 4000 W-set laadt en ontlaadt boven 2400 W; een 2400 W-set blijft
  begrensd op zijn eigen rapport).
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## [1.15.1] – Kalibratie dichter bij het gekozen aantal weken

* **Minder marge bij *Wekelijks*, *Elke 2 weken* en *Elke 3 weken*.** Een set was op de gekozen dag al aan de beurt
  als hij minstens 7 × aantal weken − 4 dagen geen 100 % had gehaald (3, 10 of 17 dagen). Bij *Elke 3 weken* kon
  hij daardoor al na 17 dagen opnieuw volladen. De grens is nu 7 × aantal weken − 1 dag (**6, 13 of 20 dagen**).
  Die ene dag marge is nodig omdat een kalibratie vaak pas in de nacht na de gekozen dag klaar is (tot *Klaar om*);
  zo blijft een vaste ronde precies 1, 2 of 3 weken.
* **Nooit voorbij *Uiterlijk na*.** Zou de volgende gekozen dag op of na *Uiterlijk na* vallen, dan doet de set al
  mee op de laatste gekozen dag daarvoor. Voorbeeld: *Elke 3 weken*, *Uiterlijk na* 21 dagen: dan is de grens 14
  dagen. Het vangnet op een willekeurige dag is daardoor alleen nog nodig als de kalibratie mislukt.
* Voorbeeld: op zondag 15 november gekalibreerd, maandag 16 november 04:46 op 100 %. Volgende ronde zondag
  6 december (20 dagen). Een set die door de zon op dinsdag 17 november of later 100 % haalt, slaat 6 december over
  en gaat op 13 december (26 dagen, nog voor *Uiterlijk na* 28).
* LEESMIJ, handleiding en de tijdlijn `docs/kalibratie-voorbeeld.png` zijn bijgewerkt; tests aangepast en
  uitgebreid (ronde die in de nacht klaar is, grens onder *Uiterlijk na*).
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (alleen het versienummer is gewijzigd).

## [1.15.0] – Per set de volgende kalibratie

* **Per set zie je nu wanneer hij weer naar 100 % gaat.** De kaart *Kalibratie (volladen naar 100 %)* op het tabblad
  Instellingen heeft onder *Set N laatst 100 %* een nieuwe regel *Set N volgende 100 %*, bijvoorbeeld
  *zo 06-12 (over 21 dagen)*. Tot nu toe was er alleen de gezamenlijke *Status*, die de eerstvolgende datum van
  alle sets samen toont.
* **Waarom dit nodig is:** elke set telt vanaf zijn eigen *laatst 100 %*. Haalt één set tussendoor al 100 % (door de
  zon of een goedkope nacht), dan telt dat als kalibratie en schuift alleen zijn eigen ronde op. De sets kunnen
  daardoor op verschillende dagen kalibreren; de nieuwe regel laat per set zien wanneer.
* De regel volgt precies dezelfde regels als de planner: de gekozen dag zodra er minstens 7 × aantal weken − 4 dagen
  voorbij zijn (vanaf 1.15.1: − 1 dag), de ingevulde datum bij *Op datum*, en *Uiterlijk na* als vangnet (de vroegste van die twee telt).
  Andere teksten: *Bezig, klaar uiterlijk morgen 07:00* (op de kalibratiedag), *Uit* of *Uit (te laat: 35 dagen)*,
  *Niet (Alleen slim ontladen)* en *Wacht op eerste keer 100 %* (bij *Alleen na max. aantal dagen* zonder datum).
* Nieuwe sensoren `sensor.zendure_setN_volgende_kalibratie` (alleen beschikbaar voor een set met IP-adres). Verder is
  niets aan de regeling of de planner gewijzigd.
* Handleiding en LEESMIJ: nieuw rekenvoorbeeld *een set haalt tussendoor al 100 %*, met een tijdlijn
  (`docs/kalibratie-voorbeeld.png`).
* Nieuwe tests voor de volgende kalibratie per set (elke 3 weken, eerder vol door de zon, de grensdag, het vangnet,
  op datum, uit, alleen slim ontladen en de doorloop tot *Klaar om*).
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## [1.14.5] – Geen laad- of verkoopactie meer voor een paar Wh

* **De planner kon een kwartier inplannen met maar een paar Wh.** Bij *Verkoop plannen* verdeelt de handelsstap de
  inkoop voor een verkoop greedy over de goedkoopste kwartieren, begrensd door de verkoopruimte, het laadvermogen
  en de vrije ruimte in de accu. Zat een goedkoop kwartier vol, dan ging het restant naar het volgende kwartier, ook
  als dat maar 5 Wh was. In de praktijk: om 11:15 *Laden van het net* met als reden *Inkopen voor verkoop: 0.01 kWh
  dit kwartier*. Om 11:20 rekende de planner opnieuw en verviel het kwartier.
* **Een laad- of verkoopactie startte al vanaf 2 Wh in het kwartier**, en dan op het minimum van 200 W. Set 1 ging
  daardoor van ontladen naar laden en 5 minuten later weer terug: twee relaisschakelingen voor bijna niets. Hetzelfde
  kon bij *Verkopen aan het net* gebeuren.
* **Nu start een nieuwe laad- of verkoopactie pas vanaf 0,05 kWh in het kwartier** (200 W gedurende een kwartier).
  Een actie die al loopt (de vorige prijsactie was dezelfde) gaat door zolang er nog iets gepland staat. Zo wordt
  hij niet aan het eind van een kwartier afgebroken om een kwartier later weer te starten.
* De handelsstap legt geen inkoop onder 0,05 kWh meer in een kwartier dat nog niet laadt. Het lopende kwartier telt
  als ladend als de prijsactie al *Laden van het net* is.
* De attributen *laadmomenten* en *verkoopmomenten* tonen alleen nog kwartieren met minstens 0,05 kWh, en voor
  het huidige kwartier alleen als er nu echt geladen of verkocht wordt.
* Nieuwe tests: een restje van een paar Wh start geen laad- of verkoopactie, een lopende actie gaat door met een
  klein restant, en een dag met kwartierprijzen en handelen start nooit een actie onder 0,05 kWh.
* Alleen de prijsplanner (`sensor.zendure_ems_prijsactie`) is gewijzigd; nieuwe helpers en instellingen zijn er niet.
  Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (alleen het versienummer is gewijzigd).

## [1.14.4] – Standby na inactiviteit werkt nu altijd

* **Een set in rust ging vaak niet in standby.** De sensoren *Zendure setN inactief* vroegen dat de laadlimiet
  (`inputLimit`) én de ontlaadlimiet (`outputLimit`) allebei 0 waren. Bij het stoppen schrijft de regeling alleen de
  limiet van de huidige richting op 0 (zo is er geen `acMode`-wissel nodig), en de set blijft in zijn rapport de oude
  limiet van de andere richting melden. Een set die sinds zijn laatste standby beide kanten op had gewerkt, telde
  daardoor nooit als inactief en bleef aan staan; in de praktijk bijvoorbeeld een uur op 0 W met `acMode` 2,
  `outputLimit` 0 en `inputLimit` 311.
* **Nu telt alleen de limiet van de richting waarin de set staat:** `inputLimit` bij `acMode` 1 (laden), anders
  `outputLimit`. De limiet van de andere richting doet in die stand niets. Een set zonder `acMode` in zijn rapport
  telt net als voorheen niet als inactief.
* De automatisering *sets in standby na inactiviteit* en de smartMode-bewaking zijn ongewijzigd; ze gebruiken dezelfde
  sensoren en werken nu dus ook na een richtingswissel. De standby-opdracht zelf zet nog steeds beide limieten op 0.
* Nieuwe tests: de inactief-sensor bij een oude limiet van de andere richting, en een set die van het net laadt,
  daarna ontlaadt en dan stopt.
* Alleen de sensoren *Zendure setN inactief* zijn gewijzigd; nieuwe helpers en instellingen zijn er niet. Vervang
  `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor (alleen het versienummer is gewijzigd).

## [1.14.3] – Na verkopen of netladen meteen terug naar nul op de meter

* **Na een kwartier verkopen of laden van het net bleven de sets te lang doorgaan.** Stopte de prijsactie *Verkopen aan
  het net*, dan zag *Korte dips negeren* de plotselinge teruglevering aan als een korte dip. De sets bleven daardoor nog
  tot de ingestelde dip-tijd (bijvoorbeeld 30 s) op vol vermogen terugleveren, in de praktijk ruim 4 kW gedurende
  ongeveer 40 s per overgang. Daarna bouwde de regeling af in stappen van *Max stap per cyclus* (standaard 1500 W).
* **Korte dips negeren geldt nu alleen nog als de vorige regelstap ook nul op de meter was.** Tijdens nul op de meter
  werkt het precies zoals voorheen (bijvoorbeeld bij een droger).
* **Direct naar het huisverbruik:** komt de regeling uit *Verkopen aan het net*, *Laden van het net* of laden/ontladen
  met vol vermogen, dan springt het vermogen in één stap naar wat het huis nodig heeft (gemeten accuvermogen min de
  afwijking op de meter), in plaats van in stappen van *Max stap per cyclus*. Zo is de teruglevering of netafname
  binnen enkele seconden weg.
* **Geen doorschieten bij het omkeren:** zolang een set na zo'n sprong nog de andere kant op draait (meting en opdracht
  met een tegengesteld teken, hoogstens 10 s), wacht de regeling met de volgende stap. De meter laat dan nog de oude
  situatie zien; voorheen kon de regeling daardoor doorschieten naar ontladen en vervolgens weer een *korte dip* zien.
* Nieuwe tests voor het einde van een verkoop- en een netlaadkwartier.
* Alleen de regeling is gewijzigd; nieuwe helpers en instellingen zijn er niet. Vervang `packages/zendure_ems.yaml`,
  herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor (alleen het
  versienummer is gewijzigd).

## [1.14.2] – Modus en profiel inklapbaar, nieuwe kaart Energie vandaag

* **Modus, Profiel activeren en Actief profiel** (met de knoppen *Opslaan als mijn profiel 1/2*) staan op het tabblad
  Overzicht nu in een eigen inklapbare groep **Modus en profiel**, net als *Laadtoestand per set*. Tik op de kop om
  de groep in of uit te klappen.
* De groep staat standaard open, ook na de update. Status, Prijsactie, Actieve sets, Versie en de regel met Net,
  Accu's, SOC, Opgeslagen en Prijs blijven altijd zichtbaar onder de groep.
* **Nieuwe kaart Energie vandaag** op Overzicht, ook als inklapbare groep: *Geladen*, *Ontladen*, *Zon*, *Huis*,
  *Net ingevoerd*, *Net teruggeleverd* en *Verwacht verbruik* in kWh, elk met een gekleurde balk (de grootste
  waarde is de volle balk). Alleen standaardkaarten, geen HACS nodig.
  * Nieuwe dagtellers (om middernacht terug naar 0): `sensor.zendure_ems_geladen_vandaag`,
    `sensor.zendure_ems_ontladen_vandaag`, `sensor.zendure_ems_huisverbruik_vandaag`, `sensor.zendure_ems_netafname_vandaag`
    en `sensor.zendure_ems_netteruglevering_vandaag`. Ze beginnen bij de update op 0, dus de eerste dag is onvolledig.
  * Huis en net worden gemeten uit de waarden die elke 5 s worden bijgewerkt (`sensor.zendure_ems_grafiek_huisverbruik`
    en de nieuwe `sensor.zendure_ems_netafname` / `sensor.zendure_ems_netteruglevering`): nauwkeurig genoeg voor een
    dagoverzicht, zonder de database te belasten. Voor de afrekening blijft je P1-meter leidend.
  * *Verwacht verbruik* is het geleerde dagverbruik voor een werkdag of weekenddag (verbruiksprofiel); zolang dat nog
    niet geleerd is: *Verwacht verbruik huis* × 24 uur.
* **Planner (per kwartier) bovenaan de rechterkolom** van Overzicht; de middelste kolom heeft nu Energie vandaag,
  Laadtoestand per set en Sets.
* **Energiestroom zonder kop:** de tekening begint nu bovenaan de kaart, zonder de titel *Energiestroom* erboven.
* **Handleiding:** nieuw hoofdstuk 5.4 *EMS op een wandtablet of in een bestaand dashboard*: EMS als extra tab in de
  menubalk van een ander dashboard (bijvoorbeeld Kiosk), met voorbeelden voor kiosk-mode, schermvullend, hoogte en een
  knop in plaats van een tab.
* Nieuwe helpers: `input_boolean.zendure_ems_toon_o_modus` en `input_boolean.zendure_ems_toon_o_energie`. Beide groepen
  staan na de update open. Je bestaande instellingen blijven ongewijzigd.
* Vervang `packages/zendure_ems.yaml`, herstart Home Assistant en plak `dashboards/dashboard.yaml` opnieuw in de
  Raw-configuratie-editor.

## [1.14.1] – Zonnecorrectie leert ook bij een late Forecast.Solar-update

* **De lerende zonnecorrectie sloeg de meeste dagen over.** De verwachting voor de dag werd precies één keer
  onthouden, om 00:10. Forecast.Solar ververst na middernacht echter op een wisselend moment (in de praktijk
  bijvoorbeeld 00:07, 00:19, 00:36 of 00:54). Was dat na 00:10, dan werd 0 kWh onthouden en meldde de
  vergelijking om 23:50 *overgeslagen (te weinig zon verwacht of geen productiemeting)*, ook op zonnige dagen.
* Nu wordt **tussen 00:00 en 05:00 elke 10 minuten** de nieuwste verwachting voor de hele dag onthouden. Een
  tijdelijke 0 of `unavailable` overschrijft een al onthouden waarde niet; na 05:00 verandert de waarde niet meer
  (dan begint de resterende verwachting te dalen). De vergelijking om 23:50 en de berekening zijn ongewijzigd.
* De al geleerde correctie, het aantal dagen en de historie blijven bewaard.
* Plak `dashboards/dashboard.yaml` opnieuw in de Raw-configuratie-editor. Alleen het versienummer is gewijzigd,
  maar anders meldt het dashboard dat package en dashboard niet dezelfde versie hebben.

## [1.14.0] – Ondersteuning voor 4 sets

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

## [1.13.1] – Minder relaisschakelingen bij het bijschakelen van een extra set

* **Minimale aan- en uittijd per set bij het bijschakelen.** Tot en met 1.13.0 kon een tweede of derde set om de paar
  seconden aan en uit gaan als de vraag rond de drempel *Volgende set inzetten vanaf* schommelde (een waterkoker, een
  droger met een element dat aan- en uitslaat, of het even doorschieten van de regeling na zo'n piek). Elke keer is
  dat een relaisklik in die set. Nu geldt:
  * een set die erbij komt, blijft **minstens 2 minuten** meedoen, zolang de richting (laden of ontladen) gelijk blijft;
  * een set die afvalt, komt **pas na 1 minuut** terug, tenzij de sets die nog draaien de vraag niet aankunnen
    (dan direct, zoals voorheen);
  * slaat de richting om (bijvoorbeeld van ontladen naar laden van zonne-overschot), dan houdt de minimale aantijd de
    set niet vast: die zou anders juist een extra relaisschakeling maken.
* In een simulatie met een vraag die elke 20 s tussen 900 en 1700 W schommelt (twee sets, drempel 60 %), daalt het
  aantal schakelingen in 10 minuten van 57 naar 9.
* De tijden van de laatste wissel per set staan in het nieuwe attribuut `set_wissel` van `sensor.zendure_ems_regelaar`.
* Er zijn geen nieuwe instellingen; je bestaande instellingen blijven ongewijzigd. Het dashboard is alleen in het
  versienummer veranderd: plak `dashboards/dashboard.yaml` toch opnieuw, anders meldt het dashboard dat package en
  dashboard niet dezelfde versie hebben.
* Tip bij veel schakelingen door een droger of waterkoker: zet ook *Korte dips negeren* aan (Instellingen → Regeling,
  bijvoorbeeld 30 s). Dan schakelt een set na zo'n piek niet een paar seconden naar laden.

## [1.13.0] – Alleen slim opladen en Alleen slim ontladen, ook per set

* **Twee nieuwe modi**, zoals *Alleen slim opladen* en *Alleen slim ontladen* in
  [Gielz' Zendure-HA-zenSDK](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/NL-%E2%80%90-Modussen): nul op de
  meter in één richting.
  * **Alleen slim opladen**: de sets laden van zonne-overschot (net rond 0 W), maar ontladen nooit. Status
    *Alleen slim opladen: niet ontladen* als het huis stroom vraagt.
  * **Alleen slim ontladen**: de sets ontladen voor het eigen verbruik (net rond 0 W), maar laden nooit, ook niet van
    de zon. Status *Alleen slim ontladen: niet laden* bij zonne-overschot.
  * Prijzen en de planner spelen in deze modi geen rol (zoals bij *Nul op de meter*). Beide staan ook als profiel in
    *Profiel activeren*.
* **Eigen modus per set** (`input_select.zendure_setN_setmodus`, op de setkaart onder *Eigen modus*):
  * **Volgt EMS-modus** (standaard): de set doet wat de modus zegt, zoals tot en met 1.12.8.
  * **Alleen slim opladen**: deze set laadt alleen van zonne-overschot en ontlaadt nooit.
  * **Alleen slim ontladen**: deze set ontlaadt alleen voor het eigen verbruik en laadt nooit.

  Zo kun je bijvoorbeeld set 1 de zon laten opvangen en set 2 's avonds het huis laten voeden. Een set in een eigen
  modus doet alleen mee aan nul op de meter: hij **laadt niet van het net** (netladen, *Laden (vol vermogen)*) en
  **verkoopt niet** (verkopen, *Ontladen (vol vermogen)*). De andere sets nemen dat over, en de planner rekent die set
  niet mee voor netladen en verkopen. De eigen modus werkt in alle modi die de sets aansturen (dus niet bij *Niet
  aansturen* en *Uit*). *Laden toegestaan* en *Ontladen toegestaan* blijven daarnaast gelden.
* Een set in *Alleen slim ontladen* doet niet mee aan de **kalibratie** (hij laadt nooit naar 100 %).
* Na de update staat elke set op *Volgt EMS-modus*: er verandert niets tot je zelf een eigen modus kiest.
* Plak na de update het nieuwe `dashboards/dashboard.yaml` in je dashboard.

## [1.12.8] – Gemeten rendement per set

* **Rendement per set uit de Zendure-integratie.** Heb je naast Zendure EMS ook de integratie *Zendure Home Assistant*
  (`zendure_ha`) draaien, dan gebruikt de EMS de **retourrendementen die die integratie per set meet** (de sensoren
  `…_roundtrip_efficiency`). Je hoeft niets in te vullen: de EMS zoekt per set de sensor van het apparaat met
  **hetzelfde serienummer**. Zonder integratie, of als een meting ontbreekt of buiten 50–100 % valt, telt die set met
  het vaste *Rendement heen en terug* (standaard 85 %), zoals tot en met 1.12.7.
* **Waarom?** Sets verschillen echt. Gemeten bij een 2400 AC+ en een 2400 AC (beide 5 packs): 85,4 % en 81,9 %. Elke kWh
  die via de minder zuinige set heen en terug gaat, verliest zo'n 3,5 % meer. Een vast rendement voor alle sets laat dat
  liggen op twee plekken:
  * **De planner** rekent met één rendement voor het hele systeem (laden loont als *prijs ÷ rendement + slijtage +
    minimale winst* ≤ latere prijs; verkopen met √rendement aan beide kanten). Dat is nu het **capaciteitsgewogen
    gemiddelde** van de gemeten sets, omdat de energie in de planning over de sets verdeeld wordt naar hun capaciteit.
    Een te hoog vast rendement laat de planner laden en verkopen bij een te klein prijsverschil; een te laag laat
    winst liggen.
  * **De regeling** koos bij een kleine vraag (één set aan het werk) puur op SOC. Nu weegt het rendement mee als
    kleine voorkeur: een set die zuiniger is dan het gemiddelde van de sets die mogen meedoen, telt alsof zijn SOC
    **2 punten hoger is per % rendement** (bij laden: lager), **hoogstens 10 punten**. Bij 85,4 % tegen 81,9 % is
    dat 7 SOC-punten: tot dat verschil doet de AC+ het werk, daarboven neemt de AC het weer over. Zo gaan zoveel
    mogelijk kWh via de zuinige set, terwijl de sets niet blijvend uit elkaar lopen (de SOC blijft leidend). De
    bestaande voorkeuren (een set die al draait, of al in de goede richting staat) blijven gelden. Werken meerdere
    sets tegelijk, dan verandert de verdeling tussen hen niet.
* **Nieuw:** `input_boolean.zendure_ems_rendement_meten` (*Gemeten rendement per set gebruiken*, Instellingen →
  *Prijssturing*, na de update aan; uit = het vaste rendement zoals vroeger), `sensor.zendure_ems_rendement` (het
  rendement dat de planner gebruikt, met de attributen `gemeten`, `bron` en `vast`, elke 5 minuten bijgewerkt) en per
  set `sensor.zendure_setN_rendement` (op de setkaart onder *Instellingen*, met attribuut `bron`: de sensor, of
  *vast*). De prijsactie heeft het nieuwe attribuut `rendement`.
* *Rendement heen en terug* heet op het dashboard nu *Rendement heen en terug (vast, zonder meting)*: het is de
  terugvalwaarde.
* **Na het bijwerken (vanaf 1.12.7 of eerder), zelf doen:**
  1. Had je een eigen automatisering (of script) die *Rendement heen en terug* op een gemeten waarde zet, **verwijder
     die**. De EMS doet dit nu zelf, en per set. Blijft hij staan, dan overschrijft hij het vaste terugvalrendement.
  2. Zet daarna *Rendement heen en terug (vast, zonder meting)* terug op **85 %**, of op je eigen gemeten waarde als
     je de Zendure-integratie niet hebt. Dit getal geldt nu alleen nog voor een set zonder meting.
  3. Kijk op de setkaarten (Instellingen) bij *Rendement heen en terug* of elke set een gemeten waarde heeft. Het
     attribuut `bron` toont de sensor, of *vast* als er geen meting gevonden is.
* Plak na de update het nieuwe `dashboards/dashboard.yaml` in je dashboard.

## [1.12.7] – Energiestroom overdag en 's nachts

* **Dag- en nachtversie van de Energiestroom.** Zolang de zon op is (`sun.sun` = *above_horizon*) toont de kaart
  een lichte dagversie van het huis: blauwe lucht met zon, groen gras, glazen ramen in plaats van verlichte, en de
  tuinlampjes uit. 's Nachts (en als `sun.sun` ontbreekt) blijft de bekende donkere versie staan. Het is dezelfde
  tekening: de accutorens van set 2 en 3, de bewegende lijnen en de waarden liggen er op dezelfde plek overheen.
  De lucht is overdag bewust middenblauw, zodat de witte tekst leesbaar blijft.
* **Beter leesbare waarden.** De namen onder de waarden (NET, ZON, HUIS, ACCU'S, AUTO) zijn helemaal wit in plaats
  van lichtgrijs, de waarden staan iets verder van hun naam en alle waarden (ook de SOC) hebben een donkere rand.
* Het dashboard wordt daardoor ongeveer 40 kB groter (de dagversie zit, net als de nachtversie, in het bestand
  zelf; je hoeft nog steeds niets naar `/config/www` te kopiëren). Geen nieuwe velden, het package verandert alleen
  van versienummer. Plak na de update het nieuwe `dashboards/dashboard.yaml` in je dashboard.

## [1.12.6] – Rustiger bij klein vermogen, sneller met een meter van 1 s, juiste prijs na een herstart

* **Minimale looptijd bij klein vermogen** (`input_number.zendure_ems_min_looptijd`, Instellingen → *Regeling*,
  standaard 60 s, ook na de update; 0 = uit). Schommelt de vraag rond het *minimaal vermogen per set* (bijvoorbeeld
  als zon en huisverbruik bijna gelijk zijn), dan ging een set steeds aan en uit. Nu blijft een set die start
  minstens deze tijd op het minimum lopen, en rust hij na het stoppen de helft van die tijd voordat een kleine vraag
  hem weer start. Een grote vraag of een duidelijk overschot (meer dan *minimaal vermogen + dode zone*) gaat altijd
  direct door. In de simulatie: 28 → 11 schakelingen in 10 minuten. De status toont *Minimale looptijd (nog … s)* of
  *Rusttijd na stoppen (nog … s)*. Nieuw attribuut `geschakeld` van `sensor.zendure_ems_regelaar`.
* **Nordpool na een herstart:** de Nordpool-integratie geeft na een herstart van Home Assistant tot het volgende
  kwartier soms prijzen zonder opslag (energiebelasting, btw, leverancier), omdat haar kostentemplate te vroeg draait.
  De afnameprijs lag dan ongeveer € 0,20 te laag, en de planner zag verkopen of laden als winstgevend terwijl dat niet
  zo was. Nu onthoudt de planner de laatste opslag (`nordpool_opslag`, `nordpool_opslag_tijd` van
  `sensor.zendure_ems_prijsactie`) en telt die erbij zolang Nordpool 0 opslag meldt, hooguit 2 uur
  (`nordpool_opslag_hersteld` = true, prijsbron *Nordpool (opslag hersteld na herstart)*).
* **Wachttijd automatisch klopt nu ook bij een meter van 1 s.** De regeling schatte het meterinterval uit de tijd
  tussen twee *veranderingen* van de meterwaarde. Blijft het vermogen een paar seconden gelijk, dan leek een DSMR
  5-meter (elke seconde) daardoor veel trager: bij een Kaifa-meter met HomeWizard P1 kwam de schatting op 10 s en de
  wachttijd op 9,5 s. Nu volgt de schatting de korte tussenpozen snel (halverwege per meting) en de lange maar
  langzaam (5 %), dus de ondergrens: het echte meterinterval. Bij een meter van 1 s wordt de wachttijd zo ongeveer
  3–3,5 s; een meter van 10 s (DSMR 4) houdt zijn lange wachttijd. Kijk op de kaart *Regeling* bij *Gemeten meterinterval* hoe snel je meter echt
  bijwerkt.
* **HomeWizard P1: gebruik homewizard-instant als het interval rond 10 s blijft.** Sommige P1-meters geven via de
  oude lokale API (`/api/v1/data`, het *HomeWizard P1 IP-adres* in het package, of een eigen REST-sensor met
  `scan_interval: 1`) maar elke 10 s een nieuwe waarde, ook bij een DSMR 5-meter. De integratie
  [homewizard-instant](https://github.com/taurgis/homeassistant-homewizard-instant) (HACS) leest de P1 elke seconde
  via de nieuwere API. Vul de vermogenssensor daarvan in bij *Netmeter-sensor* en maak *HomeWizard P1 IP-adres*
  leeg, zodat de P1 niet dubbel wordt bevraagd. Gemeten bij een Kaifa DSMR 5-meter: meterinterval van 10 s naar
  1 s, wachttijd van 9,5 s naar 3 s.
* **Planner toont starttijden:** in de uurtabel van de planner staan bij laden, verkopen en vasthouden de kwartieren
  als die niet het hele uur beslaan, bijvoorbeeld *verkopen 1,1 (16:30–17:00)*. Bovenaan staat **Volgende:** met de
  eerstvolgende tijden voor verkopen en laden, bijvoorbeeld *verkopen 16:30–19:15 · laden morgen 01:45–02:00*. De
  kaarten op *Overzicht* bevatten alleen het deel dat ze tonen, zodat het dashboard klein blijft.
* **Dashboard:** de rijen *Net* (Overzicht en EV) en *Huisverbruik* (Instellingen) gebruiken nu de 5-secondensensoren
  `sensor.zendure_ems_grafiek_net` en `sensor.zendure_ems_grafiek_huisverbruik`: minder verkeer naar de browser en
  een werkende geschiedenis als je de snelle sensoren in de recorder-exclude hebt staan.
* De tests vinden de generator nu ook zonder `PYTHONPATH`.

## [1.12.5] – Kalibratie tot de volgende ochtend, verkopen telt mee

* **Klaar de volgende ochtend** (`input_number.zendure_ems_kalibratie_tot`, Instellingen → kaart *Kalibratie*,
  standaard 7 uur, ook na de update). De kalibratiedag loopt door tot dat uur de volgende ochtend, zodat de
  goedkope nacht erna gebruikt kan worden, juist na een avondpiek waarin verkocht wordt. Tot dat uur blijft de set
  *Bezig* (max SOC 100 %). Met 0 is het weer middernacht, zoals tot en met 1.12.4.
* **Gepland verkopen telt mee.** Wat de kalibrerende set vóór zijn laatste kalibratiekwartier verkoopt (zijn deel van
  de geplande verkoop), plant de planner er na de laatste verkoop bij, in de goedkoopste kwartieren tot *Klaar om*.
  Verkopen blijft voorgaan; de kalibratie past zich eromheen aan.
* **Nieuwe attributen** van `sensor.zendure_ems_prijsactie`: `kalibratie_verkoop_kwh` (wat de set vooraf verkoopt)
  en `kalibratie_klaar_om` (tot wanneer de planner kalibratiekwartieren kiest).
* Paragraaf 8.5 van de handleiding is bijgewerkt, met een rekenvoorbeeld voor verkopen in de avondpiek.

## [1.12.4] – Betere kalibratieplanning

* **Aantal kwartieren klopt nu ook met meerdere sets.** De planner telde de kwartieren per set met het eigen
  max laadvermogen van die set. Nu telt hij ook:
  * *Systeem max laden*: is dat lager dan de som van de kalibrerende sets, dan krijgt elke set naar verhouding
    minder vermogen en plant hij meer kwartieren;
  * laden dat de gewone planning al in een kwartier had gezet (bijvoorbeeld voor de andere set): alleen het vrije
    vermogen telt mee, een vol kwartier wordt overgeslagen;
  * het **huisverbruik**: wat de kalibrerende set vóór het laatste kalibratiekwartier nog aan het huis geeft
    (zijn deel van de geplande ontlading, hooguit tot zijn min SOC), wordt er goedkoop bij ingekocht.
* **Voorrang betekent nu echt vol vermogen.** In een kalibratiekwartier laadt de kalibrerende set eerst op zijn
  volle vermogen; een andere set krijgt alleen wat daarboven overblijft. Voorheen schakelde *Staging* (standaard
  60 %) de tweede set er al bij en kreeg die een deel van de kalibratie-energie.
* **Nieuwe attributen** van `sensor.zendure_ems_prijsactie`: `kalibratie_tekort_kwh` (opgeslagen kWh tot 100 %),
  `kalibratie_huis_kwh` (wat de set vooraf nog aan het huis geeft), `kalibratie_netladen_kwh` (ingepland van het
  net) en `kalibratie_niet_ingepland_kwh` (wat vóór de deadline niet meer past; normaal 0).
* De handleiding heeft een aparte paragraaf **8.5 Kalibratie** met de berekening, rekenvoorbeelden en de gevolgen.

## [1.12.3] – Rustiger regelen, minder slijtage, kleinere database

* **Wachttijd automatisch** (`input_boolean.zendure_ems_wachttijd_auto`, Instellingen → *Regeling*, staat na de
  update aan). De regeling meet hoe vaak je netmeter een nieuwe waarde geeft (attribuut `meterinterval` van
  `sensor.zendure_ems_regelaar`) en wacht na een opdracht 2,5 s + 0,7 × dat interval, met minimaal 3 s en hoogstens
  10 s (attribuut `wachttijd_auto`): een meter die elke seconde bijwerkt geeft 3 s, een meter van 5 s geeft 6 s.
  Een te korte wachttijd bij een trage meter liet de regeling doorschieten en de sets steeds wisselen tussen laden en
  ontladen. Zolang er nog niets gemeten is, en als je de schakelaar uitzet, geldt *Wachttijd na opdracht*.
* **Minder flash-schrijfacties bij kleine vermogens:** werkt één set alleen, dan krijgt een set die al in de goede
  richting staat (acMode laden of ontladen) voorrang, zodat er geen nieuwe acMode naar het flashgeheugen hoeft. Het
  verschil in SOC weegt pas mee boven 15 %; bij grotere vermogens verdeelt de regeling zoals voorheen.
* **Kleinere database:** met een P1 die elke seconde bijwerkt, veranderen `sensor.zendure_ems_netvermogen` en
  `sensor.zendure_ems_huisverbruik` ook elke seconde. De grafiek *Vermogen* gebruikt nu
  `sensor.zendure_ems_grafiek_net` (elke 5 s; ook `sensor.zendure_ems_grafiek_huis` is er). Zet
  `sensor.zendure_ems_netvermogen` en `sensor.zendure_ems_huisverbruik` in de recorder-exclude (zie *Installatie*).
  De regeling zelf blijft op de snelle waarden werken.
* **P1 alleen elke seconde met IP-adres:** zonder IP-adres van de HomeWizard P1 doet het package geen verzoek per seconde
  meer (de REST-bron vraagt zichzelf alleen elk uur op). Met IP-adres vraagt een trigger elke seconde een nieuwe meting
  op. Nieuwe sensor `sensor.zendure_ems_netmeter_bron` (kaart *Aansluiting*): welke meter de regeling nu gebruikt.
* **Nieuwe standaardwaarden** (alleen bij een nieuwe installatie; je eigen instellingen blijven): *Kp* 0,6 (was 0,7),
  *Kd* 0 (was 0,15), *dode zone* 35 W (was 25 W), *minimaal vermogen per set* 100 W (was 50 W). Rustiger, met minder
  relaisschakelingen; vragen tot ongeveer 60 W gaan naar het net.

## [1.12.2] – HomeWizard P1 elke seconde

* **HomeWizard P1 rechtstreeks uitlezen** (`input_text.zendure_ems_p1_ip`, Instellingen → *Aansluiting*). De
  HomeWizard-integratie van Home Assistant vraagt de P1 maar elke 5 s uit, terwijl een DSMR 5-meter elke seconde een
  nieuwe meting geeft. Vul het IP-adres van je P1 in, dan leest het package de meter zelf elke seconde uit via de
  lokale API v1 (`http://IP/api/v1/data`) in de nieuwe sensor `sensor.zendure_ems_p1_vermogen`.
* Zolang die meting vers is (minder dan 10 s oud), gebruikt de regeling de P1; anders valt hij vanzelf terug op de
  *Netmeter-sensor* die je had ingevuld. Laat die dus gewoon staan. *Netmeter omkeren* geldt niet voor de P1
  (die meet altijd + = afname).
* **Voorwaarden:** zet in de HomeWizard Energy-app bij de P1 de **lokale API** aan en geef de P1 een **vast
  IP-adres** in je router. Zet `sensor.zendure_ems_p1_vermogen` in de recorder-exclude (hij werkt elke seconde bij).
* Met een meting elke seconde kan de regeling sneller: *Wachttijd na opdracht* 3–4 s en een *dode zone* van
  ongeveer 30–35 W. Met de meting van 5 s is 6 s wachttijd en 50 W dode zone rustiger (minder relaisschakelingen).
  Vanaf 1.12.3 stelt *Wachttijd automatisch* de wachttijd zelf in.
* Zonder IP-adres verandert er niets.

## [1.12.1] – Relais, kalibratie en overzicht automatiseringen

* **Overzicht van alle automatiseringen** die het package aanmaakt, met per automatisering wanneer ze start en wat
  ze doet: zie *Automatiseringen in het package* in de LEESMIJ en **hoofdstuk 13** van de handleiding.
* **Tabblad Statistieken, sectie *Relais en kalibratie*** (voor elke set, set 2 en 3 alleen met IP-adres):
  relaisschakelingen per dag (hoe vaak de set is gaan laden of ontladen, stippellijn bij 100) en kalibraties
  (hoogste SOC per dag, groen bij 100 %), zoals bij Gielz. Vereist een HACS-grafiekkaart (sinds 1.22.0 Plotly Graph Card). Na het bijwerken staat de sectie
  dicht: tik op de kop om hem te openen.
* Nieuwe sensoren per set: `sensor.zendure_setN_modus` (Opladen/Ontladen/Standby, onder 20 W = Standby),
  `sensor.zendure_setN_relais_opladen_vandaag`, `sensor.zendure_setN_relais_ontladen_vandaag` en
  `sensor.zendure_setN_relais_schakelingen_vandaag`. De kalibratiekaart gebruikt de bestaande
  `sensor.zendure_setN_soc` en `sensor.zendure_setN_dagen_sinds_vol`.
* Handleiding, **bijlage E**: omvormertemperatuur van een SolarFlow 2400 AC+ (I2400) in een automatisering.
* Plak `dashboard.yaml` opnieuw in de Raw-configuratie-editor en herstart Home Assistant voor het package.

## [1.12.0] – Geoptimaliseerd

* **Regeling rustiger:** wisselen tussen laden en ontladen gebeurt pas als ook de vorige meting (5 s eerder) die
  kant op wees; de eerste meting zet de set op 0 W. Een apparaat dat even uitvalt wordt zo niet meer achterna gejaagd.
* **Lichter voor de database:** `sensor.zendure_setN_vermogen` heeft geen snel wisselende attributen meer (`commando`,
  `zonnevermogen`); de status toont bij een genegeerde dip geen lopende secondenteller meer. Aanbevolen: zet
  `sensor.zendure_ems_netmeting` (kopie van je P1-meter, elke seconde) in de recorder-exclude.
* **Rekenwerk:** de kalibratie-instellingen worden één keer per ronde berekend in plaats van per set.
* **Dashboard bijna half zo groot** (242 → 135 kB): accutorens 2 en 3 zijn kleine losse afbeeldingen over het huis, en
  de afbeeldingen zijn compacter gecodeerd. Plak `dashboard.yaml` opnieuw in de Raw-configuratie-editor.
* **Herstel:** *Korte dips negeren tot* begon na de update van 1.11.1 op 5 s (het minimum); de update zet hem op 20 s.
* De updatemelding toont alleen de laatste versies; de volledige lijst staat in deze CHANGELOG.

## [1.11.1]

* **Korte dips negeren** (`input_boolean.zendure_ems_korte_dips_negeren`, met *Korte dips negeren tot*, standaard
  20 s). Zet hem aan en uit vanuit de automatisering van een apparaat dat steeds even uitvalt, zoals een droger.
  Ontlaadt de accu en ontstaat er plotseling overschot, dan blijft de accu die tijd doorleveren; pas als het overschot
  langer aanhoudt, regelt het EMS terug. Voorbeeld in een droger-automatisering:
  ```yaml
  - action: input_boolean.turn_on     # bij de start van het programma (turn_off bij programma klaar)
    target:
      entity_id: input_boolean.zendure_ems_korte_dips_negeren
  ```

## [1.11.0]

* **Eén package en één dashboard** voor 1, 2 of 3 sets (`packages/zendure_ems.yaml`, `dashboards/dashboard.yaml`).
  Alles van set 2 en 3 (meters, kaarten, grenzen, kalibratie, de accutorens in de Energiestroom) verschijnt pas als
  het IP-adres van die set is ingevuld. Een set zonder IP-adres vraagt Home Assistant zelf om een klein bestand
  (`/manifest.json`), zodat de rapportsensor gewoon bestaat en er geen herhaalde waarschuwingen in het logboek komen.
* **Bijwerken:** verwijder `zendure_ems_2sets.yaml` of `zendure_ems_3sets.yaml` uit `config/packages/` en zet
  `zendure_ems.yaml` ervoor in de plaats. Alle namen zijn gelijk; je instellingen blijven bewaard. Plak daarna
  `dashboard.yaml` in de Raw-configuratie-editor.

## [1.10.3]

* Twee modi: **Laden (vol vermogen)** en **Ontladen (vol vermogen)**. Alle sets laden van het net op hun max
  laadvermogen tot de max SOC (de maximale netafname blijft gelden), of ontladen op hun max ontlaadvermogen tot min SOC
  + reserve, ook naar het net. Is de accu 2 minuten vol of leeg, dan gaat de modus vanzelf terug naar de modus van
  daarvoor (`input_text.zendure_ems_vorige_modus`, anders Nul op de meter) en krijg je een melding.
* Herstel: *Profielen Handelen verkopen boven* die bij de vorige update op 0 bleef staan, wordt op 0,35 gezet.

## [1.10.2]

* **Verkopen plannen** (`input_boolean.zendure_ems_verkoop_plannen`, aangezet door de profielen *Dynamisch Handelen*
  en *Dynamisch Handelen + NOM*). De planner kiest de verkoopkwartieren (terugleverprijs ≥ *verkopen boven*, duurste
  eerst) en verkoopt alleen als terugleverprijs × √rendement − slijtage − minimale winst ≥ inkoopprijs ÷ √rendement.
  Energie komt uit de accu voor zover die niet meer nodig is voor eigen verbruik in de rest van de planning, of wordt
  bewust extra ingekocht op de goedkoopste eerdere kwartieren (zonder dat de accu overloopt). Het vermogen volgt uit
  de geplande kWh plus het huisverbruik op dat moment.
* Nieuwe attributen van de prijsactie: `verkoopvermogen`, `gepland_verkopen_kwh`, `inkopen_voor_verkoop_kwh`,
  `verwachte_handelswinst`, `verkoopmomenten`. In de planner-tabel: 💶 verkopen.
* Na de update het profiel Handelen één keer opnieuw activeren, zodat Verkopen plannen aan gaat.

## [1.10.1]

* Profiel **Dynamisch Handelen + NOM** (zoals bij Gielz): Prijsgestuurd, slim laden aan, slim ontladen uit, verkopen
  aan het net boven *Profielen Handelen verkopen boven*. Laadt in de goedkope kwartieren, verkoopt boven die prijs op vol
  vermogen en houdt de rest van de tijd de meter op 0. Bij *Dynamisch Handelen* blijft slim ontladen aan: de accu wordt
  dan buiten het verkopen bewaard voor de dure kwartieren.

## [1.10.0]

* **Kalibratie (volladen naar 100 %)**: het BMS laadt de accu zelf vol als hij ongeveer een maand geen 100 % heeft
  gehaald, ook als de stroom dan duur is. Kies nu zelf het moment (Instellingen, kaart *Kalibratie*):
  *Wekelijks*, *Elke 2 weken* of *Elke 3 weken* op een gekozen dag, *Op datum*, of *Alleen na max. aantal dagen*.
  Op de kalibratiedag mag de set tot 100 % laden, en in de modus Prijsgestuurd plant de planner het netladen in de
  goedkoopste kwartieren tot middernacht (ook zonder winst). Daarboven ontlaadt de set die dag niet meer tot hij 100 %
  heeft bereikt. *Uiterlijk na* (standaard 28 dagen) werkt altijd als vangnet.
* Elke set apart: alleen de sets die aan de beurt zijn, gaan naar 100 %. Het aantal kwartieren volgt uit de set die
  het langst nodig heeft (met zijn eigen max laadvermogen), en in een kalibratiekwartier krijgen die sets voorrang bij
  het laden (attributen `kalibratie_nu` en `kalibratie_kwartieren` van de prijsactie).
* Per set wordt bijgehouden wanneer hij voor het laatst 100 % bereikte (`input_datetime.zendure_setN_laatst_vol`,
  zelf aan te passen, bijvoorbeeld met de datum uit Gielz) en hoeveel dagen dat geleden is
  (`sensor.zendure_setN_dagen_sinds_vol`). Op het Overzicht staat de kaart *Kalibratie (100 %)* met de status
  (Bezig / Volgende / Te laat).

## [1.9.11]

* Rustige energiestroom: de afbeelding gebruikt nu afgevlakte sensoren (`sensor.zendure_ems_weergave_net`, `_zon`,
  `_huis`, `_accu`, `_ev`), elke 5 s bijgewerkt met een glijdend gemiddelde (~15 s). Kleine waarden rond 0 tonen als 0,
  zodat de lijnen niet steeds aan/uit springen. De regeling werkt nog steeds op de snelle metingen.
* Voeg `sensor.zendure_ems_weergave_*` toe aan `entity_globs` in je recorder-exclude.

## [1.9.10]

* Herstel besparing: de grafieken *Besparing per dag* en *Opgebouwde besparing* gebruiken nu
  `sensor.zendure_ems_besparing_teller` (waarde ontladen − kosten laden, zonder startwaarde). Het invullen van de
  startwaarde gaf eerder een sprong van ruim € 1.000 (het nieuwe veld begon op −1.000). *Totaal* toont nog steeds de
  besparing inclusief startwaarde, maar heeft geen statistiek meer. Bij een update vanaf vóór 1.9.2 wordt de
  startwaarde eerst op 0 gezet.
* Opruimen (eenmalig): Ontwikkelaarshulpmiddelen → Statistieken → bij `sensor.zendure_ems_besparing_totaal` de
  melding oplossen met *Verwijderen*.

## [1.9.9]

* **Indeling van het Overzicht in drie kolommen**: links energiestroom en modus/status/profiel; in het midden
  laadtoestand per set, sets en de planner; rechts laadtoestand (24 uur), vermogen en EV laden.
* **Compactere planner**: *kWh* staat in de kolomkop, kortere prijsbalk; vandaag en morgen als aparte kaarten
  (voor morgen staat een melding tot de prijzen er zijn, meestal rond 13:00).

## [1.9.8]

* Herstel: de planner op het Overzicht gebruikt nu echt de volle breedte van twee kolommen (de kaart kreeg in
  1.9.7 maar de helft van de brede sectie).
* Een set die (nog) niet is aangesloten, krijgt op het Overzicht geen meter en geen kaart meer met
  "Entiteit is momenteel niet beschikbaar"; ze verschijnen vanzelf zodra de set gegevens levert.

## [1.9.7]

* **Nieuwe indeling van het Overzicht** (4 kolommen op een breed scherm): links de energiestroom met daaronder modus,
  status en profiel; in het midden de laadtoestand per set met daaronder de sets; rechts de planner, twee kolommen
  breed. Daaronder vermogen, EV laden en laadtoestand (24 uur). Op een smaller scherm schuift alles in dezelfde
  volgorde onder elkaar.

## [1.9.6]

* De **dagplanning** op het tabblad *Statistieken* is twee kolommen breed, net als de planner op het Overzicht.

## [1.9.5]

* Dagplanning (Statistieken) en planner (Overzicht): een kwartier waarin de zon ongeveer precies het verbruik dekt,
  heet nu **☀️ Zon dekt verbruik** in plaats van *Rust*. *Rust* blijft alleen over voor kwartieren zonder zon en
  (bijna) zonder verbruik.
* **Tabblad Statistieken inklapbaar**: tik op de kop van een blok om het te openen of te sluiten (standaard open).
* **Planner twee kolommen breed**: het Overzicht gebruikt nu de sectie-indeling van Home Assistant, zodat de planner
  per kwartier over twee kolommen loopt en de tabel niet meer afbreekt. Op een telefoon is alles één kolom.

## [1.9.4]

* **Planner per kwartier in een nieuwe opmaak**: bovenaan wat de regeling nu doet en de totalen; daaronder per dag
  een tabel met de prijs in kleur (groen/oranje/rood) en een balk, ⬇ goedkoopste en ⬆ duurste uur, het plan met
  pictogrammen en de laadtoestand met een batterijpictogram. Het huidige uur staat vet met ◀.
* **Inklapbare onderdelen op het Overzicht** (standaard open): laadtoestand per set, vermogen, planner, EV laden,
  sets en laadtoestand (24 uur). Energiestroom en modus blijven altijd zichtbaar.

## [1.9.3]

* **Inklapbare onderdelen** op het tabblad *Instellingen*: tik op de kop van een onderdeel om het te openen of te
  sluiten. Alleen standaardkaarten (tegel + voorwaardelijke kaart); de stand wordt onthouden in
  `input_boolean.zendure_ems_toon_…`. Bij de eerste keer staat alles ingeklapt.

## [1.9.2]

* **Besparing door de accu** (tabblad *Statistieken*): kosten laden en waarde ontladen van alle sets samen,
  gewogen met de prijs van dat moment. Laden uit het net = afnameprijs, laden met zonne-overschot =
  terugleverprijs; leveren aan het huis = afnameprijs, verkopen aan het net = terugleverprijs (t/m 2026 gelijk).
  Vandaag, deze maand, totaal, gemiddelde laadprijs/ontlaadwaarde, staafgrafiek per dag en opgebouwde besparing.
  Met *Besparing startwaarde* neem je de stand van je batterij planner mee.

## [1.9.1]

* **Standby na inactiviteit** (zoals Gielz' *Standby Vertraging*): staat een set langer dan 5 minuten op 0 W, dan
  krijgt hij eenmalig `smartMode: 0` met beide limieten op 0 en gaat hij helemaal in standby. De smartMode-bewaking
  laat die set dan met rust; zodra de regeling weer vermogen vraagt, gaat hij met `smartMode: 1` weer aan.
  Instelbaar op de kaart *Regeling (geavanceerd)* → *Standby na inactiviteit* (0 = uit). Nieuwe sensoren
  *Zendure setN inactief*.
* **Startprofiel met historie van je vorige aansturing**: kaart *Planner* → *Historie laadvermogen/ontlaadvermogen
  accu*. Voor Gielz: `sensor.zendure_2400_ac_vermogen_import` en `sensor.zendure_2400_ac_vermogen_export`. Daarna
  *Startprofiel uit historie opbouwen*. Zonder deze sensoren rekent het profiel op uren waarin de oude aansturing de
  accu liet leveren met (bijna) 0 W verbruik, en toont de dagplanning daar *Rust*.
* Energiestroom: grotere, beter leesbare bijschriften.

## [1.9.0]

* **Profielen** (Overzicht): kies *Nul op de meter*, *Dynamisch NOM*, *Dynamisch NOM (Duur)*, *Dynamisch Handelen*, *Dynamisch Handelen + NOM*
  of *Stand-by* en alle prijsinstellingen worden in één keer gezet (namen zoals bij Gielz). Met de knoppen
  *Opslaan als mijn profiel 1/2* bewaar je je eigen instellingen (inclusief minimale winst, slijtage en afschalen)
  en zet je ze later met één keuze terug. Sensor *Actief profiel* laat zien welk profiel geldt, of *Aangepast*.

## [1.8.2]

* De kwartierplanning (attribuut *komende*) staat in een eigen sensor: `sensor.zendure_ems_planning`. Die gaat
  uit de database (recorder-exclude); `sensor.zendure_ems_stroomprijs` blijft bewaard, zodat de prijsgrafieken op
  het tabblad Statistieken historie hebben. **Pas je recorder-exclude aan** als daar de stroomprijs in stond.

## [1.8.1]

* **Accucapaciteit per set** (kaart *Grenzen set N*): vul de totale capaciteit in als die afwijkt van
  aantal packs × capaciteit per pack, bv. een 2400 AC+ met 2,4 kWh ingebouwd + 4 × 2,88 kWh = **13,92 kWh**.
  0 = automatisch (zoals voorheen). Gebruikt voor opgeslagen energie, gemiddelde SOC, reserve en planner.
* **Versienummer in het dashboard**: in de titel, op het Overzicht (*Versie package*) en bovenaan Instellingen,
  met een waarschuwing als package en dashboard verschillen.

## [1.8.0]

* **Reserve per set** (kaart *Grenzen set N*, veld *Reserve boven min SOC*, standaard 0 kWh): Zendure EMS
  ontlaadt een set niet onder minimale SOC + reserve. In de set zelf blijft de gewone minimale SOC staan, zodat
  de reserve in een noodgeval (off-grid-stopcontact) bruikbaar is. Zakt een set onder de reserve, dan laadt de
  planner (Prijsgestuurd) het tekort bij in het goedkoopste kwartier van de komende 12 uur, ook zonder winst.
* **Nieuwe energiestroom-afbeelding**: moderne woning in isometrische weergave (platte daken, zonnepanelen,
  gevelbekleding, netaansluitkast, accu's aan de gevel, auto aan de laadkabel). Alleen het dashboard opnieuw plakken.

## [1.7.1]

Bevat alle aanpassingen uit de lokale versie 1.7.0-ram, plus:

* **Flashgeheugen sparen**: limieten gaan met `smartMode: 1` naar het RAM. De laad/ontlaadstand (`acMode`)
  gaat alleen mee als een set echt van richting wisselt; stoppen (0 W) zet alleen de limiet van de huidige
  richting op 0, zonder standwissel. Direct na een opdracht wordt de stand niet nog eens verstuurd, ook niet
  als het rapport van de set nog de oude stand laat zien.
* Schakelaar *Limieten naar flash schrijven* (uit = RAM, aanbevolen), sensoren *Zendure setN smartMode* en
  automatisering *smartMode (RAM) bewaken*.
* **Tabblad Statistieken**: dagplanning, grafieken en geleerd verbruik. Vereist een HACS-grafiekkaart
  (sinds 1.22.0 **Plotly Graph Card**). Overzicht en Instellingen werken ook zonder.
* **Afbeeldingen in het dashboard zelf**: de map `/config/www/zendure_ems` is niet meer nodig. Verwijder
  hem nadat het nieuwe dashboard werkt. **Laat de map `www` zelf staan**: HACS bewaart daar zijn kaarten.

## [1.7.0]

* **Afschalen in stappen**: bij een negatieve prijs gaat de exportlimiet van de omvormer stap voor stap
  naar 0 (standaard 500 W per 10 s, instelbaar op de kaart *Zonnepanelen afschalen*) en daarna op dezelfde
  manier terug naar normaal. Een omvormer met eigen meter (zoals de GoodWe) levert met limiet 0 traploos
  precies het huisverbruik.
* **Bewaking**: zet een andere automatisering de exportlimiet of het extra apparaat terug terwijl er is
  afgeschaald, dan schaalt het package binnen een minuut opnieuw af (met melding in het logboek).

## [1.6.4]

* Energiestroom: de laadlijn naar de auto stopt bij de laadklep; AUTO staat onder de auto.
* Handleiding: dashboardinstallatie stap voor stap (paragraaf 4.2).

## [1.6.3]

* Verfijnde energiestroom-afbeelding: zachte schaduwen, dakpanelen met cellen, ramen met gloed, nieuwe auto
  en gloeiende stroomlijnen. Kopieer de map `www/zendure_ems` opnieuw en plak het dashboard opnieuw.

## [1.6.2]

* **Energiestroom-afbeelding** bovenaan het Overzicht: een huis met bewegende lijnen voor net
  (afname of teruglevering), zon, huisverbruik, accu's (laden of ontladen) en de auto, met de actuele
  waarden. Alleen standaardkaarten (picture-elements) en SVG-bestanden, geen HACS.
* (Vanaf 1.7.1 zitten de afbeeldingen in het dashboard zelf; kopiëren naar `/config/www` is niet meer nodig.)
* Nieuwe sensor *Netmeting* (`sensor.zendure_ems_netmeting`): de echte P1-waarde, inclusief de auto.

## [1.6.1]

* **Kaart EV laden op het Overzicht**: schakelaar *EV laden van het net* (zet je eigen laadschakelaar om),
  *Auto laadt*, laadvermogen, kWh, laadtijd en kosten van vandaag (kWh × huidige stroomprijs), en het
  netvermogen zoals de accu's het zien.

## [1.6.0]

* **EV laden van het net** (kaart *EV laden* op Instellingen), voor een granny-lader op een slimme stekker.
  Vul de vermogenssensor van de stekker in (bv. `sensor.energy_socket_vermogen`) en de schakelaar die je
  omzet als je gaat laden (bv. `input_boolean.ev_laden_actief`). Staat die aan, dan trekt het package het
  laadvermogen van de netmeting af: de sets ontladen niet voor de auto. Staat hij uit, dan is de auto
  gewoon verbruik en mogen de sets hem voeden.
* Gebruik als netmeter je **echte P1-sensor**, niet een eigen "P1 gecorrigeerd": de hoofdzekering-bewaking
  blijft zo de echte afname zien.
* De auto telt nooit mee in het verbruiksprofiel (ook niet in *Startprofiel uit historie*).

## [1.5.0]

* **Aparte terugleverprijs per kwartier** (kaart *Teruglevering*). Tot en met 2026 gelijk aan de afnameprijs
  (salderen). Vanaf 1 januari 2027: kale marktprijs (uit een tweede prijssensor, bv.
  `sensor.nordpool_kwh_nl_eur_3_10_0`), eventueel met btw, een vaste vergoeding of terugleverkosten, en een
  bonus. Voor de **Zonneplan-zonnebonus**: btw aan, vaste vergoeding 0,02, bonus 10 %, alleen overdag aan.
  De bonus wordt alleen gegeven als marktprijs + vaste vergoeding positief is.
* **Afschalen en verkopen gebruiken de terugleverprijs.** In 2027 is de afnameprijs door de energiebelasting
  (€ 0,1065/kWh incl. btw) vaak nog positief terwijl terugleveren geld kost; daarom wordt op de
  terugleverprijs afgeschaald.
* De vermindering energiebelasting is een vast bedrag per jaar en speelt geen rol bij de beslissingen.
* De planner-tabel heeft een kolom *Terug* met de terugleverprijs.

## [1.4.0]

* **Zonnepanelen afschalen bij negatieve prijs** (kaart *Zonnepanelen afschalen*, staat standaard op *Uit*):
  * *Bij volle accu*: de sets laden eerst op vol vermogen van het net; zijn ze allemaal vol, dan gaat een
    limiter-schakelaar aan, de exportlimiet van de omvormer naar 0 (de omvormer levert alleen nog het
    huisverbruik) en een extra apparaat naar zijn afgeschaalde limiet. *Direct*: meteen bij een negatieve prijs.
  * Bij een positieve prijs (boven *Afschalen onder prijs*) gaat alles terug naar de normale waarden.
  * Instelbaar: exportlimiet-entiteit (bv. `number.goodwe_net_exportlimiet`, normaal 3000 / afgeschaald 0),
    limiter-schakelaar (bv. `input_boolean.goodwe_net_limiter_inschakelen`) en extra apparaat
    (bv. `number.solarflow_800_output_limit`, normaal 800 / afgeschaald 0).
* Bij een negatieve prijs met volle sets wordt de accu vastgehouden in plaats van ontladen.
* **Zet je eigen automatisering voor negatieve prijzen uit**, en alles wat de 2400 via een eigen
  keuzelijst aanstuurt: Zendure EMS stuurt de sets zelf aan.

## [1.3.0]

* **Aparte verbruiksprofielen voor werkdagen en weekend** (elk 96 kwartieren). Je huidige profiel wordt
  bij de update voor beide overgenomen.
* **Lerende zonnecorrectie** (*Zonnecorrectie leren*, standaard aan): om 00:10 wordt de verwachting voor
  de hele dag onthouden (sinds 1.14.1 tussen 00:00 en 05:00, zie daar), om 23:50 vergeleken met de gemeten opbrengst. De correctie schuift 20 % richting
  gemeten ÷ verwacht en wordt na 3 dagen door de planner gebruikt. Vereist een productiemeting
  (*Zonneproductie-sensor* of zonnepanelen op de sets).
* **Startprofiel uit historie** (knop op het dashboard, script `script.zendure_ems_startprofiel`): leest
  met `recorder.get_statistics` de uurgemiddelden van netmeter, accu's en zonneproductie (standaard 28
  dagen) en bouwt daaruit beide profielen. Gebruik dit pas als alle sets zijn aangesloten.

## [1.2.0]

* **Snellere, rustigere regeling**: reageert op elke nieuwe meterwaarde en wacht daarna tot de opdracht is
  uitgevoerd (nieuw: *Wachttijd na opdracht*). Standaard *Kp* is nu 0,7. In de simulatie is het net na een
  verandering gemiddeld in 7,9 s weer rond 0 W (was 24,5 s), met 46 % minder uitwisseling door naregelen.
* **Minimaal vermogen per set** (nieuw): geen inefficiënte mini-vermogens en geen aan-uit-gespring.
* **Slimmere planner**: kiest per tekort tussen eerder vasthouden en eerder laden, met een vast plan per
  kwartier. In de geteste scenario's 3–9 % lagere voorspelde kosten dan versie 1.1.
* **Slijtagekosten per kWh** (nieuw, standaard 0,03). *Minimale winst* gaat daarom standaard van 0,10 naar 0,05.
* **Bijwerken vanaf 1.1**: vervang het package-bestand en herstart. De nieuwe velden krijgen automatisch
  eenmalig hun standaardwaarde; je bestaande instellingen blijven ongewijzigd en je krijgt een melding.
  Zet daarna zelf *Kp* op 0,7 en *Minimale winst per kWh* op 0,05 als je de nieuwe standaarden wilt.
