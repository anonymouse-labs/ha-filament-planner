<div align="center">

<img src="custom_components/filament_planner/brand/icon.png" width="128" alt="Filament Planner icon">

# Filament Planner

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=anonymouse-labs&repository=ha-filament-planner&category=integration) [![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/anonymouse0501)

[Nederlands](#nederlands) | [English](#english)

</div>

## Nederlands

Plan je 3D-prints op filament. Filament Planner kijkt vooruit: hij leest de platen die je nog wilt printen en vertelt per kleur of je voorraad genoeg is, voordat je op Print drukt.

- 🧵 Leest je spoelen uit de **Bambu Lab-cloud**: de filamentlijst die je beheert in Bambu Studio of de Bambu Handy-app.
- 📂 Leest je **printwachtrij** uit een Google Drive-map met gesliceerde platen en berekent hoeveel filament elke kleur nodig heeft.
- ⚖️ Toont het **saldo per kleur**: voorraad min nodig.
- ✂️ **Boekt filament automatisch af** na elke print die [ha-bambulab](https://github.com/greghesp/ha-bambulab) volgt.
- 📦 **Verplaatst een geprinte plaat** desgewenst naar een klaar-map, zodat hij niet meer meetelt in de wachtrij.
- 💬 Stuurt **meldingen**, bij voorkeur via [WhatsApp Notifier](https://github.com/anonymouse-labs/ha-whatsapp-notifier).

De Bambu Lab-cloud is de bron van je voorraad. Zonder Bambu Lab-account werkt de integratie niet.

> **Geen officiële integratie.** Niet gemaakt, ondersteund of goedgekeurd door Bambu Lab of Google.

### Wat maakt Filament Planner anders?

De meeste filamentintegraties houden bij wat een print heeft verbruikt. Filament Planner doet dat ook, maar zijn kern is **plannen vóór het printen**:

- 🗂️ **Planning voor je hele printwachtrij.** Zet je gesliceerde platen in een Google Drive-map. Filament Planner leest uit elk bestand hoeveel gram elke kleur nodig heeft, telt de hele wachtrij op en zet dat tegen je voorraad. Per kleur zie je een **saldo**. Zo weet je vooraf of een rol het redt voor alle platen samen, niet alleen voor de print die nu start.
- ⏱️ **Printtijd van de wachtrij.** De geschatte printtijd per plaat en voor de hele wachtrij, rechtstreeks uit de gesliceerde bestanden.
- 📦 **De wachtrij ruimt zichzelf op.** Een plaat die helemaal geprint en afgeboekt is, gaat naar een [klaar-map](#klaar-map-geprinte-platen-automatisch-verplaatsen). Een mislukte print blijft in de wachtrij staan.
- 🎯 **Voorraad per echte spoel, uit Bambu Studio.** De voorraad komt van de spoelen in de Filament Manager van Bambu Studio of Bambu Handy, met hun restgewicht en notitie. Mat en glanzend van dezelfde kleur blijven gescheiden. Pas je een gewicht aan in Bambu Studio, dan neemt Filament Planner dat over zonder iets dubbel af te boeken. Je hoeft in Home Assistant niets in te voeren.
- 🎨 **Plannen met een ander filament dan waarmee je slicede.** Bambu Studio slicet alleen met wat in je AMS zit. Per kleur in de wachtrij kies je in Home Assistant op welke spoel hij telt. Een kleur zonder spoel krijgt een melding met de dichtstbijzijnde spoel ([CIEDE2000](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000)) of de kleurcode om toe te voegen.
- 🔁 **Een lopende print gaat niet verloren.** Bestand, plaat en grammen worden bij de start opgeslagen. Een herstart van Home Assistant of een verplaatst bestand halverwege kost de afboeking niet.
- 🧩 **Planning werkt zonder printerintegratie.** Voorraad, nodig en saldo hebben alleen de Bambu Lab-cloud en Drive nodig. [ha-bambulab](https://github.com/greghesp/ha-bambulab) is er alleen voor het automatisch afboeken.
- 💬 **Meldingen via WhatsApp.** Met [WhatsApp Notifier](https://github.com/anonymouse-labs/ha-whatsapp-notifier) krijg je een appje als een kleur tekortkomt, een nieuwe spoel opduikt of een bestand niet gesliceerd is. Zie [Meldingen](#meldingen).

### Hoe het werkt

1. Elke 15 minuten leest de integratie je spoelen uit de Bambu Lab-cloud, alleen lezen. Spoelen worden gegroepeerd in **kleurgroepen** op materiaal, kleur en notitie. Twee spoelen met dezelfde kleur en hetzelfde materiaal maar een andere notitie (bijvoorbeeld `matte` en `glossy`) zijn twee kleurgroepen met elk een eigen voorraad.
2. Elke 10 minuten leest hij de gesliceerde bestanden (`*.gcode.3mf`) in je Google Drive-map en telt de grammen per kleur op. Dat is wat je **nodig** hebt.
3. Elke bestandskleur wordt aan een kleurgroep gekoppeld (zie [Kleuren matchen](#kleuren-matchen)). **Saldo** is voorraad min nodig.
4. Meldt ha-bambulab dat een print start, dan worden het bestand en de grammen per kleur opgeslagen. Is de print klaar of mislukt, dan wordt het gebruikte filament afgeboekt (zie [Afboekregels](#afboekregels)).
5. Met een [klaar-map](#klaar-map-geprinte-platen-automatisch-verplaatsen) gaat een volledig geprinte plaat na het afboeken uit de wachtrijmap.

Standaard wordt niets naar de Bambu Lab-cloud geschreven. Verbruik staat in een lokaal grootboek per spoel. Wijzig je het restgewicht van een spoel in Bambu Studio, dan begint het grootboek van die spoel opnieuw vanaf het nieuwe cloudgewicht. Zo wordt nooit iets dubbel afgeboekt.

### Vereisten

- Home Assistant 2026.10 of nieuwer.
- Een Bambu Lab-account met je spoelen in de filamentlijst van Bambu Studio of Bambu Handy.
- Een Google-account voor de Drive-map met je gesliceerde platen.
- Optioneel, voor automatisch afboeken: [ha-bambulab](https://github.com/greghesp/ha-bambulab) met je printer.
- Optioneel, voor meldingen: [WhatsApp Notifier](https://github.com/anonymouse-labs/ha-whatsapp-notifier) of een andere `notify`-entiteit.

### Installatie

#### Via HACS

1. Klik op deze knop om de repository in HACS te openen:

   [![Open je Home Assistant en toon de repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=anonymouse-labs&repository=ha-filament-planner&category=integration)

   Of voeg hem handmatig toe: HACS > ⋮ > Aangepaste repositories > `https://github.com/anonymouse-labs/ha-filament-planner`, categorie *Integratie*.
2. Installeer **Filament Planner** en herstart Home Assistant.
3. Ga naar **Instellingen > Apparaten en diensten > Integratie toevoegen** en kies **Filament Planner**.

#### Handmatig

1. Download `filament_planner.zip` van de [laatste release](https://github.com/anonymouse-labs/ha-filament-planner/releases).
2. Pak hem uit naar `config/custom_components/filament_planner/`.
3. Herstart Home Assistant en voeg de integratie toe.

### Google Drive instellen

De integratie leest de map met een Google-**serviceaccount**. Zonder klaar-map alleen lezen (`drive.readonly`). Je maakt het account zelf aan, het is gratis.

1. Open de [Google Cloud Console](https://console.cloud.google.com/projectcreate) en maak een project, of kies een bestaand project.
2. [Zet de Google Drive API aan](https://console.cloud.google.com/apis/library/drive.googleapis.com) voor dat project.
3. Open [Serviceaccounts](https://console.cloud.google.com/iam-admin/serviceaccounts) en klik op **Serviceaccount maken**. Een naam is genoeg, sla de rollen over.
4. Open het nieuwe serviceaccount, tabblad **Sleutels**, dan **Sleutel toevoegen > Nieuwe sleutel maken > JSON**. Je browser downloadt een `.json`-bestand. **Plak dit bestand nooit in een chat, issue of forum.**
5. Kopieer het e-mailadres van het serviceaccount uit dat bestand (`client_email`, eindigt op `iam.gserviceaccount.com`).
6. Klik in [Google Drive](https://drive.google.com/drive/my-drive) (webversie) met rechts op de map met je gesliceerde platen, kies **Delen** en voeg dat adres toe als **Kijker**. Wil je een klaar-map, kies dan **Bewerker** (zie hieronder).
7. Open de map. De adresbalk toont `drive.google.com/drive/folders/<ID>`.
8. Plak bij het toevoegen van de integratie de volledige inhoud van het JSON-bestand en het adres van de map (of alleen de ID).

Alleen bestanden direct in die map worden gelezen, geen submappen.

#### Klaar-map: geprinte platen automatisch verplaatsen

Met een klaar-map verplaatst de integratie een plaat zelf, zodra de print klaar is en is afgeboekt. Dan telt hij niet meer mee als nodig. Daarvoor moet het serviceaccount in Drive mogen schrijven.

1. Maak in de map met je platen een submap, bijvoorbeeld `klaar`. Een submap valt onder het delen van de bovenliggende map, en submappen worden niet als wachtrij gelezen.
2. Klik in Google Drive met rechts op de **wachtrijmap**, kies **Delen**, zoek het e-mailadres van het serviceaccount en verander de rol van **Kijker** in **Bewerker**. Klik op **Opslaan**. Deelde je de map nog niet, voeg het adres dan meteen toe als **Bewerker**.
3. Open de submap `klaar` en kopieer het adres uit de adresbalk.
4. In Home Assistant: **Instellingen > Apparaten en diensten > Filament Planner > ⋮ > Opnieuw configureren > Google Drive-mappen of -sleutel wijzigen**. Laat de JSON-sleutel leeg, dan blijft de opgeslagen sleutel staan. Plak het adres van de submap bij **Klaar-map** en sla op.
5. De integratie controleert nu of het serviceaccount bestanden uit de wachtrijmap mag halen en in de klaar-map mag zetten. Zo niet, dan zie je *"Het serviceaccount kan hier geen bestanden verplaatsen"*. Controleer dan de rol uit stap 2.

Wanneer wordt een plaat verplaatst?

- Alleen na `finish`, als de laatste aftrek **Afgeboekt** toont. Eerst afboeken, dan verplaatsen.
- Niet na `failed` of een geannuleerde print: die plaat moet opnieuw, dus hij blijft in de wachtrij.
- Niet als het bestand meer dan één plaat heeft: dan zouden de andere platen uit de wachtrij verdwijnen. Exporteer elke plaat apart (zie [Een gesliceerd bestand maken](#een-gesliceerd-bestand-maken)) of verplaats het bestand zelf.
- De sensor **Laatste aftrek** toont het resultaat in het attribuut `moved`: `moved` (verplaatst), `multi_plate` (meer platen, niet verplaatst), `not_in_folder` (stond niet meer in de map) of een Drive-fout zoals `forbidden`. Een mislukte verplaatsing verandert niets aan de afboeking.

Zonder klaar-map verplaats je platen zelf, bijvoorbeeld naar een map `klaar`. Doe dat pas als de laatste aftrek **Afgeboekt** toont. Het bestand wordt in de map opgezocht als de print start en als hij eindigt. Is het dan al weg, dan past er niets: de laatste aftrek toont **Geen passend bestand** en er wordt niets afgeboekt. Dat gebeurt achteraf ook niet. Corrigeer de voorraad dan zelf via **Voorraad wijzigen**.

> **Let op:** met de rol Bewerker kan iedereen met de JSON-sleutel bestanden in die map wijzigen en verwijderen. Deel alleen de wachtrijmap, nooit je hele Drive. Of Google het verplaatsen van bestanden die jij bezit toestaat aan een Bewerker, kan per account verschillen. Toont `moved` de waarde `forbidden`, verplaats dan zelf en meld het via een issue.

#### Een gesliceerd bestand maken

Slice de plaat in Bambu Studio en kies **File > Export > Export plate sliced file**. (Menunamen van Bambu Studio staan in deze README in het Engels.) Dat geeft een `.gcode.3mf`. Een gewoon projectbestand (`.3mf` zonder slicen) bevat geen filamentverbruik. Het staat dan bij **Niet gesliceerd** en telt niet mee.

### Configuratie

Bij het toevoegen vraagt de integratie om:

1. **Bambu Lab-account**: e-mail en wachtwoord, daarna een e-mailcode of 2FA-code als Bambu Lab daarom vraagt. Het wachtwoord wordt alleen gebruikt om een inlogtoken te krijgen en wordt nooit opgeslagen.
2. **Google Drive**: de JSON-sleutel van het serviceaccount, de map en optioneel de klaar-map.

Daarna:

- **Configureren** (opties): hoe vaak de cloud en de map worden gelezen, kleuren matchen en meldingen.
- **Opnieuw configureren**: opnieuw inloggen bij Bambu Lab, of de Drive-mappen of -sleutel wijzigen. Laat de JSON leeg om de opgeslagen sleutel te houden.

Het Bambu Lab-token is ongeveer 90 dagen geldig. Twee weken voor het verloopt vraagt een reparatiemelding (en, als dat aan staat, een melding) je opnieuw in te loggen. Weigert de cloud het token, dan start Home Assistant de inlogflow.

### Entiteiten

Eén apparaat **Filament Planner** met deze entiteiten.

Per kleurgroep, bijvoorbeeld `PLA #006633 matte`:

| Entiteit | Betekenis |
|---|---|
| `… voorraad` (number) | Resterende grammen over alle spoelen van de groep, min lokaal verbruik. Je kunt hem in Home Assistant wijzigen, zie hieronder. |
| `… nodig` (sensor) | Grammen die de gesliceerde bestanden in de wachtrij nodig hebben. |
| `… saldo` (sensor) | Voorraad min nodig. Negatief betekent dat je meer filament nodig hebt. |

Attributen: `material`, `color`, `note`, `spools` (id, naam, merk, rest, in printer), `file_colors` (welke bestandskleuren hier meetellen en hoe ze gekoppeld zijn, met hun bestanden) en `files` (namen van de gesliceerde bestanden die op deze groep tellen).

**Voorraad wijzigen in Home Assistant.** Vul een nieuwe waarde in bij de voorraad, bijvoorbeeld na het wegen van een spoel. Die wordt opgeslagen als lokale correctie voor de kleurgroep (attribuut `correction`), prints worden ervan afgeboekt en het saldo volgt. Verandert het restgewicht van een spoel van die groep in Bambu Studio, dan wint de cloudwaarde weer. De waarde wordt niet naar de Bambu Lab-cloud geschreven.

Een bestandskleur zonder passende spoel krijgt een eigen groep `unknown …` met een negatief saldo. Hij wordt nooit genegeerd.

Kleurgroepentiteiten komen en gaan met de groepen. Een groep die verdwijnt wordt uit het entiteitenregister gehaald, hij wordt nooit als 0 g getoond.

Algemene sensoren:

| Sensor | Betekenis |
|---|---|
| Platen in wachtrij | Aantal gesliceerde platen. Attributen tonen elk bestand met zijn grammen en geschatte printtijd (`seconds`, `duration` als `H:MM`), plus `total_seconds` en `total_duration` voor de hele wachtrij. Bestanden die een oudere versie in de cache zette, worden één keer opnieuw gelezen. |
| Totaal nodig | Grammen nodig voor de hele wachtrij. |
| Totale voorraad | Som van de voorraad van alle kleurgroepen. |
| Niet gesliceerd | Bestanden in de map zonder gesliceerde platen (diagnostisch). |
| Niet gekoppelde kleuren | Bestandskleuren zonder kleurgroep (diagnostisch). |
| Laatste aftrek | Resultaat van de laatst gevolgde print, met bestand, plaat, aandeel, grammen per kleur en, met een klaar-map, `moved`. |

#### Dashboardvoorbeeld

```yaml
type: entities
title: Filament
entities:
  - sensor.filament_planner_totale_voorraad
  - sensor.filament_planner_totaal_nodig
  - sensor.filament_planner_platen_in_wachtrij
  - sensor.filament_planner_laatste_aftrek
```

Entity-ID's hangen af van je kleuren en taal. Controleer ze onder **Instellingen > Apparaten en diensten > Filament Planner**.

### Acties

| Actie | Gebruik |
|---|---|
| `filament_planner.refresh` | Lees de cloud en de map nu. |
| `filament_planner.map_color` | Tel een bestandskleur (`material`, `color`) altijd bij een gekozen kleurgroep (een van zijn entiteiten). Laat `group` weg om de koppeling te verwijderen. Alleen voor beheerders. |
| `filament_planner.reset_ledger` | Vergeet het lokale verbruik van één spoel (`spool_id`) of van een hele kleurgroep, en de correctie. Alleen voor beheerders. |

### Spoelen aan de AMS koppelen

Hierdoor verliest de juiste spoel filament. Aan kleuren alleen zie je geen verschil tussen mat grijs en glanzend grijs, aan de spoel in een AMS-slot wel.

**In Bambu Studio** (of Bambu Handy), voor elk slot met een spoel uit je filamentlijst:

1. Open de **AMS material settings** van het slot.
2. Kies **Select filament**, open het tabblad **Filament Manager** en kies de spoel die echt in dat slot zit.
3. Klik op **Confirm**. De spoel staat nu als **In use** in de Filament Manager.

Bambu Lab slaat dan bij die spoel op dat hij in de printer zit en in welk slot (`inPrinter`, `amsId`, `slotId`), en zet de slotkleur op de kleur van de spoel. Filament Planner leest dit uit de cloud. Wissel je een spoel, koppel de nieuwe dan op dezelfde manier, zodat cloud en printer overeenkomen.

**Bij het afboeken van een print** kijkt Filament Planner eerst naar de spoelen in de printer. Elke kleur uit het gesliceerde bestand gaat naar de geladen spoel van hetzelfde materiaal die qua kleur het dichtst in de buurt komt, binnen de maximale afstand. Een grijs uit het bestand wordt op het grijs in de AMS geboekt, niet op een van de andere grijzen op je plank, ook niet als een plankspoel precies de kleur van het bestand heeft.

Wat dit niet kan:

- **Bambu Studio laat je alleen slicen met filamenten die in je AMS zitten.** Een plaat voor een filament dat nog niet geladen is, heeft de kleur van een ander filament. Kies wat hij echt nodig heeft met de select `… in bestanden`, zie hieronder. Dit beïnvloedt alleen de sensoren **nodig** en **saldo**, nooit wat na een print wordt afgeboekt.
- **Twee geladen spoelen met dezelfde kleur** (bijvoorbeeld mat en glanzend wit in twee slots) worden uit elkaar gehouden met het filamentprofiel van het gesliceerde bestand, als de twee spoelen in Bambu Studio verschillende profielen hebben (zie [Kleuren matchen](#kleuren-matchen)). Met hetzelfde profiel wordt een van de twee afgeboekt en zet de sensor **Laatste aftrek** de kleur onder `ambiguous`. Laad ze met een duidelijk andere kleur, of kies met de select `… in bestanden`.
- De cloud weet alleen wat je Bambu Studio of Bambu Handy vertelt. Wissel je een spoel zonder de nieuwe te koppelen, dan wordt de oude afgeboekt.
- Getest met generieke spoelen die je zelf koppelt, zoals hierboven. Spoelen met een Bambu Lab-RFID-tag zijn niet getest.

### Kleuren matchen

De kleur in een gesliceerd bestand is de kleur van het filamentprofiel in je project. Die is niet altijd precies de kleur van een spoel in je lijst. Elke bestandskleur `(materiaal, #RRGGBB)`, per filamentprofiel, wordt zo gekoppeld:

1. Een **vaste keuze**: de select `… in bestanden` die Filament Planner toevoegt voor elke kleur en elk filamentprofiel in de wachtrij. De actie `filament_planner.map_color` zet een keuze voor de hele kleur, gebruikt voor elk profiel zonder eigen keuze.
2. Een groep met **hetzelfde materiaal en dezelfde kleur**. Zijn er meer (zelfde kleur, andere notitie), dan wint de groep met een spoel met het **filamentprofiel** van het bestand, daarna de groep met een spoel in de printer, anders de groep met de meeste voorraad. De keuze staat in het attribuut `file_colors`.
3. Optioneel (standaard aan): de **dichtstbijzijnde kleur** van hetzelfde materiaal binnen een maximale afstand. De afstand is [CIEDE2000](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000), die volgt hoe mensen kleurverschillen zien. Rond 2 is nauwelijks zichtbaar, 10 (de standaard) is een duidelijk vergelijkbare tint. Voorbeeld: een projectkleur `#101410` (bijna zwart) past bij een zwarte spoel.
4. **Geen match**: de kleur krijgt een groep `unknown` met een negatief saldo, de sensor **Niet gekoppelde kleuren**, een reparatiemelding en een melding. De melding noemt de dichtstbijzijnde spoel op voorraad, of vraagt je de spoel toe te voegen in Bambu Studio > Filament Manager met het exacte materiaal en de kleurcode.

**Zelfde kleur, andere spoel.** Elk filament in een gesliceerd bestand draagt de id van zijn filamentprofiel, bijvoorbeeld `GFL99` voor Generic PLA of `GFA01` voor Bambu PLA Matte. Bambu Studio neemt het profiel van de spoel in de AMS bij het slicen. Een bestand gesliceerd met Cotton White (`GFL99`) telt dus op Cotton White, en een bestand gesliceerd met Ivory White (`GFA01`) op Ivory White, hoewel beide `#FFFFFF` zijn. Dit werkt alleen als de twee spoelen verschillende profielen hebben. Een eigen profiel (bijvoorbeeld een kopie met de naam `PLA profiel Sterk`) heeft een eigen id die bij geen spoel past: dan gelden de regels hierboven. Bij het afboeken beslist nog steeds de spoel in de printer, want die is gebruikt. De profiel-id kiest alleen tussen twee geladen spoelen met dezelfde kleur. Elk profiel krijgt een eigen select, bijvoorbeeld `PLA #FFFFFF GFL99 in bestanden` en `PLA #FFFFFF GFA01 in bestanden`, met het profiel in het attribuut `filament_id`.

**Kiezen in Home Assistant.** Bambu Studio laat je alleen slicen met filamenten in je AMS. Voor een plaat die je later met een ander filament print, kies je de juiste spoel in de select `<kleur> in bestanden` (bijvoorbeeld `PLA #898989 in bestanden` > `PLA #FF3300 Army Red`). Anders blijft hij op `Automatisch`. De attributen tonen welke bestanden de kleur gebruiken, hoe hij nu meetelt en de dichtstbijzijnde spoel.

Een vaste keuze wint altijd, ook bij het afboeken. Alles over afboeken staat in [Spoelen aan de AMS koppelen](#spoelen-aan-de-ams-koppelen).

### Afboekregels

De print wordt gevolgd via de sensor `print_status` van ha-bambulab.

| Printerstatus | Wat er gebeurt |
|---|---|
| `prepare`, `slicing`, `running`, `pause` | Een job start. Het bestand, de plaat en de grammen per kleur worden opgeslagen, zodat een herstart of het verplaatsen van het bestand de afboeking niet kwijtraakt. |
| `finish` | 100 % van de plaat wordt afgeboekt. Met een klaar-map gaat het bestand daarna naar die map. |
| `failed` (ook een geannuleerde print) | Het aandeel dat tijdens `running` is bereikt, wordt afgeboekt. Het bestand blijft in de wachtrij. |
| `idle`, `init` zonder `finish` of `failed` | Er wordt niets afgeboekt. |
| `offline`, `unknown`, `unavailable` | De job blijft bewaard, de printer kan even weg zijn. |

- Het geprinte bestand wordt gevonden via de `subtask_name` van de printer, vergeleken met de bestandsnamen (kleine letters, zonder `.gcode.3mf`, `.3mf` of `.gcode`, alleen letters en cijfers). Bestanden die de map verlieten, worden onthouden.
- Een bestand met één gesliceerde plaat heeft geen plaatnummer nodig. Bij een bestand met meer platen komt de plaat uit een printerbestandsnaam als `plate_2.gcode`, als de printer die meldt. Lukt dat niet, dan wordt het totaal van het bestand gebruikt en meldt de sensor **Laatste aftrek** dat (`whole_file`).
- Het gewicht komt uit het gesliceerde bestand. Het kan iets afwijken van wat de printer meldt.
- Binnen een kleurgroep wordt eerst de spoel in de printer gebruikt, daarna de spoel met de minste rest, zodat geopende spoelen opgaan. Raakt een groep leeg, dan wordt de rest als tekort geboekt.
- Elke print wordt één keer afgeboekt. Hetzelfde einde twee keer gemeld doet niets.

### Meldingen

> 💬 **Tip: meldingen via WhatsApp.** Met [WhatsApp Notifier](https://github.com/anonymouse-labs/ha-whatsapp-notifier), ook van mij, stuurt Filament Planner zijn meldingen als WhatsApp-bericht naar jezelf of een groep. Gratis, zelf gehost, zonder externe server of abonnement. Installeer WhatsApp Notifier eerst, dan verschijnt hij hier als keuze.

Kies onder **Configureren** hoe je een melding krijgt:

- **WhatsApp Notifier** (aanbevolen): gratis, stuurt WhatsApp-berichten rechtstreeks vanuit Home Assistant, zonder externe server of betaalde API. Hij gebruikt een onofficieel WhatsApp-protocol, houd daar rekening mee. Laat de chat-ID leeg voor zijn standaard chat.
- **Elke notify-entiteit**: een WhatsApp Notifier-chat, de mobiele app, enzovoort.
- **Home Assistant-melding**: een blijvende melding. Wordt ook gebruikt als verzenden mislukt.

Elke soort kan aan of uit: nieuwe spoel gevonden (met een herinnering om het gewicht te controleren), saldo onder 0 g, saldo onder een drempel, onbekende kleur in de wachtrij (met de dichtstbijzijnde spoel of de kleurcode om toe te voegen in Bambu Studio), niet-gesliceerd bestand in de map, inlog bij Bambu Lab verloopt binnenkort.

Elke gebeurtenis wordt één keer gestuurd. Een saldomelding komt pas terug als het saldo herstelde en weer daalt. Gebeurtenissen binnen 30 seconden worden samengevoegd, en er gaan maximaal 20 berichten per minuut uit. Teksten volgen de taal van Home Assistant (Engels en Nederlands).

### Beperkingen

- De Bambu Lab-cloud-API is onofficieel en kan zonder aankondiging veranderen. Alleen de wereldwijde regio wordt ondersteund.
- Verbruik terugschrijven naar de Bambu Lab-cloud kan nog niet. Verbruik staat in het lokale grootboek.
- Geeft de cloud ooit een lege spoellijst terwijl je spoelen had, dan wordt die update genegeerd om het grootboek te beschermen. Verwijder je echt alle spoelen, verwijder de integratie dan en voeg hem opnieuw toe.
- Eindigt een print terwijl Home Assistant uit staat en print je daarna hetzelfde bestand opnieuw, dan kunnen de twee prints als één tellen.
- Print volgen vraagt ha-bambulab. Zonder werken voorraad en saldo nog, maar wordt er niets afgeboekt of verplaatst.
- Bestanden met meer platen worden niet automatisch verplaatst.

### Problemen oplossen

| Probleem | Oorzaak en oplossing |
|---|---|
| "De Google Drive API staat niet aan" | Zet de Drive API aan voor het project van het serviceaccount (stap 2). |
| "Map niet gevonden" of "Geen toegang" | Deel de map met het e-mailadres van het serviceaccount als Kijker (of Bewerker met een klaar-map) en controleer de map-ID. Een niet-gedeelde map lijkt voor Google leeg, daarom controleert de integratie eerst de map zelf. |
| "Het serviceaccount kan hier geen bestanden verplaatsen" | Geef het serviceaccount de rol **Bewerker** op de wachtrijmap, zie [Klaar-map](#klaar-map-geprinte-platen-automatisch-verplaatsen). |
| Laatste aftrek toont `moved: forbidden` | Google weigerde het verplaatsen. De afboeking staat. Verplaats het bestand zelf en controleer de rol Bewerker. |
| "Dit is geen geldige JSON" | Plak het hele bestand, inclusief de eerste en laatste accolade. |
| Een sleutel maken is geblokkeerd | Je organisatie blokkeert serviceaccountsleutels (`iam.disableServiceAccountKeyCreation`). Gebruik een persoonlijk Google-account of vraag de beheerder. |
| Een bestand staat bij "Niet gesliceerd" | Exporteer het met **Export plate sliced file**, zie hierboven. |
| "Verkeerd e-mailadres of wachtwoord" | Gebruik het e-mailadres en wachtwoord van het Bambu Lab-account, geen inlog via een derde partij. |
| "De Bambu Lab-cloud blokkeerde het verzoek" | Cloudflare blokkeerde het verzoek. Probeer het later opnieuw. |
| Een kleur blijft "niet gekoppeld" | Voeg de spoel toe in Bambu Studio, verhoog de maximale kleurafstand of gebruik `filament_planner.map_color`. |
| Laatste aftrek zegt "Geen passend bestand" | De bestandsnaam op de printer past bij geen bestand in de map. Houd de naam van het gesliceerde bestand gelijk aan de printjob. |

Diagnostische gegevens (**⋮ > Diagnostische gegevens downloaden**) verbergen je token, account, Google-sleutel, map-ID's en printerserienummers.

### Privacy en beveiliging

- Het Bambu Lab-wachtwoord wordt nooit opgeslagen. Het token, het account-e-mailadres en de Google-serviceaccountsleutel staan in het config-item.
- Home Assistant slaat config-items op in `.storage` **zonder versleuteling**. Iedereen met toegang tot je Home Assistant-bestanden of back-ups kan de serviceaccountsleutel lezen. Trek de sleutel in via de Google Cloud Console als hij ooit uitlekt.
- Zonder klaar-map is Google-toegang alleen lezen. Met een klaar-map vraagt de integratie het volledige Drive-bereik. Het serviceaccount ziet nog steeds alleen de mappen die je met hem deelt, maar kan daarin dan bestanden wijzigen en verwijderen. De integratie verplaatst alleen geprinte platen.
- Bambu Lab-toegang is alleen lezen.
- Alleen `api.bambulab.com`, `bambulab.com` en Google API-hosts worden benaderd.
- Bestandsinhoud wordt als onbetrouwbaar behandeld: groottes zijn begrensd, zip-bestanden worden alleen in het geheugen gelezen en XML met een DTD wordt geweigerd.

### Werkt samen met

- [WhatsApp Notifier](https://github.com/anonymouse-labs/ha-whatsapp-notifier): meldingen via WhatsApp, zonder externe server.

### Met dank aan

- [Timmes123/ha-bambu-filaments](https://github.com/Timmes123/ha-bambu-filaments) voor het documenteren van de filament-API en de inlogflow van de Bambu Lab-cloud. Deze integratie heeft een eigen implementatie.
- [greghesp/ha-bambulab](https://github.com/greghesp/ha-bambulab) voor de printerintegratie waarop het volgen van prints bouwt.
- [OpenBambuAPI](https://github.com/Doridian/OpenBambuAPI) voor de communitydocumentatie van de Bambu Lab-cloud.

### Steun

Bespaart deze integratie je tijd, dan kun je me [steunen op Ko-fi](https://ko-fi.com/anonymouse0501). Het is helemaal optioneel en de integratie blijft in beide gevallen gratis.

### Licentie

MIT, zie [LICENSE](LICENSE).

---

## English

Plan your 3D prints around your filament. Filament Planner looks ahead: it reads the plates you still want to print and tells you per color whether your stock is enough, before you press Print.

- 🧵 Reads your spools from the **Bambu Lab cloud**: the filament list you manage in Bambu Studio or the Bambu Handy app.
- 📂 Reads your **print queue** from a Google Drive folder with sliced plate files and works out how much filament each color needs.
- ⚖️ Shows the **balance per color**: stock minus needed.
- ✂️ **Deducts filament automatically** after every print tracked by [ha-bambulab](https://github.com/greghesp/ha-bambulab).
- 📦 Optionally **moves a printed plate** to a done folder, so it no longer counts in the queue.
- 💬 Sends **notifications**, preferably through [WhatsApp Notifier](https://github.com/anonymouse-labs/ha-whatsapp-notifier).

The Bambu Lab cloud is the source of your stock. Without a Bambu Lab account the integration does not work.

> **Not an official integration.** Not made, supported or endorsed by Bambu Lab or Google.

### What makes Filament Planner different?

Most filament integrations track what a print used. Filament Planner does that too, but its core is **planning before you print**:

- 🗂️ **Planning for your whole print queue.** Put your sliced plates in a Google Drive folder. Filament Planner reads from each file how many grams every color needs, adds up the whole queue and sets that against your stock. Per color you get a **balance**. So you know up front whether a spool lasts for all plates together, not only for the print that starts now.
- ⏱️ **Print time of the queue.** The estimated print time per plate and for the whole queue, straight from the sliced files.
- 📦 **The queue cleans itself up.** A plate that printed in full and is booked moves to a [done folder](#done-folder-move-printed-plates-automatically). A failed print stays in the queue.
- 🎯 **Stock per real spool, from Bambu Studio.** Stock comes from the spools in the Filament Manager of Bambu Studio or Bambu Handy, with their remaining weight and note. Matte and glossy of the same color stay apart. Change a weight in Bambu Studio and Filament Planner takes it over without deducting anything twice. Nothing to enter in Home Assistant.
- 🎨 **Plan with another filament than you sliced with.** Bambu Studio only slices with what is in your AMS. Per color in the queue you choose in Home Assistant which spool it counts on. A color without a spool gets a notification with the nearest spool ([CIEDE2000](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000)) or the color code to add.
- 🔁 **A running print is never lost.** File, plate and grams are stored when the print starts. A Home Assistant restart or a file moved halfway does not cost the deduction.
- 🧩 **Planning works without a printer integration.** Stock, needed and balance only need the Bambu Lab cloud and Drive. [ha-bambulab](https://github.com/greghesp/ha-bambulab) is only needed for automatic deduction.
- 💬 **Notifications through WhatsApp.** With [WhatsApp Notifier](https://github.com/anonymouse-labs/ha-whatsapp-notifier) you get a message when a color runs short, a new spool shows up or a file is not sliced. See [Notifications](#notifications).

### How it works

1. Every 15 minutes the integration reads your spools from the Bambu Lab cloud, read-only. Spools are grouped into **color groups** by material, color and note. Two spools with the same color and material but a different note (for example `matte` and `glossy`) are two color groups with their own stock.
2. Every 10 minutes it reads the sliced files (`*.gcode.3mf`) in your Google Drive folder and adds up the grams per color. That is what you **need**.
3. Each file color is matched to a color group (see [Color matching](#color-matching)). **Balance** is stock minus needed.
4. When ha-bambulab reports that a print started, the file and the grams per color are stored. When the print finishes or fails, the used filament is deducted (see [Deduction rules](#deduction-rules)).
5. With a [done folder](#done-folder-move-printed-plates-automatically), a plate that printed in full leaves the queue folder after it is booked.

By default nothing is written to the Bambu Lab cloud. Usage is kept in a local ledger per spool. When you change the remaining weight of a spool in Bambu Studio, the ledger of that spool starts again from the new cloud weight, so nothing is ever deducted twice.

### Requirements

- Home Assistant 2026.10 or newer.
- A Bambu Lab account with your spools in the filament list of Bambu Studio or Bambu Handy.
- A Google account for the Drive folder with your sliced plates.
- Optional, for automatic deduction: [ha-bambulab](https://github.com/greghesp/ha-bambulab) with your printer.
- Optional, for notifications: [WhatsApp Notifier](https://github.com/anonymouse-labs/ha-whatsapp-notifier) or any `notify` entity.

### Installation

#### Through HACS

1. Click this button to open the repository in HACS:

   [![Open your Home Assistant instance and open the repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=anonymouse-labs&repository=ha-filament-planner&category=integration)

   Or add it by hand: HACS > ⋮ > Custom repositories > `https://github.com/anonymouse-labs/ha-filament-planner`, category *Integration*.
2. Install **Filament Planner** and restart Home Assistant.
3. Go to **Settings > Devices & services > Add integration** and choose **Filament Planner**.

#### Manual

1. Download `filament_planner.zip` from the [latest release](https://github.com/anonymouse-labs/ha-filament-planner/releases).
2. Unpack it to `config/custom_components/filament_planner/`.
3. Restart Home Assistant and add the integration.

### Google Drive setup

The integration reads the folder with a Google **service account**. Without a done folder it only reads (`drive.readonly`). You create it yourself, it is free.

1. Open the [Google Cloud Console](https://console.cloud.google.com/projectcreate) and create a project, or pick an existing one.
2. [Enable the Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com) for that project.
3. Open [Service accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) and click **Create service account**. A name is enough, skip the roles.
4. Open the new service account, tab **Keys**, then **Add key > Create new key > JSON**. Your browser downloads a `.json` file. **Never paste this file in a chat, issue or forum.**
5. Copy the service account email from that file (`client_email`, ends with `iam.gserviceaccount.com`).
6. In [Google Drive](https://drive.google.com/drive/my-drive) on the web, right-click the folder with your sliced plates, choose **Share** and add that email as **Viewer**. For a done folder choose **Editor** instead (see below).
7. Open the folder. The address bar shows `drive.google.com/drive/folders/<ID>`.
8. When you add the integration, paste the full contents of the JSON file and the folder address (or only the ID).

Only files directly in that folder are read, not subfolders.

#### Done folder: move printed plates automatically

With a done folder the integration moves a plate itself, once the print finished and is booked. Then it no longer counts as needed. For this the service account needs write access in Drive.

1. In the folder with your plates, make a subfolder, for example `done`. A subfolder is shared together with its parent, and subfolders are never read as queue.
2. In Google Drive, right-click the **queue folder**, choose **Share**, find the service account email and change its role from **Viewer** to **Editor**. Click **Save**. If you did not share the folder yet, add the email as **Editor** right away.
3. Open the `done` subfolder and copy the address from the address bar.
4. In Home Assistant: **Settings > Devices & services > Filament Planner > ⋮ > Reconfigure > Change the Google Drive folders or key**. Leave the JSON key empty to keep the stored key. Paste the subfolder address under **Done folder** and save.
5. The integration now checks that the service account may take files out of the queue folder and put them in the done folder. If not, you see *"The service account cannot move files here"*. Check the role from step 2.

When is a plate moved?

- Only after `finish`, when the last deduction shows **Booked**. First booked, then moved.
- Not after `failed` or a cancelled print: that plate has to be printed again, so it stays in the queue.
- Not when the file has more than one plate: the other plates would leave the queue too. Export each plate on its own (see [How to make a sliced file](#how-to-make-a-sliced-file)) or move the file yourself.
- The **Last deduction** sensor shows the outcome in the attribute `moved`: `moved`, `multi_plate` (several plates, not moved), `not_in_folder` (no longer in the folder) or a Drive error such as `forbidden`. A failed move never changes the deduction.

Without a done folder, move printed plates yourself, for example to a folder `done`. Do this only after the last deduction shows **Booked**. The file is looked up in the folder when the print starts and when it ends. If it is already moved by then, nothing matches: the last deduction shows **No matching file** and no grams are deducted. The deduction is not made afterwards. Correct the stock by hand with **Edit stock**.

> **Note:** with the Editor role, anyone with the JSON key can change and delete files in that folder. Share only the queue folder, never your whole Drive. Whether Google lets an Editor move files that you own can differ per account. If `moved` shows `forbidden`, move the file yourself and please open an issue.

#### How to make a sliced file

In Bambu Studio slice the plate, then choose **File > Export > Export plate sliced file**. This gives a `.gcode.3mf`. A normal project file (`.3mf` without slicing) has no filament usage. It is listed as **Not sliced** and does not count.

### Configuration

Adding the integration asks for:

1. **Bambu Lab account**: email and password, then an email code or a 2FA code when Bambu Lab asks for one. The password is only used to get a sign-in token and is never stored.
2. **Google Drive**: the service account JSON, the folder and optionally the done folder.

Afterwards:

- **Configure** (options): how often to poll the cloud and the folder, color matching, and notifications.
- **Reconfigure**: sign in to Bambu Lab again, or change the Drive folders or key. Leave the JSON empty to keep the stored key.

The Bambu Lab token lasts about 90 days. Two weeks before it expires a repair issue (and, if enabled, a notification) asks you to sign in again. If the cloud rejects the token, Home Assistant starts the sign-in flow.

### Entities

One device **Filament Planner** with these entities.

Per color group, for example `PLA #006633 matte`:

| Entity | Meaning |
|---|---|
| `… stock` (number) | Remaining grams over all spools of the group, minus local usage. You can change it in Home Assistant, see below. |
| `… needed` (sensor) | Grams needed by the sliced files in the queue. |
| `… balance` (sensor) | Stock minus needed. Negative means you need more filament. |

Attributes: `material`, `color`, `note`, `spools` (id, name, vendor, remaining, in printer), `file_colors` (which file colors count here and how they were matched, with their files) and `files` (names of the sliced files that count on this group).

**Changing the stock in Home Assistant.** Enter a new value in the stock number, for example after weighing a spool. It is stored as a local correction for the color group (attribute `correction`), prints are deducted from it, and the balance follows. When the remaining weight of a spool of that group changes in Bambu Studio, the cloud value wins again. The value is not written to the Bambu Lab cloud.

A file color without any matching spool gets its own group `unknown …` with a negative balance. It is never ignored.

Color group entities are created and removed with the groups. A group that disappears is removed from the entity registry, it is never shown as 0 g.

General sensors:

| Sensor | Meaning |
|---|---|
| Plates in queue | Number of sliced plates. Attributes list each file with its grams and estimated print time (`seconds`, `duration` as `H:MM`), plus `total_seconds` and `total_duration` for the whole queue. Files cached by an older version are read again once. |
| Total needed | Grams needed for the whole queue. |
| Total stock | Sum of the stock of all color groups. |
| Not sliced | Files in the folder without sliced plates (diagnostic). |
| Unmatched colors | File colors without a color group (diagnostic). |
| Last deduction | Result of the last tracked print, with file, plate, share, grams per color and, with a done folder, `moved`. |

#### Dashboard example

```yaml
type: entities
title: Filament
entities:
  - sensor.filament_planner_total_stock
  - sensor.filament_planner_total_needed
  - sensor.filament_planner_plates_in_queue
  - sensor.filament_planner_last_deduction
```

Entity IDs depend on your colors and language. Check them under **Settings > Devices & services > Filament Planner**.

### Actions

| Action | Use |
|---|---|
| `filament_planner.refresh` | Read the cloud and the folder now. |
| `filament_planner.map_color` | Always count a file color (`material`, `color`) against a chosen color group (any of its entities). Leave out `group` to remove the mapping. Admin only. |
| `filament_planner.reset_ledger` | Forget the local usage of one spool (`spool_id`) or of a whole color group, and its correction. Admin only. |

### Link your spools to the AMS

This is what makes the right spool lose filament. Colors alone cannot tell a matte grey from a glossy grey, but the spool in an AMS slot can.

**In Bambu Studio** (or Bambu Handy), for every slot that holds a spool from your filament list:

1. Open the **AMS material settings** of the slot.
2. Choose **Select filament**, open the **Filament Manager** tab and pick the spool that is really in that slot.
3. Click **Confirm**. The spool now shows **In use** in the Filament Manager.

Bambu Lab then stores for that spool that it is in the printer and in which slot (`inPrinter`, `amsId`, `slotId`), and sets the slot color to the color of the spool. Filament Planner reads this from the cloud. When you swap a spool, link the new one the same way, so the cloud and the printer agree.

**When a print is booked**, Filament Planner first looks at the spools that are in the printer. Each color in the sliced file goes to the loaded spool of the same material that is nearest in color, within the maximum distance. A grey from the file is booked on the grey in the AMS, not on one of the other greys on your shelf, even when a shelf spool has exactly the color of the file.

What this cannot do:

- **Bambu Studio only lets you slice with filaments that are in your AMS.** A plate for a filament that is not loaded yet has the color of another filament. Choose what it really needs with the select `… in files`, see below. This only affects the **needed** and **balance** sensors, never what is deducted after a print.
- **Two loaded spools with the same color** (for example matte and glossy white in two slots) are told apart by the filament profile of the sliced file, when the two spools use different profiles in Bambu Studio (see [Color matching](#color-matching)). With the same profile, one of them is booked and the sensor **Last deduction** lists the color under `ambiguous`. Load them with a clearly different color, or choose with the select `… in files`.
- The cloud only knows what you tell Bambu Studio or Bambu Handy. If you swap a spool without linking the new one, the old spool is booked.
- This was tested with generic spools that you link yourself, as above. Spools with a Bambu Lab RFID tag have not been tested.

### Color matching

The color in a sliced file is the color of the filament profile in your project. It is not always exactly the color of a spool in your list. Each file color `(material, #RRGGBB)`, per filament profile, is matched like this:

1. A **fixed choice**: the select `… in files` that Filament Planner adds for every color and filament profile in the queue. The action `filament_planner.map_color` sets a choice for the whole color, used for every profile without a choice of its own.
2. A group with the **same material and color**. If there are several (same color, different note), the group whose spool has the **filament profile** of the file wins, then the group with a spool in the printer, else the group with the most stock. The choice is shown in the `file_colors` attribute.
3. Optional (on by default): the **nearest color** of the same material within a maximum distance. The distance is [CIEDE2000](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000), which follows how people see color differences. About 2 is barely visible, 10 (the default) is a clearly similar shade. Example: a project color `#101410` (near black) matches a black spool.
4. **No match**: the color gets an `unknown` group with a negative balance, the **Unmatched colors** sensor, a repair issue and a notification. The notification names the nearest spool in stock, or tells you to add the spool in Bambu Studio > Filament Manager with the exact material and color code.

**Same color, other spool.** Every filament in a sliced file carries the id of its filament profile, for example `GFL99` for Generic PLA or `GFA01` for Bambu PLA Matte. Bambu Studio takes the profile from the spool in the AMS when you slice. So a file sliced with Cotton White (`GFL99`) counts on Cotton White, and a file sliced with Ivory White (`GFA01`) counts on Ivory White, although both are `#FFFFFF`. This only works when the two spools have different profiles. A profile of your own (for example a copy named `PLA profiel Sterk`) has its own id that matches no spool: then the rules above apply. When a print is booked, the spool in the printer still decides, because that is what was used. The profile id only chooses between two loaded spools of the same color. Each profile gets its own select, for example `PLA #FFFFFF GFL99 in files` and `PLA #FFFFFF GFA01 in files`, with the profile under the attribute `filament_id`.

**Choosing in Home Assistant.** Bambu Studio only lets you slice with filaments in your AMS. For a plate you will print later with another filament, pick the right spool in the select `<color> in files` (for example `PLA #898989 in files` > `PLA #FF3300 Army Red`). It stays `Automatic` otherwise. The attributes show which files use the color, how it is counted now and the nearest spool.

A fixed choice always wins, also when a print is booked. Everything about booking is in [Link your spools to the AMS](#link-your-spools-to-the-ams).

### Deduction rules

The print is followed through the `print_status` sensor of ha-bambulab.

| Printer status | What happens |
|---|---|
| `prepare`, `slicing`, `running`, `pause` | A job starts. The file, the plate and the grams per color are stored, so a restart or moving the file does not lose the deduction. |
| `finish` | 100 % of the plate is deducted. With a done folder, the file then moves there. |
| `failed` (also a cancelled print) | The share reached while `running` is deducted. The file stays in the queue. |
| `idle`, `init` without `finish` or `failed` | Nothing is deducted. |
| `offline`, `unknown`, `unavailable` | The job is kept, the printer may just be gone for a moment. |

- The printed file is found by the `subtask_name` of the printer, compared to the file names (lower case, without `.gcode.3mf`, `.3mf` or `.gcode`, letters and digits only). Files that left the folder are remembered.
- A file with one sliced plate needs no plate number. For a file with several plates, the plate comes from a printer file name like `plate_2.gcode` when the printer reports one. If it cannot be found, the total of the file is used and the **Last deduction** sensor says so (`whole_file`).
- The weight comes from the sliced file. It can differ a little from the weight the printer reports.
- Within a color group, the spool in the printer is used first, then the spool with the least remaining, so opened spools get used up. When a group runs empty, the rest is booked as a shortage.
- Every print is deducted once. The same end reported twice does nothing.

### Notifications

> 💬 **Tip: notifications through WhatsApp.** With [WhatsApp Notifier](https://github.com/anonymouse-labs/ha-whatsapp-notifier), also by me, Filament Planner sends its notifications as WhatsApp messages to yourself or a group. Free, self-hosted, without an external server or subscription. Install WhatsApp Notifier first, then it shows up here as a choice.

Under **Configure** choose how to be notified:

- **WhatsApp Notifier** (recommended): free, sends WhatsApp messages straight from Home Assistant, without an external server or paid API. It uses an unofficial WhatsApp protocol, so use it with that in mind. Leave the chat ID empty for its default chat.
- **Any notify entity**: a WhatsApp Notifier chat, the mobile app, and so on.
- **Home Assistant notification**: a persistent notification. Also used when sending fails.

Each kind can be switched on or off: new spool found (with a reminder to check its weight), balance below 0 g, balance below a threshold, unknown color in the queue (with the nearest spool or the color code to add in Bambu Studio), unsliced file in the folder, Bambu Lab sign-in expires soon.

Each event is sent once. A balance alert comes back only after the balance recovered and drops again. Events within 30 seconds are combined, and at most 20 messages per minute are sent. Texts follow the language of Home Assistant (English and Dutch).

### Limitations

- The Bambu Lab cloud API is unofficial and may change without notice. Only the global region is supported.
- Writing usage back to the Bambu Lab cloud is not available yet. Usage lives in the local ledger.
- If the cloud ever returns an empty spool list while you had spools, the update is ignored to protect the ledger. If you really remove every spool, remove and add the integration.
- If a print ends while Home Assistant is down and you then print the same file again, the two prints can count as one.
- Print tracking needs ha-bambulab. Without it, stock and balance still work, but nothing is deducted or moved.
- Files with several plates are never moved automatically.

### Troubleshooting

| Problem | Cause and fix |
|---|---|
| "The Google Drive API is not enabled" | Enable the Drive API for the project of the service account (step 2). |
| "Folder not found" or "Access denied" | Share the folder with the service account email as Viewer (or Editor with a done folder), and check the folder ID. A folder that is not shared looks empty to Google, so the integration checks the folder itself first. |
| "The service account cannot move files here" | Give the service account the **Editor** role on the queue folder, see [Done folder](#done-folder-move-printed-plates-automatically). |
| Last deduction shows `moved: forbidden` | Google refused the move. The deduction stands. Move the file yourself and check the Editor role. |
| "This is not valid JSON" | Paste the complete file, including the first and last curly bracket. |
| Creating a key is blocked | Your organization blocks service account keys (`iam.disableServiceAccountKeyCreation`). Use a personal Google account or ask the admin. |
| A file is listed as "Not sliced" | Export it with **Export plate sliced file**, see above. |
| "Wrong email or password" | Use the Bambu Lab account email and password, not a third-party login. |
| "The Bambu Lab cloud blocked the request" | Cloudflare blocked the request. Try again later. |
| A color stays "unmatched" | Add the spool in Bambu Studio, raise the maximum color distance, or use `filament_planner.map_color`. |
| Last deduction says "No matching file" | The printer file name does not match any file in the folder. Keep the name of the sliced file the same as the print job. |

Diagnostics (**⋮ > Download diagnostics**) hide your token, account, Google key, folder IDs and printer serials.

### Privacy and security

- The Bambu Lab password is never stored. The token, the account email and the Google service account key are stored in the config entry.
- Home Assistant stores config entries in `.storage` **without encryption**. Anyone with access to your Home Assistant files or backups can read the service account key. Revoke the key in the Google Cloud Console if it ever leaks.
- Without a done folder, Google access is read-only. With a done folder the integration asks for the full Drive scope. The service account still sees only the folders you share with it, but it can then change and delete files in them. The integration only moves printed plates.
- Bambu Lab access is read-only.
- Only `api.bambulab.com`, `bambulab.com` and Google API hosts are contacted.
- File contents are treated as untrusted: sizes are limited, zip files are read in memory only and XML with a DTD is rejected.

### Works with

- [WhatsApp Notifier](https://github.com/anonymouse-labs/ha-whatsapp-notifier): notifications through WhatsApp, without an external server.

### Credits

- [Timmes123/ha-bambu-filaments](https://github.com/Timmes123/ha-bambu-filaments) for documenting the Bambu Lab cloud filament API and login flow. This integration has its own implementation.
- [greghesp/ha-bambulab](https://github.com/greghesp/ha-bambulab) for the printer integration that print tracking builds on.
- [OpenBambuAPI](https://github.com/Doridian/OpenBambuAPI) for the community documentation of the Bambu Lab cloud.

### Support

If this integration saves you some time, you can [support me on Ko-fi](https://ko-fi.com/anonymouse0501). It's entirely optional, and the integration stays free either way.

### License

MIT, see [LICENSE](LICENSE).
