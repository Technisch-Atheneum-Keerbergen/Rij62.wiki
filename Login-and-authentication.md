# Motivation external login
- If we are going to use a password to log in we should probably also add a password reset button which requires significantly more work.
- Users don't want another password.
- Google as a lot of recovery options if you forget your google password
- A lot of security work has been done for us If we use an external provider like google
- Use Google Identity Services because of great support for mobile and security.

# User stories
## Admin
As an admin I want to log in with my google account and get access to the admin control page.

## App user
As a user of the mobile app I want to log in via google and get access to the admin control page.


# Technical login Flow

> [!NOTE] 
> Make sure you add a user to the database for testing.
>

1. Svelte does api calls to google (client side)
2. Svelte sends jwt token from google to api
3. API validates JWT token via google api and returns an api key
4. Svelte uses API key in requests to the API via `Authorization: Bearer <api key>` header
5. After some time if the API key expires the API returns an error and svelte does step 1 again.  

# Jwt Token
The jwt token returned form the API (not google) contains the following claims
- IsAdmin 
- UserId
- DisplayName


# API

## `POST /api/auth/debug`
```
{
   "id": 3
}
```
Log in as user <id>

Use the obtained token in other requests using the `Authorization: Bearer <token>` header
### Response
```
OK {
  "token":"jiflejflsjefkl" // jwt token
}
```


## `POST /api/auth/google`
```
{
   "token":"fekljslfejk" // token obtained from google api
}
```
Log in as user <id>

Use the obtained token in other requests using the `Authorization: Bearer <token>` header
### Response
```
OK {
  "token":"jiflejflsjefkl" // jwt token
}
```
