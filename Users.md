**# Authentication API**

***

Login API
The Login API endpoint allows users to authenticate with their email and password. Upon successful authentication, a JSON Web Token (JWT) is generated for the user, which is used to authorize subsequent requests.
Endpoint
URL: /api/auth/login
Method: POST
Request Headers
Content-Type: application/json
Request Body Parameters
<html>
<body>
<!--StartFragment-->
Parameter | Type | Description | Required
-- | -- | -- | --


</tbody><!--EndFragment-->
</body>
</html>
Request Example
POST /api/auth/login
{
    "email": "user@example.com",
    "password": "userpassword"
}
Response
Success Response (200)
Upon successful login, the server responds with a JSON object that includes the following details:

message: Confirmation message
token: JWT token for authorization
user_id: Unique identifier of the user
role: The role of the user (e.g., admin, client)
Response Example
{
    "message": "Login successful",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user_id": 123,
    "role": "client"
}
<html>
<body>
<!--StartFragment--><h5>Error Responses</h5>
Status Code | Message | Description
-- | -- | --
400 | Email and password are required. | Missing email or password in the request body.
401 | Email or password is incorrect. | Incorrect email or password provided.
500 | Internal server error. | Issue with database connection or server error.

<h4>Process Flow</h4><ol><li><strong>Input Validation:</strong> The API checks if both <code>email</code> and <code>password</code> are provided in the request body.</li><li><strong>User Lookup:</strong> The API searches for a user record in the database matching the provided email.</li><li><strong>Password Verification:</strong> The API verifies that the provided password matches the stored password for the user.</li><li><strong>Token Generation:</strong> Upon successful authentication, a JWT is created for the user, with an expiration time of 1 hour.</li><li><strong>Login Token Update:</strong> The user's <code>login_token</code> field in the database is updated with the generated JWT.</li><li><strong>Response:</strong> The API returns a JSON object with the JWT, user ID, and role.</li></ol><h4>Notes</h4><ul><li>Ensure the environment variable <code>JWT_SECRET</code> is set, as it is used to sign the JWT.</li><li>The <code>login_token</code> field in the database is updated every time the user logs in, which can be useful for tracking sessions.</li></ul><h4>Security Considerations</h4><ul><li><strong>Password Storage:</strong> This example assumes passwords are stored in plaintext, but in production, they should be securely hashed.</li><li><strong>JWT Secret:</strong> Keep the <code>JWT_SECRET</code> environment variable secure and confidential.</li><li><strong>Token Expiration:</strong> The token expiration is set to 1 hour. You may adjust this duration as needed.</li></ul><h4>Dependencies</h4><ul><li><strong>MySQL2:</strong> Database connection and querying.</li><li><strong>jsonwebtoken:</strong> For generating and verifying JWTs.</li></ul><!--EndFragment-->
</body>
</html>