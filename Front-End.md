
### Frontend Documentation: Login and Signup Page

#### HTML Structure (`index.html`)

This HTML file provides a structure for a login and signup page, with two main forms: one for logging in and another for signing up. The file contains:
- **Login Form**: Allows users to enter their email and password. It includes a toggle to switch to the signup form.
- **Signup Form**: Collects user information like username, email, password, phone number, and address. It includes a toggle to return to the login form.
- **JavaScript File Inclusion**: The file `script.js` is included to handle form actions.
- **CSS Stylesheet**: `style.css` styles the page for a simple and clean look.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login & Signup</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <div class="form-container" id="login-form">
            <h2>Login</h2>
            <form>
                <input type="email" id="login-email" placeholder="Email" required>
                <input type="password" id="login-password" placeholder="Password" required>
                <button type="button" onclick="login()">Login</button>
                <p class="toggle-form" onclick="showSignup()">Don't have an account? Sign up here</p>
            </form>
        </div>

        <div class="form-container" id="signup-form" style="display: none;">
            <h2>Signup</h2>
            <form>
                <input type="text" id="signup-username" placeholder="Username" required>
                <input type="email" id="signup-email" placeholder="Email" required>
                <input type="password" id="signup-password" placeholder="Password" required>
                <input type="text" id="signup-phone" placeholder="Phone Number" required>
                <input type="text" id="signup-address" placeholder="Address" required>
                <button type="button" onclick="signup()">Sign Up</button>
                <p class="toggle-form" onclick="showLogin()">Already have an account? Login here</p>
            </form>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>


`````

#### JavaScript Functionality (`script.js`)

- **API URL**: Defines `apiUrl`, which points to the backend API for login and signup requests.
- **`login()` Function**: 
  - Collects email and password from the login form.
  - Sends a `POST` request to the API to authenticate the user.
  - If successful, stores a token in `localStorage` and redirects to the homepage; otherwise, shows an error message.
- **`signup()` Function**:
  - Collects details (username, email, password, phone, address) from the signup form.
  - Sends a `POST` request to create a new user account.
  - If successful, switches to the login form; otherwise, shows an error message.
- **Form Toggle Functions**:
  - **`showSignup()`**: Hides the login form and shows the signup form.
  - **`showLogin()`**: Hides the signup form and shows the login form.

```javascript
const apiUrl = 'http://localhost:3000/api'; 

// log in
function login() {
    const email = document.getElementById('login-email').value;
    const password = document.getElementById('login-password').value;

    fetch(`${apiUrl}/login`, {  
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({ email, password })
    })
    .then(response => response.json())
    .then(data => {
        if (data.message === 'Login successful') {
            alert('Login successful!');
            localStorage.setItem('token', data.token);  
            window.location.href = '/home';  
        } else {
            alert(data.message);
        }
    })
    .catch(error => {
        console.error('Error:', error);
        alert('Error: ' + error.message);
    });
}

// signup
function signup() {
    const username = document.getElementById('signup-username').value;
    const email = document.getElementById('signup-email').value;
    const password = document.getElementById('signup-password').value;
    const phone_number = document.getElementById('signup-phone').value;
    const address = document.getElementById('signup-address').value;

    fetch(`${apiUrl}/signup`, {  
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({ username, email, password, phone_number, address })
    })
    .then(response => {
        if (!response.ok) {
            throw new Error(`HTTP error! Status: ${response.status}`);
        }
        return response.json();
    })
    .then(data => {
        if (data.message === 'Signup successful') {
            alert('Signup successful!');
            showLogin();  
        } else {
            alert(data.message);
        }
    })
    .catch(error => {
        console.error('Error:', error);
        alert('Error: ' + error.message);
    });
}

// switch login signup
function showSignup() {
    document.getElementById('login-form').style.display = 'none';
    document.getElementById('signup-form').style.display = 'block';
}

function showLogin() {
    document.getElementById('login-form').style.display = 'block';
    document.getElementById('signup-form').style.display = 'none';
}

`````

#### Styling (`style.css`)

The CSS styles provide:
- **Centering and Layout**: The forms are centered on the page with a simple, clean design.
- **Form Inputs and Buttons**: Styled for a modern look, with hover effects on buttons.
- **Toggle Links**: Styled for easy navigation between login and signup forms.

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background-color: #f0f0f0;
}

.container {
    width: 300px;
    background: #ffffff;
    border-radius: 8px;
    box-shadow: 0px 4px 8px rgba(0, 0, 0, 0.1);
    padding: 20px;
}

h2 {
    text-align: center;
    color: #333;
    margin-bottom: 20px;
}

.form-container {
    display: flex;
    flex-direction: column;
}

input {
    padding: 10px;
    margin: 10px 0;
    border: 1px solid #ccc;
    border-radius: 4px;
}

button {
    padding: 10px;
    background-color: #28a745;
    color: #fff;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

button:hover {
    background-color: #218838;
}

.toggle-form {
    text-align: center;
    margin-top: 10px;
    color: #007bff;
    cursor: pointer;
}

.toggle-form:hover {
    text-decoration: underline;
}


`````
---

