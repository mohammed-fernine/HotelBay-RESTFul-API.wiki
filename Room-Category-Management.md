   <div style="font-family: sans-serif; max-width: 800px; line-height: 1.6; color: #333;">

  <p style="background-color: #fff9f4; padding: 15px; border-left: 5px solid #e67e22; font-style: italic;">
    <strong>Feature: Room Category Management</strong><br>
    These scenarios allow administrators to define and manage different types of rooms (e.g., Deluxe, Suite) available across the hotel network.
  </p>

  <hr style="border: 0; height: 1px; background: #eee; margin: 20px 0;">

  <details style="margin-bottom: 15px; border: 1px solid #fcefe3; padding: 10px; border-radius: 5px;">
    <summary style="color: #d35400; font-weight: bold; cursor: pointer;">Scenario: Create room category</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> an administrator is authenticated.</li>
      <li><strong>When</strong> the administrator calls <code style="background: #fdf2e9; padding: 2px 5px;">POST /room-categories</code> with a name like "Single" or "Suite".</li>
      <li><strong>Then</strong> the system should store the new category.</li>
      <li><strong>And</strong> the response status code should be <strong>201 Created</strong>.</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #fcefe3; padding: 10px; border-radius: 5px;">
    <summary style="color: #d35400; font-weight: bold; cursor: pointer;">Scenario: Update room category</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> a room category exists in the system.</li>
      <li><strong>When</strong> the administrator calls <code style="background: #fdf2e9; padding: 2px 5px;">PUT /room-categories/{id}</code> with an updated name or description.</li>
      <li><strong>Then</strong> the system should save the updated category information.</li>
      <li><strong>And</strong> the response status code should be <strong>200 OK</strong>.</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #fcefe3; padding: 10px; border-radius: 5px;">
    <summary style="color: #d35400; font-weight: bold; cursor: pointer;">Scenario: Delete room category</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> a room category exists.</li>
      <li><strong>When</strong> the administrator calls <code style="background: #fdf2e9; padding: 2px 5px;">DELETE /room-categories/{id}</code>.</li>
      <li><strong>Then</strong> the category should be removed from the system.</li>
      <li><strong>And</strong> historical reservation information should remain unaffected.</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #fcefe3; padding: 10px; border-radius: 5px;">
    <summary style="color: #d35400; font-weight: bold; cursor: pointer;">Scenario: List room categories</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> several room categories exist in the system.</li>
      <li><strong>When</strong> a user calls <code style="background: #fdf2e9; padding: 2px 5px;">GET /room-categories</code>.</li>
      <li><strong>Then</strong> the system should return all available room categories.</li>
      <li><strong>And</strong> the response status code should be <strong>200 OK</strong>.</li>
    </ul>
  </details>

</div>