# Actuele stand

Datum: 30 november 2026. Planfase voor GD2.1. De monitoringsapplicatie is nog niet gerealiseerd.

## Project en publicatie

- Het team bestaat uit de projecteigenaar (GitHub r0754228), Mahmut Gunal en Bernard Tesink. De taakverdeling in het plan is een startvoorstel.
- Het onderwerp is een zelfstandige AWS-monitoring-POC, geïnspireerd op een stageopdracht. SIOP/DX NetOps is geen schoolafhankelijkheid.
- De projecteigenaar heeft de Canvas-groepskeuze bevestigd. De eerste planopdracht noemt 30 november 2026, 23:59 als deadline.
- De repository [r0754228/aws-operations-monitor](https://github.com/r0754228/aws-operations-monitor) is openbaar aangemaakt. Het volledige plan, stappenplan, drie eigen schema's, de technische documentatie en samenwerkingstemplates zijn [gepubliceerd op main](https://github.com/r0754228/aws-operations-monitor/commit/d12049c1cf799d45db375ec124a492d252d98814).
- De startpagina en het plan zijn zonder GitHub-aanmelding geopend en gecontroleerd. De interne documentlinks bestaan en alle drie de schema's laden in de gepubliceerde pagina's.
- Er zijn [tien open starttaken](https://github.com/r0754228/aws-operations-monitor/issues), allemaal gekoppeld aan het openbare [projectbord](https://github.com/users/r0754228/projects/1). Er zijn nog geen uitvoerders of streefdata namens het team vastgelegd.
- De docent kan de inhoud openbaar lezen. Alleen uitgenodigde groepsleden krijgen schrijfrechten. Uitnodigingen, acceptatie en bewerktoegang zijn nog niet als voltooid bevestigd.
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

- Feitelijke Canvas-inlevering van de openbare repositorylink.
- Uitnodigingen en bewerktoegang van ieder groepslid; OneDrive-rechten.
- EC2, CloudWatch en actuele tijdelijke aanmelding vanaf de lokale collector.
- Beperkte Terraform-proef met AWS-provider en labrechten.
- Lokale Python/ClickHouse/Grafana-keten, herhaalbare Ansible/Compose-uitrol en gegevensbackup met herstelproef.
- Offline CI, foutgedrag, automatische opname van nieuwe testresources en de gezamenlijke demo.

## Eerstvolgende stappen

Gebruik de openbare repositorylink voor de Canvas-opdracht en leg de feitelijke inlevering apart vast. Regel de uitgestelde teamtoegang en bevestig de startverdeling samen.

De eerste implementatiestap is M1: één complete lokale keten met gemarkeerde voorbeelddata. Daarna volgen echte AWS-toegang, de Terraform-projectroute en gegevensherstel. CloudFormation blijft het geteste alternatief; beide tools beheren niet dezelfde resources tegelijk.

Na publicatie beschrijft dit bestand de geïntegreerde toestand op main. Taakdetails en open PR's blijven bij de GitHub-issues en pull requests.
