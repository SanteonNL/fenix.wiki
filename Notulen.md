# 2024-03-14

FHIR API (low code FHIR Facade) waarmee je data van een patiënt/cohort kan opvragen (gepseudonimiseerd/geanonimiseerd) en valideren, dit resulteert in bulk export bestand in FHIR format.

**Randvoorwaarden:**

ZKH kant: weinig impact, betekent: 
- zo min mogelijk specialiseerde expertise nodig in het ZKH (zo min mogelijk SQL/BI capaciteit)
- geen grote infrastructurele vereisten

Ontwikkelkant:
- toepassen van SOLID principes voor opzet van applicatie
- integratie tests vanuit de front-end kunnen uitvoeren door de gebruikers, resultaten van in kunnen zien
- unit testing standaard meenemen, waar nodig
- gebruikers-acceptatie test van een nieuwe versie van de applicatie (beta-release)
- geen .csv's meer
- applicatie blijft niet hangen, als er iets fout gaat, dan gaat het fout. 



Wat bieden we aan: 
Docker/container image beschikbaar stellen, deze wordt in het ZKH gestart.

**Docker/container image**
inhoud:
* Front-end van de applicatie
* FHIR endpoints (de applicatie biedt een aantal endpoints aan en het ZKH configureert de endpoints die worden gebruikt) - Incrementeel data uitvragen.
* Administratie/configuratie endpoints (Connections & Users)
* Request - FHIR BULK QUERY vuur je af op de geconfigureerde endpoints (per DSD 1 bulk query) - Distributie hiervan (eerste versie opnemen in FENIX, ervan uitgaande distributie anders moet worden ingericht) dat en wat wordt wel/niet ondersteund? 
Zelf kunnen beheren of je antwoord gaat geven op een request. Ook mogelijkheid om een request handmatig te kunnen draaien. Melding als een endpoint niet bestaat/beschikbaar. 
* FHIR BULK QUERY (waar staan deze / versiebeheer?) Elements gebruiken voor dataminimalisatie. 
* Logging - inzicht in performance
* User beheer (autorisatie / authenticatie - wie mag wat doen) Users autoriseren voor specifieke requests. Anonimisatie wel/niet meegeven in security. 
* Lokaal / TEST / PROD - verschillende inrichtingen van de docker image. 
* Debug management  (uitwerken in Request pagina)
* Release management + notes
eerste idee: docker image versies? gebruiken voor onze releases
Waarmee je in de applicatie zelf kan aangeven met welke release je wilt gaan werken (nice to have) 





# 2024-03-07

- incrementeel bronspecifiek, questmanager vs hix, epic, op patientniveau 


- Als gebruiker wil ik een query replace en find kunnen do
- @Tommy query cohort in group of in search fhirpath?
- Naar achteren verplaatsen security toevoegen

connections_config.yaml
```yaml 
connections:
  - name: HIX
    type: database
    details:
      type: "mysql"
      username: user1
      password: pass1
      repository:
        type: github
        url: https://github.com/SanteonNL/hix-queries/tree/main"
        username: user1
        password: pass1
      pass_through_query_parameters: true  
  - name: Flat files
    type: csv
    details:
      directory: path/to/csv/files
```

endpoints_config.yaml
```yaml
endpoints:
  - url: Encounter
    elements: 
      - name: "Encounter"
        query_connection_source: file in repository
        connection_name: HIX
        file_in_repository: FHIR/Encounter-afspraak.sql
        find_and_replace:
          - text_to_replace: "patient_id"
            replace_with: "patient_id"
            in: query
          - text_to_replace: "encounter_id"
            replace_with: "encounter_id"
            in: response
        pass_through_query_parameters: 
          - key: subject
            fieldname: afspr.patientnr
            text_to_replace: /*where-clause 1*/  
          - key: period.start
            fieldname: afspr.STARTDATUM
            text_to_replace: /*where-clause 2*/    
  - url: Observation?code=dtnt
    elements: 
        - name: "Observation"
          query_connection_source: file in repository
          connection_name: HIX
          file_in_repository: FHIR/Observation-hix-metingen-dtnt.sql
    query_parameters:
      - key: code
        value: dtnt
        description: Door to needle time
  - query_test_parameters:
      - key: subject
        value: 12345
        description: Patient number
      - key: period.start
        value: 2021-01-01
        description: Start date     
```



# 2024-03-06

Vandaag is Bram gestart met het tekenen van concept wireframes van de FENIX applicatie:


![image](https://github.com/SanteonNL/fenix/assets/24189428/5bce9e76-9401-4be1-b442-60bfcee008e4)


Jos & Floortje gingen kijken naar FHIR BULK API:

https://build.fhir.org/ig/HL7/bulk-data/

https://hl7.org/fhir/R4/group.html = cohort?

https://hl7.org/fhir/R4/parameters.html = huidige filtering in DSD?

idee is dat dit de inhoud van de API kan gaan zijn. Jos & Floortje zijn ook nog naar het stapje hiervoor gegaan, het modelleren van de DSD (yaml), maar dan in Art Decor.

Dat hebben we bekeken en Jos gaat kijken of we een deel van de IBD yaml kunnen configureren in Art Decor, er zijn een paar smaakjes hoe dit vorm te geven.

Hier gaan we wat uit proberen.

 

Verder morgen wat mij betreft nog even een stapje terug en kijken welke componenten we allemaal nodig hebben en welke interfaces daartussen benodigd zijn.

Dat we samen tot een overzicht komen, uit welke onderdelen onze MVP bestaat.  

  

# 2024-03-04

Proces: Na elke werksessie een (kleine) overdracht schrijven voor het gehele team. 

Rondvraag: wat gaan we doen/opleveren?
- Leny: nog niet heel veel ideeën, geen wens om lang te vergaderen. Goed idee van tevoren nodig en waar moet het aan voldoen. Moeten ook dingen gaan uitproberen en dan verder. Wel goed nadenken, niet te snel gaan. 
- Jeen: representatie van klant perspectief – wat moet er aan de klant kant gebeuren om het tot een succes te maken. Rekening houden met de impact in de huizen, moet uitvoerbaar zijn (uitgangspunt). Andere ziekenhuizen hebben meer werk te verzetten t.a.v. andere huizen, ook rekening mee houden, niet blind staren op het succes van 1 ZKH. Doel: 1 aanlevering werkend krijgen in FHIR. 
- Thom: 2 kanten op gaan, nu: DSG 1.5 hetzelfde met de DSG alleen met FHIR erbij. Ook carte blanche werken, opnieuw dingen bekijken of ze anders kunnen. Kritisch kijken: wat willen we ermee? Hoe pakken we bepaalde dingen aan, schaalbaar maken. 
- Tommy: vanaf de grond aan opnieuw beginnen. 2 grote vragen: weinig info over te vinden, vertaling van onze datasetdefinities naar FHIR? wat leveren we uiteindelijk op, casus specifiek maken, bv. IBD, met deze data elementen. Hiernaar toe bewegen.  In- en output vaststellen. 
- Bram: ik verwacht dat we een soort DSG gaan bouwen die FHIR slikt en FHIR ophoest, meer als API i.p.v. command line application. De huidige DSG is niet echt een command line application. Het wordt een uitdaging om 100% FHIR compatibel te krijgen, 80% is makkelijk waarschijnlijk. Wat verstaan we onder FHIR compatibel? Moeilijk antwoord: kan zijn: FHIR api compatibel, of FHIR modelling. Diverse FHIR implementaties ondersteunen verschillende aspecten in mindere en meerdere waarde. 
Discussie of we extensies moeten gaan aanmaken. 
- Floortje: graag iets willen opleveren waar de hoofd-BI-ers blij van worden, van yes dat we dit willen gaan gebruiken. Schaalbaar ook naar andere ziekenhuizen. Makkelijk in gebruik, bewust documenteren. 



**Brainstormsessie als input voor PvE**
Grootste tekortkomingen van de huidige DSG, geen doel om alles opnieuw te schrijven.
-	Geen reviewproces van gebruikers ingebed. 
-	Copy paste
-	weinig object orientated programming flavour (aangepast aan Go); dus schalen en bijhouden van code is moeizaam
-	missende test suite
Veel herhaalde code, dus simpele aanpassingen zijn veel knip en plak werk
-	Input/output alles op model instance level ipv als gehele file
-	Teveel dingen in 1 methode
-	multi functional functions
-	Uitvraag van datamodel per patient ipv cohort, vb. 19u 1 DSD data ophalen.
-	inconsistent naming
-	niet 1 waarheid ( meerdere keren dezelfde definities), nu 1 waarheid en afleidingen daarvan met de hand gemaakt, is fout gevoelig. 
-	dubbele code
-	wel concurrent queries maar niet de rest van de verwerking
-	debug categorien ( welke informatie wil ik zien) – bv. laat aan verificatie logging zien. 
-	push vs pull cxd.se03e
-	releasen naar ziekenhuizen toe. Pull push mechanisme release? Zkh kan kiezen met welke release versie er wordt gebruikt om data aan te leveren. Idee: docker images, voorwaarde: geen gesloten image, onderscheid: applicatie / query / configmaps?
-	csv;s openen in VS code is niet leuk, Jeen tipt: Excel viewer.
-	geen FHIR input (via API)
-	geen FHIR output
-	gebruiksvriendelijkheid
-	traag
-	te veel herhaalde code, Bram dacht CTRL+C CTRL+V 
-	platte structuren weer minder plat proberen te maken met talloze koppeltabellen die ellelang zijn (csv’s). 
-	Inzicht in performance ( wat duurt er nou precies zo lang)
-	Inzicht logging (dashboard is nu alleen centraal zichtbaar) verificatie van te voren uitvoeren, voordat er data wordt aangeleverd, alternatief als powerbi voor resultaat verificatie?
-	Doorlooptijden over het algemeen heel snel, af en toe een dipje (oorzaak nog niet kunnen vinden). 
-	DSG blijft niet hangen, als er iets fout gaat, dan gaat het fout. 


Behouden: (denkt Bram):
-	weinig impact (Jeen bevestigd)
-	betrouwbaar (Jeen bevestigd)
-	query configuratie
-	lead/co-lead verantwoordelijk voor transformatie naar FHIR, lokaal kleine aanpassingen doorvoeren, aangepast aan de eigen bron. Minder relevant voor Epic? Want daar FHIR API gebruiken? Er zijn verschillen in output van FHIR Api’s.  Ondersteunen verschillende source modellen, gebruikers mogelijkheid geven om te mappen naar een target FHIR model. 

Stoppen: 
-	geaggregeerde uitkomsten / geautomatiseerde SB route (nemen we niet mee!). 

Verbeteren:
-	NTS? Moeten alle codes niet gewoon in de DSD hangen? Zelf in control en syncen?
-	Valuesets nu dubbel

Programma van eisen op hoofdlijnen
•	Schaalbaar
•	Pull vs Push
Functioneel ontwerp
Proces beschrijving
Technisch ontwerp
Overzicht van uitgangspunten, eisen die daar uit volgen, als startpunt

Use case IBD BGZ? want Health RI wil deze dataset in FHIR output en vraagt dit aan Cumuluz. 
Hoog over processen, uitwerken in procesbeschrijvingen per stap: 
Als ziekenhuislid wil ik data gaan aanleveren, ik start de installatie. 
Als ziekenhuislid wil ik IBD data gaan aanleveren op HIPS t.b.v. SBB IBD. 

06-03-2024
 

Procesbeschrijvingen: 
-	Downloaden van een applicatie
-	Bijwerken van een applicatie
-	Opstarten van de applicatie 
-	Configureren van de applicatie
-	ZKH geeft aan IBD-ready-voor test (met verificatie errors)
-	ZKH geeft aan IBD-ready-voor prod (met verificatie errors) – deze data stroomt automatisch
-	ZKG geeft aan IBD-ready-voor lokaal (met verificatie errors)
-	Handmatige actie bij een release prod
-	Verschillende type calls (pull):
o	Test / prod / lokaal
o	Per dataset
o	Per model binnen de dataset? (voor lokaal – call vanuit MST)
-	Wie kan calls sturen?
-	Type calls die kunnen worden verstuurd?
-	Inhoud van een call? Gebaseerd op een dataset, data minimalisatie!
-	Antwoord op een call? 
-	Op kunnen vragen welke DSD’s worden al ondersteund?
-	Een ZKH moet ook DSD kunnen toevoegen (schaalbaarheid). 
-	Open repo (code van de applicatie en t.b.v. schaalbaarheid – anderen ook in werken)
-	Gesloten repo
o	queries voor de data extractie en vervolgens transformatie naar FHIR
o	of: vertaalslag naar FHIR al bij de bron, dan alleen logica nodig. 
o	Willekeurige source transformatie naar FHIR (PvE)

-	Opzetten vertrouwensband aanvrager + antwoorder
o	Autorisatie / authenticatie – Inloggen op de service
o	Gebruikersbeheer / Beveiliging
o	Call afvuren richting ziekenhuis
o	Antwoord op de call vanuit het ziekenhuis

# 06-02-2024 Requirements vanuit de FHIR Brainstormsessie
* Push vs Pull | van Push naar Pull FHIR API _(14-3 check!)_
* Federatief _(14-3 buiten scope van MVP, evt. binnen scope van Plugin deeltraject, parkeren in afwachting van vantage6)_
* Durf te kiezen _(14-3 check!)_
* Nictiz? Hoe omgaan met ZIBS/SIM on FHIR _(14-3 hebben we een eigen SIM package nodig? Nu nog wel, voor in het achterhoofd)_
* Common data model vs Kwaliteit _(14-3 we starten nu met ons common data model, wel mogelijkheid om met extra mapping datakwaliteit te verhogen)_
* Betere uniforme registratie m.b.v. leverancier _(14-3 buiten scope van MVP)_
* Leverancier = middel _(14-3 FENIX is een tussenoplossing, omdat het middel onvoldoende faciliteert)_
* Efficiëntie in oplossing, 1 plek logica _(14-3 check!)_
* Datasetgenerator liefst als module in bron _(14-3 buiten scope van MVP)_
* 100% FHIR of het past FHIR of FHIR uitbreiden _(14-3 check!)_
* AI gebruiken voor ongestructuurde data onsluiting of voor afleidingen _(14-3 buiten scope van MVP, evt. binnen scope van Plugin deeltraject, parkeren in afwachting van vantage6)_
* Minimale inspanning voor (nieuwe) extracties _(14-3 check!)_
* Releases op elkaar afstemmen van bron _(14-3 check?)_
* Releases op elkaar afstemmen van extractietool _(14-3 check?)_
* Lokaal ook makkelijk beschikbaar ongeanonimiseerd _(14-3 check!)_
* Changes duidelijk vindbaar _(14-3 check!)_
* Eenduidige standaard _(14-3 check!)_
* Invulling FHIR profiel vrijheid per ziekenhuis _(14-3 check, endpoints zelf te modelleren!)_
* Inhoudelijk moeten ook landelijke afspraken worden gemaakt _(14-3 scope Nicitz/Cumuluz)_
* Om gaan met andere databronnen _(14-3 check!)_
* Inkoop vs open source _(14-3 MVP nu open source)_
* Privacy / Juridische schaalbaar _(14-3 bronhouder verantwoordelijk voor bescherming van data)_
* Voldoen aan wetgeving  _(14-3 bronhouder verantwoordelijk voor bescherming van data)_
* Gebruikersvriendelijk  _(14-3 check!)_
* Hergebruik / zo efficiënt mogelijk  _(14-3 check!)_

* Beginpunt = Bronnen
* Eindpunt = dataset



