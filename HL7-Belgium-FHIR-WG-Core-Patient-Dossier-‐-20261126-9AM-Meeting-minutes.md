## 20261126 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Alexandere Cid Margues
* Alexis Van Zeveren
* Annabel Dompas (partially)
* Anne Nerenhausen 
* Brecht Van Vooren (partially)
* Brian Thieren
* Dominiek Leclerq 
* Etienne Cantineau
* Hans De Keersmaecker
* Ivan Coppieters
* Joeri Holtzem
* Joost Fierens (partially)
* José Costa Teixeira
* Karlien Erauw
* Kris Remory
* Linse Matté
* Marcelo Romero-Cors
* Marie-Alexandra Lambot
* Philippe Baise
* Roel Barelds (partially)
* Tomas Geens
* Toon Keersmaekers
* Vincent Jeunen

#### Excused
* Arne Van Gelder
* Benny Verhamme
* Cédric Louis
* Hanne Vuegen 
* Jean-Michel Polfliet
* Karen Jutten
* Loïc Carlier
* Maxime Caucheteur
* Maximilien Dheygere
* Morgane de Coen
* Laurens Sebrechts
* Quinten Spillemaeckers
* Steven Van den Berghe 
* Tak Hoo Chak
* Tim Bogaert
* Tom Andries
* Veerle Michiels
* Werner De Mulder
* Yurrit Avonds

#### Agenda
* Presentation of business documentation of careset LifeStyle
* Resolution of issues on Allergy careset
* BeEncounter & BeEpisodeOfCare: all ok for publication
* BeCareTeam/Plan: update before moving to publication - repo
* FHIR profile on BeScoreResult: review as some issues needed to be resolved


#### Minutes
* Discussing issue on the build of Care Team: https://github.com/hl7-be/patient-care/issues/50 and 48 - WG agrees and status moved to resolved
* Presentation of business documentation of careset LifeStyle: see BusDoc here https://github.com/hl7-be/patient-dossier/issues/37
    * logical model: https://build.fhir.org/ig/hl7-be/lifestyle/branches/lifestyle/en/StructureDefinition-BeModelLifestyle.html
    * profile here: https://build.fhir.org/ig/hl7-be/lifestyle/branches/lifestyle/en/StructureDefinition-be-observation-lifestyle.html

* Starting resolution on allergy issues

* Allergy that has been recorded in the past does not have a Snomed CT code, at RSW end this is mandatory. We will have to decide how to deal with this. 
    * GP soft indicate that the GP refset is not sufficient complete 
    * what if this is an allergy related to medication/ATC code
    * allergies are codes at all ends, not only by GP soft
    * GP refset has not been maintained as it is considered for a transition phase to move to the use of Snomed CT. Up until then there is a need to have an updated GP refset 
    * the option to use of free text is there to add additional information; guidance here will have to be added
    * mapping has a specific purpose                                                                

* https://github.com/hl7-be/allergy/issues/133: 
    * test cases in pdf version are OK but not on the test server
    * talking about RelatedPerson: in Netherlands there is a ZIB on this - do we go ahead with creating a profile BeRelatedPerson with a limited valueset. An analysis has to be done on the impact on other caresets by RIZIV BeSafeShare team. Other caresets can go ahead with using RelatedPerson

* https://github.com/hl7-be/allergy/issues/114: edit/delete
    * implementers need guidance on some cases

#### Next meeting date: Thursday 3 December 9AM

#### Agenda next meeting: 
* Continuation of resolution of issues on Allergy careset - https://github.com/hl7-be/allergy/issues
* presentation of BusDoc on careset Lifestyle: 26 Nov by Alexandre - repo: patient-dossier 
* BeCareTeam/Plan: repo patient-care update 
* update on BeEncounter and BeEpisodeOfCare (in core-clinical) & BeCareTeam/Plan: FHIR profile moved to main? publication date ETA ?
* Resolution of new issues in patient-dossier and in core-clinical
* update on BeGoal: will RIZIV-INAMI include this ?