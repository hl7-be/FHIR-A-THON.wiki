## 20261112 9AM HL7 Belgium WG Core/Patient Dossier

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
* Roel Barelds
* Tim Bogaert
* Tom Andries
* Tomas Geens
* Werner De Mulder
* Yurrit Avonds

#### Agenda
* BeEncounter & BeEpisodeOfCare: feedback on logical model & FHIR profile
* BeCareTeam/Plan: update 
* Resolution of issues on Allergy careset
* FHIR profile on BeScoreResult: review as some issues needed to be resolved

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
    * test cases in pdf version are OK but not on the test 



#### Next meeting date: additional meeting on Monday 23 November 9AM (week 16-20 Nov is not possible due to HL7 EU WGM)

#### Agenda next meeting: 
* presentation of BusDoc on careset Lifestyle: 26 Nov by Alexandre - repo: patient-dossier 
* CareTeam: are issues 28 and 35 being acted upon ? is a BeRelatedPerson being created in core? 
* update on BeEncounter and BeEpisodeOfCare (in core-clinical): FHIR profile moved to main? publication date ETA ?
* Resolution of new issues in patient-dossier and in core-clinical
* discuss way of working forward with the Allergy careset - https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG - to plan as from mid August
* update on BeGoal: will RIZIV-INAMI include this ?