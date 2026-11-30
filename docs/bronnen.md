# Bronnenregister

Dit openbare register beschrijft de herkomst van het plan en verwijst naar officiële technische documentatie. Het bevat geen oorspronkelijke bedrijfs-/stagebijlagen, cursusbestanden, persoonsgegevens of ongefilterde AWS-uitvoer.

## Opdracht en uitgangspunten

| Bron | Betekenis voor dit plan |
| --- | --- |
| Door de gebruiker aangeleverde Canvas-opdracht GD2.1 | Groepsinschrijving, GitHub voor project/code, teamtoegang en een plan voor wat en hoe we bouwen. Getoonde deadline: 30 november 2026, 23:59. |
| Kickoff van het vak DevOps | Businessplan, Kanban/Git, cloud, monitoring, infrastructuur als code, samenwerking en een live demo. De exacte finale evaluatiedatum is nog niet vastgesteld. |
| Aangeleverde stagebrief over AWS-monitoringintegratie | Inspiratie voor discovery, relaties, performance/health, netwerkcontext, normalisatie, opslag en visualisatie. Het volledige stagebereik wordt niet als schoolvereiste overgenomen. |
| DevOps-leerstof en vastgelegde eigen labervaring | Basis in Git, Docker, lokale Terraform-voorbeelden en Ansible. Dit bewijst geen reeds werkende AWS-monitoringketen of zelfstandige beheersing van alle nieuwe tools. |
| Technische services-/toolsverkenning van 30 november | Afweging van EC2/VPC/EBS/CloudWatch, Python, lokale ClickHouse/Grafana, Terraform/Ansible/Compose, CI en een eventuele eigen lees-API. Actuele keuzes staan in het plan en besluiten. |
| Uitgevoerde sandbox-netwerkproef van 30 november | Beperkte CloudFormation-netwerkherbouw, ook na een echte nieuwe labsessie in een ander Academy-account. De bewijsgrenzen staan hieronder. |

## Geanonimiseerde samenvatting van de herstelproef

Een lokaal CloudFormation-bestand beschreef een VPC, subnet en securitygroep. Drie proeven toonden aanmaken en gecontroleerd verwijderen van de eigen testresources. In de derde proef was de eerste labsessie echt beëindigd en een nieuwe sessie in een ander Academy-account gestart. Het opnieuw lokaal gelezen bestand kwam byte voor byte overeen met de in AWS uitgevoerde template.

De bedoelde adresruimtes, DNS-instellingen, subnetkoppeling en beperkte verkeersregels kwamen terug. De nieuwe stack bereikte CREATE_COMPLETE en daarna DELETE_COMPLETE. Fysieke identifiers waren nieuw; niet vastgelegde plaatsing kon verschillen. Eén proef toonde ook handmatige bestandsupload via de AWS-console.

Alle eigen proefstacks zijn verwijderd. Beide gestarte labsessies zijn via End Lab beëindigd en de timer bereikte nul. De volledige automatische Academy-achtergrondopruiming is niet afzonderlijk gecontroleerd.

Dit is bewijs voor de beschreven netwerkherbouw. Niet getest zijn de AWS-Terraform-route, EC2/CloudWatch vanaf een externe Python-collector, een complete applicatie, applicatiedataherstel of een volledige export van een AWS-account. Deze verschillende claims blijven afzonderlijk.

## Officiële technische referenties

Deze bronnen ondersteunen het ontwerp. Bij implementatie worden ze naast de gekozen versies en de feitelijke labrechten gebruikt. Een documentatielink bewijst geen geslaagde projectconfiguratie.

### Samenwerking

- [GitHub — rechten in een persoonlijke repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/permission-levels-for-a-personal-account-repository)
- [GitHub — collaborators uitnodigen](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)
- [GitHub — branchbescherming](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub — gezamenlijk organisatiebeheer](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/maintaining-ownership-continuity-for-your-organization)
- [Microsoft — OneDrive delen en bewerkrechten](https://support.microsoft.com/en-us/onedrive/share-files-and-folders-in-microsoft-onedrive)
- [Microsoft — syncbeperkingen en conflicten](https://support.microsoft.com/en-us/onedrive/restrictions-and-limitations-in-onedrive-and-sharepoint)

### AWS en Python

- [AWS boto3 — instances ophalen](https://docs.aws.amazon.com/boto3/latest/reference/services/ec2/client/describe_instances.html)
- [AWS — EC2 API, pagination en consistentie](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeInstances.html)
- [AWS boto3 — CloudWatch-metingen ophalen](https://docs.aws.amazon.com/boto3/latest/reference/services/cloudwatch/client/get_metric_data.html)
- [AWS boto3 — aanmelding en tijdelijke credentials](https://docs.aws.amazon.com/boto3/latest/guide/credentials.html)
- [AWS — standaard- en gedetailleerde EC2-monitoring](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/manage-detailed-monitoring.html)
- [AWS — EC2-statuschecks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html)
- [AWS — CloudWatch en netwerktoegang](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/infrastructure-security.html)
- [AWS — IAM-praktijken](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

### Uitrol, weergave en herstel

- [Ansible — Docker Compose toepassen](https://docs.ansible.com/projects/ansible/latest/collections/community/docker/docker_compose_v2_module.html)
- [Grafana — officiële ClickHouse-datasource](https://grafana.com/docs/plugins/grafana-clickhouse-datasource/latest/)
- [Grafana — datasource configureren](https://grafana.com/docs/plugins/grafana-clickhouse-datasource/latest/configure/)
- [Grafana — Node Graph-gegevensvereisten](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/node-graph/)
- [AWS — CloudFormation-overzicht](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-overview.html)
- [AWS — stack maken met een templatebestand](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-create-stack.html)
- [AWS — mogelijkheden en beperkingen van IaC generator](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/generate-IaC.html)
- [HashiCorp — doel van Terraform-state](https://developer.hashicorp.com/terraform/language/state/purpose)
- [HashiCorp — Terraform AWS-provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [FastAPI — basis voor een eventuele eigen lees-API](https://fastapi.tiangolo.com/tutorial/first-steps/)

## Nieuwe bronnen en wijzigingen

Vermeld titel, datum/versie, relevante conclusie en het issue waarin de betekenis wordt beoordeeld. Een afgeschermde bron blijft buiten de openbare repository. Beschrijf alleen de toegestane algemene conclusie; publiceer geen bedrijfstekst, studentene-mails, aanmeldgegevens, persoonlijke PC-paden of echte AWS-identificaties.

Bewaar bronfeiten, eigen interpretatie en een door het team bevestigd besluit afzonderlijk. Een gewijzigde bron wordt inhoudelijk beoordeeld en kan pas daarna een planwijziging opleveren.
