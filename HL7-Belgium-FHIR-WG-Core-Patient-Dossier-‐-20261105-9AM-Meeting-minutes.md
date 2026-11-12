## 20261105 9AM HL7 Belgium WG Core/Patient Dossier

#### Attendees 
* Alexis Van Zeveren
* Anne Nerenhausen 
* Dominiek Leclerq 
* Etienne Cantineau
* Hanne Vuegen (partially)
* Hans De Keersmaecker
* Jean-Michel Polfliet
* Joost Fierens
* José Costa Teixeira
* Karlien Erauw
* Marcelo Romero-Cors (partially)
* Marie-Alexandra Lambot
* Maxime Caucheteur
* Maximilien Dheygere
* Philippe Baise
* Sam Jocqué
* Steven Van den Berghe 
* Tomas Geens
* Toon Keersmaekers
* Vincent Jeunen
* Werner De Mulder

#### Excused
* Annabel Dompas
* Arne Van Gelder
* Benny Verhamme
* Brian Thieren
* Cédric Louis
* Ivan Coppieters
* Karen Jutten
* Kris Remory
* Loïc Carlier
* Morgane de Coen
* Laurens Sebrechts
* Quinten Spillemaeckers
* Roel Barelds
* Tak Hoo Chak
* Tim Bogaert
* Tom Andries
* Veerle Michiels
* Yurrit Avonds

#### Agenda
* BeCareTeam/Plan: update 
* FHIR profile on BeScoreResult: review as some issues needed to be resolved
* BeEncounter & BeEpisodeOfCare: feedback on logical model & FHIR profile
* Resolution of issues

#### Minutes
* Review valueset for Participant Role for BeCareTeam
    * available https://github.com/hl7-be/patient-dossier/issues/18
* Discussing issue https://github.com/hl7-be/patient-dossier/issues/35 on BeCareTeam
    * for CarePlan a CareTeam will perform the treatment, a CareTeam can perform multiple CarePlans which will cause inconsistency, it would be up to the business to decide on this (there is upcoming legislation, referring to the patient's fixed careteam

* Discussing issue https://github.com/hl7-be/patient-dossier/issues/28: some changes are necessary 

* BeEncounter and BeEpisodeOfCare: will be merged to the main branch
     * business documentation is available here: https://github.com/hl7-be/core-clinical/issues/139 , version 0.9
     * model is available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-BeModelEncounter.html
     * profile is available here: https://build.fhir.org/ig/hl7-be/core-clinical/branches/encounter/en/StructureDefinition-be-encounter.html
     * it is dependent on CareTeam & BeEpisodeOfCare, therefor looking into BeEpisodeOfCare
     * diagnosis (in Episode of Care): pre-adopt 5R element as extension or using the BE extension, WG decides to use the BE extension - is applica
     * discussing issue https://github.com/hl7-be/core-clinical/issues/173: extension has to be on condition
     * Encounter has a reference to Episode of Care, which is not so urgent to publish but it is ready for publication ; we discuss to move to publication without need to implement. Therefore we have to remove the MustSupport for EpisodeOfCare in BeEncounter. 
     * references in BeEncounter to BeEpisodeOfCare: discussing possibility to add status "experimental" which is not possible. Adding maturity would mean if we add maturity in every resource which would mean a republication of all resources, which is not an option. We will add a textual warning "as per the Belgian eHealth roadmap it is not meant to be implemented" and move to publication. 
     * BeEncounter: BeObservation has been changed to BeClinicalObservation
     * BeEncounter: reference to BeCareTeam and BeCarePlan has been changed
--> plan: publication of BeEncounter (more urgent as used in eBirth), BeEpisodeOfCare (not so urgent), BeCareTeam and BeCarePlan will go together
     * final review of BeEncounter: WG agrees 


* BeCareTeam & BeCarePlan: publication is not urgent, date will be decided later
     * When will BeGoal included in the work with BeCareTeam and BeCarePlan? This is not urgent, there is a link with Born in Belgium, for which integration for mid 2027: RIZIV will start working on BusDoc, ETA TBC
     * valueset for PractionerRole has been worked on by RIZIV-INAMI and was checked with NRC regarding Snomed CT: issue 18 on github/patient-dossier
     * BeGoal: will RIZIV-INAMI include this? it is on the roadmap but BusDoc are not ready, very similar to the int'l profile

#### Next meeting date: 12 November 9AM

#### Agenda next meeting: 
* CareTeam: are issues 28 and 35 being acted upon ? is a BeRelatedPerson being created in core? 
* update on BeEncounter and BeEpisodeOfCare (in core-clinical): FHIR profile moved to main? publication date ETA ?
* Resolution of new issues in patient-dossier and in core-clinical
* discuss way of working forward with the Allergy careset - https://github.com/hl7-be/allergy/issues: plan when to relaunch allergy WG - to plan as from mid August
* update on BeGoal: will RIZIV-INAMI include this ?