# AutoLoc associations

The UML uses English names. The Java classes keep the names from Lab 1.

| Association | Fetch | Cascade | Reason |
| --- | --- | --- | --- |
| Agency to Vehicle | LAZY | None | Read the fleet only when needed. Vehicles can move to another agency. |
| Agency to Employee | LAZY | None | Agency details do not need a staff list. Employees can transfer. |
| Vehicle to Equipment | LAZY | None | Load options on demand. Several vehicles share the same equipment. |
| Customer to Reservation | LAZY | PERSIST | Skip the history when reading a profile. Save new bookings with the customer and keep past bookings. |
| Reservation to Vehicle | LAZY | None | Booking dates can be read alone. The vehicle already exists. |
| Reservation to Contract | LAZY | ALL | A booking may have no contract yet. Its own contract follows its lifecycle. |
| Contract to Payment | LAZY | ALL and orphanRemoval | Load payments for billing. Deleting a contract or removing a payment from its list removes the dependent rows. |
| Vehicle to Maintenance | LAZY | PERSIST | Skip service history when listing cars. Save new entries with the car and keep the history. |

Reverse links use LAZY and no cascade. A payment must never delete its contract.
Paiement.contrat owns contrat_id_contrat. Initially only a payment can reach its contract.
Contrat.paiements uses mappedBy = "contrat" to read the same key in the other direction.
The join table vehicle_equipment contains vehicle_id and equipment_id.

In a temporary H2 test, loading a contract with LAZY left the payments unloaded until access.
EAGER loaded them immediately. Removing a payment and flushing left zero payment rows in both tests.
The final mapping uses LAZY. Access the list inside the transaction.
