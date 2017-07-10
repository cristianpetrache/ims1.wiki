
# InCrys Media Web Services

## User Stories
Provide a set of REST services using JSON to allow web and mobile applications to achieve the following user stories:

### Registration
A user can register by providing the following information:
- display name (maximum 100 characters)
- date of birth (only adults can register)
- email address (must be valid addresses and be unique in the system); emails will be used as usernames; emails must be validated by sending a validation message.
- password (must be between 8 and 100 characters, can contain any character, but at least one upper case and one number); passwords must not be exposed to anybody, including the InCrys Media Srl personnel.
- secret code (to be validated against the service provided by Petrache Srl)

### Login
Users can login with their username and password. Users must not be able to login with addresses not validated by the system.

A user that fails to provide the correct password more than 5 times, must be locked for 15 minutes (configurable).

A login session must expire after 15 minutes (configurable) of inactivity.

### Update User Profile
Authenticated users must be able to update their:
- display name
- password 
- date of birth

The same validation rules apply.

## Non-functional Requirements
The system must be highly available and be able to take additional load without code changes. In case of disruptions, it is acceptable if users need to login again before continuing to interact with the services.

## Petrache SRL has provided a Postman collection here:
https://www.getpostman.com/collections/94bd4e472303f208f894

- POST on https://validate.mybluemix.net/token/your_github_user_here creates a token (you must replace your_github_user_here with your github user) - the response contains a json in the format {"token": "someSpecialToken"}
- PUT on https://validate.mybluemix.net/token consumes the token (a 200 http return code means the token was ok) - the body must be a json in this format: {"token": "someSpecialToken"}