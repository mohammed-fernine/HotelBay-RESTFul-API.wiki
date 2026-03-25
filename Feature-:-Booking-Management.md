<div style="font-family: sans-serif; max-width: 800px; line-height: 1.6; color: #333;">
  
  <p style="background-color: #f8f9fa; padding: 15px; border-left: 5px solid #3498db; font-style: italic;">
    <strong>Description:</strong> This feature enables guests to safely create, view, and cancel reservations, as well as check room availability for specific dates.
  </p>

  <hr style="border: 0; height: 1px; background: #eee; margin: 20px 0;">

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">Create Booking</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> the client is authenticated as a guest.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">POST /bookings</code> with valid reservation details.</li>
      <li><strong>Then</strong> the client receives a response status code of <strong>201 Created</strong>.</li>
      <li><strong>And</strong> the pending booking is saved in the system.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">Cancel Booking</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> the guest has a confirmed reservation.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">PUT /bookings/{id}/cancel</code>.</li>
      <li><strong>Then</strong> the client receives a response status code of <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the reservation is marked as "canceled" in the database.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">View Booking Details</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> the guest has an existing reservation.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">GET /bookings/{id}</code>.</li>
      <li><strong>Then</strong> the client receives a response status code of <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the system returns the complete reservation details.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">List User Bookings</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> the client is authenticated as a guest.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">GET /users/{userId}/bookings</code>.</li>
      <li><strong>Then</strong> the client receives a response status code of <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the system returns a list of all the user's reservations.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">Check Room Availability</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> the user provides specific check-in and check-out dates.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">GET /rooms/availability</code>.</li>
      <li><strong>Then</strong> the client receives a response status code of <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the system returns a list of available rooms for those dates.</li>
    </ul>
  </div>

</div>