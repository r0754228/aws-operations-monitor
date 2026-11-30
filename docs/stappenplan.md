# Van plan naar werkende demonstratie

Dit is de korte leesroute door het project. De uitwerking, taakverdeling en mijlpalen staan in het [plan van aanpak](plan-van-aanpak.md). De toepassing moet nog worden gebouwd; het schema toont de voorgenomen route.

![Zes stappen met doel en zichtbaar beoogd resultaat](afbeeldingen/projectfasen.svg)

## 1. Doel, scope en samenwerking afspreken

**Doel:** iedereen weet welk probleem we oplossen en hoe het team samenwerkt.

We bouwen een lokaal overzicht voor een beheerder van een kleine AWS-testomgeving. De eerste versie gebruikt EC2, netwerkrelaties, de EBS-systeemschijf en standaard CloudWatch-metingen. We spreken uitvoerders, andere reviewers en de eerste gezamenlijke werksessie af.

**Zichtbaar resultaat:** één plan in GitHub, kleine taken op het bord en gecontroleerde toegang voor alle groepsleden. Het plan en de taken zijn voorbereid; de groepsleden krijgen toegang zodra hun accounts zijn bevestigd.

**Verder lezen:** [werkwijze](werkwijze.md) · [teamtoegang regelen](https://github.com/r0754228/aws-operations-monitor/issues/1).

## 2. De gegevensbron technisch bewijzen

**Doel:** vroeg controleren dat Python buiten AWS echte inventaris en metingen mag uitlezen.

We gebruiken de tijdelijke Academy-aanmelding voor één afgesproken account/regio. De proef vraagt de eigen testinstance en een echte CloudWatch-meting op. We vergelijken de antwoorden met de console en leggen fouten en beperkingen vast. Een eerdere netwerkherbouwproef vervangt deze gegevensproef niet.

**Zichtbaar resultaat:** controleerbare AWS-bronuitvoer met bron, scope, meettijd en ophaaltijd. Credentials blijven lokaal en buiten het bewijs.

**Verder lezen:** [technische keuzes](technische-keuzes.md) · [AWS-uitleesproef](https://github.com/r0754228/aws-operations-monitor/issues/2).

## 3. Eén volledige keten laten werken

**Doel:** de onderdelen vroeg samenbrengen, voordat iedere student het eigen onderdeel uitbreidt.

We bouwen eerst samen een kleine lokale keten met gemarkeerde voorbeelddata: Python verwerkt een resource, ClickHouse bewaart de gegevens en Grafana toont een tabel en één paneel. Daarna koppelen we de bewezen AWS-uitlezing aan diezelfde route. Voorbeeldgegevens worden niet als live AWS-data gepresenteerd.

**Zichtbaar resultaat:** één echte resource en één echte grafiek van bron tot dashboard, met zichtbare actualiteit. Ook zonder actieve sandbox blijft de lokale voorbeeldroute te demonstreren.

**Verder lezen:** [architectuur](architectuur.md) · [eerste keten](https://github.com/r0754228/aws-operations-monitor/issues/3).

## 4. Infrastructuur en installatie herhaalbaar maken

**Doel:** een andere student kan de afgesproken omgeving vanuit de repository uitrollen.

Terraform beschrijft de tijdelijke AWS-testomgeving. Ansible configureert de lokale Linux-projecthost. Docker Compose start de Python-collector, ClickHouse en Grafana. De tools krijgen elk een eigen verantwoordelijkheid. Terraform en CloudFormation beheren niet gelijktijdig dezelfde resources.

**Zichtbaar resultaat:** een beoordeeld infrastructuurplan, herhaalbare lokale installatie en een tweede Ansible-run zonder onnodige wijzigingen. Terraform met de AWS-provider moet nog worden getest; CloudFormation is het geteste netwerkalternatief.

**Verder lezen:** [Terraform-taak](https://github.com/r0754228/aws-operations-monitor/issues/4) · [Ansible/Compose-taak](https://github.com/r0754228/aws-operations-monitor/issues/5).

## 5. Betrouwbaarheid en herstel aantonen

**Doel:** het systeem toont fouten eerlijk en bewaart gegevens bruikbaar.

We verwerken pagination, onvolledige antwoorden, verlopen aanmelding en herhaalde metingen. Een mislukte verzameling krijgt een zichtbare status. Eén kleine CI-pipeline controleert code en configuratie. Bouwplan, softwareconfiguratie en databasegegevens krijgen elk een passende herstelproef.

**Zichtbaar resultaat:** een werkende foutproef, herkenbare verouderde gegevens, een gecontroleerd teruggezette back-up en relevante automatische controles.

**Verder lezen:** [acceptatiecriteria](acceptatiecriteria.md) · [betrouwbare verwerking](https://github.com/r0754228/aws-operations-monitor/issues/6) · [CI](https://github.com/r0754228/aws-operations-monitor/issues/7) · [herstel](https://github.com/r0754228/aws-operations-monitor/issues/8).

## 6. Het resultaat demonstreren en overdragen

**Doel:** alle drie de studenten kunnen de volledige oplossing en de eigen bijdrage uitleggen.

We oefenen de presentatie, tonen de gegevensroute, laten een extra testresource ontdekken en tonen wat er gebeurt wanneer de collector stopt. De codeversie, relevante resultaten en leerpunten worden vastgelegd. De documentatie volgt het werkelijk gebouwde resultaat.

**Zichtbaar resultaat:** een werkende live demo, een begrijpelijke presentatie en actuele documentatie met gecontroleerd bewijs.

**Verder lezen:** [demo en einddocumentatie](https://github.com/r0754228/aws-operations-monitor/issues/9) · [actuele stand](actuele-stand.md).

## Uitbreidingen na de kern

Een kleine eigen lees-API kan opgeslagen inventaris en verzamelstatus als JSON aanbieden. Een kleine S3-testbucket kan extra resourcevariatie geven. Beide worden pas toegevoegd nadat de kern werkt, de meerwaarde duidelijk is en de benodigde rechten zijn gecontroleerd.

**Verder lezen:** [eigen lees-API](https://github.com/r0754228/aws-operations-monitor/issues/10) · [scope en keuzes](technische-keuzes.md).

