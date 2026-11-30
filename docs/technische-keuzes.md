# Technische keuzes

Dit document legt het voorgestelde ontwerp voor de eerste schoolversie uit. De toepassing is nog niet geïmplementeerd. Het [plan van aanpak](plan-van-aanpak.md) beschrijft de uitvoering en de [acceptatiecriteria](acceptatiecriteria.md) bepalen het bewijs.

## Klein genoeg om volledig te demonstreren

We kiezen één tijdelijke AWS-testomgeving en één blijvende lokale Linux-projecthost. Python haalt inventaris en geselecteerde metingen op; ClickHouse bewaart de genormaliseerde gegevens; Grafana maakt inventaris, relaties, performance, health en actualiteit zichtbaar.

Dit neemt bruikbare kerntaken uit de stage over. De schoolversie heeft een zelfstandig eindresultaat. SIOP/DX NetOps blijft afzonderlijk stagewerk en is geen toegangseis voor de schooldemo.

## Gekozen middelen en hun grenzen

| Middel | Reden en grens |
| --- | --- |
| Terraform | Aanbevolen primaire infrastructuurroute, aansluitend op de leerstof. De AWS-provideruitrol in deze Sandbox is nog te testen. Het team controleert eerst toegestane resources en acties. |
| CloudFormation | Bewezen alternatief voor de kleine netwerkherbouw. Het bestaande proefbestand is bewijs, geen voltooide projectomgeving. We kiezen één beheerder voor dezelfde resources. |
| Ansible | De lokale Linux-host en projectconfiguratie herhaalbaar voorbereiden en Compose toepassen. Ansible en Terraform voeren verschillende taken uit. |
| Docker Compose | Drie lokale services samen beschrijven: Python-collector, ClickHouse en Grafana. De normale stopactie bewaart bedoelde opslag. |
| Python en boto3 | AWS-API's lezen, data normaliseren, fouten registreren, opslaan en exporteren. De onderdelen blijven afzonderlijk testbaar. |
| ClickHouse | Inventaris, relaties en meetgeschiedenis samen bevraagbaar opslaan. Eén kleine installatie, vier tabellen en beperkte retentie; geen cluster. |
| Grafana | Tabellen, tijdreeksen en status uit ClickHouse tonen. Datasource, SQL en dashboards zijn versiebeheerbare configuratie. |
| GitHub Actions | Een kleine CI-route voor betekenisvolle offline code-/configuratiecontroles. Geen automatische AWS-beheertoegang en geen tweede parallelle Jenkins-pipeline. |

CloudFormation heeft VPC/subnet/securitygroep herbouwd na een echte labsessiewissel; Terraform is voorlopig aanbevolen omdat het team dat in het vak heeft gebruikt. Een geslaagde CloudFormation-proef bewijst geen Terraform-toegang. Als de gekozen route niet werkt, wordt een wijziging van aanpak met reden vastgelegd in de [besluiten](besluiten.md).

## AWS-diensten met een concrete functie

EC2 levert één kleine meetinstance; de VPC met subnet en securitygroep geeft een afgebakende netwerkcontext. EBS is de systeemschijf, niet de blijvende opslag voor meetgeschiedenis. CloudWatch levert native CPU-, netwerk- en statuscheckmetingen. Bestaande tijdelijke Academy-aanmelding voorkomt de aanname dat het team nieuwe IAM-rollen of blijvende sleutels mag maken.

De lokale collector hoeft de privéinstance niet via SSH te bereiken. Voor native metingen is geen publiek IP, Internet Gateway of NAT Gateway vereist. De lokale projecthost heeft wel toegang tot de AWS-API's nodig. Een latere internetdownload vanuit de instance of publiek bereikbare applicatie vraagt een andere netwerkkeuze.

De oorspronkelijke CloudFormation-proef bewijst de netwerkhandelingen; rechten voor EC2, CloudWatch en externe boto3-aanmelding blijven apart te controleren. Een eerder geslaagd EC2-leslab verleent geen rechten in deze Sandbox.

CloudWatch standaardmonitoring levert CPU/netwerk doorgaans in perioden van vijf minuten; statuscheckmetingen in perioden van één minuut. Gedetailleerde monitoring of een extra agent is geen startvoorwaarde. RAM en vrije filesystemruimte worden niet als standaardgegevens beloofd. Zie [AWS-monitoring](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/manage-detailed-monitoring.html).

## Waarom ClickHouse hier wel past

Prometheus met JSON-inventaris is een eenvoudiger alternatief voor een project dat vooral hostmetrics en tijdreeksen wil tonen. Wij willen ook genormaliseerde resources, relaties en historie ondervragen, en ClickHouse komt rechtstreeks uit de stageoriëntatie. Daarom onderzoeken we deze database als kleine kern, met een vroege proef van één batch en één Grafana-paneel.

De eerste opzet gebruikt append-only verzamelrondes en een expliciet onderscheid tussen complete, partial en failed. De query's kiezen een geldige complete inventaris en behandelen herhaalde metingen bewust. We vertrouwen niet op automatische, onmiddellijk juiste deduplicatie: bij ReplacingMergeTree gebeurt deduplicatie tijdens merges en zijn aanvullende querykeuzes nodig. Zie de [ClickHouse-uitleg](https://github.com/ClickHouse/clickhouse-docs/blob/main/docs/guides/developer/replacing-merge-tree.md).

De officiële Grafana-datasource werkt met een passende leesidentiteit voor ClickHouse. De versiecombinatie en benodigde query-instellingen worden in de vroege proef getest. Verbindingstest, tabelquery en tijdreeks moeten alle drie werken; alleen een groene verbindingstest is onvoldoende. Zie [Grafana-configuratie](https://grafana.com/docs/plugins/grafana-clickhouse-datasource/latest/configure/).

Een relatietabel hoort bij de kern. Een automatisch getekende topologiekaart vraagt passend nodes-/edges-formaat en een technische proef; die beloven we nog niet. Zie [Grafana Node Graph](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/node-graph/).

## API-gebruik en de eventuele eigen API

Het echte API-werk begint bij EC2/VPC en CloudWatch via boto3. Die aanvragen vormen de verbindende laag van de eerste versie. We hoeven daarvoor niet eerst een eigen webdienst te bouwen.

Na een werkende gegevensketen kan een kleine REST-API de opgeslagen inventaris en status voor andere toepassingen ontsluiten. FastAPI is een mogelijk middel. De eerste beperking is GET /inventory en GET /status, alleen lezen en lokaal/afgeschermd voor de demo. Geen AWS-aanmaakknoppen, willekeurige shellopdrachten, publieke registratie of extra API Gateway/Lambda.

Een versieerbare JSON-export blijft ook zonder eigen REST-API mogelijk. Hij draagt de genormaliseerde betekenis over, maar is geen bewering dat SIOP of DX NetOps dit formaat al accepteert.

## Wat bewust buiten de eerste versie blijft

Een eigen kleine S3-bucket is een eerste mogelijke uitbreiding voor inventaris van een extra resourcetype. De interne S3-template-upload van CloudFormation is geen functioneel applicatieonderdeel en geen back-up die de sandboxreset overleeft.

Kafka, brede multi-accountdiscovery en flowdata komen pas in beeld bij een concrete onderzoeksvraag na de kern. RDS, EKS, Kubernetes, Lambda, een AI-chatbot, n8n en Portainer zijn geen verplichte bouwstenen. Jenkins blijft een alternatief voor CI als het team daarvoor kiest; geen tweede pipeline alleen om een extra tool te tonen.

De status van de eigen collector en de leeftijd van data zijn wel kernonderdelen. Volledige onafhankelijke hostmonitoring is dat nog niet. Een storing in ClickHouse of Grafana vraagt een externe controle, omdat dezelfde stack zichzelf dan niet betrouwbaar kan blijven bewaken.

## Voorwaarden voordat de kern vaststaat

Tijdens de eerste integratie worden AWS-leesrechten, tijdelijke SDK-aanmelding, EC2/CloudWatch-toegang, de gekozen IaC-route en de lokale capaciteit afzonderlijk gecontroleerd. De versies van images, plugin, Python-dependencies en Ansible-modules worden getest en daarna vastgezet.

De eerste mijlpaal moet één volledige kleine keten aantonen: herkenbare voorbeelddata, opslag en dashboard, plus één echte AWS-aanvraag. Als die keten niet werkt, stoppen uitbreidingen en wordt de kleinste blokkade opgelost. Een noodzakelijke vereenvoudiging wordt met het team besloten; er wordt niet ongemerkt een tweede database of extra platform ingevoerd.

Heropbouwen van AWS-configuratie, uitrollen van software en terugzetten van gegevens zijn drie verschillende proeven. Alleen de afgebakende CloudFormation-netwerkherbouw heeft al bewijs; de overige projectresultaten zijn nog gepland.

Aanvullende herkomst van de keuzes staat bij de [bronnen](bronnen.md).
