<div style="font-family: sans-serif; max-width: 800px; line-height: 1.6; color: #333;">

  <h2 style="color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 10px;">
    Feature: Ratings
  </h2>
  
  <p style="background-color: #f8f9fa; padding: 15px; border-left: 5px solid #3498db; font-style: italic;">
    <strong>Description:</strong> This feature allows guests to provide numerical feedback on their stays and enables the system to calculate aggregate scores for hotels.
  </p>

  <hr style="border: 0; height: 1px; background: #eee; margin: 20px 0;">

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">Add a Rating</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> a guest has completed their stay.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">POST /hotels/{hotelId}/ratings</code> with a valid score (1 to 5).</li>
      <li><strong>Then</strong> the response status code should be <strong>201 Created</strong>.</li>
      <li><strong>And</strong> the rating should be persisted in the database.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">View Average Rating</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> a hotel has received multiple guest ratings.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">GET /hotels/{hotelId}/rating</code>.</li>
      <li><strong>Then</strong> the response status code should be <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the system returns a calculated average of all ratings for that hotel.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">Update a Rating</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> a guest has already submitted a rating for a specific stay.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">PUT /ratings/{id}</code> with a revised score.</li>
      <li><strong>Then</strong> the response status code should be <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the specific rating record is updated in the system.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #c0392b;">Reject Invalid Rating (Validation)</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> a guest attempts to submit a rating.</li>
      <li><strong>When</strong> the client calls <code style="background: #fee; padding: 2px 5px;">POST /hotels/{hotelId}/ratings</code> with a score outside the allowed range.</li>
      <li><strong>Then</strong> the response status code should be <strong>400 Bad Request</strong>.</li>
      <li><strong>And</strong> the response body should contain a validation error message.</li>
    </ul>
  </div>

</div>