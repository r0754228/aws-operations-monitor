# Architectuur van AWS Operations Monitor

Ontwerp voor de eerste schoolversie, 30 november 2026. De toepassing is nog niet gebouwd. De afzonderlijke CloudFormation-netwerkproef bewijst een klein deel van de infrastructuurherbouw; zij bewijst geen werkende collector, Terraform-uitrol of gegevensherstel.

Dit document beschrijft de gegevensroute. De [technische keuzes](technische-keuzes.md) leggen de afwegingen vast; de [acceptatiecriteria](acceptatiecriteria.md) beschrijven het benodigde bewijs.

## De gegevensroute

~~~mermaid
flowchart LR
  A[AWS EC2 en VPC API's] --> C
  B[AWS CloudWatch] --> C
  subgraph L[Blijvende lokale Linux-projecthost]
    P[Herkenbare voorbeelddata] --> C[Python collector met boto3]
    C --> D[Normalisatie]
    D --> E[ClickHouse]
    E --> F[Grafana]
    E --> G[JSON export]
  end
  G -. later stagewerk .-> H[SIOP of DX NetOps adapter]
~~~

De AWS-bron bestaat tijdens een actieve Academy-labsessie. De lokale collector, ClickHouse en Grafana draaien als drie Docker Compose-services. Hun configuratie en blijvende lokale gegevens zijn gescheiden van de tijdelijke AWS-testresources.

Terraform is de aanbevolen primaire route voor de projectinfrastructuur en sluit aan op de leerstof. De AWS-provideruitrol moet nog worden getest. CloudFormation is het bewezen alternatief voor een klein netwerk. Het team gebruikt voor dezelfde resources één beheerder. Ansible configureert de lokale Linux-host en past de gedeelde Compose-configuratie toe.

De genormaliseerde JSON-export is een zelfstandige schooloplevering. Zij is nog geen geteste SIOP/DX NetOps-koppeling. Een productadapter vraagt tijdens de stage afzonderlijk onderzoek naar interfaces, betekenis van velden en toegang.

## De minimale AWS-omgeving

| Onderdeel | Rol in de eerste versie |
| --- | --- |
| EC2 | Eén kleine toegestane Amazon Linux-testinstance; later tijdelijk een tweede voor de discoveryproef |
| VPC | Eén VPC, subnet en securitygroep met herkenbare projecttags |
| EBS | De kleine EC2-systeemschijf; volume en instancekoppeling zijn inventariseerbaar |
| CloudWatch | Native EC2 CPU-, netwerk- en statuscheckmetingen |
| Tijdelijke labaanmelding | De bestaande Academy-labrol gebruiken; geen nieuwe IAM-rollen of blijvende sleutels veronderstellen |

Type, AMI, regio, quotum en rechten worden vóór uitvoering gecontroleerd. De eerdere EC2-oefeningen uit het Cloud-vak bewijzen niet automatisch deze mogelijkheden in de huidige Sandbox.

Voor native EC2-metingen mag de meetinstance privé blijven. De lokale collector vraagt AWS-API's over HTTPS op en heeft geen SSH-verbinding met de instance nodig. Internet Gateway, NAT Gateway en publiek IPv4 zijn geen afhankelijkheden van deze meetopstelling. Er is geen internetdownload via cloud-init nodig. Een later script dat pakketten downloadt of een publiek bereikbare applicatie vraagt een afzonderlijk netwerkontwerp.

De EC2-rootdisk is tijdelijke opslag; hij bewaart de lokale ClickHouse-geschiedenis niet. Een eigen S3-bucket voor aanvullende inventaris is een eerste mogelijke uitbreiding. De templatebucket die CloudFormation bij console-upload gebruikt, is geen blijvende back-upbestemming.

## Ophalen en normaliseren

De Python-code krijgt afzonderlijke onderdelen voor contextcontrole, ophalen, normaliseren, opslaan en exporteren. Daarmee kunnen dataverwerking en foutgedrag ook zonder actieve AWS-sessie worden getest.

De voorgestelde bronaanvragen zijn:

- EC2: DescribeInstances, DescribeVpcs, DescribeSubnets, DescribeSecurityGroups, DescribeNetworkInterfaces en DescribeInstanceStatus.
- EBS: DescribeVolumes wanneer volume-eigenschappen worden meegenomen.
- CloudWatch: GetMetricData voor bekende metricnamen, dimensies en tijdvakken. ListMetrics is niet automatisch een noodzakelijke extra afhankelijkheid.

De collector verwerkt pagination en ontbrekende optionele velden. Niet alle API's ondersteunen dezelfde tagfilters; noodzakelijke relatieobjecten worden aanvullend opgehaald. Account, regio en resource-ID bepalen de identiteit. Een naam of IP-adres alleen is daarvoor onvoldoende.

Alleen de afgesproken projectscope wordt als inventaris gepubliceerd. De collector leest netwerk- en securitycontext; hij wijzigt geen securitygroepen of firewallregels.

## Metingen en hun betekenis

| Gegeven | Beoogde bron en verwerking |
| --- | --- |
| CPUUtilization | CloudWatch, Average over perioden van 300 seconden |
| NetworkIn en NetworkOut | CloudWatch, Sum in bytes over perioden van 300 seconden |
| EC2-statuschecks | CloudWatch-statuscheckmetingen met perioden van 60 seconden |
| Instance-state | EC2-API; bijvoorbeeld running of stopped, met aparte behandeling van niet-toepasselijke statuschecks |

Dit gebruikt standaardmonitoring. Vaker verversen in Grafana maakt de onderliggende AWS-metingen niet sneller. Ontbrekende of vertraagde meetpunten worden niet vervangen door een verzonnen nulwaarde. Op een kale privéinstance kan echt weinig of geen netwerkverkeer voorkomen.

Vrij RAM en vrije filesystemruimte zijn geen beloofde standaard EC2-metingen. EBS-volumeomvang is iets anders dan vrije ruimte in het besturingssysteem. Een aanvullende agent of andere meetroute is hiervoor later nodig.

## Gegevensmodel

| Tabel | Minimale velden |
| --- | --- |
| resources | run_id, account_id, region, resource_type, resource_id, name, state, relevante netwerkkenmerken |
| relations | run_id, source_key, relation_type, target_key |
| metrics | run_id, resource_key, metric_name, dimensions_key, measured_at, value, unit, period, statistic, collected_at |
| collection_runs | run_id, schema_version, source, scope, lab_context, started_at, finished_at, status, aantallen, foutcategorie |

Een resource_key combineert account, regio, type en resource-ID. De lab_context is een niet-geheime aanduiding van de verzamelsessie; hij bevat geen toegangstoken. Scope beschrijft het bronaccount, de regio en de projectselectie.

Source is aws of fixture. Metrics zijn via run_id aan bron en scope gekoppeld. De dashboardquery's scheiden echte en voorbeeldgegevens en laten bewust een historische sessie kiezen. Opgeslagen gegevens opnieuw lezen maakt ze niet actueel.

Tijdstempels worden in UTC opgeslagen; Grafana kan Belgische tijd tonen. Meettijd bij AWS en ophaaltijd blijven apart. Dimensions_key legt AWS-dimensies in een vaste volgorde vast. De identiteit van een meting bevat resource, metricnaam, dimensies, meettijd, periode en statistiek, zodat herhaalde inname niet dubbel telt.

De JSON-export bevat schema_version, bron, scope, labcontext, tijdstempels, runstatus, resources en relaties. Het eerste contract legt ook de geselecteerde metricvelden vast. Het exporteert geen credentials.

## Complete inventaris en historie

De eerste opzet gebruikt append-only batches. Een inventarisrun krijgt pas status complete nadat de bijbehorende resource- en relatierijen zijn opgeslagen. Het actuele inventarisoverzicht gebruikt de laatste complete run van dezelfde bron, scope en gekozen labcontext.

Een nieuwe partial of failed run wordt als probleem getoond. Hij mag eerdere geldige inventaris niet automatisch leegmaken of resources als verwijderd voorstellen. Inventarisvolledigheid en beschikbaarheid van CloudWatch-meetpunten blijven verschillende zaken: een complete inventaris kan nog geen verse meting hebben.

Retentie wordt vroeg gekozen op basis van testvolume en lokale capaciteit. Een cluster en complexe databaseoptimalisatie vallen buiten de eerste versie. De gekozen opslag- en querylogica moet met echte herhaalde inname aantonen dat metrics niet dubbel tellen; een database-engine alleen garandeert dat niet.

## Dashboards en de eigen keten

Grafana bevraagt ClickHouse via de officiële datasourceplugin en een afzonderlijke leesidentiteit. SQL, datasource en dashboards staan in Git en worden bij deployment geconfigureerd.

De eerste panelen tonen inventaris per type, een relatietabel, CPU/netwerk, instance-state/statuschecks en de laatste succesvolle verzameling. Bron, scope, labcontext en gegevensouderdom blijven zichtbaar. Een visuele topologiekaart is een uitbreiding na een proef met het benodigde nodes-/edges-formaat.

AWS-monitoring gaat over gevonden resources. Ketenmonitoring gaat over ophalen, verwerken, opslaan en actualiteit. Een draaiende collector bewijst geen geslaagde AWS-aanvraag.

Tijdens de eerste integratie kiezen en documenteren we verzamelfrequentie, ontdektermijn en stale-grens. CloudWatch-meetvertraging krijgt een afzonderlijke verwachting. Bij verlopen credentials, ontbrekende meetpunten of queryfouten mag geen groene gezondheidsstatus ontstaan.

Als ClickHouse of Grafana uitvalt, kan deze stack niet onafhankelijk blijven waarschuwen. De POC legt daarom ook een externe controle van de lokale projecthost vast. Volledige onafhankelijke hostmonitoring is een uitbreiding.

## Heropbouwen en bewaren

Ansible bereidt de lokale host, mappen en configuratie voor en start Compose. Versies van images, plugin, Python en Ansible-modules worden bij de eerste proef op onderlinge werking getest en vastgezet. Historische cursusversies worden niet automatisch geschikt verklaard voor nieuwe dependencies.

Herstel krijgt drie afzonderlijke bewijzen:

1. AWS-infrastructuur opnieuw maken vanuit de gekozen Terraform- of CloudFormation-configuratie, met actuele toegestane aanmelding.
2. Software en configuratie opnieuw uitrollen vanuit Git: Ansible, Compose, SQL, datasource en dashboards.
3. Een consistente databaseback-up/export en eventuele applicatiebestanden terugzetten in een aparte testopstelling en op inhoud controleren.

Een normale stopactie verwijdert geen opslagvolume. De lokale host is geen wegwerpdeel van de AWS-sandbox. Starten gebeurt wanneer het team de omgeving nodig heeft; geen ongevraagde automatische opstart of verborgen achtergrondwerking. Eventuele eigen workers moeten samen met de toepassing kunnen stoppen.

De CloudFormation-proeven A, B en C zijn afzonderlijk afgerond en de eigen stacks zijn verwijderd. C herbouwde VPC, subnet en securitygroep na End Lab en een nieuwe Start Lab in een ander Academy-account. Het lokale bestand en de uitgevoerde templates hebben dezelfde hash. Dit bewijst die afgebakende netwerkherbouw; geen volledige accountexport, EC2-/applicatieherstel, Terraform-uitrol of externe boto3-toegang.

Lezen door de collector en wijzigen via het bouwplan zijn gescheiden functies. Academy-rechten blijven bepalend. Credentials, private sleutels, Terraform-state en actieve databasevolumes horen niet in Git of gedeelde OneDrive-bestanden. CI begint met offline controles en krijgt niet automatisch AWS-beheertoegang.

## Kleine uitbreidingen

Na de eerste werkende keten kan een eigen alleen-lezen REST-API de opgeslagen gegevens beschikbaar maken:

- GET /inventory: resources en relaties uit een gekozen complete run.
- GET /status: bron, scope, laatste succesvolle verzameling, verzamelstatus en gegevensouderdom.

FastAPI is hiervoor een voorstel. De API blijft lokaal of afgeschermd voor de demo. Geen AWS-beheerknoppen, willekeurige shellopdrachten, publieke registratie of extra AWS API Gateway/Lambda nodig. De procesindeling wordt pas bij implementatie gekozen en getest.

Een eigen S3-testbucket kan daarna een extra ontdekt resourcetype zijn. Brede multi-accountdiscovery, Kafka en flowdata vragen een afzonderlijke keuze. SIOP/DX NetOps blijft stagewerk. Geen van deze uitbreidingen blokkeert de zelfstandige schooldemo.

Zie de [technische keuzes](technische-keuzes.md), [acceptatiecriteria](acceptatiecriteria.md) en [bronnen](bronnen.md).

