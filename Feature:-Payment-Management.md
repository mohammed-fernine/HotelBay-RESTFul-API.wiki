<div style="font-family: sans-serif; max-width: 800px; line-height: 1.6; color: #333;">
  
  <p style="background-color: #f8f9fa; padding: 15px; border-left: 5px solid #3498db; font-style: italic;">
    <strong>Description:</strong> This feature handles the processing, confirmation, and failure states of guest payments for their hotel reservations.
  </p>

  <hr style="border: 0; height: 1px; background: #eee; margin: 20px 0;">

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">Process Payment</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> the guest has a pending reservation.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">POST /payments</code> with a valid payment amount.</li>
      <li><strong>Then</strong> the client receives a response status code of <strong>201 Created</strong>.</li>
      <li><strong>And</strong> the payment status is set to "processing" in the system.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">Confirm Payment</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> a payment attempt is successful.</li>
      <li><strong>When</strong> the system calls <code style="background: #eef; padding: 2px 5px;">PUT /payments/{id}/confirm</code>.</li>
      <li><strong>Then</strong> the system returns a response status code of <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the reservation state changes to "confirmed".</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #c0392b;">Handle Payment Failure</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> the client provides invalid payment details.</li>
      <li><strong>When</strong> the client calls <code style="background: #fee; padding: 2px 5px;">POST /payments</code>.</li>
      <li><strong>Then</strong> the client receives a response status code of <strong>400 Bad Request</strong>.</li>
      <li><strong>And</strong> the reservation remains in a "pending" state.</li>
    </ul>
  </div>

</div>