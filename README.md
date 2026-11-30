# AWS Operations Monitor

**[Plan van aanpak](docs/plan-van-aanpak.md) · [Stappenplan](docs/stappenplan.md) · [Takenbord](https://github.com/users/r0754228/projects/1) · [Samenwerking](docs/werkwijze.md)**

Een zelfstandig DevOps-groepsproject voor drie studenten: een kleine AWS-testomgeving automatisch ontdekken, de relaties en geselecteerde meetgegevens bewaren en deze zichtbaar maken in Grafana.

Een technisch beheerder moet in één overzicht kunnen zien welke EC2-instance bij welk subnet, welke securitygroep en welke EBS-systeemschijf hoort, wat CPU/netwerkmetingen tonen en wanneer die gegevens voor het laatst succesvol zijn verzameld. Daarmee maken we automatisch verzamelen, datakwaliteit en herhaalbare uitrol concreet.

We bouwen een lokale Python/boto3-collector, ClickHouse en Grafana als drie Compose-services. Terraform is de voorgestelde primaire route voor de AWS-testinfrastructuur; Ansible configureert de lokale Linux-projecthost. De toepassing houdt herkenbare voorbeelddata en echte AWS-data uit elkaar. Een eigen kleine lees-API en S3-inventaris zijn uitbreidingen na een werkende eerste keten.

**Planfase — 30 november 2026.** Deze repository bevat het uitgewerkte projectvoorstel. De toepassing is nog niet gebouwd; AWS-Terraform, externe SDK-toegang en gegevensherstel zijn nog niet getest. Een afzonderlijke CloudFormation-netwerkproef is wél geslaagd, ook na een echte nieuwe labsessie in een ander Academy-account. Dat bewijs betreft een VPC, subnet en securitygroep. Zie de [actuele stand](docs/actuele-stand.md) voor wat is aangetoond en wat nog openstaat.

![Voorgestelde gegevensroute van tijdelijke AWS-bron naar lokale Python-collector, ClickHouse en Grafana](docs/afbeeldingen/architectuur.svg)

## Begin hier

- [Plan van aanpak](docs/plan-van-aanpak.md): doel, scope, taakverdeling, mijlpalen en oplevering.
- [Stappenplan](docs/stappenplan.md): zes stappen, telkens met doel, resultaat en eerstvolgende taak.
- [Repositorystructuur](docs/repositorystructuur.md): waar de documentatie staat en waar de latere code komt.
- [Werkwijze](docs/werkwijze.md): GitHub, OneDrive, reviews en het gebruik van AI-hulp.
- [Architectuur](docs/architectuur.md): componenten, gegevensafspraken en controleproeven.
- [Technische keuzes](docs/technische-keuzes.md): afweging van de gekozen tools en uitgestelde uitbreidingen.
- [Acceptatiecriteria](docs/acceptatiecriteria.md): wat we concreet aantonen en welk bewijs daarbij hoort.
- [Actuele stand](docs/actuele-stand.md): alleen de aantoonbare geïntegreerde toestand.
- [Besluiten](docs/besluiten.md): voorgestelde en later bevestigde keuzes.
- [Bronnen](docs/bronnen.md): opdrachtbronnen en technische documentatie.
- [Overdrachten](docs/overdrachten/README.md): korte taakoverdrachten voor mensen en hun hulpmiddelen.

## Kern en grenzen

| Eerste volledige versie | Na een werkende kern |
| --- | --- |
| Eén toegestane AWS-sandbox/regio; EC2, VPC, subnet, netwerkinterface, securitygroep en EBS-systeemschijf | Een kleine S3-testbucket als extra inventarisbron |
| Standaard CloudWatch CPU-, netwerk- en statuscheckmetingen | Eigen lokale read-only REST-API voor opgeslagen inventaris en verzamelstatus |
| Python, lokale ClickHouse-opslag en Grafana; reproduceerbare uitrol en gegevensbackup | Meer resourcetypen of een visuele topologie na een gerichte proef |
| Git-branches, PR's, review door een andere student en later één offline CI-pipeline | Kafka of bredere cloudintegratie alleen bij een aantoonbare behoefte |

De AWS-monitoringstage is de inhoudelijke inspiratie. SIOP/DX NetOps-integratie is afzonderlijk later stagewerk en geen afhankelijkheid van de schooloplevering. De tijdelijke sandbox bewaart niet als enige plek de toepassing of haar meetgeschiedenis.

## Team

| Student | Voorgestelde startverantwoordelijkheid | Eerste reviewer |
| --- | --- | --- |
| Projecteigenaar (r0754228) | AWS/Terraform, lokale host, Ansible en integratiecoördinatie | Bernard |
| Mahmut Gunal | Python-collector, normalisatie en gegevenscontract | r0754228 |
| Bernard Tesink | ClickHouse, Grafana en integratieproeven | Mahmut |

Deze verdeling is een bespreekbaar startvoorstel, geen inschatting van ieders vaardigheden. Iedereen maakt documentatie bij het eigen werk, kan bijdragen aan elk onderdeel en oefent het opnieuw uitrollen. Reviewers en coördinatie rouleren.

## Werkplekken

Repository: [r0754228/aws-operations-monitor](https://github.com/r0754228/aws-operations-monitor). De repository is openbaar zodat de docent het plan via de Canvas-link zonder GitHub-aanmelding kan lezen. Openbaar lezen geeft geen schrijfrechten: alleen uitgenodigde groepsleden krijgen bewerktoegang. Publicatie van de planinhoud, geaccepteerde uitnodigingen en gecontroleerde bewerktoegang worden afzonderlijk bijgehouden in de actuele stand.

Gedeelde documentmap: **OneDrive – Thomas More / DevOps Groep D 2.12**.

GitHub bewaart code, technische documentatie, besluiten, issues en reviews. OneDrive bewaart bronnen, overlegbijlagen, bewijs, het gezamenlijke Word-verslag, de presentatie en inleverversies. Een bestand krijgt één bewerkbare hoofdlocatie.

Een clone staat bij iedere student in een eigen ontwikkelmap buiten OneDrive. Iedere inhoudelijke wijziging gaat via een taakbranch en een PR; een andere student controleert het resultaat. De werkwijze beschrijft ook hoe iedere AI-assistent de actuele projectinformatie leest en een controleerbare taakoverdracht maakt.

De [tien starttaken](https://github.com/r0754228/aws-operations-monitor/issues) staan op het openbare [projectbord](https://github.com/users/r0754228/projects/1). Uitvoerders, reviewers en streefdata worden samen bevestigd; een open taak is nog geen uitgevoerd resultaat.

## Eerste opdracht

De screenshot van “Dropfolder plan GD2.1” noemt **30 november 2026 om 23:59** als inlevermoment. Het plan moet in GitHub staan. De screenshot vraagt groepsinschrijving, een repository met toegang voor alle groepsleden en een plan voor wat we bouwen en hoe we samenwerken.

De projecteigenaar heeft de Canvas-groepskeuze bevestigd. Het volledige plan wordt voor deze opdracht in GitHub geplaatst; uitnodigingen, bewerktoegang en de feitelijke inlevering worden pas als voltooid gemeld nadat ze zijn gecontroleerd. De bestaande OneDrive-mapnaam D 2.12 blijft behouden; uit de benaming van de Canvas-opdracht volgt geen automatische hernoeming.

