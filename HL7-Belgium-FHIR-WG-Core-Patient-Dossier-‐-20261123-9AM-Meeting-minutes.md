## 20261123 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Alexandere Cid Margues
* Alexis Van Zeveren
* Anne Nerenhausen 
* Brecht Van Vooren
* Dominiek Leclerq 
* Etienne Cantineau
* Hanne Vuegen 
* Hans De Keersmaecker
* Ivan Coppieters
* José Costa Teixeira
* Karlien Erauw
* Kris Remory
* Marie-Alexandra Lambot
* Philippe Baise
* Roel Barelds
* Steven Van den Berghe 
* Tak Hoo Chak
* Toon Keersmaekers
* Veerle Michiels
* Vincent Jeunen

#### Excused
* Annabel Dompas
* Arne Van Gelder
* Benny Verhamme
* Brian Thieren
* Cédric Louis
* Jean-Michel Polfliet
* Joost Fierens
* Karen Jutten
* Loïc Carlier
* Marcelo Romero-Cors
* Maxime Caucheteur
* Maximilien Dheygere
* Morgane de Coen
* Laurens Sebrechts
* Quinten Spillemaeckers
* Tim Bogaert
* Tom Andries
* Tomas Geens
* Werner De Mulder
* Yurrit Avonds

#### Agenda
* BeEncounter & BeEpisodeOfCare: all ok for publication
* BeCareTeam/Plan: update before moving to publication - repo
* Resolution of issues on Allergy careset
* FHIR profile on BeScoreResult: review as some issues needed to be resolved
* Presentation of business documentation of careset LifeStyle

#### Minutes
* BeEncounter and BeEpisodeOfCare: will be merged to the main branch but there are some issues pending:
     * includes change on BeProcedure RecordedDate: WG agrees to use the Belgian extension
     * see issues 188, 178, 194, 193 in https://github.com/hl7-be/core-clinical/issues/
     * issue 193: 1**1 on encounter: cannot be changed, but encounter class can be modified to 1..* so BusDoc has to be changed from 
     * issue 191: was already agreed upon
     * issue 159-160-161-162: body site should be added as required binding for clinical observation
     * issue 186: needs to go through FHIR validation meeting

* Update BeCareTeam & CarePlan
    * latest BusDoc available here https://github.com/hl7-be/patient-dossier/issues/18 (dependency removed) as asked in issue 35
    * patient-care repo to remove but this also includes BeGoal 

* Starting resolution on allergy issues
* https://github.com/hl7-be/allergy/issues/133: 
    * test cases in pdf version are OK but not on the test 
    * talking about RelatedPerson: in Netherlands there is a ZIB on this
* https://github.com/hl7-be/allergy/issues/114: edit/delete
    * implementers need guidance on some cases

#### Next meeting date: additional meeting on Monday 23 November 9AM (week 16-20 Nov is not possible due to HL7 EU WGM)

#### Agenda next meeting: 
* Continuation of resolution of issues on Allergy careset - https://github.com/hl7-be/allergy/issues
* presentation of BusDoc on careset Lifestyle: 26 Nov by Alexandre - repo: patient-dossier 
* BeCareTeam/Plan: repo patient-care update 
* update on BeEncounter and BeEpisodeOfCare (in core-clinical) & BeCareTeam/Plan: FHIR profile moved to main? publication date ETA ?
* Resolution of new issues in patient-dossier and in core-clinical
* update on BeGoal: will RIZIV-INAMI include this ?