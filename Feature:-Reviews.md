<div style="font-family: sans-serif; max-width: 800px; line-height: 1.6; color: #333;">

  <h2 style="color: #2c3e50; border-bottom: 2px solid #27ae60; padding-bottom: 10px;">
    Feature: Guest Reviews Management
  </h2>
  
  <p style="background-color: #f8f9fa; padding: 15px; border-left: 5px solid #27ae60; font-style: italic;">
    <strong>Description:</strong> This feature enables guests to share textual feedback about their stay, allowing future users to read about others' experiences.
  </p>

  <hr style="border: 0; height: 1px; background: #eee; margin: 20px 0;">

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2e7d32;">Add a Review</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> a guest has a completed reservation for the hotel.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">POST /hotels/{hotelId}/reviews</code> with a textual description.</li>
      <li><strong>Then</strong> the response status code should be <strong>201 Created</strong>.</li>
      <li><strong>And</strong> the review is saved to the hotel profile.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2e7d32;">View Hotel Reviews</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> a hotel has received reviews from past guests.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">GET /hotels/{hotelId}/reviews</code>.</li>
      <li><strong>Then</strong> the response status code should be <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the system returns a list of reviews.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2e7d32;">Update a Review</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> a guest has previously submitted a review.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">PUT /reviews/{id}</code> with an updated description.</li>
      <li><strong>Then</strong> the response status code should be <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the system updates the review text.</li>
    </ul>
  </div>

</div>