# API Documentation

## Authentication API

### Login API

The Login API endpoint allows users to authenticate with their email and password. Upon successful authentication, a JSON Web Token (JWT) is generated for the user, which is used to authorize subsequent requests.

#### Endpoint
- **URL:** `/api/auth/login`
- **Method:** `POST`

#### Request Headers
- **Content-Type:** `application/json`

#### Request Body Parameters
| Parameter | Type   | Description                  | Required |
|-----------|--------|------------------------------|----------|
| email     | string | The email address of the user | Yes      |
| password  | string | The password of the user      | Yes      |

#### Request Example

```json
POST /api/auth/login
{
    "email": "user@example.com",
    "password": "userpassword"
}
```

#### Response

##### Success Response (200)
Upon successful login, the server responds with a JSON object that includes the following details:
- `message`: Confirmation message
- `token`: JWT token for authorization
- `user_id`: Unique identifier of the user
- `role`: The role of the user (e.g., `admin`, `client`)

###### Response Example

```json
{
    "message": "Login successful",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user_id": 123,
    "role": "client"
}
```

##### Error Responses

| Status Code | Message                                     | Description                                        |
|-------------|---------------------------------------------|----------------------------------------------------|
| 400         | Email and password are required.            | Missing email or password in the request body.     |
| 401         | Email or password is incorrect.             | Incorrect email or password provided.              |
| 500         | Internal server error.                      | Issue with database connection or server error.    |

#### Process Flow

1. **Input Validation:** The API checks if both `email` and `password` are provided in the request body.
2. **User Lookup:** The API searches for a user record in the database matching the provided email.
3. **Password Verification:** The API verifies that the provided password matches the stored password for the user.
4. **Token Generation:** Upon successful authentication, a JWT is created for the user, with an expiration time of 1 hour.
5. **Login Token Update:** The user's `login_token` field in the database is updated with the generated JWT.
6. **Response:** The API returns a JSON object with the JWT, user ID, and role.

#### Notes

- Ensure the environment variable `JWT_SECRET` is set, as it is used to sign the JWT.
- The `login_token` field in the database is updated every time the user logs in, which can be useful for tracking sessions.

#### Security Considerations

- **Password Storage:** This example assumes passwords are stored in plaintext, but in production, they should be securely hashed.
- **JWT Secret:** Keep the `JWT_SECRET` environment variable secure and confidential.
- **Token Expiration:** The token expiration is set to 1 hour. You may adjust this duration as needed.

#### Dependencies
- **MySQL2:** Database connection and querying.
- **jsonwebtoken:** For generating and verifying JWTs.

***
# API Documentation

## Authentication API

### Signup API

The Signup API allows new users to register on the platform as clients. This process stores the user’s details in both the `users` table and the `client` table.

#### Endpoint
- **URL:** `/api/auth/signup`
- **Method:** `POST`

#### Request Headers
- **Content-Type:** `application/json`

#### Request Body Parameters
| Parameter    | Type   | Description                         | Required |
|--------------|--------|-------------------------------------|----------|
| username     | string | The username of the new user        | Yes      |
| email        | string | The email address of the new user   | Yes      |
| password     | string | The password of the new user        | Yes      |
| phone_number | string | Phone number for contact            | Yes      |
| address      | string | Address of the user                | Yes      |

#### Request Example

```json
POST /api/auth/signup
{
    "username": "JohnDoe",
    "email": "johndoe@example.com",
    "password": "securepassword123",
    "phone_number": "+1234567890",
    "address": "123 Main Street"
}
```

#### Response

##### Success Response (201)
Upon successful registration, the server responds with a confirmation message and the new user’s ID.

###### Response Example

```json
{
    "message": "Signup successful",
    "user_id": 123
}
```

##### Error Responses

| Status Code | Message                         | Description                                       |
|-------------|---------------------------------|---------------------------------------------------|
| 400         | Missing required fields         | Some required fields are missing in the request.  |
| 500         | Internal server error           | Issue with database connection or server error.   |

#### Process Flow

1. **User Creation:** The API inserts a new user in the `users` table with `role` set to `client`.
2. **Client Information:** Inserts additional client information (phone number, address) in the `client` table.
3. **Response:** Returns the new user ID if successful, or an error message if failed.

#### Dependencies
- **bcrypt:** For hashing passwords (if implemented).
- **MySQL2:** For database connection and querying.


---

### Logout API

The Logout API endpoint clears the login token for a user, effectively logging them out from the platform.

#### Endpoint
- **URL:** `/api/auth/logout`
- **Method:** `POST`

#### Request Headers
- **Content-Type:** `application/json`

#### Request Body Parameters
| Parameter | Type | Description                   | Required |
|-----------|------|-------------------------------|----------|
| user_id   | int  | Unique identifier of the user | Yes      |

#### Request Example

```json
POST /api/auth/logout
{
    "user_id": 123
}
```

#### Response

##### Success Response (200)
Upon successful logout, the server responds with a confirmation message.

###### Response Example

```json
{
    "message": "Logout successful"
}
```

##### Error Responses

| Status Code | Message                    | Description                                       |
|-------------|----------------------------|---------------------------------------------------|
| 400         | User ID is required        | `user_id` field is missing in the request body.   |
| 404         | User not found             | The specified `user_id` does not exist.           |
| 500         | Internal server error      | Issue with database connection or server error.   |

#### Process Flow

1. **Input Validation:** The API verifies the presence of the `user_id` parameter.
2. **Token Removal:** Clears the `login_token` field for the specified user in the `users` table.
3. **Response:** Returns a confirmation message on success, or an error message if failed.

#### Notes
- This API endpoint does not revoke other active sessions the user may have. It only clears the login token of the current session.
  
#### Dependencies
- **MySQL2:** For database connection and querying.
