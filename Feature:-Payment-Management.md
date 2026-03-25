**Description:** This feature handles the processing, confirmation, and failure states of guest payments for their hotel reservations.

### Process Payment
* **Given** the guest has a pending reservation.
* **When** the client calls `POST /payments` with a valid payment amount.
* **Then** the client receives a response status code of `201 Created`.
* **And** the payment status is set to "processing" in the system.

### Confirm Payment
* **Given** a payment attempt is successful.
* **When** the system calls `PUT /payments/{id}/confirm`.
* **Then** the system returns a response status code of `200 OK`.
* **And** the reservation state changes to "confirmed".

### Handle Payment Failure
* **Given** the client provides invalid payment details.
* **When** the client calls `POST /payments`.
* **Then** the client receives a response status code of `400 Bad Request`.
* **And** the reservation remains in a "pending" state.