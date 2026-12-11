## 20261211 11AM HL7 Belgium FHIR WG Workflow

#### Attendees 
* Dries Vanstappen
* Etienne Cantineau
* Hans De Keersmaecker
* José Costa Teixeira
* Karlien Erauw
* Marcelo Romero
* Morgane De coen
* Philippe Baise
* Lionel Cremer

#### Excused
* Alexis Van Zeveren
* Anne Nerenhausen 
* Cedric De Backer
* Emmanuelle Karagianis
* Hendrik Janssen
* Ivan Coppieters
* Jean-Michel Polfliet
* Morgane de Coen
* Marie-Alexandra Lambot
* Linse Matté
* Shauny Persy
* Yurrit Avonds
* Roel Barelds
* Steven Van den Berghe 
* Werner De Mulder

#### Agenda
* Context around this new WG
* Determine scope and use cases of this WG

#### Minutes
* continue work on short-lived/shortterm tasks
     * define use cases for this
     * medication use cases: cancellation of a medication request, completing a medication request, changing privacy provisions (consent)



* a new repository has been created: workflow, see here: https://github.com/hl7-be/workflow
* how to place an order, how to make dependencies b/w executions, FHIR has mechanism but they are very generic ; challenges on task status
* It is import to identify the problems in Belgium 
* For ReferralPrescription, a specific Task profiles exist already:
    * https://build.fhir.org/ig/hl7-be/referral/StructureDefinition-be-referral-task.html
    * https://build.fhir.org/ig/hl7-be/referral/StructureDefinition-be-performer-task.html
    * https://build.fhir.org/ig/hl7-be/referral/StructureDefinition-be-organization-task.html
* Need for medication prescription, see here: https://github.com/hl7-be/medication/issues/320
* Discussion: we need shortlived tasks with request changes

#### Next meeting: Friday 11 Dec at 11AM 