<div style="font-family: sans-serif; max-width: 800px; line-height: 1.6; color: #333;">
  
  <p style="background-color: #f8f9fa; padding: 15px; border-left: 5px solid #3498db; font-style: italic;">
    <strong>Description:</strong> This feature manages the security of the application by allowing users to securely register, log in, and log out of their accounts.
  </p>

  <hr style="border: 0; height: 1px; background: #eee; margin: 20px 0;">

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">User Registration</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> the client provides valid registration details.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">POST /users/register</code>.</li>
      <li><strong>Then</strong> the client receives a response status code of <strong>201 Created</strong>.</li>
      <li><strong>And</strong> a new user account is created and persisted in the database.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">User Login</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> the client provides valid login credentials.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">POST /users/login</code>.</li>
      <li><strong>Then</strong> the client receives a response status code of <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the system returns an active authentication token.</li>
    </ul>
  </div>

  <div style="margin-bottom: 25px;">
    <h3 style="color: #2980b9;">User Logout</h3>
    <ul style="list-style-type: none; padding-left: 20px;">
      <li><strong>Given</strong> the client is currently logged in.</li>
      <li><strong>When</strong> the client calls <code style="background: #eef; padding: 2px 5px;">POST /users/logout</code>.</li>
      <li><strong>Then</strong> the client receives a response status code of <strong>200 OK</strong>.</li>
      <li><strong>And</strong> the active authentication token is invalidated.</li>
    </ul>
  </div>

</div>