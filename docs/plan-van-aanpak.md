# Plan van aanpak AWS Operations Monitor

Versie 1.0, 30 november 2026. Plan voor Dropfolder plan GD2.1, met een uitgewerkte schoolscope, aanpak, voorgestelde taakverdeling en acceptatiecriteria. Technische keuzes worden bij de eerste integratie gevalideerd; dit plan presenteert geen al gerealiseerde monitoring-POC.

Dit document is het volledige plan in de gezamenlijke openbare repository. Uitnodigingen, gecontroleerde bewerktoegang en Canvas-inlevering worden afzonderlijk bevestigd wanneer ze werkelijk zijn uitgevoerd. De projecteigenaar heeft de Canvas-groepskeuze bevestigd.

## Doel en waarde

Wij bouwen een proof of concept waarmee een beheerder een kleine AWS-testomgeving kan ontdekken en volgen zonder per resource een handmatig monitoringoverzicht te onderhouden. Het systeem maakt zichtbaar welke resources bestaan, hoe ze samenhangen, welke geselecteerde performance- en healthsignalen beschikbaar zijn en hoe actueel die gegevens zijn.

De aanleiding is de stageopdracht “Research and Development of Amazon Web Services Monitoring Integration for SIOP / DX NetOps”. Het schoolproject krijgt een eigen afgebakend eindresultaat: een lokale, reproduceerbare monitoringtoepassing die de tijdelijke AWS-sandbox als echte gegevensbron kan gebruiken. Toegang tot SIOP / DX NetOps is geen schoolafhankelijkheid. De stage kan later afzonderlijk verderbouwen op het gegevensmodel en de opgedane ervaring.

De Cloud Operations Sandbox is op 30 november onderzocht in us-east-1; het live startpaneel toonde 120 minuten. Een CloudFormation-bestand kon een VPC, subnet en securitygroep aanmaken, verwijderen en opnieuw aanmaken. Na End Lab en een nieuwe Start Lab in een ander Academy-account bereikte hetzelfde opnieuw lokaal gelezen bouwplan opnieuw CREATE_COMPLETE. De beschreven netwerk- en DNS-instellingen zijn teruggelezen en gecontroleerd; ook de derde teststack is verwijderd. Dit bewijst de herbouw van het afgebakende netwerk over een echte sessiewissel. De projectapplicatie, gegevensherstel en EC2/CloudWatch-leesroute zijn nog niet getest.

Onze belangrijkste gebruiker is een technisch beheerder die bijvoorbeeld wil weten: welke EC2-instance hoort bij welk subnet, welke securitygroep en welke EBS-systeemschijf, wat tonen CPU/netwerkmetingen en wanneer zijn die gegevens voor het laatst succesvol verzameld? De waarde ligt in één controleerbare gegevensroute met zichtbare relaties en actualiteit, in plaats van losse handmatige lijstjes en screenshots per dienst.

Het project levert onderwijskundige en technische waarde: reproduceerbare infrastructuur, automatische discovery, API-integratie, opslag, monitoring, versiebeheer en aantoonbare samenwerking. We beloven geen commercieel product of volledige productie-integratie.

## Resultaat van de eerste volledige versie

De beoogde schooltoepassing draait lokaal als Python-collector, ClickHouse en Grafana. Een andere student moet de volledige lokale keten met gemarkeerde voorbeelddata kunnen starten, controleren en demonstreren zonder een actieve AWS-sessie. Voorbeelddata blijven zichtbaar onderscheiden van live AWS-data. Tijdens een beschikbare labsessie moet dezelfde toepassing echte AWS-data verzamelen; na het stoppen van de sandbox moet de bewaarde lokale geschiedenis bruikbaar blijven en het uitblijven van nieuwe gegevens zichtbaar worden. Dit zijn te realiseren eigenschappen, geen resultaten van de netwerkproef.

Voor de live AWS-proef opent de beheerder Grafana en ziet:

1. Een inventaris van de afgebakende AWS-resources.
2. Relaties tussen account, regio, VPC, subnet, EC2, netwerkinterface, securitygroep en EBS-systeemschijf.
3. Geselecteerde EC2-metingen: CPUUtilization, NetworkIn en NetworkOut.
4. Instance-state en EC2-statuschecks als healthsignalen.
5. Relevante netwerk/securitycontext, zoals gekoppelde securitygroepen en publieke/private adressen.
6. Laatste succesvolle verzameling, gedeeltelijke/falende runs en zichtbare veroudering van gegevens.
7. Een nieuw ontdekte, correct gemarkeerde testinstance zonder handmatige wijziging van het dashboard.

Een reproduceerbare JSON-export beschrijft de gegevens voor overdracht en latere verwerking. Een eventuele SIOP/DX NetOps-adapter is afzonderlijk stagewerk en geen voorwaarde om het schoolproject af te ronden. Zonder toegang en productdocumentatie claimen we geen geteste productkoppeling.

## Afbakening

| Onderdeel | Eerste versie | Uitbreiding na een werkende kern |
| --- | --- | --- |
| AWS-bereik | Tijdelijke Cloud Operations Sandbox; voor de proef us-east-1, beperkte projectscope | Andere toegestane accounts/regio's en Organizations |
| Resources | Eén kleine EC2-testinstance met EBS-systeemschijf, VPC, subnet, netwerkinterface en securitygroep; later een tweede tijdelijke instance voor discovery | Kleine S3-bucket voor extra inventaris na rechtencontrole; andere categorieën pas bij concrete behoefte |
| Discovery | Selectie via projectscope/tags waar ondersteund, plus noodzakelijke relatieobjecten | Brede accountinventaris |
| Performance | CPU en netwerkmetingen uit CloudWatch | Geheugen/filesystem via aanvullende meetroute |
| Health | EC2-state/statuschecks en eigen verzamelstatus | AWS Health API en servicebrede incidenten |
| Opslag | Eén kleine lokale ClickHouse-installatie met gegevensback-up buiten de sandbox | Schaalvergroting en verdere analytische optimalisatie |
| Weergave | Grafana-tabellen, tijdreeksen en eenvoudige statusweergave | Visueel getekende topologie na technische proef |
| Integratie | Gedocumenteerd JSON-contract en export; schooldemo werkt zelfstandig | Afzonderlijk stagevervolg met SIOP/DX NetOps-toegang |
| Eigen API | AWS-API's worden via Python gebruikt; geen eigen API-server nodig voor de eerste keten | Kleine lokale read-only REST-API voor opgeslagen inventaris en verzamelstatus |
| Distributie | Collector schrijft rechtstreeks naar opslag | Kafka wanneer ontkoppeling/replay een aantoonbaar probleem oplost |
| Verkeer | Geen flowtelemetrie vereist | VPC Flow Logs als expliciete uitbreiding |

Een relatietabel is wel onderdeel van de kern; een mooie interactieve topologiekaart is dat nog niet. We gebruiken bestaande API's en dashboards, en bouwen geen omvangrijke eigen website.

De EC2-instance kan voor dit meetdoel privé blijven. De lokale collector gebruikt de AWS-API's via HTTPS; hij hoeft niet via SSH op de instance aan te melden. Een Internet Gateway, NAT Gateway, publiek IPv4-adres, load balancer of VPN is daarom geen afhankelijkheid van deze eerste meetopstelling. Een latere toepassing die zelf downloads nodig heeft vraagt een aparte netwerkkeuze. Instance-type, AMI, capaciteit en rechten worden eerst gecontroleerd; t3.micro is hoogstens een te toetsen voorstel.

## Technische aanpak

AWS EC2/VPC-API's, EBS-eigenschappen en CloudWatch worden gelezen met een kleine Python-collector op basis van boto3. De collector controleert account/regio, haalt gegevens op, normaliseert identifiers en relaties, schrijft batches naar ClickHouse en kan dezelfde gegevens volgens een versieerbaar JSON-contract exporteren. De code wordt verdeeld in ophalen, normaliseren, opslaan en exporteren, zodat fouten en tests gericht te begrijpen zijn.

Grafana bevraagt ClickHouse via de officiële datasourceplugin. De eerste versie bestaat uit drie lokale Compose-services: collector, ClickHouse en Grafana. De datasource, SQL en dashboards worden als bestanden bewaard en tijdens uitrol geconfigureerd. De collector ondersteunt een herkenbare voorbeeldroute en een afzonderlijk te testen echte AWS-route; een voorbeeldrun wordt nooit als live verzameling aangeduid.

Terraform is de voorgestelde primaire projectroute voor de toegestane AWS-testinfrastructuur. Het sluit aan op de behandelde leerstof, maar uitrol met de AWS-provider in deze sandbox is nog niet getest en krijgt eerst een beperkte proef. CloudFormation is het reeds geteste alternatief; het bestaande netwerkbestand blijft bewijs van de herstelwerkwijze. Als een beargumenteerde overstap nodig blijkt, leggen we dat vast. Beide tools beheren niet dezelfde resources tegelijk. Ansible heeft een andere taak: de lokale Linux-projecthost en de Compose-uitrol configureren.

De voorgestelde projecthost is een blijvende lokale Linux-omgeving, buiten de tijdelijke AWS-sandbox. De geschikte bestaande of aparte omgeving wordt eerst gecontroleerd op capaciteit en afhankelijkheden; bestaande cursuslabs worden niet vervangen. AWS levert testresources en live brongegevens tijdens een labsessie, niet de enige bewaarplaats van de schoolapplicatie of haar meetgeschiedenis.

## Waarom deze onderdelen

| Middel | Functie | Verband met het vak/de stage |
| --- | --- | --- |
| Git/GitHub | Code, reviews, issues, plan en besluiten | Bekende basis voor versiebeheer en teamwerk |
| Terraform | Voorgestelde primaire AWS-projectroute voor herhaalbaar maken, vergelijken en opruimen | Toepassing van behandelde IaC; AWS-providerroute nog te testen. CloudFormation is getest alternatief, geen tweede parallelle beheerder |
| Ansible | Host voorbereiden en deployment uitvoeren | Verderbouwen op inventory, playbooks, packages en configuratie |
| Docker Compose | Drie services als één toepassing uitrollen | Voortbouwen op de container-/Compose-oefeningen |
| Python/boto3 | AWS-API's ophalen en gegevens normaliseren | Sluit direct aan bij de stage; gewone Python-code is testbaar |
| ClickHouse | Inventaris, relaties en meetgeschiedenis bevraagbaar opslaan | Nieuwe maar afgebakende stagegerichte bouwsteen |
| Grafana | Gegevens en versheid begrijpelijk tonen | Past bij de monitoringmodule en de stage |
| GitHub Actions | Na de eerste werkende keten één kleine pipeline met offline code-/configuratiecontroles | CI toepassen zonder extra Jenkins-server of automatische cloudbeheertoegang |

ClickHouse is de belangrijkste nieuwe bouwsteen. We starten daarom met een korte technische proef, voordat we uitgebreide discovery schrijven. Eén tabelbatch en één Grafana-paneel moeten vroeg aantonen dat de combinatie bruikbaar is.

## Python- en API-werk

De eerste AWS-route gebruikt de bestaande tijdelijke Academy-aanmelding; nieuwe IAM-rollen of blijvende toegangssleutels zijn geen aanname. Een verzamelronde controleert de verwachte regio en actuele accountidentiteit. Boto3 leest instances en de relevante netwerkobjecten; de EBS-rootvolume-ID en de koppeling aan de instance horen bij de inventaris. Dit is geen meting van vrije filesystemruimte binnen Linux.

CloudWatch levert de gekozen CPU-/netwerkmetingen en EC2-statuschecks. De collector legt metricnaam, dimensies, meetperiode, statistiek en meettijd vast. Standaard CPU/netwerkmetingen hebben perioden van vijf minuten; statuscheckmetingen perioden van één minuut. Een snellere dashboardverversing maakt die AWS-metingen niet sneller. Netwerkverkeer op een kale privéinstance kan echt nul zijn; een ontbrekend datapunt wordt niet als nul verzonnen.

We verwerken paginering, ontbrekende optionele velden, niet-running instances, geweigerde toegang, verlopen sessies en gedeeltelijk mislukte runs. Alleen een complete inventaris vervangt de vorige complete stand. Een fout krijgt een zichtbare status, geen stilzwijgend gezond resultaat.

Na de eerste werkende keten kan een kleine eigen Python REST-API worden toegevoegd. Het voorstel is beperkt tot `GET /inventory` voor opgeslagen genormaliseerde resources/relaties en `GET /status` voor bron, account/regio, laatste succesvolle verzameling en gegevensouderdom. FastAPI is daarvoor een mogelijke keuze, geen al geïnstalleerde afhankelijkheid. De API is alleen lezen, lokaal of afgeschermd voor de demonstratie en geeft geen credentials terug. AWS API Gateway, Lambda, gebruikersregistratie en een eigen frontend zijn niet nodig voor deze uitbreiding.

Een kleine S3-testbucket is een andere mogelijke uitbreiding: automatisch bucketinventaris en eigenschappen ophalen zodra de kern werkt en de API-rechten zijn gecontroleerd. De bucket is geen gegarandeerd blijvende back-upbestemming buiten de sandbox.

Prometheus met inventaris-JSON is een eenvoudiger alternatief voor een project dat vooral om tijdreeksen en hostmetrics draait. We kiezen hier voorlopig ClickHouse omdat het combineren van inventaris, relaties en historie dichter bij de stage ligt. We voegen geen tweede database of Prometheusdienst toe zonder afzonderlijke meetbehoefte.

Jenkins, n8n, Portainer, Kubernetes en een AI-chatbot zijn geen verplichte kernonderdelen. Een extra product moet aantoonbaar iets oplossen. Kafka en flowtelemetrie blijven uitbreidingen. De stagebron beschrijft de genoemde producten en diensten niet allemaal als verplicht volledig te realiseren onderdelen van deze schoolversie.

## Automatische controles

Na de eerste werkende keten richten we één kleine GitHub Actions-pipeline in. Die controleert Python-syntaxis en betekenisvolle unit tests met voorbeelddata, en valideert de gekozen infrastructuur-/configuratiebestanden zonder AWS-resources te starten. Benodigde tools/providers krijgen een vastgelegde versie; een eerste download of initialisatie is iets anders dan een live AWS-test. Er komt geen tweede parallelle Jenkins-pipeline zonder een bewust gewijzigd teambesluit.

Een groene controle is pas bewijs nadat de pipeline werkelijk is uitgevoerd. PR-beschrijvingen noemen wat lokaal is getest, wat automatisch is gecontroleerd en welke live proef nog ontbreekt. Deze planpublicatie bevat nog geen applicatiecode of geslaagde CI-run.

## Samenwerking en taakverdeling

We gebruiken korte taakbranches en pull requests naar main. Iedere taak heeft een uitvoerder, een andere student als reviewer, een controleerbaar resultaat en eventueel een afhankelijkheid.

| Trekker | Eerste werkpakket | Eerste reviewer |
| --- | --- | --- |
| Projecteigenaar (r0754228) | AWS-scope/rechten, Terraform-proef en infrastructuur, lokale projecthost en Ansible-uitrol | Bernard |
| Mahmut Gunal | Collector, pagination, normalisatie, relaties, exportcontract en codecontroles | r0754228 |
| Bernard Tesink | ClickHouse-schema, Grafana-provisioning, dashboards en integratiebewijzen | Mahmut |

We bouwen eerst samen één dunne volledige keten: voorbeeldresource -> normalisatie -> opslag -> Grafana. Daarna kunnen de drie werkpakketten parallel verder op basis van hetzelfde gegevenscontract.

De trekkers bewaken hun onderdeel, maar bezitten het niet exclusief. Iedereen schrijft de eigen uitleg, controleert werk van anderen en demonstreert ten minste één keer een onderdeel buiten het eigen startpakket. Bij complexe integratie gebruiken we pair programming: één student voert uit, een tweede denkt en controleert mee; daarna wisselen de rollen.

Kanban-kolommen: Backlog, Klaar om te starten, Bezig, Review, Klaar. Per student is bij voorkeur één ontwikkeltaak tegelijk actief. Een afhankelijkheidsprobleem krijgt een issue of comment, niet alleen een melding in een privéchat.

## Mijlpalen

![Zes voorgenomen projectstappen, van plan en team tot demonstratie en overdracht, met doel en zichtbaar resultaat](afbeeldingen/projectfasen.svg)

Het [stappenplan](stappenplan.md) geeft de korte leesroute bij dit schema. De lokale prototypeketen met voorbeelddata en een vroege AWS-uitleesproef bereiden samen de eerste volledige live keten voor. De mijlpalen hieronder onderscheiden die lokale proef van de latere complete AWS-integratie.

| Mijlpaal | Resultaat | Bewijs / voorwaarde voor verdergaan |
| --- | --- | --- |
| M0 — plan en toegang | Gekozen Canvas-groep vastleggen; repository en volledig plan publiceren; teamtoegang en eerste issues inrichten | Groepskeuze door projecteigenaar bevestigd; GitHub-link, geaccepteerde uitnodigingen en inlevering afzonderlijk controleren |
| M1 — eerste lokale integratie | Drie lokale Compose-services, klein schema, één fixturebatch en één Grafana-paneel | Andere student kan de volledige keten zonder AWS-sessie herhalen; voorbeeldbron is zichtbaar |
| M2 — echte gegevensketen | Externe AWS-query testen; discovery, relaties, geselecteerde metrics en health voor de beperkte AWS-scope | Vergelijking met AWS-bronuitvoer en timestamps; tijdelijke toegang en beperkingen vastgelegd |
| M3 — reproduceerbaarheid | Getoetste Terraform-route of gemotiveerd alternatief; Ansible, lokale provisioning en automatische opname nieuwe resource | Tweede student rolt vanuit Git uit; lokale gegevensbackup terugzetten en herbouw van de projectomgeving na een nieuwe labsessie aantonen |
| M4 — kwaliteit en afronding | Eén offline CI-pipeline, foutproeven, documentatie, exportcontract en geoefende demo | Bewijs per acceptatiepunt, reproduceerbare controles, presentatie en gezamenlijke uitleg |

Alleen M0 heeft nu een bevestigde datum: **30 november 2026, 23:59 Belgische tijd**, volgens de screenshot. De overige mijlpalen krijgen concrete data na controle van de finale evaluatiedatum en jullie beschikbaarheid. “Januari of juni” in de kickoff is geen precieze kalenderdeadline.

Bij M1 kiezen en documenteren we ook de verzamelfrequentie, het maximale aantal verzamelrondes waarin een nieuwe resource zichtbaar moet worden en de grens voor verouderde gegevens. Voor CloudWatch geldt een afzonderlijke verwachte meetvertraging.

## Werken binnen een labsessie

We plannen de tijdelijke AWS-proeven binnen de live getoonde twee uur. De lokale toepassing en het bouwplan staan vóór Start Lab klaar; we besteden de sessie niet eerst aan lange lokale installatie. Een werkindeling is: eerst account/regio en actuele aanmelding controleren, daarna de toegestane testomgeving uitrollen, live inventaris en metingen verzamelen, vergelijken en bewijs bewaren, en ruim voor het einde uitsluitend de eigen resources opruimen en End Lab bevestigen. De exacte tijdvakken worden op basis van de eerste projectproef bijgesteld; CloudWatch krijgt tijd om meetpunten te leveren.

Code en configuratie blijven in Git; consistente lokale gegevensbackups en geselecteerd bewijs worden buiten de sandbox bewaard. Een volgende sessie kan een ander account en nieuwe resource-ID's hebben. De toepassing ontdekt die opnieuw en toont eerdere gegevens alleen met hun oorspronkelijke bron en tijdstempel.

Als M1 niet lukt, stoppen we uitbreidingen en lossen we de kleinste blokkade op. We veranderen niet stilzwijgend de stack of de scope. Een noodzakelijke vereenvoudiging wordt kort onderzocht, met het team besloten en in Git vastgelegd.

## Eerste voorgestelde taken

Deze lijst licht het werk toe. De [GitHub-issues](https://github.com/r0754228/aws-operations-monitor/issues) en het [projectbord](https://github.com/users/r0754228/projects/1) vormen de actuele takenlijst.

| Taak | Resultaat | Trekker / reviewer |
| --- | --- | --- |
| Werkplek en groepsinschrijving | Bevestigde Canvas-groepskeuze vastleggen; volledig plan publiceren en teamtoegang controleren | Projecteigenaar / Bernard |
| AWS-verkenning afronden | Bewezen netwerkrechten aanvullen met EC2/CloudWatch, externe leesroute en lab-/budgetgrenzen | r0754228 / Mahmut |
| Gegevenscontract | Resource-ID's, scope, relaties, tijdstempels en bronafspraken | Mahmut / Bernard |
| ClickHouse/Grafana-proef | Eén batch opslaan en één paneel opbouwen uit Git-configuratie | Bernard / Mahmut |
| Eerste integratie | De volledige kleine keten samen werkend | Alle drie |
| Terraform-projectroute testen | Beperkte AWS-providerproef met eigen gemarkeerde resources; CloudFormation alleen als gemotiveerd alternatief | Projecteigenaar / Bernard |
| AWS-discovery | Afgebakende resources en relaties met pagination ophalen | Mahmut / r0754228 |
| Opslag en historie | Complete/partial/failed runs, idempotente metricinname | Mahmut + Bernard / r0754228 |
| Dashboards en versheid | Inventaris, metrics, health en laatste succesvolle run | Bernard / Mahmut |
| Ansible en CI | Lokale hostconfiguratie en uitrol; na de eerste werkende keten één offline controlepipeline | Projecteigenaar / Bernard |
| Acceptatie en demo | Nieuwe resource vanzelf zichtbaar; fout- en heruitrolproef | Bernard / Mahmut |
| Documentatie/presentatie | Uitleg code, keuzes, rollen, leerpunten en AI-bijdrage | Ieder voor eigen deel; gezamenlijke review |

## Definitie van klaar

Dit zijn onze voorgestelde acceptatiecriteria, geen verzonnen docentpuntenverdeling.

- Een echte AWS-resource en de relevante relaties kloppen met de brongegevens.
- De collector ondersteunt de benodigde paginering en behandelt optionele velden zonder crash.
- Een gedeeltelijk mislukte inventarisatie laat vorige complete gegevens beschikbaar en toont de fout.
- Een nieuwe correct gemarkeerde EC2-instance wordt zonder handmatige resourceconfiguratie zichtbaar binnen het bij M1 afgesproken aantal verzamelrondes.
- Herhaalde inname telt dezelfde AWS-meting niet dubbel.
- De gebruiker ziet bron, scope, meettijd/ophaaltijd en veroudering.
- Het stoppen/herstellen van de collector wordt zichtbaar als verlies/herstel van actualiteit volgens de bij M1 vastgelegde stale-grens.
- De configuratie en dashboards kunnen vanuit Git opnieuw uitgerold worden.
- De lokale keten is met gemarkeerde voorbeelddata volledig te demonstreren zonder actieve AWS-sessie; live AWS-proeven hebben afzonderlijk bewijs.
- Een consistente back-up van de lokale projectgegevens is buiten de sandbox bewaard en in een afgesproken lege testopstelling teruggezet.
- Een tweede student kan de omgeving opbouwen en de keten uitleggen.
- Een andere student heeft de wijziging en het bewijs gereviewd.
- Documentatie vermeldt relevante beperkingen en gebruikte AI-hulp.

Voor een eventuele eigen REST-API gelden extra criteria: de endpoints tonen dezelfde complete run als database/dashboard, vermelden bron en actualiteit, geven geen credentials terug en wijzigen geen AWS-resource. Deze uitbreiding is geen voorwaarde om de eerste lokale keten te laten werken.

## Risico's en keuzes

De geteste omgeving is Cloud Operations Sandbox in us-east-1 met een live getoonde sessieduur van 120 minuten. De uitgevoerde proef bewijst rechten voor die specifieke CloudFormation-netwerkhandelingen, niet voor iedere AWS-actie. Het persoonlijke AWS-account is buiten de proef gebleven. EC2, CloudWatch en Python/boto3-toegang vanuit de lokale projecthost moeten nog worden gecontroleerd. De cursus beschrijft IAM als alleen-lezen; nieuwe rollen of profielen zijn geen ontwerpaanname. We gebruiken uitsluitend de toegestane labtoegang en afgesproken testresources.

De eerste twee netwerkproeven vonden binnen één actieve sessie plaats. Een derde proef met hetzelfde lokale bestand bereikte ook na echte sessiebeëindiging en nieuwe Start Lab in een ander account CREATE_COMPLETE. Gelijke configuratie betekent geen gelijke resource-ID; een vaste beschikbaarheidszone moet expliciet in het bouwplan staan. Deze proef bouwt een klein netwerk opnieuw op en bewaart geen draaiende servers, meetgeschiedenis of applicatiebestanden. Daarom bewaren we bouwplan, software/configuratie en applicatiegegevens als drie afzonderlijke onderdelen buiten de sandbox. Een template, Terraform-state of AWS-inventaris vervangt geen gegevensbackup.

Alle drie de eigen netwerkproefstacks zijn verwijderd. Voor beide gestarte labsessies is End Lab bevestigd en de timer bereikte nul. De afronding van de automatische Academy-achtergrondopruiming is niet afzonderlijk onderzocht. Dit geeft geen bewijs van EC2-, CloudWatch- of SDK-werking in de nog te bouwen toepassing.

CloudWatch-metingen komen niet noodzakelijk onmiddellijk binnen. De demo houdt rekening met de beschikbare meetfrequentie en AWS-vertraging. Ontbrekende gegevens worden niet als nul of gezond gepresenteerd.

Geheugen en filesystemgebruik zijn geen beloofde standaard EC2-metingen. AWS Health en andere brede AWS-diensten kunnen aanvullende rechten/abonnementen vereisen. Ze blokkeren de eerste versie niet.

SIOP/DX NetOps-toegang ontbreekt en is geen afhankelijkheid van de schooldemo. Het exportcontract blijft bruikbaar als zelfstandige oplevering. De werkelijke productintegratie wordt pas in een afzonderlijk stagevervolg ontworpen en getest met de juiste toegang. De schoolafbakening wordt met de docent afgestemd.

De repository wordt op verzoek openbaar zodat de docent het plan zonder aanmelding kan lezen. Alleen uitgenodigde groepsleden krijgen schrijfrechten. Menselijke kruisreview is de werkafspraak; ingestelde branchregels worden na inrichting gecontroleerd. Bedrijfs-/stagebijlagen, echte AWS-identificaties, aanmeldgegevens en ongefilterde uitvoer komen niet in de publieke repository. We gebruiken algemene documentatie en geanonimiseerde voorbeelden.

## Uitrol, demo en oplevering

De demo toont vanuit een afgesproken beginstand de opnieuw uitgerolde lokale toepassing en de volledige gegevensroute. De vaste lokale demonstratie gebruikt gemarkeerde voorbeelddata. Tijdens een beschikbare AWS-labsessie toont een afzonderlijke proef echte inventaris/relaties, metrics/health en automatische opname van een nieuwe testresource. De toepassing laat bij een gesloten sandbox de laatste succesvolle verzameling en veroudering zien. Iedere student licht een deel toe en kan de hele route beschrijven; een fixture wordt niet gebruikt om een ontbrekende live proef als geslaagd af te vinken.

We maken onderscheid tussen opnieuw uitrollen van de toepassing en vernietigen van opslag. Bij een schone reconstructie gebruiken we een afzonderlijke testopstelling; bewaarde meetgeschiedenis wordt niet onbedoeld verwijderd.

Opleveringen: Git-repository met code en plan; technische documentatie en dataflow; tests en geselecteerd bewijs; Grafana-dashboards; IaC/deploymentbestanden; gegevensbackup met geteste herstelprocedure; JSON-exportcontract; presentatie en leerpunten. De volledige Simac-stageopdracht is een mogelijk later afzonderlijk vervolg, geen behaalde eindclaim of schoolafhankelijkheid van deze POC.

Voor de eerste dropfolder publiceren we dit volledige plan met de werkwijze en architectuur in GitHub en gebruiken we de repository-/planlink in het gevraagde Canvas-formaat. Dat formaat is in de screenshot niet zichtbaar en wordt vóór inlevering gecontroleerd. De groepskeuze is door de projecteigenaar bevestigd; repositorypublicatie, geaccepteerde uitnodigingen, bewerktoegang en feitelijke inlevering hebben elk hun eigen controle. Een gepubliceerd plan is nog geen ingeleverde Canvas-opdracht of werkende toepassing.

