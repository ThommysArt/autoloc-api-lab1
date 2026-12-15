# AutoLoc fetch and cascade strategy

## Contract ↔ Payment

| Association | Fetch | Cascade | Justification |
|---|---|---|---|
| `Contrat.paiements` → `Paiement` | `LAZY` | `ALL` + `orphanRemoval = true` | `Paiement` owns the foreign key through `paiement.contrat`. A payment has no independent lifecycle: it is created, changed and removed with its contract. Keeping the collection lazy avoids loading payments whenever a contract is read. |

The owning side is `Paiement.contrat` (`@ManyToOne`). The inverse side is `Contrat.paiements` (`@OneToMany(mappedBy = "contrat")`). `Contrat.addPaiement` keeps both sides synchronized.

## Remaining associations

| Association | Owning side / mapping | Fetch | Cascade | Justification |
|---|---|---|---|---|
| `Agence.vehicules` ↔ `Vehicule.agence` | `Vehicule` owns the foreign key (`@ManyToOne`) | `LAZY` on both sides | None | A vehicle can survive deletion or reassignment of its agency, so deletion must not cascade. Collections remain lazy to avoid loading every vehicle with an agency. |
| `Agence.employes` ↔ `Employe.agence` | `Employe` owns the foreign key (`@ManyToOne`) | `LAZY` on both sides | None | Employees have their own lifecycle and should not be deleted automatically with an agency. Lazy loading keeps agency reads lightweight. |
| `Vehicule.equipements` ↔ `Equipement` | `Vehicule` owns the `vehicle_equipment` join table (`@ManyToMany`) | `LAZY` | None | Equipment is shared between vehicles and has an independent lifecycle. A `Set` prevents duplicate links in the join table. |
| `Client.reservations` ↔ `Reservation.client` | `Reservation` owns the foreign key (`@ManyToOne`) | `LAZY` | `PERSIST` on `Client.reservations` | A new reservation can be persisted from its client graph, but updates/removals remain explicit to avoid accidental data loss. The collection is lazy because a client may have many reservations. |
| `Reservation.vehicule` | `Reservation` owns the foreign key (`@ManyToOne`) | `LAZY` | None | The vehicle must already exist independently; reservation operations must not create, modify or delete vehicles implicitly. |
| `Reservation.contrat` ↔ `Contrat.reservation` | `Contrat` owns the foreign key (`@OneToOne`) | `LAZY` | `ALL` on `Reservation.contrat` | A contract depends on its reservation. Cascading all operations from the reservation side keeps the dependent contract synchronized, while `Contrat` remains the owning side that stores `id_reservation`. |
| `Vehicule.maintenances` ↔ `Maintenance.vehicule` | `Maintenance` owns the foreign key (`@ManyToOne`) | `LAZY` | `PERSIST` on `Vehicule.maintenances` | A maintenance record can be persisted with its vehicle, but vehicle updates/removals must not implicitly alter maintenance history. The collection is lazy because maintenance history can grow. |

## General rule applied

- Collections use `FetchType.LAZY`.
- Single-valued associations use `FetchType.LAZY` unless the related object is always required.
- `CascadeType.ALL` is used only where the child has no meaningful independent lifecycle.
- `orphanRemoval` is used only for contract payments, where removing a payment from the contract collection means the payment should be deleted.
- No `@Data` annotation is used on entities because generated `equals`, `hashCode` and `toString` methods can recurse on bidirectional associations.
