# Werkwijze voor het team

Versie 1.0, 30 november 2026. Werkafspraken voor de drie studenten en de hulpmiddelen waarmee zij werken. De inhoudelijke taakverdeling blijft een startvoorstel dat het team samen bevestigt.

We houden de samenwerking klein: één repository, één Kanban-bord, één gedeelde documentmap en korte overdrachten per taak. Studenten blijven verantwoordelijk voor keuzes, uitvoering en controle.

![Samenwerking via GitHub voor taken, branches en review en OneDrive voor documenten, met actuele context voor iedere student en diens hulpmiddelen](afbeeldingen/samenwerking.svg)

## Eén hoofdlocatie per soort informatie

| Informatie | Bewerkbare hoofdlocatie | Wat staat elders? |
| --- | --- | --- |
| Code, gekozen AWS-bouwplan, Ansible, Compose, SQL, tests en dashboardconfiguratie | GitHub | Hoogstens een vastgezette export met commitnummer |
| Plan, architectuur, technische handleiding en besluiten | GitHub | OneDrive bevat een verwijzing of gedateerde inleverexport |
| Taken, uitvoerder, reviewer en blokkades | GitHub Issues/Project | Overlegnotulen verwijzen naar de issues |
| Originele opdrachtbestanden en ontvangen bijlagen | OneDrive | Bronregister in GitHub met link/versie en relevante conclusie |
| Screenshots en geselecteerde testbewijzen | OneDrive | Issue/PR bevat bewijslocatie en bijbehorende commit |
| Gezamenlijk Word-verslag en PowerPoint | Eén online bestand per document in OneDrive | GitHub bewaart de technische feiten en verwijzing |
| Definitieve ingeleverde versies | Gedateerde map in OneDrive | Repositorytag/commit en inleverlink worden vastgelegd |

We onderhouden geen tweede bewerkbare kopie van code, plan of voortgang in OneDrive. Exports worden herkenbaar als momentopname aangeduid.

## Voorgestelde OneDrive-indeling

De bestaande mapnaam “DevOps Groep D 2.12” blijft behouden.

~~~text
DevOps Groep D 2.12/
  START_HIER.txt
  01_Bronnen/
  02_Overleg/
  03_Bewijs/
  04_Verslag en presentatie/
  05_Inleveringen/
~~~

START_HIER.txt bevat projectnaam, GitHub-link, uitleg van deze mappen en de leesvolgorde uit README. Het bevat geen aparte actuele takenlijst.

01_Bronnen bewaart originele opdrachten, kickoff, relevante nieuwe docentfeedback en toegestane stagebijlagen. Een gewijzigde bron krijgt een versie/datum; een vorige bron wordt niet stilzwijgend overschreven.

02_Overleg bevat korte notulen en overlegbijlagen. Besluiten die het project sturen worden ook verwerkt in docs/besluiten.md via de normale reviewroute.

03_Bewijs krijgt submappen per taak of proef. Een bewijsbestand heeft bijvoorbeeld de naam 2026-12-02-discovery-nieuwe-instance.png. Gebruik bij een bewijsnotitie datum, student, omgeving, commit en resultaat. Bewijs van een fixture is geen live AWS-bewijs.

04_Verslag en presentatie bevat de gezamenlijk bewerkbare Office-documenten. Werk in hetzelfde online document. Maak geen parallelle bestanden met namen als definitief_final_v3.

05_Inleveringen bevat vastgezette versies per inleverdatum, met een tekstbestand dat de GitHub-commit/tag en de feitelijke inlevering noemt. Een map “inleveringen” is op zichzelf geen bewijs dat Canvas iets heeft ontvangen.

Deze indeling is voorgesteld, nog niet aangemaakt in de gedeelde OneDrive.

## Rechten en eigendom

Iedere student gebruikt een eigen GitHub-account. We bereiden één openbare repository onder het bevestigde account r0754228 voor, zodat de docent het plan zonder aanmelding kan lezen. Mahmut en Bernard krijgen na uitnodiging en acceptatie collaborator-toegang om code te bewerken, branches te maken en via PR's samen te werken. Openbaar lezen geeft derden geen schrijfrechten. De opdracht om de repository en het volledige plan te publiceren is gegeven; verzonden uitnodigingen en geaccepteerde bewerktoegang worden pas na controle als voltooid vermeld.

Een persoonlijk repository heeft één eigenaar; collaborator zijn geeft geen gezamenlijk eigendom over alle instellingen. Als jullie werkelijk gezamenlijk beheer willen, kan dezelfde ene repository in een kleine organisatie komen, met minstens twee owners. Dat is een beheerskeuze en geen reden om het project meteen in meerdere repositories te splitsen.

De opgegeven studentene-mails kunnen voor uitnodigingen worden gebruikt. Uitnodigingen moeten worden geaccepteerd. Toegang is pas gecontroleerd wanneer iedere student de repository kan openen en een eigen testbranch/kleine wijziging kan aanbieden.

De openbare repository bevat het plan, algemene ontwerpdocumentatie en later alleen geschikte projectcode en geanonimiseerde voorbeelden. Originele stage-/bedrijfsdocumenten, cursusbestanden, persoonlijke aanmeldgegevens, studentene-mails, echte AWS-account-/resource-ID's en ongefilterde uitvoer worden niet gepubliceerd. Bewijs en gegevensbackups met niet-openbare inhoud blijven in de daarvoor afgesproken afgeschermde teamopslag. OneDrive delen we met de bedoelde personen en bewerkrechten. Lokale aanwezigheid van een map bewijst niet dat hun online toegang werkt.

Een review door een andere student blijft de regel. De feitelijke branchregels en schrijfrechten worden na inrichting gecontroleerd; een geplande reviewafspraak is niet vanzelf een ingestelde GitHub-bescherming.

## Lokale ontwikkelomgeving

Iedere student clonet de repository naar een eigen ontwikkelmap buiten OneDrive, bijvoorbeeld een eigen map onder de thuismap. Absolute paden verschillen per student. In projectbestanden gebruiken we relatieve paden.

Git synchroniseert commits en branches. OneDrive synchroniseert documenten. We plaatsen geen .git-directory of actieve Git-worktree in de gedeelde synchronisatiemap.

Iedere student kan de voorgestelde Python/ClickHouse/Grafana-keten lokaal met gemarkeerde voorbeelddata draaien zonder actieve AWS-sessie. Een gedeelde blijvende lokale projecthost en een tijdelijke AWS-testbron hebben een verschillende levensduur. De toegepaste omgeving en datavorm staan bij ieder testbewijs.

De AWS-testomgeving wordt tijdens een lab door één aangewezen student uitgerold; die rol rouleert. Terraform is de voorgestelde primaire projectroute en wordt eerst in de sandbox getest. CloudFormation is het reeds geteste alternatief en blijft proefbewijs. We gebruiken één beheerder per resource; een eventuele overstap wordt in besluiten vastgelegd. De CloudFormation-proef bewijst geen geteste Terraform-uitrol. Bij Terraform spreken we gedeelde state en locking af vóór gezamenlijke cloud-uitvoering; drie afzonderlijke states beheren niet tegelijk dezelfde resources. State en credentials horen niet in OneDrive of gewone Git-bestanden.

Vóór een labsessie controleren we de huidige sandbox, regio en toegestane handelingen. Tijdelijke aanmelding wordt opnieuw verkregen en nooit als overdrachtsbestand gedeeld. Na herbouw ontdekt de collector de nieuwe IDs; dezelfde template betekent geen gelijke identifiers. Nieuwe IAM-rollen of extra labrechten zijn geen vanzelfsprekende ontwerpstap.

We bewaren bouwplan, software/configuratie en consistente gegevensbackups buiten de tijdelijke sandbox. Een infrastructuurtemplate is geen save van serverbestanden of database-inhoud. Herbouw binnen een actieve sessie, herbouw na een nieuwe sessie en herstel van de applicatiegegevens krijgen afzonderlijke bewijsregels. De kleine CloudFormation-netwerkproef heeft de nieuwe sessie doorstaan; de uiteindelijke Terraform-projectomgeving en gegevensherstel moeten nog worden aangetoond.

## Namen

Projecttitel: AWS Operations Monitor.
Repository: aws-operations-monitor.
Hoofdbranch: main.

Taakbranches noemen het werk, bijvoorbeeld:
- feature/aws-discovery
- feature/cloudwatch-metrics
- feature/grafana-overzicht
- fix/ontbrekende-subnetgegevens
- docs/plan-van-aanpak

Wanneer er echte issue-nummers zijn, kan dat nummer worden toegevoegd, bijvoorbeeld feature/12-aws-discovery. Een nieuw voorstel krijgt niet alvast een fictieve GitHub-issueverwijzing.

Commits beschrijven het resultaat, bijvoorbeeld “Voeg subnetrelaties aan inventaris toe”. Geen account-/modelnamen of verzonnen “agentrollen” in projectnamen. Het inhoudelijke AI-gebruik documenteren we wel eerlijk.

## Een werksessie van begin tot einde

1. Controleer eigen branch, commit en git status. Bewaar eigen wijzigingen voordat je van branch wisselt. Haal de remote-stand op. Werk main zo nodig bij met een fast-forward; een conflict of afwijkende geschiedenis wordt onderzocht. Geen automatische reset of force-push.
2. Lees README, plan, werkwijze, actuele stand, besluiten en de eigen taak. Bekijk relevante gemergede PR's en overdrachten sinds de vorige sessie.
3. Controleer nieuwe bronnen/overlegbijlagen in OneDrive als je daar toegang toe hebt. Een tool die die map niet kan lezen meldt dat; hij doet niet alsof hij is bijgewerkt.
4. Kies één issue. Leg uitvoerder, reviewer, acceptatiecriteria, afhankelijkheden en werkbranch vast.
5. Laat de gebruikte AI eerst kort teruggeven welke scope, branch/commit en actuele feiten hij gebruikt. Corrigeer een verouderde aanname voordat er verder wordt gebouwd.
6. Werk in kleine wijzigingen aan de taak. Verander gedeelde gegevensafspraken pas na overleg met de andere betrokken uitvoerder.
7. Voer passende controles uit. Maak onderscheid tussen voorgestelde controles, werkelijk uitgevoerde controles, fixture-tests en live controles.
8. Maak een commit en PR met reden, resultaat, bewijs, beperkingen en gevolgen voor andere onderdelen.
9. Een andere student kijkt inhoudelijk na en probeert het relevante resultaat te reproduceren. AI kan daarbij helpen; de student blijft de reviewer.
10. Verwerk feedback en merge. Werk de geïntegreerde actuele stand bij als het resultaat die werkelijk verandert. Sluit het issue pas wanneer de afgesproken criteria zijn aangetoond.
11. De volgende student haalt de nieuwe hoofdbranch op en laat de eigen AI de relevante wijzigingen lezen.

Een AI-chat die al uren openstaat krijgt dus opnieuw de gewijzigde context vóór het vervolgwerk. We nemen niet aan dat die live meeleest.

## Wat ieder hulpmiddel moet lezen

De korte vaste startset bestaat uit README.md, docs/actuele-stand.md, docs/besluiten.md en de eigen taak. Bij een nieuwe chat komen plan, werkwijze en architectuur erbij. Daarna alleen de relevante code, bron en eerdere overdrachten.

Lees bij twijfel de concrete bron; een samenvatting is geen vervanging voor gewijzigde opdrachteisen.

Er is één geïntegreerde actuele stand op main. Werk in een open PR of eigen branch staat daar nog niet als klaar. De PR beschrijft wel wat daar al is geprobeerd.

We schrijven geen eindeloze gezamenlijke chatdump of door drie studenten tegelijk bijgewerkt “AI-geheugen”. Overdrachten zijn kort, taakgebonden en gaan door Git-review. Een wisselende weekcoördinator controleert de samenhang; die persoon is geen verplichte tussenpersoon voor alle merges.

## Starttekst voor iedere AI

> Je helpt mij bij ons AWS Operations Monitor-project. Lees de beschikbare README, actuele stand, besluiten, werkwijze en de documenten/code bij mijn gekozen taak. Controleer branch, commit en lokale wijzigingen als je die toegang hebt. Geef eerst kort aan wat werkelijk is geïntegreerd, wat nog een voorstel is en wat mijn taak vraagt. Lees relevante nieuwe bronnen en overdrachten. Meld ontbrekende toegang en gebruik geen aannames over bestanden die je niet kunt openen. Werk binnen deze taak en behoud het werk van anderen. Leg wijzigingen, controles en open punten controleerbaar vast.

## Eindtekst voor iedere AI

> Maak een korte overdracht met student, datum, taak/issue, branch en uitgangscommit. Beschrijf wijzigingen, reden, werkelijk uitgevoerde controles met resultaat/bewijs, beperkingen, gevolgen voor andere onderdelen en de volgende stap. Benoem welke documentatie moet worden bijgewerkt. Claim geen geslaagde test, deployment of AWS-werking die niet is uitgevoerd. Noem jouw bijdrage en wat de student nog moet controleren.

Het commitnummer in een overdracht is de gebruikte basis- of implementatiecommit, niet een zelfverwijzende hash van het nog te maken overdrachtscommit.

## Hulpmiddelen zonder GitHub- of OneDrive-toegang

De student maakt een actueel contextpakket van de vaste startset, het issue, relevante bronfragmenten en de benodigde code. Het pakket vermeldt datum en basiscommit. Een browserchat kan een eerder bestandupload niet automatisch als nieuwste toestand beschouwen.

Het antwoord uit zo'n chat is een voorstel. De student brengt het terug in de eigen branch, controleert het en biedt het via de gewone PR-route aan. Een AI zonder projecttoegang kan geen cloudresultaat of integratie bevestigen.

Als een bestand niet toegankelijk is of relevante context ontbreekt, meldt het hulpmiddel precies wat het wel en niet heeft gezien. Andere studenten hoeven hun hele chatgeschiedenis niet te delen.

## Nieuwe bron, upload, screenshot of ontvangen bericht

Een upload is voor het team verwerkt nadat de betekenis is vastgelegd:

1. Bewaar het bestand in de passende OneDrive-map.
2. Maak of wijzig een GitHub-issue “Nieuwe bron: korte omschrijving”.
3. Vermeld OneDrive-link/pad, datum/versie, herkomst, vermoedelijke impact en wie het bekijkt.
4. Laat een andere student de relevante eis of conclusie controleren.
5. Verwerk een echte wijziging van de aanpak in besluiten, plan of taakcriteria via een PR.
6. De volgende werksessie leest die wijziging.

Een gestuurd bericht dat een besluit verandert krijgt dezelfde korte vastlegging. Een hele mail- of chatthread hoeft niet standaard naar GitHub.

Bij een nieuwe bron versus een oude samenvatting zoeken we eerst uit wat de actuele bron is. Een bronbestand geeft informatie; het geeft een AI geen zelfstandige toestemming om cloudresources te wijzigen, een script uit te voeren of anderen te berichten.

Een vergeten bronmelding kan bij de sessiestart worden ontdekt door nieuwe/gewijzigde OneDrive-bestanden te vergelijken met het bronregister. Dat vereist werkelijke toegang en controle; het is geen gegarandeerde automatische detectie.

## Overdracht en actuele stand

Een taakoverdracht in docs/overdrachten is alleen nodig wanneer er betekenisvolle tussenstand, een blokkade of een oplevering is. Voor een kleine afgebouwde wijziging kan de PR-beschrijving voldoende zijn.

Een overdracht bevat:
- Student, datum, taak, branch en gebruikte basis-/implementatiecommit.
- Verandering en reden.
- Werkelijk geteste toestand en bewijslocatie.
- Voorstellen, aannames, fixtures en live resultaten duidelijk onderscheiden.
- Gevolgen voor andere onderdelen.
- Volgende concrete stap.
- Gebruikte AI-hulp en menselijke controle.

De actuele stand bevat alleen wat op main is geïntegreerd en aantoonbaar werkt, plus de belangrijkste open beperking en volgende integratiestap. Takenstatus blijft bij de issues.

## Overleg en kwaliteit

Start ieder gezamenlijk werkblok met een korte stand-up: gedaan, volgend werk, blokkade. Bespreek aan het einde wat er werkelijk in main is gekomen.

Plan regelmatig een gezamenlijke integratieproef. Kijk niet alleen of ieders eigen onderdeel los werkt. Doe een korte retrospective bij een mijlpaal: wat vertraagde ons en welke ene afspraak verbeteren we?

Iedere student moet de eigen bijdrage en de complete gegevensroute kunnen verdedigen. Een AI-goedkeuring vervangt geen studentenreview. Twee AI-antwoorden die hetzelfde zeggen zijn geen zelfstandig bewijs.

We documenteren volgens projectniveau 4 waar AI heeft geholpen, hoe de uitkomst is gecontroleerd en wat is aangepast. Geen fictieve zelfstandig behaalde resultaten of verzonnen tests.

Bij de voorbereiding van dit plan is AI-hulp gebruikt voor bronanalyse, uitwerking van scope en samenwerking, en het opstellen van de documentatie. De studenten controleren de gemaakte keuzes en blijven verantwoordelijk voor de ingeleverde inhoud. Tijdens de implementatie krijgt iedere betekenisvolle bijdrage dezelfde korte vastlegging van hulp, controle en aanpassing.

## Grenzen en optionele vereenvoudiging

De basis vereist geen bots, accountkoppelingen tussen AI-tools, automatische watchers of permanente processen op jullie pc's. De afspraak is: bij elke werkstart actualiseren en bij elke betekenisvolle overdracht publiceren.

Later kan een handmatig gestart commando een contextpakket of bronnenlijst samenstellen. Dat krijgt een duidelijke datum/commit en is een afgeleide export. Het wordt pas toegevoegd als de handmatige werkwijze te veel tijd kost.

Projectservices worden tijdens afgesproken labs/demos bewust gestart en gestopt. Lokale tools blijven niet onnodig achter op de achtergrond. De cloud-opruimprocedure verwijdert uitsluitend eigen gemarkeerde testresources, na controle van de betrokken CloudFormation-stack/resources of het Terraform-verwijderplan, afhankelijk van de gekozen beheerder. De Academy-basisomgeving wordt niet als projectresource opgeruimd.

