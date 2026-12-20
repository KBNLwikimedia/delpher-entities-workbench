# Delpher Entiteiten Workbench

[![Materiaal](https://img.shields.io/badge/materiaal-Delpher%20%2F%20KB-01415b)](https://www.delpher.nl)
[![Gekoppeld aan](https://img.shields.io/badge/gekoppeld%20aan-Wikidata-990000)](https://www.wikidata.org)
[![Gemaakt voor](https://img.shields.io/badge/gemaakt%20voor-HackaLOD%202026-b23a53)](https://netwerkdigitaalerfgoed.nl/hackalod/)
[![Licentie](https://img.shields.io/github/license/KBNLwikimedia/delpher-entities-workbench?label=licentie&color=00857b)](LICENSE)

<p align="center">
  <a href="https://www.delpher.nl" title="Delpher"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/media/delpher-logo-dark.svg">
    <img src="assets/media/delpher-logo.svg" alt="Delpher" height="54">
  </picture></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.wikidata.org" title="Powered by Wikidata"><img src="assets/media/wikidata-stamp.png" alt="Powered by Wikidata" height="46"></a>
  &nbsp;&nbsp;&nbsp;
</p>

In een oud krantenartikel staan veel namen van 'dingen': mensen, schepen, diersoorten, plaatsen, instituten en organisaties. De **Delpher Entiteiten Workbench** haalt die er automatisch uit en doet meteen een gok over wat elk ding zou kunnen zijn. Maar wat er werkelijk klopt bepaal jij. Je loopt die gokken na, verbetert wat ernaast zit, en koppelt ze waar dat kan aan [Wikidata](https://www.wikidata.org).

De artikelen komen uit [Delpher](https://www.delpher.nl), waarin de [nationale bibliotheek van Nederland](https://www.kb.nl) miljoenen kranten heeft gedigitaliseerd en doorzoekbaar gemaakt.

## HackaLOD 2026

<img src="assets/media/hackalod-logo.jpg" alt="HackaLOD 2026, Middelburg" align="right" width="210" hspace="16" vspace="6">

Deze werkbank gaat waarschijnlijk handig van pas komen bij de [HackaLOD 2026](https://netwerkdigitaalerfgoed.nl/hackalod/) in Middelburg, de Nederlandse hackathon over digitaal erfgoed die het [Netwerk Digitaal Erfgoed](https://nl.wikipedia.org/wiki/Netwerk_Digitaal_Erfgoed) elk jaar organiseert. De LOD in die naam staat voor **[Linked Open Data](https://nl.wikipedia.org/wiki/Linked_data)**, en daar draait het hele evenement om: erfgoedgegevens die niet alleen vrij te gebruiken zijn, maar die ook naar elkáár verwijzen. Het verschil zit hem in wat er precies wordt vastgelegd — niet "hier staat de tekst *Max Weber*", maar "hier wordt [díé Max Weber](https://nl.wikipedia.org/wiki/Max_Weber_%28zo%C3%B6loog%29) bedoeld, dezelfde als in dat andere bestand", zodat een computer verbanden kan leggen die anders alleen een mens ziet.

## De Siboga-expeditie

<img src="assets/media/siboga-expeditie-logo.jpg" alt="Hr.Ms. Siboga" align="right" width="280" hspace="16" vspace="6">

In de werkbank zijn op dit moment krantenartikelen over de **[Siboga-expeditie](https://nl.wikipedia.org/wiki/Siboga-expeditie)** geladen. Dit was een Nederlandse zeeonderzoeksexpeditie die in 1899 en 1900 door de Indonesische archipel voer. Ik heb deze expeditie gekozen omdat er zoveel vakgebieden tegelijk bij kwamen kijken: er voeren zoölogen, botanici, geologen en een [hydrograaf](https://nl.wikipedia.org/wiki/Hydrografie) mee, er werd onderweg [etnografisch](https://nl.wikipedia.org/wiki/Etnografie) materiaal verzameld, en er werd gepeild en in kaart gebracht.

En daarom ligt de opbrengst nu zo verspreid. De verzamelde dieren en planten gingen in glazen potten en zinken kisten naar het Zoölogisch Laboratorium in Amsterdam, en de etnografica die onderweg zijn verworven bevinden zich in het [Koninklijk Instituut voor de Tropen](https://nl.wikipedia.org/wiki/Koninklijk_Instituut_voor_de_Tropen). Er kwamen 28 detailkaarten van ankerplaatsen, zeestraten en eilandengroepen uit voort, twee zeekaarten met dieptemetingen, honderd hydrografische aantekeningen en een expeditiejournaal met 323 meetstations. De wetenschappelijke uitkomsten verschenen als 148 monografieën van 61 onderzoekers uit tien landen, waarvan de laatste pas in 1986 uitkwam — ruim tachtig jaar na thuiskomst. [Anna Weber-van Bosse](https://nl.wikipedia.org/wiki/Anna_Weber-van_Bosse), een van de drie vrouwen aan boord, schreef in 1904 haar eigen reisverslag *[Een jaar aan boord H.M. Siboga](https://resolver.kb.nl/resolve?urn=MMSFUBA02:000012938)*. En Nederland volgde het allemaal thuis in de krant — verslagen die je nu via Delpher kunt teruglezen. Al dat materiaal ligt dus bij andere instellingen, in andere systemen, en elk met een eigen manier om op te schrijven over wie of wat iets gaat. 

## Delpher als Linked Open Data

<a href="https://lod-cloud.net/" title="Het LOD-cloud diagram op lod-cloud.net"><img src="assets/media/lod-cloud.png" alt="Het LOD-cloud diagram: honderden gekleurde bollen met lijnen ertussen" align="right" width="250" hspace="16" vspace="6"></a>

Van al die bronnen leveren de krantenartikelen een eigen uitdaging op, want een krant is platte tekst: een naam erin is een rijtje letters en verder niets. Daar is deze werkbank de voorbereiding op. Door zo'n naam te koppelen aan een item in [Wikidata](https://www.wikidata.org) - en Wikidata is zelf Linked Open Data - wordt dat rijtje letters een verwijzing die andere collecties óók begrijpen. Zo worden de Delpher-artikelen onderdeel van de **[Linked Open Data cloud](https://lod-cloud.net/)**, alle verzamelingen ter wereld die op die manier naar elkaar verwijzen, en waarin Wikidata een veelgebruikt ankerpunt is. Daarmee zijn ze op de hackathon gewoon te combineren met de specimens, de kaarten, de etnografica en de archiefstukken over dezelfde expeditie.

## Hoe werkt het?

Het begint met een zoekopdracht bij Delpher. Van elk artikel dat daaruit komt haalt de app de volledige tekst op, de scan van de krantenpagina waarop het stond, en de plaats van ieder woord op die scan. Vervolgens gaat hij in die tekst op zoek naar namen, en daarmee is het automatische deel afgelopen. De rest doe jij: in de werkbank loop je de gevonden namen langs en bevestig je wat klopt, verbeter of hernoem je wat ernaast zit, voeg je samen wat hetzelfde blijkt te zijn en splits je wat toch twee verschillende dingen waren. En als je zeker weet over wie of wat het gaat, leg je zelf de koppeling met Wikidata, waarbij de app je alleen helpt met zoeken. Alles wat je beslist wordt opgeschreven en gedateerd, en je kunt het later altijd weer intrekken.

## Zo ziet het eruit

<!-- GALERIJ:START -- gegenereerd, zie scripts/build_readme_gallery.py -->
De zeventien schermen, in de volgorde waarin je ze tegenkomt. Klik op een afbeelding om hem groot te bekijken.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/01-uitleg.png"><img src="assets/media/01-uitleg.png" alt="Over deze workbench"></a>
<br><b>1 &middot; Eerst even lezen wat dit is</b><br>
De pagina ‘Over deze workbench’ legt in gewone taal uit waar de app voor is en in welke volgorde je te werk gaat. Geschreven voor iemand die hem voor het eerst opent.
</td>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/02-overzicht.png"><img src="assets/media/02-overzicht.png" alt="Het projectoverzicht"></a>
<br><b>2 &middot; Al je projecten op een pagina</b><br>
Een tegel per onderwerp, met het eigen logo erachter en hoeveel krantenartikelen erin zitten. Onder de streep staan de projecten die je hebt uitgezet: die zijn uit de app, maar op je schijf staat alles nog.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/03-nieuw-project.png"><img src="assets/media/03-nieuw-project.png" alt="Het formulier voor een nieuw project"></a>
<br><b>3 &middot; Een nieuw project beginnen</b><br>
Onder het naamveld staat wat die naam gaat worden: het webadres, en de map op je schijf. Bij het logo zie je alvast de lettercode die je krijgt als je er geen kiest — hier <code>ZUI</code>. Rechts staan de vier stappen die je daarna doorloopt.
</td>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/04-galerij.png"><img src="assets/media/04-galerij.png" alt="De krantenartikelen naast elkaar"></a>
<br><b>4 &middot; De krantenartikelen van een project</b><br>
Links de kolom om mee te filteren. Op elk kaartje staan de scan van de krantenpagina, het stukje tekst waarin je zoekwoord voorkomt, en de namen die iemand in dat artikel heeft goedgekeurd. &lt;b&gt;De scans en de tekstfragmenten zijn hier bewust vervaagd vanwege het auteursrecht&lt;/b&gt; — deze vier artikelen zijn van 1993, 1993, 1984 en 1960. De titel, de krant en de datum zijn leesbaar gelaten, want daarmee vind je het artikel bij Delpher zelf terug.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/05-zoeksuggesties.png"><img src="assets/media/05-zoeksuggesties.png" alt="Het zoekvak biedt een goedgekeurde naam aan"></a>
<br><b>5 &middot; Typen in het zoekvak</b><br>
De bovenste regel zoekt gewoon op die letters. Daaronder wordt Anna Weber-van Bosse aangeboden als naam — gevonden op een schrijfwijze die in de kranten staat, met het merkje van Wikidata omdat vaststaat wie ze is, en goed voor 28 artikelen. &lt;b&gt;De scans en de tekstfragmenten op de kaartjes erachter zijn vervaagd vanwege het auteursrecht&lt;/b&gt;; de suggestielijst zelf, waar dit beeld over gaat, is onaangeroerd.
</td>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/06-filteren.png"><img src="assets/media/06-filteren.png" alt="De filterkolom met twee jaren en een soort bericht aangevinkt"></a>
<br><b>6 &middot; Filteren met de kolom links</b><br>
Achter elk vinkje staat hoeveel artikelen er overblijven als je het aanzet. Hier staan twee jaren en een soort bericht tegelijk aan. Alles wat je aanvinkt komt in het webadres te staan, dus je kunt precies dit beeld doorsturen.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/07-groeperen.png"><img src="assets/media/07-groeperen.png" alt="De artikelen gegroepeerd per jaar"></a>
<br><b>7 &middot; De uitkomst per jaar bij elkaar</b><br>
Dezelfde zoekopdracht, maar nu op jaar gegroepeerd. Zo zie je wanneer er over je onderwerp geschreven werd, in plaats van alleen hoeveel. &lt;b&gt;De scan en het tekstfragment zijn vervaagd vanwege het auteursrecht&lt;/b&gt; — dit artikel komt uit NRC Handelsblad van 1988.
</td>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/08-lezer.png"><img src="assets/media/08-lezer.png" alt="Het leesscherm: scan, tekst en de gevonden namen"></a>
<br><b>8 &middot; Een artikel lezen</b><br>
Linksboven de scan van de krantenpagina, daaronder de tekst met om elke naam een lijntje in de kleur van zijn soort, en rechts alle namen op soort gegroepeerd. Per naam zie je hoe zeker de herkenning is, welke schrijfwijzen dit artikel gebruikt, en het Wikidata-nummer als dat is goedgekeurd. &lt;b&gt;De scan en de artikeltekst zijn vervaagd vanwege het auteursrecht&lt;/b&gt; — dit is een krant uit 1993. De omkaderde namen zijn met opzet scherp gebleven: dat zijn de herkende entiteiten waar deze workbench om draait, en een naam is een feit en geen beschermde tekst.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/09-lichtbak.png"><img src="assets/media/09-lichtbak.png" alt="De scan op ware grootte over het leesscherm heen"></a>
<br><b>9 &middot; De scan op ware grootte</b><br>
Klik op de scan en hij komt schermvullend over de rest heen, om te verslepen. De gekleurde markeringen zijn de zoekwoorden waarmee dit artikel bij Delpher gevonden is, elk in de kleur van zijn eigen zoekopdracht. &lt;b&gt;De scan is hier vervaagd vanwege het auteursrecht&lt;/b&gt;, en van de hele reeks was dit het beeld waar dat het hardst nodig was: in het origineel stond het volledige artikel uit 1993 leesbaar op ware grootte. Wil je het lezen, dan doe je dat bij Delpher zelf.
</td>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/10-bevestigen.png"><img src="assets/media/10-bevestigen.png" alt="Het venster dat om bevestiging vraagt"></a>
<br><b>10 &middot; Het ene venster waar elke wijziging langs gaat</b><br>
Het zegt wat het gaat vastleggen en ook wat het met opzet niet doet. De laatste regel voor de knoppen is elke keer dezelfde keuze: alleen dit artikel, of alle artikelen — met erbij hoe vaak de naam voorkomt, zodat die tweede keuze een getal is en geen gok. &lt;b&gt;De scan en de artikeltekst erachter zijn vervaagd vanwege het auteursrecht&lt;/b&gt;; het venster zelf, waar dit beeld over gaat, is scherp gebleven.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/11-correcties-artikel.png"><img src="assets/media/11-correcties-artikel.png" alt="De beslissingen die op dit artikel van invloed zijn"></a>
<br><b>11 &middot; Wat er al besloten is over dit artikel</b><br>
Naast de tekst zie je welke eerdere beslissingen op dit artikel doorwerken, met een legenda van de zeven soorten die je kunt nemen. Elke regel is met een klik weer in te trekken. &lt;b&gt;De scan en de artikeltekst zijn vervaagd vanwege het auteursrecht&lt;/b&gt;; de omkaderde namen zijn scherp gelaten, want daar gaat het paneel ernaast over.
</td>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/12-entiteiten.png"><img src="assets/media/12-entiteiten.png" alt="Alle namen van het project in een lijst"></a>
<br><b>12 &middot; Alle namen van een project in een lijst</b><br>
Een regel per naam, met de soort, wat Wikidata erover zegt, alle schrijfwijzen die in de kranten staan, het goedgekeurde nummer en hoe vaak de naam voorkomt. Hier werk je een heel project door in plaats van een artikel.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/13-dubbelen.png"><img src="assets/media/13-dubbelen.png" alt="Namen die waarschijnlijk hetzelfde zijn, bij elkaar gezet"></a>
<br><b>13 &middot; Namen die op elkaar lijken, bij elkaar</b><br>
De app zet namen die waarschijnlijk hetzelfde zijn bij elkaar, zodat je ze in een keer kunt samenvoegen. Vaak zijn het leesfouten in de scan: <code>Snellius-expeditie</code> staat er ook als <code>Snelliusexpeditie</code> en <code>SneUlus-expeditie</code>.
</td>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/14-entiteit-paneel.png"><img src="assets/media/14-entiteit-paneel.png" alt="Het paneel van een naam, met zijn geschiedenis"></a>
<br><b>14 &middot; Een naam, van dichtbij</b><br>
De velden die je kunt aanpassen, de foto waar Wikidata naar wijst, alle schrijfwijzen, en onderaan de geschiedenis. Dat laatste staat nergens anders: de lijst met beslissingen bewaart alleen wat er nu geldt.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/15-correcties.png"><img src="assets/media/15-correcties.png" alt="Alle beslissingen van het project op een rij"></a>
<br><b>15 &middot; Alles wat er ooit besloten is</b><br>
Elke beslissing die iemand ooit nam, gegroepeerd op soort en te sorteren. Per regel staat hoe ver hij reikt en wanneer hij genomen is — en je kunt hem hier weer intrekken.
</td>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/16-geschiedenis.png"><img src="assets/media/16-geschiedenis.png" alt="Het logboek van het project"></a>
<br><b>16 &middot; Het logboek, op volgorde van tijd</b><br>
Hetzelfde verhaal maar dan chronologisch: wat er gebeurd is, wanneer, en door wie. Er wordt alleen aan toegevoegd en nooit in geschrapt, dus je kunt altijd terugzien hoe iets zo gekomen is.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://raw.githubusercontent.com/KBNLwikimedia/delpher-entities-workbench/refs/heads/main/assets/media/17-voettekst.png"><img src="assets/media/17-voettekst.png" alt="De voettekst met de vrijwaring"></a>
<br><b>17 &middot; En onderaan elke pagina de vrijwaring</b><br>
Deze workbench is geen product van Delpher of van de KB, hoe vaak hun beeldmerken hier ook staan. Wat er dan wél is en wat je er niet aan mag ontlenen staat in de voettekst, op elke pagina, ook op de twee die verder helemaal geen app zijn.
</td>
</tr>
</table>
<!-- GALERIJ:EINDE -->

## Waar de code staat

Voorlopig niet hier. Het is gereedschap voor onderzoek, nog volop in de maak, en het draait nu alleen nog op mijn laptop, samen met alle krantenartikelen die er inmiddels in zitten en alle beslissingen die daarover genomen zijn. Of de code openbaar wordt, zie ik later wel.

## Waar deze repo dan wél voor is

Dit is het meldpunt. Fouten, wensen en open vragen worden verzameld bij [Issues](https://github.com/KBNLwikimedia/delpher-entities-workbench/issues), en
dat is op dit moment het hele doel van deze repo. Een melding is dus welkom, ook al kun je de code waar hij over gaat nog niet inzien.

## Het materiaal

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/media/delpher-logo-dark.svg">
  <img src="assets/media/delpher-logo.svg" alt="Delpher" align="right" width="200" hspace="16" vspace="6">
</picture>

De artikelteksten, de scans en de automatisch uitgelezen tekst komen van Delpher en de KB, en daarvoor gelden [de gebruiksvoorwaarden van Delpher zelf](https://www.delpher.nl/over-delpher/gebruiksvoorwaarden). Op de afbeeldingen hierboven zie je dat materiaal in die context terug. De namen die eruit komen koppelen we aan Wikidata, en dat is CC0: vrij te gebruiken door iedereen.

## Auteursrecht: wat hier wel en niet gebeurt

Op een deel van de krantenartikelen in deze workbench rust nog auteursrecht. De oudste in dit project zijn van rond 1900 en die zijn allang vrij, maar er zitten ook artikelen bij uit 1960, 1984, 1988 en 1993, en die zijn dat niet. [De gebruiksvoorwaarden van Delpher](https://www.delpher.nl/over-delpher/gebruiksvoorwaarden) zeggen daar twee dingen over. Dit hoofdstuk legt uit wat die twee betekenen en wat dit project daarvoor doet — niet in algemene termen, maar met de aantallen en de bestanden erbij, zodat het na te rekenen is.

**Het eerste gaat over verspreiden.** Rust er auteursrecht op een werk, dan mag je het downloaden of printen voor privégebruik zoals studie, maar je mag die download of print niet verder verspreiden of herpubliceren — niet op papier en niet digitaal, en dus ook niet via internet. **Dat gebeurt hier dan ook niet, en dat is te controleren.** Wat er op GitHub staat is deze pagina en wat zij nodig heeft: tweeëndertig bestanden, namelijk de README zelf, de beelden eronder, één Jekyll-include, één stylesheet, één script en de licentie. Er staat geen enkele krantentekst, geen PDF, geen paginascan en geen uitgelezen OCR-bestand. De opgehaalde artikelen, de scans, de OCR en alle beslissingen die erover genomen zijn blijven op de laptop van de maker; ze zijn met opzet uitgesloten van versiebeheer en zijn nooit naar GitHub gegaan.

**De schermafbeeldingen waren de ene plek waar krantenmateriaal tóch de deur uit ging, en dat is gerepareerd.** Zeventien schermafbeeldingen laten zien hoe de app werkt, en in acht daarvan was een scan-uitsnede of de uitgelezen tekst van een naoorlogs artikel leesbaar — in één geval zelfs het hele artikel op ware grootte. **Sinds december 2026 is dat materiaal in die beelden onleesbaar gemaakt.** Wat scherp is gebleven is alleen wat geen beschermde tekst is: de herkende namen van personen, schepen, soorten en plaatsen, de titel en de herkomstregel waarmee je het artikel bij Delpher terugvindt, en de interface van de app zelf. Het onleesbaar maken gebeurt met [scripts/blur_screenshots.py](scripts/blur_screenshots.py), dat het gebied eerst sterk verkleint en daarna pas vervaagt — die eerste stap gooit de beeldinformatie werkelijk weg in plaats van haar te bedekken.

**Het tweede gaat over aantallen.** De gebruiksvoorwaarden zeggen ook dat het downloaden van grote aantallen (mogelijk) auteursrechtelijk beschermde objecten niet is toegestaan, en dat bulkgebruik onder voorwaarden wél mogelijk is voor wetenschappelijke onderzoeksdoeleinden, waarvoor ze doorverwijzen naar [Data in Delpher](https://www.delpher.nl/over-delpher/data-in-delpher). **Dit project bevat 97 artikelen**, over één onderwerp: de Siboga-expeditie van 1899-1900. Dat is geen bulk maar een handvol, met de hand gekozen rond één historische vraag, en de meeste ervan zijn bovendien zo oud dat er helemaal geen auteursrecht meer op rust.

**En linken mag.** Delpher staat uitdrukkelijk toe dat je naar een object verwijst, en dat is precies de vorm die deze workbench kiest: elk artikel draagt een *Bekijk op Delpher*-link naar de resolver van de KB, zodat wie het artikel wil lezen dat bij de bron doet. De workbench is een leeslaag over Delpher, geen kopie ervan.

**De text- en datamining-exceptie.** Wat de app met de opgehaalde tekst doet — er automatisch namen uit halen en die aan Wikidata koppelen — is naar de letter wat de Auteurswet text- en datamining noemt: *"een geautomatiseerde analysetechniek die gericht is op de ontleding van tekst en gegevens in digitale vorm om informatie te genereren zoals, maar niet uitsluitend, patronen, trends en onderlinge verbanden"* ([artikel 25a, derde lid Aw](https://wetten.overheid.nl/BWBR0001886#HoofdstukI_Paragraaf6_Artikel25a)). Sinds de Nederlandse uitvoering van de [EU-richtlijn auteursrecht in de digitale eengemaakte markt](https://eur-lex.europa.eu/legal-content/NL/TXT/?uri=CELEX%3A32019L0790) kent de wet daar twee uitzonderingen voor, en dit project steunt op allebei.

**[Artikel 15n Aw](https://wetten.overheid.nl/BWBR0001886#HoofdstukI_Paragraaf6_Artikel15n)** is de eerste. Dat artikel zegt dat de reproductie *door onderzoeksorganisaties en cultureel erfgoedinstellingen* om met het oog op wetenschappelijk onderzoek tekst- en datamining te verrichten op werk waartoe zij rechtmatige toegang hebben, geen inbreuk op het auteursrecht is — en dat van die bepaling niet bij overeenkomst kan worden afgeweken. De KB, nationale bibliotheek van Nederland is een voor het publiek toegankelijke bibliotheek en daarmee een cultureelerfgoedinstelling in de zin van [artikel 25a, vierde lid Aw](https://wetten.overheid.nl/BWBR0001886#HoofdstukI_Paragraaf6_Artikel25a), en zij is een onderzoeksinstelling. Deze workbench is in die context gebouwd: als onderzoeksgereedschap voor het Wikimedia-werk binnen de KB, om uit te zoeken hoe de namen in gedigitaliseerde kranten aan Linked Open Data te koppelen zijn. De reproductie die daarvoor nodig is — de opgehaalde artikelen op de schijf — wordt bewaard zolang dat voor dat onderzoek nodig is, staat op één machine en wordt niet verspreid, wat precies is wat het tweede lid van dat artikel vraagt.

**[Artikel 15o Aw](https://wetten.overheid.nl/BWBR0001886#HoofdstukI_Paragraaf6_Artikel15o)** is de tweede, en die geldt voor iedereen, los van wie je bent. Een reproductie in het kader van tekst- en datamining is geen inbreuk, mits degene die het doet rechtmatige toegang tot het werk heeft en de rechthebbende het auteursrecht niet uitdrukkelijk en op passende wijze heeft voorbehouden. Delpher is vrij en zonder account te raadplegen, dus van rechtmatige toegang is sprake. Deze grond staat op zichzelf: ook wie de redenering onder artikel 15n niet zou volgen, komt hier uit.

**Dit is geen juridisch advies.** Het is een uitleg van wat deze workbench doet en waarom de maker meent dat dat binnen de kaders blijft, geschreven door iemand die geen jurist is. Meent iemand dat er toch materiaal in staat dat er niet hoort, dan is [een issue](https://github.com/KBNLwikimedia/delpher-entities-workbench/issues) de snelste weg en wordt het weggehaald.

## Disclaimer

Deze workbench is puur onderzoeksgereedschap, ontwikkeld voor het Wikimedia-werk van de maker binnen de KB, nationale bibliotheek van Nederland. **Desondanks is het geen officiële dienst en geen ondersteund product van de KB, van Delpher of van Netwerk Digitaal Erfgoed.** Die organisaties hebben zich er niet over uitgesproken, de KB staat er als organisatie niet voor in en levert er geen ondersteuning op, en wat je hier aan namen, koppelingen en aantallen ziet is geen standpunt van een van hen. **Het beeldmerk van de KB stond hier eerder wel en is in december 2026 weggehaald**, want een logo doet meer dan een naam: het suggereert een officiële status die dit gereedschap niet heeft.

Het is een experiment:

- **Geen garanties.** De app wordt geleverd zoals hij is. Over juistheid, volledigheid, actualiteit en beschikbaarheid wordt niets beloofd.
- **Geen rechten.** Aan de getoonde namen, koppelingen en aantallen kunnen geen rechten worden ontleend. De namen worden automatisch herkend en dat gaat geregeld mis; waar een mens ze heeft nagekeken is dat de opvatting van die persoon.
- **Geen ondersteuning.** Er is geen helpdesk, geen toezegging over onderhoud, en geen garantie dat deze app er morgen nog is.
- **Geen aansprakelijkheid.** De maker aanvaardt geen aansprakelijkheid voor schade die voortkomt uit het gebruik van deze app of van de gegevens erin.
- **Het bronmateriaal.** De krantenartikelen komen van Delpher en blijven vallen onder [de gebruiksvoorwaarden van Delpher](https://www.delpher.nl/over-delpher/gebruiksvoorwaarden). Het zijn historische teksten: ze bevatten woorden en opvattingen die vandaag als kwetsend of onjuist gelden, en er is niets aan gekuist.
- **De schermafbeeldingen zijn bewust onleesbaar gemaakt.** Waar in een schermafbeelding de scan of de uitgelezen tekst van een mogelijk auteursrechtelijk beschermd krantenartikel te zien was, is dat vervaagd, zodat er met deze pagina geen beschermde tekst of afbeelding wordt herpubliceerd. De herkende namen en de herkomstgegevens zijn wél leesbaar gebleven, want dat zijn feiten en geen beschermde tekst. Zie [Auteursrecht: wat hier wel en niet gebeurt](#auteursrecht-wat-hier-wel-en-niet-gebeurt) voor de hele redenering.

## Licentie

De code valt onder de voorwaarden in [LICENSE](LICENSE), terwijl het opgehaalde krantenmateriaal onder de voorwaarden van Delpher en de KB blijft vallen. Die licentie dekt dus **niet** het krantenmateriaal: wat je in de schermafbeeldingen ziet staan blijft van zijn eigen rechthebbenden, en juist daarom is alles wat daarin mogelijk nog beschermd is vervaagd. Aan de vervaagde beelden kun je ook geen rechten ontlenen om het onderliggende materiaal alsnog ergens anders te gebruiken; wie het artikel wil hebben, haalt het bij Delpher.

## Wie dit maakt

<a href="https://www.kb.nl/over-ons/experts/olaf-janssen" title="Olaf Janssen op kb.nl"><img src="assets/media/olaf-janssen.jpg" alt="Portretfoto van Olaf Janssen" align="right" width="130" hspace="16" vspace="6"></a>

Deze workbench is gebouwd door [Olaf Janssen](https://www.kb.nl/over-ons/experts/olaf-janssen), Wikimedia-coördinator bij de KB, nationale bibliotheek van Nederland, voor zijn Wikimedia-werk daar.

**Het is een onderzoeksprototype en geen publicatie**, en dat is niet alleen een slag om de arm maar ook precies waarom het gebruikte materiaal binnen de kaders van het auteursrecht blijft. Er wordt hier iets uitgezocht: of de namen die in gedigitaliseerde kranten voorkomen machinaal te herkennen en aan [Wikidata](https://www.wikidata.org) te koppelen zijn, en wat een mens daar dan nog aan moet bijsturen. Dat is onderzoek en studie, en daar zijn de uitzonderingen in de Auteurswet voor bedoeld — welke artikelen dat precies zijn staat hierboven bij [Auteursrecht: wat hier wel en niet gebeurt](#auteursrecht-wat-hier-wel-en-niet-gebeurt). Wat eruit komt zijn namen en koppelingen, geen heruitgave van de kranten: het materiaal is de meetlat waartegen het gereedschap wordt afgesteld, niet het product dat verspreid wordt.

Dat het binnen die context gemaakt is, maakt het nog geen dienst of product van de KB — zie de [disclaimer](#disclaimer) hierboven voor wat dat wel en niet betekent.

---

<!-- LAATST-GEWIJZIGD -->
<sub>Laatst bijgewerkt: 2026-12-20.</sub>