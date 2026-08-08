# Collabera-Test
## Section 2 API Test

### Requirements

- Install Postman Desktop.

- Create a GoREST personal access token.

- Import the collection.

- Set the access_token collection variable to your token.

- How to get the token

- Open https://gorest.co.in/

- Sign in.

- Open Access Tokens / create a personal access token.

- Copy the token.

- In Postman, open the collection -> Variables.

- Set CURRENT VALUE of access_token to the token.

- Execute the tests

## Scenario 1 - Create Employee

Run:Scenario 1 - Create Employee

### The request sends:

- Method: POST

- URL: https://gorest.co.in/public/v2/users

- Name: API Test Employee

- Gender: male

- Email: generated dynamically for every run

- Status: active

### Automated assertions:

- HTTP status is 201 Created

- Response contains id

- id is a JavaScript number

- Returned name/gender/email/status match the request

## Scenario 2 - Verify First User Status

Run:Scenario 2 - Verify First User Status

### The request sends:

- Method: GET

- URL: https://gorest.co.in/public/v2/users?page=1&per_page=1

### Automated assertions:

- HTTP status is 200 OK

- Response is a non-empty array

- First entry status is either active or inactive

- Run both

- In Postman, select the collection and use Collection Runner. Both requests can be executed in order.

### Important : The token is intentionally NOT included in this file. Set it locally in Postman before running Scenario 1.
