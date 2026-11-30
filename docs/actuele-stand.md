# Actuele stand

Datum: 30 november 2026. Planfase voor GD2.1. De monitoringsapplicatie is nog niet gerealiseerd.

## Project en publicatie

- Het team bestaat uit de projecteigenaar (GitHub r0754228), Mahmut Gunal en Bernard Tesink. De taakverdeling in het plan is een startvoorstel.
- Het onderwerp is een zelfstandige AWS-monitoring-POC, geïnspireerd op een stageopdracht. SIOP/DX NetOps is geen schoolafhankelijkheid.
- De projecteigenaar heeft de Canvas-groepskeuze bevestigd. De eerste planopdracht noemt 30 november 2026, 23:59 als deadline.
- De repository is aangemaakt als [r0754228/aws-operations-monitor](https://github.com/r0754228/aws-operations-monitor). Het volledige plan wordt nu voor inhoudspublicatie gecontroleerd; een publicatiecommit en de online inhoudscontrole worden na succes vastgelegd.
- De repository is bedoeld om openbaar leesbaar te zijn voor de docent. Alleen uitgenodigde groepsleden krijgen schrijfrechten. Uitnodigingen, acceptatie en bewerktoegang zijn nog niet als voltooid bevestigd.
- OneDrive blijft de gedeelde plaats voor toegestane bronbestanden, overlegbijlagen, afgeschermd bewijs, verslag en presentatie. De inrichting en rechten worden afzonderlijk gecontroleerd.

## Uitgewerkt plan

De documentatie beschrijft de scope, architectuur, technische keuzes, acceptatiecriteria, mijlpalen, samenwerking en voorgestelde taakverdeling. De kern is EC2 met EBS-systeemschijf, netwerkrelaties en standaard CloudWatch-metingen, verzameld via lokale Python/boto3 en bewaard in ClickHouse voor Grafana.

Terraform is de voorgestelde primaire AWS-projectroute; de AWS-uitrol is nog niet getest. Ansible configureert de lokale Linux-projecthost en Docker Compose de lokale services. Een eigen kleine lees-API en S3-inventaris zijn uitbreidingen na de eerste werkende keten. Daarna wordt één offline CI-pipeline ingericht; er is nog geen geslaagde projectpipeline.

De beoogde lokale keten moet ook zonder actieve AWS-sessie met zichtbaar gemarkeerde voorbeelddata te demonstreren zijn. Eerder opgeslagen live gegevens houden hun echte bron en verzameltijd. Dit zijn te realiseren eigenschappen, geen reeds geslaagde applicatieproeven.

## Aangetoonde netwerkherbouw

Op 30 november is in de Cloud Operations Sandbox een beperkt lokaal CloudFormation-bouwplan voor een VPC, subnet en securitygroep getest. De live sessie duurde volgens het startpaneel 120 minuten. De eerste twee proeven toonden aanmaken, verwijderen en opnieuw aanmaken vanuit hetzelfde bestand; één daarvan gebruikte handmatige bestandsupload.

Na End Lab en een echte nieuwe Start Lab in een ander Academy-account is hetzelfde lokale bestand opnieuw uitgevoerd. De uit de console teruggelezen template was byte voor byte gelijk aan het oorspronkelijke bestand. De nieuwe stack bereikte CREATE_COMPLETE en de bedoelde adresruimtes, DNS-instellingen, subnetkoppeling en beperkte verkeersregels zijn gecontroleerd. De fysieke identifiers waren nieuw; een niet vastgelegde beschikbaarheidszone kon verschillen.

Alle drie de eigen teststacks en hun expliciete resources zijn verwijderd. Beide gestarte labsessies zijn via End Lab beëindigd en de timer bereikte nul. De afronding van de automatische Academy-achtergrondopruiming is niet afzonderlijk onderzocht. De basisomgeving is niet handmatig als projectresource opgeruimd.

Dit bewijst herbouw van dit afgebakende netwerk over een echte sessiewissel. Het bewijst geen volledige accountsave, EC2/CloudWatch of externe Python-toegang, AWS-Terraform-uitrol, gegevensherstel of werkende monitoringsapplicatie. Het openbare plan bevat deze geanonimiseerde conclusie; originele uitvoer met identificaties en bedrijfs-/cursusbestanden wordt niet gepubliceerd.

## Nog te controleren of uit te voeren

- Gepubliceerde planinhoud en definitieve publicatiecommit; feitelijke Canvas-inlevering.
- Uitnodigingen en bewerktoegang van ieder groepslid; OneDrive-rechten.
- EC2, CloudWatch en actuele tijdelijke aanmelding vanaf de lokale collector.
- Beperkte Terraform-proef met AWS-provider en labrechten.
- Lokale Python/ClickHouse/Grafana-keten, herhaalbare Ansible/Compose-uitrol en gegevensbackup met herstelproef.
- Offline CI, foutgedrag, automatische opname van nieuwe testresources en de gezamenlijke demo.

## Eerstvolgende stappen

Publiceer en controleer het volledige plan in GitHub; gebruik de juiste link voor de Canvas-opdracht. Leg de feitelijke inlevering apart vast. Regel daarna teamtoegang en bevestig de startverdeling samen.

De eerste implementatiestap is M1: één complete lokale keten met gemarkeerde voorbeelddata. Daarna volgen echte AWS-toegang, de Terraform-projectroute en gegevensherstel. CloudFormation blijft het geteste alternatief; beide tools beheren niet dezelfde resources tegelijk.

Na publicatie beschrijft dit bestand de geïntegreerde toestand op main. Taakdetails en open PR's blijven bij de GitHub-issues en pull requests.
