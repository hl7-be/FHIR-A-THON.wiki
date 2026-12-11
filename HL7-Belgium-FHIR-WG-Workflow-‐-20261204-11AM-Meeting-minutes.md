## 20261204 11AM HL7 Belgium FHIR WG Workflow

to be ADJUSTED !!
#### Attendees 
* Bart Rondou
* Cedric De Backer
* Dries Vanstappen
* Etienne Cantineau
* Hans De Keersmaecker
* José Costa Teixeira
* Karlien Erauw
* Lionel Cremer
* Marcelo Romero
* Philippe Baise
* Veerle Michiels

#### Excused
* Jean-Michel Polfliet
* Morgane de Coen
* Marie-Alexandra Lambot
* Roel Barelds
* Steven Van den Berghe 
* Werner De Mulder

#### Agenda
* Determine scope and use cases of this WG

#### Minutes
* continue discussion on common workflows and short-lived / shortterm task for the medication prescription
* discussing guidance from HL7 international and FHIR workflows and cancelling & modifying orders: Jose introduces the HL7 Clinical Order Workflows guidance as the basis for Belgium’s common workflow mechanisms, including request ownership, coordination, fulfilment, cancellation, and status changes; the group agreed to review and refine the guidance rather than create separate local patterns. The guidance distinguishes the original Request from Tasks used to communicate workflow actions. A Coordination Task tracks fulfilment throughout its lifecycle, while dedicated Tasks ask the other party to cancel fulfilment or change the Request status.
* Discussing [build.fhir.ig/fhir-cow-ig/branches/main/en/](https://build.fhir.org/ig/HL7/fhir-cow-ig/branches/main/en/)
* Follow-up needed on 
     * Workflow Guidance Updates: Update the workflow guidance to distinguish placer and fulfiller cancellation options, document the status-change request and status-reason handling, and add the corresponding request tables.
     * Coordination Task Cancellation: Clarify in the guidance that, once a coordination task is in progress, the placer must use a fulfillment-cancellation request rather than canceling the coordination task directly.
     * Reservation Workflow: Document how the reservation use case fits the workflow, including fulfiller selection, coordination-task status transitions, and cancellation while the task is not yet in progress. 
     * Patient-Initiated Requests: Define how patient- or citizen-initiated cancellation requests are represented when submitted through a pharmacy, placer, representative, or portal, including how the initiating patient is recorded. 

#### Next meeting: Friday 11 Dec at 11AM 