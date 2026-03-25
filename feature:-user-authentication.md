**Description:** This feature manages the security of the application by allowing users to securely register, log in, and log out of their accounts.

### User Registration
* **Given** the client provides valid registration details.
* **When** the client calls `POST /users/register`.
* **Then** the client receives a response status code of `201 Created`.
* **And** a new user account is created and persisted in the database.

### User Login
* **Given** the client provides valid login credentials.
* **When** the client calls `POST /users/login`.
* **Then** the client receives a response status code of `200 OK`.
* **And** the system returns an active authentication token.

### User Logout
* **Given** the client is currently logged in.
* **When** the client calls `POST /users/logout`.
* **Then** the client receives a response status code of `200 OK`.
* **And** the active authentication token is invalidated.