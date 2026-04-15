 <div style="font-family: sans-serif; max-width: 800px; line-height: 1.6; color: #333;">

  <p style="background-color: #f4f0f7; padding: 15px; border-left: 5px solid #8e44ad; font-style: italic;">
    <strong>Feature: Room Management</strong><br>
    These scenarios allow administrators to manage individual physical rooms within specific hotels and allow users to find them.
  </p>

  <hr style="border: 0; height: 1px; background: #eee; margin: 20px 0;">

  <details style="margin-bottom: 15px; border: 1px solid #ebdef0; padding: 10px; border-radius: 5px;">
    <summary style="color: #6c3483; font-weight: bold; cursor: pointer;">Scenario: Create room</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> a hotel exists in the system.</li>
      <li><strong>When</strong> the administrator calls <code style="background: #f5eef8; padding: 2px 5px;">POST /hotels/{hotelId}/rooms</code> with identifier, type, capacity, and price.</li>
      <li><strong>Then</strong> the system should store the room information.</li>
      <li><strong>And</strong> associate the room with the hotel.</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #ebdef0; padding: 10px; border-radius: 5px;">
    <summary style="color: #6c3483; font-weight: bold; cursor: pointer;">Scenario: Update room information</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> a room exists in a hotel.</li>
      <li><strong>When</strong> the administrator calls <code style="background: #f5eef8; padding: 2px 5px;">PUT /rooms/{id}</code> with a new description or price.</li>
      <li><strong>Then</strong> the system should save the updated room information.</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #ebdef0; padding: 10px; border-radius: 5px;">
    <summary style="color: #6c3483; font-weight: bold; cursor: pointer;">Scenario: Delete room</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> a room exists in a hotel.</li>
      <li><strong>When</strong> the administrator calls <code style="background: #f5eef8; padding: 2px 5px;">DELETE /rooms/{id}</code>.</li>
      <li><strong>Then</strong> the room should be removed from the list of available rooms.</li>
      <li><strong>And</strong> past reservations should remain recorded.</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #ebdef0; padding: 10px; border-radius: 5px;">
    <summary style="color: #6c3483; font-weight: bold; cursor: pointer;">Scenario: Search rooms</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> multiple hotels and rooms exist in the system.</li>
      <li><strong>When</strong> a user calls <code style="background: #f5eef8; padding: 2px 5px;">GET /rooms/search</code> with filters like location, category, and price.</li>
      <li><strong>Then</strong> the system should return rooms that match the search criteria and are available.</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #ebdef0; padding: 10px; border-radius: 5px;">
    <summary style="color: #6c3483; font-weight: bold; cursor: pointer;">Scenario: View room details</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> a room exists in the system.</li>
      <li><strong>When</strong> a user calls <code style="background: #f5eef8; padding: 2px 5px;">GET /rooms/{id}</code>.</li>
      <li><strong>Then</strong> the system should return the room type, capacity, price, and description.</li>
    </ul>
  </details>

</div>


      
      