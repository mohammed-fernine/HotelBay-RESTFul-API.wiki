 <div style="font-family: sans-serif; max-width: 800px; line-height: 1.6; color: #333;">

  <p style="background-color: #f8f9fa; padding: 15px; border-left: 5px solid #27ae60; font-style: italic;">
    <strong>Feature: Hotel Administration</strong><br>
    These scenarios allow administrators to manage hotel properties, from registration to visibility control.
  </p>

  <hr style="border: 0; height: 1px; background: #eee; margin: 20px 0;">

  <details style="margin-bottom: 15px; border: 1px solid #eee; padding: 10px; border-radius: 5px;">
    <summary style="color: #2e7d32; font-weight: bold; cursor: pointer;">Scenario: Create hotel</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> an administrator is authenticated</li>
      <li><strong>When</strong> the administrator submits a request to create a new hotel with name, description, location, and contact information</li>
      <li><strong>Then</strong> the system should store the hotel information</li>
      <li><strong>And</strong> the system should return the created hotel details</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #eee; padding: 10px; border-radius: 5px;">
    <summary style="color: #2e7d32; font-weight: bold; cursor: pointer;">Scenario: Update hotel information</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> a hotel already exists in the system</li>
      <li><strong>When</strong> the administrator updates the hotel description or contact information</li>
      <li><strong>Then</strong> the system should save the updated hotel information</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #eee; padding: 10px; border-radius: 5px;">
    <summary style="color: #2e7d32; font-weight: bold; cursor: pointer;">Scenario: Activate hotel</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> a hotel exists but is inactive</li>
      <li><strong>When</strong> the administrator activates the hotel</li>
      <li><strong>Then</strong> the hotel should become available for room searches and reservations</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #eee; padding: 10px; border-radius: 5px;">
    <summary style="color: #2e7d32; font-weight: bold; cursor: pointer;">Scenario: Deactivate hotel</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> a hotel exists and is active</li>
      <li><strong>When</strong> the administrator deactivates the hotel</li>
      <li><strong>Then</strong> the hotel should become unavailable for new reservations</li>
      <li><strong>And</strong> existing reservations should remain valid</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #eee; padding: 10px; border-radius: 5px;">
    <summary style="color: #2e7d32; font-weight: bold; cursor: pointer;">Scenario: Consult hotel details</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> a hotel exists in the system</li>
      <li><strong>When</strong> a user requests the hotel details</li>
      <li><strong>Then</strong> the system should return the hotel name, description, location, and services</li>
    </ul>
  </details>

  <details style="margin-bottom: 15px; border: 1px solid #eee; padding: 10px; border-radius: 5px;">
    <summary style="color: #2e7d32; font-weight: bold; cursor: pointer;">Scenario: List all hotels</summary>
    <ul style="list-style-type: none; padding-left: 20px; margin-top: 10px;">
      <li><strong>Given</strong> multiple hotels exist in the system</li>
      <li><strong>When</strong> a user requests the list of hotels</li>
      <li><strong>Then</strong> the system should return all registered hotels</li>
    </ul>
  </details>

</div>