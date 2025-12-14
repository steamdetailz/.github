# SteamDetailz – Domain Logic Documentation

*(Positive & Negative Scenarios)*

---

## 1. Purpose of This Document

This document defines **how the system behaves at the domain level**:

* What decisions are made
* In what order
* Under what conditions
* With what guarantees

It explicitly separates:

* **Automation (default path)**
* **Human intervention (edge cases)**

UI, API, and DB layers **must follow this behavior**, not invent their own logic.

---

## 2. Core Domain Principles (NON-NEGOTIABLE)

1. **No false promises to customers**
2. **Entitlement is always protected**
3. **Negative constraints override positive ones**
4. **Admin intervention is expected only in exceptional cases, not as a normal flow**
5. **Nothing is auto-cancelled silently**
6. **Every decision is auditable**

---

## 3. Availability Model (Global Rule)

Availability is **derived**, never stored.

A service is available **if and only if**:

```
Location access hours allow service
AND Location is NOT unavailable
AND Technician is allocated
AND Technician is NOT unavailable
AND Technician is free
```

This formula applies everywhere:

* Booking
* Scheduling
* Subscription validation
* Admin revalidation

---

## 4. Entities Involved (Conceptual)

* **User** → Customer / Technician / Admin
* **Service Location** → Society / Office
* **Vehicle** → Location-bound customer vehicle
* **Service** → What is performed
* **Subscription** → Commercial entitlement
* **Service Schedule** → Intent
* **Schedule Occurrence** → Promise
* **Booking** → Execution
* **Technician Allocation** → Where tech can work
* **Unavailability** → Where work cannot happen

---

## 5. POSITIVE SCENARIOS (+ve)

### 5.1 One-Time Booking (Happy Path)

#### Flow

1. Customer selects:

   * Vehicle
   * Service
   * Date & time
2. System validates availability (formula above)
3. Booking is created
4. Payment is completed
5. Technician performs service
6. Booking marked completed
7. Feedback collected

#### Guarantees

* Booking exists only if service is possible
* No booking without availability
* Payment always maps to a booking

---

### 5.2 Subscription Purchase (Happy Path)

Example:

> Monthly 4 washes, every Sunday

#### Step-by-Step Domain Logic

1. **Payment succeeds**
2. **Subscription is created**

   * Total washes = 4
   * Remaining washes = 4
3. **Service schedule is created**

   * Weekly
   * Sunday
4. **All schedule occurrences are generated upfront**

   * 4 Sundays
5. **All occurrences are validated**

   * Availability check passes
6. **Bulk entitlement reservation**

   * Remaining washes → 0
7. **Occurrences marked as RESERVED**
8. **Subscription becomes ACTIVE**
9. **Customer is confirmed**

#### Guarantees

* All 4 washes are guaranteed
* No week-by-week uncertainty
* Customer trust preserved

---

### 5.3 Booking Execution from Subscription

1. Upcoming reserved occurrence is picked
2. Technician is selected
3. Booking is created
4. Service is performed
5. Booking completed

❗ No entitlement deduction here
(It already happened during reservation)

---

## 6. NEGATIVE SCENARIOS (−ve)

Negative scenarios are expected in real-world operations and are handled safely without breaking customer guarantees.

Negative scenarios **do not break the system**.
They move the flow into **controlled admin intervention**.

---

### 6.1 Technician Unavailable (After Subscription Purchase)

**Scenario**
Technician takes sick leave on a reserved day.

#### Domain Behavior

* Allocation still exists
* Unavailability overrides allocation
* Occurrence cannot be booked automatically

#### System Action

* Occurrence marked: `needs_admin_action`
* Admin notified

#### Admin Options

* Assign another technician
* Adjust allocation window
* Reschedule occurrence

#### Guarantee

* Customer entitlement remains intact

---

### 6.2 Location Unavailability (Event / Restriction)

**Scenario**
Society blocks service on Sept 4 (8 AM–1 PM)

#### Domain Behavior

* Location access hours overridden
* Existing bookings / occurrences impacted

#### System Action

* Detect overlapping bookings & occurrences
* Mark them as `needs_admin_action`
* Raise admin alert

#### Admin Options

* Reschedule booking
* Reschedule occurrence
* Cancel booking (refund logic applies)

#### Guarantee

* No auto-cancellation
* Subscription not reduced unfairly

---

### 6.3 Partial Validation During Subscription Purchase (Edge Case)

**Scenario**
3 occurrences valid, 1 invalid (rare).

#### Domain Behavior

* Subscription enters `pending_fulfillment`
* Valid occurrences reserved
* Invalid occurrence flagged

#### Admin Role

* Fix availability
* Reschedule invalid occurrence
* Re-trigger validation

#### Activation Rule

> Subscription becomes ACTIVE **only when all occurrences are reserved**

---

### 6.4 Admin Changes After Booking Exists

**Scenario**
Admin changes:

* Access hours
* Allocation
* Unavailability

#### Domain Behavior

* Existing bookings are NOT auto-cancelled
* Impact is detected

#### System Action

* Flag affected bookings
* Require admin decision

---

### 6.5 Payment Success but Fulfillment Fails

**Scenario**
Payment captured, but admin cannot resolve availability.

#### Domain Behavior

* Subscription remains inactive
* No bookings are executed

#### Admin Options

* Refund
* Partial compensation
* Alternative scheduling

#### Guarantee

* Customer never loses money silently

---

## 7. State Machines (Conceptual)

### Subscription States

```
draft
→ pending_fulfillment
→ active
→ expired / cancelled
```

### Schedule Occurrence States

```
pending
→ reserved
→ booked
→ completed

pending / reserved
→ needs_admin_action
→ (revalidated) → reserved
```

### Booking States

```
pending_payment
→ confirmed
→ assigned
→ in_progress
→ completed

any → cancelled / expired
```

---

## 8. Admin Intervention Philosophy

Admin is:

* A **resolver**, not a bypass
* Cannot violate domain invariants
* Must always trigger revalidation

Admin actions **never**:

* Reduce entitlement silently
* Break audit trail
* Skip availability checks

---

## 9. WhatsApp Bot Role (Domain View)

* Stateless UI layer
* Drives user flow
* Stores conversational context
* Makes **zero business decisions**

All decisions pass through:

> Domain services

---

## 10. Domain Invariants (MUST BE ENFORCED)

1. Remaining washes never go negative
2. Booking requires availability
3. Reserved occurrence must exist before booking
4. Unavailability overrides availability
5. Vehicle location is immutable
6. Admin changes always trigger revalidation
7. Customer confirmation only after guarantees are met

---

## 11. Error Handling Strategy

* Fail early
* Fail explicitly
* Pause instead of rollback when human decision is needed
* Never partially confirm to customer

---

## 12. Final Summary (Executive View)

> The domain layer exists to **protect promises**, not to optimize flow speed.
> Automation is the default.
> Human intervention exists only for real-world exceptions.
> No data is destroyed.
> No customer is misled.

---

## 13. Implementation Readiness

This domain document is now ready to be used for:

* API implementation
* Azure Functions workflows
* EF Core services
* Admin UI flows
* Automated tests

