Description: This feature handles the processing, confirmation, and failure states of guest payments for their hotel reservations.

### Process Payment
Given the guest has a pending reservation.
When the client calls POST /payments with a valid payment amount.
Then the client receives a response status code of 201 Created.
And the payment status is set to "processing" in the system.
