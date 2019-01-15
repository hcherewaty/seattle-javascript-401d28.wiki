# Notes on Authentication

****Authentication:**  You are who you say you are**

**Auth-server: ** 
1.  Create an account
  - app.post('/signup', someFunction)
    - Get good info
      - Require a username*
      - Require a password* (run password through bcrypt)
      - Email
    
    - Send back a token: JWT (json webAuth-server token)


**Authorization:  What you can do**
2.  Sign-in (sending in header of request:  username and password)
  - app.post('/signin', function)
    - Get username & password
    - Validate  -->  Bcrypt "compare":  True/False
    - Return a token <-- if pw is good, return a token, if not = error
      - Creating a session

## Session 
**A token is a session **

Ex:
{
  id: ___,  
  other info about you of what you do and search so that when you come back they can send custom ads, etc.
}


## Passwords
Bcrypt + salt:
Password:  lfvelvq3ni$^%&(21) . - one way encryption, cannot decrypt, can only encrypt
(salt)secret:  secret +hash+secret
An encryption of an encryption with stuff on either side that may or may not be encrypted.  secret is a string

