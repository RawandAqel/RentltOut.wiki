<html>
<body>
<!--StartFragment--><h2>Authentication API</h2><h3>Login API</h3><p>The Login API endpoint allows users to authenticate with their email and password. Upon successful authentication, a JSON Web Token (JWT) is generated for the user, which is used to authorize subsequent requests.</p><h4>Endpoint</h4><ul><li><strong>URL:</strong> <code>/api/auth/login</code></li><li><strong>Method:</strong> <code>POST</code></li></ul><h4>Request Headers</h4><ul><li><strong>Content-Type:</strong> <code>application/json</code></li></ul><h4>Request Body Parameters</h4>
Parameter | Type | Description | Required
-- | -- | -- | --
email | string | The email address of the user | Yes
password | string | The password of the user | Yes

<h4>Request Example</h4><!--EndFragment-->
</body>
</html>