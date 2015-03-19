#General
##Response  
The response for all services is a JSON object with the following structure:  
- success = true or false
- result = if success is true, this contains the result object
- error = if success is false, this contains the error message  
Examples:  
    `{"success":true, "result":{}}`  
    `{"success":false, "error": "Some error"} ` 

#Services  
## Users
###Register
POST /users  
_http://localhost:3000/users_  
Registers a new user  
**Parameters:**
- token = a valid register token
- user = an user object
    - first_name (string)
    - last_name (string)
    - email (required, string)
    - password (required, string)
    - password_confirmation (required, string)
    - xango_id (string)
    - iuvare_id (string)
    - sponsor_xango_id (string)
    - sponsor_iuvare_id (string)
    - placement_xango_id (string)
    - placement_iuvare_id (string)  

### Login  
POST /users/sign_in  
_http://localhost:3000/users/sign_in_  
Logins a user  
**Parameters:**
- user = an user object
    - email
    - password  

### Logout  
GET /logout  
_http://localhost:3000/logout_  
Logs out an user
