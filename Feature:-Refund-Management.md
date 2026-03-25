<div style="font-family: sans-serif; max-width: 800px; line-height: 1.6; color: #333;">

  <p style="background-color: #fff9eb; padding: 15px; border-left: 5px solid #f39c12; font-style: italic;">
    <strong>Description:</strong> This feature handles the lifecycle of refund operations, from the initial guest request to final administrative processing.
  </p>

  <hr style="border: 0; height: 1px; background: #eee; margin: 20px 0;">

  <div style="margin-bottom: 25px;">
    <h3 style="color: #d35400;">Request Refund</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> a guest has a canceled reservation eligible for a refund.</li>
      <li><strong>When</strong> the client calls <code style="background: #fdf2e9; padding: 2px 5px;">POST /refunds</code> with the reservation ID.</li>
      <li><strong>Then</strong> the client receives status code of <strong>201 Created</strong>.</li>
      <li><strong>And</strong> the refund request is recorded as <strong>Pending</strong>.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #d35400;">Approve Refund</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> a pending refund request exists.</li>
      <li><strong>When</strong> the administrator calls <code style="background: #fdf2e9; padding: 2px 5px;">PUT /refunds/{id}/approve</code>.</li>
      <li><strong>Then</strong> the administrator receives status code of <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the refund status is updated to <strong>Approved</strong>.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #d35400;">Process Refund</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> an administrator has approved a refund request.</li>
      <li><strong>When</strong> the system processes the transaction via <code style="background: #fdf2e9; padding: 2px 5px;">PUT /refunds/{id}/process</code>.</li>
      <li><strong>Then</strong> the API returns status code of <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the refund status is marked as <strong>Completed</strong>.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #c0392b;">Reject Refund Request (Ineligible)</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> a reservation is not eligible for a refund (e.g., past the deadline).</li>
      <li><strong>When</strong> the client calls <code style="background: #fdeaea; padding: 2px 5px;">POST /refunds</code> with the reservation ID.</li>
      <li><strong>Then</strong> the response status code should be <strong>400 Bad Request</strong>.</li>
      <li><strong>And</strong> an error message is returned explaining the ineligibility.</li>
    </ul>
  </div>

</div>