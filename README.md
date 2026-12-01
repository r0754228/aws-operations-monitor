# AWS Operations Monitor

<p>
<strong>Team:</strong>
<a href="https://github.com/r0754228"><img src="https://avatars.githubusercontent.com/u/338154629?v=4&amp;size=64" width="24" height="24" alt="" /> Mo Khosravi</a>
&nbsp;·&nbsp;
<a href="https://github.com/maho50"><img src="https://avatars.githubusercontent.com/u/363186438?s=64&amp;v=4" width="24" height="24" alt="" /> Mahmut Gunal</a>
&nbsp;·&nbsp;
<a href="https://github.com/r1089002"><img src="https://avatars.githubusercontent.com/u/232545406?s=64&amp;v=4" width="24" height="24" alt="" /> Bernard Tesink</a>
</p>

Een DevOps-groepsproject van drie studenten: een kleine AWS-omgeving automatisch in kaart brengen en de werking ervan tonen in één Grafana-dashboard.

**Status: projectplan.** De toepassing moet nog worden gebouwd. Hieronder beschrijven we wat we willen opleveren en hoe we dat samen aanpakken.

## Ons doel

Een beheerder moet snel zien welke servers er zijn, hoe ze verbonden zijn en hoe ze presteren. We automatiseren dit met de DevOps-onderdelen uit het vak. Een andere student moet de oplossing opnieuw kunnen opbouwen en uitleggen.

## Wat gaan we bouwen?

We beginnen met één Linux-testserver in de AWS-sandbox. Een Python-programma haalt de inventaris en CloudWatch-metingen op. ClickHouse bewaart de gegevens; Grafana toont het overzicht.

```mermaid
flowchart LR
  A["AWS-sandbox: EC2, netwerk en EBS"]
  W["CloudWatch: metingen en statuschecks"]
  subgraph L["Lokale projecthost met Docker Compose"]
    P["Python / boto3"] --> C["ClickHouse"] --> G["Grafana"]
  end
  A --> P
  W --> P
```

<table>
<tr>
<td width="140" align="center"><img src="https://raw.githubusercontent.com/r0754228/aws-operations-monitor/5b1f997e60fce115d1d2e1eb0c6ca2fd8c3ffa38/team/bernard-presenteren.png" width="120" alt="Bernard Tesink presenteert het dashboard" /></td>
<td>
<strong>Het dashboard toont:</strong>
<ul>
<li>De EC2-server met bijbehorend netwerk, subnet, beveiligingsgroep en EBS-systeemschijf.</li>
<li>CPU- en netwerkmetingen, serverstatus en beschikbare statuschecks.</li>
<li>Wanneer de gegevens voor het laatst succesvol zijn opgehaald en wanneer ze verouderd zijn.</li>
</ul>
</td>
</tr>
</table>

Nieuwe testservers moeten automatisch verschijnen binnen het afgesproken aantal verzamelrondes. De toepassing en meetgeschiedenis blijven lokaal bewaard wanneer de sandbox eindigt.

## Welke onderdelen gebruiken we?

| Onderdeel | Rol in ons project |
| --- | --- |
| **AWS EC2, VPC en EBS** | De testserver, netwerkonderdelen en systeemschijf die we inventariseren. |
| **AWS CloudWatch** | Bron van CPU-, netwerk- en statuscheckmetingen. |
| **Python met boto3** | AWS-API’s uitlezen, gegevens verwerken en naar de database schrijven. |
| **ClickHouse** | Inventaris, relaties en historische metingen samen bevraagbaar bewaren. |
| **Grafana** | Tabellen, grafieken en actualiteit van de gegevens tonen. |
| **Terraform** | De AWS-testomgeving als code beschrijven, opbouwen en opruimen. |
| **Ansible** | De lokale Linux-projecthost en softwareconfiguratie voorbereiden. |
| **Docker Compose** | Python, ClickHouse en Grafana als drie samenwerkende services starten. |
| **Git en GitHub Actions** | Versiebeheer, taken, reviews en later automatische code- en configuratiecontroles. |

Terraform moet nog in deze sandbox worden getest. CloudFormation is het geteste netwerkalternatief; beide tools beheren niet dezelfde resources tegelijk.

## Hoe werken Python en de API’s?

<table>
<tr>
<td width="140" align="center"><img src="https://raw.githubusercontent.com/r0754228/aws-operations-monitor/5b1f997e60fce115d1d2e1eb0c6ca2fd8c3ffa38/team/mahmut-programmeren.png" width="120" alt="Mahmut Gunal werkt met Python en de API’s" /></td>
<td>Python controleert account en regio, leest AWS-resources en metingen en schrijft ze in een vast formaat naar ClickHouse. Grafana leest die gegevens. Bron, tijdstempels, fouten en ontbrekende metingen blijven herkenbaar.</td>
</tr>
</table>

## Ons stappenplan

```mermaid
flowchart LR
  A["1. Afspraken"] --> B["2. AWS-toegang"] --> C["3. Eerste keten"]
  C --> D["4. Uitrol"] --> E["5. Kwaliteit en herstel"] --> F["6. Demo"]
```

| Stap | Wat doen we? | Wat tonen we aan? |
| --- | --- | --- |
| **1. Afspraken maken** | Scope, teamtoegang, kleine taken en reviewers vastleggen. | Iedereen weet wat we bouwen en hoe we samenwerken. |
| **2. AWS-toegang toetsen** | Met tijdelijke labgegevens één resource en een CloudWatch-meting via Python opvragen. | Echte gegevens kunnen de lokale toepassing bereiken. |
| **3. Eerste keten bouwen** | Samen Python → ClickHouse → Grafana werkend maken, eerst met herkenbare voorbeelddata en daarna met AWS. | Eén server en één echte grafiek van bron tot dashboard. |
| **4. Uitrol automatiseren** | Terraform, Ansible en Compose toepassen en door een tweede student laten uitvoeren. | De omgeving is herhaalbaar op te bouwen. |
| **5. Kwaliteit en herstel testen** | Foutgedrag, automatische controles en een databaseback-up met herstelproef uitwerken. | Fouten zijn zichtbaar en opgeslagen gegevens zijn terug te zetten. |
| **6. Demo voorbereiden** | Nieuwe resource laten ontdekken, documentatie bijwerken en samen presenteren. | Een werkende demonstratie die alle drie kunnen uitleggen. |

Een eigen kleine lees-API en S3-inventaris zijn mogelijke uitbreidingen na een werkende kern.

## Hoe werken we met drie studenten?

We werken als drie gelijkwaardige teamleden en nemen samen beslissingen. De eerste keten bouwen we samen; daarna verdelen we kleine taken met telkens een andere student als reviewer.

| Mo Khosravi | Mahmut Gunal | Bernard Tesink |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/r0754228/aws-operations-monitor/5b1f997e60fce115d1d2e1eb0c6ca2fd8c3ffa38/team/mo-basis.png" width="96" alt="Teamfiguur van Mo Khosravi" /> | <img src="https://raw.githubusercontent.com/r0754228/aws-operations-monitor/5b1f997e60fce115d1d2e1eb0c6ca2fd8c3ffa38/team/mahmut-basis.png" width="96" alt="Teamfiguur van Mahmut Gunal" /> | <img src="https://raw.githubusercontent.com/r0754228/aws-operations-monitor/5b1f997e60fce115d1d2e1eb0c6ca2fd8c3ffa38/team/bernard-basis.png" width="96" alt="Teamfiguur van Bernard Tesink" /> |
| **Startvoorstel:** AWS, Terraform, lokale host en Ansible | **Startvoorstel:** Python, API-uitlezing en gegevensverwerking | **Startvoorstel:** ClickHouse, Grafana en integratieproeven |
| **Eerste reviewer:** Bernard Tesink | **Eerste reviewer:** Mo Khosravi | **Eerste reviewer:** Mahmut Gunal |

Taken en reviews rouleren. Bij moeilijke integratie doen we pair programming: één voert uit, de ander denkt en controleert mee; daarna wisselen we.

```mermaid
flowchart LR
  T["Kleine taak"] --> B["Eigen branch"] --> P["Pull request"]
  P --> R["Review door ander teamlid"] --> M["Samenvoegen"]
  R -. feedback .-> B
  M --> O["Overdracht en volgende stap"] --> T
```

**GitHub:** plan, code, taken en reviews. Wijzigingen gaan via een branch en pull request met controle door een andere student. **OneDrive — DevOps Groep D 2.12:** bronnen, overleg, bewijs, verslag en presentatie. Git-clones staan buiten OneDrive. De praktische werkhandleiding en planning staan in deze OneDrive-map; begin daar bij START_HIER.md.

Na elke werkronde noteren we wijzigingen, controles en de volgende stap. Bij hervatten lezen groepsleden en hun AI-hulpmiddelen die overdracht. Gebruikte AI-hulp en menselijke controle worden vermeld. De teamfiguren zijn met AI uitgewerkt met de oorspronkelijke ontwerpen als vaste referentie.

## Werken met de tijdelijke sandbox

<table>
<tr>
<td width="140" align="center"><img src="https://raw.githubusercontent.com/r0754228/aws-operations-monitor/5b1f997e60fce115d1d2e1eb0c6ca2fd8c3ffa38/team/mo-uitleggen.png" width="120" alt="Mo Khosravi legt het opnieuw opbouwen van de omgeving uit" /></td>
<td>
<p>De onderzochte sandbox toonde twee uur per sessie. Bouwplan, softwareconfiguratie en databaseback-up bewaren we buiten AWS. Bij hervatten vernieuwen we de aanmelding en ontdekken we de actuele resources opnieuw.</p>
<p>Alleen netwerkherbouw met CloudFormation is al aangetoond na een echte sessiewissel. AWS-uitlezing, Terraform, de toepassing en databaseherstel testen we nog. Aanmeldgegevens blijven buiten Git.</p>
</td>
</tr>
</table>

## Wanneer is het project geslaagd?

De demo toont echte AWS-gegevens, automatische discovery en herkenbare veroudering. Een tweede student kan opnieuw uitrollen en een back-up herstellen. Alle drie kunnen de oplossing, hun bijdrage en de reviews uitleggen.

Dit voorstel is het plan voor de eerste opdracht. Alle drie de studenten hebben schrijfrechten. De eerste eigen branch/publicatie en gezamenlijke review worden bij de start van het bouwen gecontroleerd. De Canvas-inlevering wordt afzonderlijk bevestigd.
