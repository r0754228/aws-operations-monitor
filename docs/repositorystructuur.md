# Repositorystructuur

We gebruiken één repository voor dit schoolproject. Daardoor horen wijzigingen aan infrastructuur, Python, opslag, dashboard en documentatie bij dezelfde versie. De README vormt de introductie; de documenten hieronder geven de details.

## Wat er nu staat

| Plaats | Inhoud |
| --- | --- |
| [README](../README.md) | Korte uitleg van doel, beoogd resultaat, team en leesroute |
| [Stappenplan](stappenplan.md) | Zes stappen met doel, resultaat en taken |
| [Plan van aanpak](plan-van-aanpak.md) | Volledige scope, aanpak, rolvoorstel, mijlpalen en oplevering |
| [Architectuur](architectuur.md) | Gegevensroute en afspraken tussen de componenten |
| [Technische keuzes](technische-keuzes.md) | Rol van AWS-services, Terraform, Ansible, Docker en Python |
| [Werkwijze](werkwijze.md) | GitHub, OneDrive, branches, reviews, pair programming en overdracht |
| [Acceptatiecriteria](acceptatiecriteria.md) | Controleerbare voorwaarden voor een geslaagd resultaat |
| [Actuele stand](actuele-stand.md) | Wat werkelijk is voorbereid, aangetoond en nog uit te voeren |
| [Besluiten](besluiten.md) | Voorgestelde en bevestigde keuzes met reden |
| [Bronnenregister](bronnen.md) | Opdrachtbronnen en officiële technische referenties |
| afbeeldingen/ | Eigen schema's voor architectuur, projectstappen en samenwerking |
| [Overdrachten](overdrachten/README.md) | Korte taakgebonden overdrachten |
| .github/ | Taakformulier en pull-requesttemplate |
| .gitignore | Houdt lokale aanmelding, toestand en data buiten versiebeheer |

De [issues](https://github.com/r0754228/aws-operations-monitor/issues) en het [takenbord](https://github.com/users/r0754228/projects/1) bevatten het uitvoerende werk. We maken geen tweede kopie van iedere taak in een afzonderlijk bestand.

## Waar de latere implementatie komt

Deze ontwikkelmappen zijn voorgesteld. Ze worden aangemaakt wanneer er echte bestanden voor bestaan; het plan doet niet alsof de toepassing nu al is gebouwd.

| Voorgenomen map | Verantwoordelijkheid |
| --- | --- |
| src/ | Python-code voor ophalen, normaliseren, opslaan en exporteren |
| terraform/ | Gekozen AWS-bouwplan, variabelen, outputs en vastgelegde provider |
| ansible/ | Inventoryvoorbeelden, playbooks en rollen voor de lokale projecthost |
| deploy/ | Gedeelde Compose-definitie en niet-geheime configuratievoorbeelden |
| database/ | Schema, migraties en controlequery's |
| grafana/ | Datasource- en dashboardconfiguratie |
| tests/ | Betekenisvolle tests en duidelijk gemarkeerde voorbeelddata |

Een eventuele eigen lees-API krijgt een plek binnen de Python-code zodra die uitbreiding wordt gekozen. We maken pas afzonderlijke repositories als een onderdeel later werkelijk zelfstandig wordt ontwikkeld en opgeleverd.

## Wat buiten de repository blijft

Tijdelijke AWS-aanmelding, private sleutels, Terraform-state, actieve databasevolumes en volledige back-ups blijven buiten Git. De toegestane bronbestanden, afgeschermde bewijsstukken, het gezamenlijke verslag en de presentatie hebben hun hoofdlocatie in OneDrive. De openbare repository bevat uitleg en gecontroleerde samenvattingen, geen oorspronkelijke cursus- of bedrijfsbijlagen.

