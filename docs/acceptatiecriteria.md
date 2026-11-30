# Acceptatiecriteria

Deze criteria bepalen wanneer de eerste volledige schoolversie werkt. Het zijn geplande controles, geen behaalde testresultaten en geen docentpuntenverdeling.

Het [plan van aanpak](plan-van-aanpak.md) bepaalt de mijlpalen. De [architectuur](architectuur.md) beschrijft de gegevensroute; de [technische keuzes](technische-keuzes.md) geven de afbakening.

## Benodigd bewijs

Ieder resultaat vermeldt de geteste codeversie, datum, uitvoerder, reviewer, bron aws of fixture en relevante account/regio/labcontext. Deel alleen geselecteerd bewijs zonder toegangssleutels, tokens of private sleutels. Een screenshot van een dashboard vervangt de controle tegen brongegevens niet.

| Nr. | Criterium | Concrete controle en bewijs |
| --- | --- | --- |
| A01 | De AWS-bron is echt bereikbaar | De lokale Python-collector controleert de bedoelde account/regio en leest één eigen EC2-instance en bijbehorende CloudWatch-data. Bewaar resultaat en tijdstip zonder credentials. Alleen consoletoegang is onvoldoende bewijs voor deze verbinding. |
| A02 | De eigen AWS-testomgeving is herhaalbaar | Het gekozen bouwplan maakt de toegestane projectresources met tags en onderlinge koppelingen. Bewaar plan, uitgevoerde configuratie en broncontrole. Bij een nieuwe labsessie worden actuele credentials en identifiers gebruikt. De volledige projectomgeving moet deze proef nog doorstaan. |
| A03 | Normalisatie behandelt geldige varianten | Tests met een normale response en ontbrekende optionele velden leveren het afgesproken schema op. Een ontbrekend optioneel veld veroorzaakt geen crash of verzonnen waarde. |
| A04 | Pagination mist geen resultaten | Een test met ten minste twee responsepagina's bewaart de resources uit beide pagina's. Benoem dat dit een gecontroleerde fixturetest is als de kleine liveomgeving maar één pagina heeft. |
| A05 | Inventaris en relaties kloppen | Vergelijk een echte instance, interface, subnet, VPC en securitygroep met AWS-bronuitvoer. Iedere getoonde relatie gebruikt de juiste samengestelde identifiers. EBS-omvang en koppeling worden apart gecontroleerd wanneer ze worden getoond. |
| A06 | Metingen hebben de juiste betekenis | Controleer CPU/netwerk/statuschecks tegen dezelfde CloudWatch-periode en statistiek. Dashboard toont meettijd, eenheid en bron. Ontbrekende punten blijven ontbrekend; nulwaarden worden alleen getoond als AWS ze levert. |
| A07 | Een mislukte ronde beschadigt geen inventaris | Laat een aanvraag gecontroleerd mislukken. Partial/failed is zichtbaar, terwijl de vorige complete inventaris van dezelfde context beschikbaar blijft. Er verschijnt geen onterechte melding dat alle resources verwijderd zijn. |
| A08 | Herhaalde inname telt niet dubbel | Bied dezelfde metingen opnieuw aan. De query geeft dezelfde waarden en hetzelfde aantal unieke meetpunten terug, met de afgesproken sleutel van resource, dimensies, meettijd, periode en statistiek. |
| A09 | Een nieuwe projectresource verschijnt vanzelf | Maak volgens het afgesproken bouwplan een tweede tijdelijke testinstance. Binnen de vastgelegde ontdektermijn verschijnt deze met relaties in de inventaris, zonder handmatig een resource-ID in collector of dashboard toe te voegen. Respecteer meetvertraging voor de eerste CloudWatch-punten. |
| A10 | Veroudering en herstel zijn zichtbaar | Stop de collector langer dan de afgesproken grens. Gegevensouderdom loopt op en de status wordt verouderd. Start opnieuw en controleer een nieuwe succesvolle run. Een draaiend proces alleen telt niet als herstel. |
| A11 | Sessiewissel en voorbeelddata blijven herkenbaar | Verlopen aanmelding levert een fout-/stale-status op. Een nieuwe labcontext gebruikt opnieuw ontdekte IDs. Zonder actieve AWS-sessie blijft de lokale keten met gemarkeerde fixtures of duidelijk historische data demonstrabel; zij presenteert die niet als actuele AWS-data. |
| A12 | Een tweede student kan uitrollen | De tweede student volgt de documentatie op een afgesproken aparte Linux-testomgeving. Ansible, Compose, SQL, datasource en dashboards komen uit Git. Een herhaalde run veroorzaakt geen onverklaarde aanpassingen of onnodige herstarts. |
| A13 | Gegevensherstel is echt uitgevoerd | Maak een consistente back-up/export met enkele bekende meetpunten en inventaris. Zet die terug in een afgesproken lege testopstelling. Vergelijk inhoud en timestamps; toon dat Grafana de teruggezette geschiedenis kan lezen. Een bewaard volume zonder herstelproef voldoet niet. |
| A14 | Stoppen en opleveren zijn beheersbaar | De normale stopactie stopt de projectservices en eventuele eigen workers, terwijl bedoelde gegevens behouden blijven. De wijziging is door een andere student gereviewd; documentatie, testbewijs, beperkingen en relevante AI-hulp zijn bijgewerkt. |

De voor ontdekking en veroudering gebruikte waarden worden tijdens de eerste integratie vastgelegd: verzamelinterval, maximaal aantal rondes, stale-grens en verwachte CloudWatch-vertraging. Het team gebruikt diezelfde waarden bij A09 en A10.

## Bestaand bewijs en de grens daarvan

De losse CloudFormation-netwerkproeven A, B en C zijn al uitgevoerd. Hetzelfde YAML-bestand bouwde VPC, subnet en securitygroep opnieuw op; C vond plaats na End Lab en een nieuwe Start Lab in een ander Academy-account. De uitgevoerde templates hebben dezelfde hash. Alle drie eigen teststacks zijn verwijderd.

Dat ondersteunt de haalbaarheid van afgebakende netwerkherbouw. Het vinkt A01, A02 of A13 voor de volledige projectomgeving niet af: EC2/CloudWatch/boto3, AWS-Terraform, de monitoringtoepassing en gegevensherstel zijn afzonderlijke nog te bewijzen onderdelen. Zie de [actuele stand](actuele-stand.md).

## Uitbreidingen krijgen eigen controle

Een eigen REST-API is pas aan de beurt nadat verzamelen, opslag en dashboard samen werken. Indien toegevoegd: GET /inventory levert dezelfde complete inventaris als de database; GET /status geeft dezelfde bron, scope, status en gegevensouderdom. Geen credentials of AWS-beheeracties via deze lees-API.

Een S3-uitbreiding moet een eigen testbucket correct ontdekken en herkenbaar aan de gekozen scope toevoegen. S3-verkeersmetingen in een korte labsessie zijn geen vooraf beloofd resultaat.

SIOP/DX NetOps-productintegratie, Kafka, multi-accountdiscovery en flowdata tellen niet mee als verplichte voorwaarden voor de eerste schoolversie.
