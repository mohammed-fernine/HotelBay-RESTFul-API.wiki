**Description:** This feature enables guests to safely create, view, and cancel reservations, as well as check room availability for specific dates.

### Create Booking
* **Given** the client is authenticated as a guest.
* **When** the client calls `POST /bookings` with valid reservation details.
* **Then** the client receives a response status code of `201 Created`.
* **And** the pending booking is saved in the system.

### Cancel Booking
* **Given** the guest has a confirmed reservation.
* **When** the client calls `PUT /bookings/{id}/cancel`.
* **Then** the client receives a response status code of `200 OK`.
* **And** the reservation is marked as "canceled" in the database.

### View Booking Details
* **Given** the guest has an existing reservation.
* **When** the client calls `GET /bookings/{id}`.
* **Then** the client receives a response status code of `200 OK`.
* **And** the system returns the complete reservation details.

### List User Bookings
* **Given** the client is authenticated as a guest.
* **When** the client calls `GET /users/{userId}/bookings`.
* **Then** the client receives a response status code of `200 OK`.
* **And** the system returns a list of all the user's reservations.

### Check Room Availability
* **Given** the user provides specific check-in and check-out dates.
* **When** the client calls `GET /rooms/availability`.
* **Then** the client receives a response status code of `200 OK`.
* **And** the system returns a list of available rooms for those dates.