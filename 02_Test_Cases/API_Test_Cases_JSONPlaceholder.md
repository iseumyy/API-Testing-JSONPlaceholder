# API Test Cases – JSONPlaceholder

**Project:** API Testing – JSONPlaceholder  
**Tool:** Postman  
**Base URL:** `https://jsonplaceholder.typicode.com`  
**Execution summary:** 15 Passed, 0 Failed, 0 Errors

> Note: JSONPlaceholder is a simulated REST API. POST, PUT, PATCH, and DELETE responses demonstrate expected API behavior, but changes are not persisted permanently.

## Test Case List

| Test Case ID | Request | Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| API-TC-001 | GET `/users/1` | Retrieve an existing user | HTTP 200; name is `Leanne Graham`; email is not empty | HTTP 200; expected name and non-empty email returned | Passed |
| API-TC-002 | GET `/users/999` | Retrieve a user ID that does not exist | HTTP 404; response body is empty (`{}`) | HTTP 404; response body `{}` | Passed |
| API-TC-003 | POST `/users` | Create a user with valid data | HTTP 201; returned name and email match request data | HTTP 201; expected name and email returned | Passed |
| API-TC-004 | PUT `/users/1` | Replace user data | HTTP 200; returned name and email match submitted data | HTTP 200; expected name and email returned | Passed |
| API-TC-005 | PATCH `/users/1` | Update only the user's email | HTTP 200; returned email is `newemail@example.com` | HTTP 200; expected email returned | Passed |
| API-TC-006 | DELETE `/users/1` | Delete an existing user (simulated) | HTTP 200; response body is empty (`{}`) | HTTP 200; response body `{}` | Passed |

## Detailed Test Cases

### API-TC-001 — Retrieve an existing user
- **Method and endpoint:** GET `/users/1`
- **Precondition:** API endpoint is reachable.
- **Steps:**
  1. Send a GET request to `https://jsonplaceholder.typicode.com/users/1`.
  2. Verify the HTTP status code.
  3. Verify the returned user's name.
  4. Verify that the email field is not empty.
- **Test data:** User ID `1`
- **Expected result:** HTTP 200; `name` equals `Leanne Graham`; `email` is not empty.
- **Actual result:** HTTP 200; name and email validations passed.
- **Status:** Passed

### API-TC-002 — User not found
- **Method and endpoint:** GET `/users/999`
- **Precondition:** API endpoint is reachable.
- **Steps:**
  1. Send a GET request to `https://jsonplaceholder.typicode.com/users/999`.
  2. Verify the HTTP status code.
  3. Verify that the JSON response object is empty.
- **Test data:** User ID `999`
- **Expected result:** HTTP 404 and empty response object `{}`.
- **Actual result:** HTTP 404 and empty response object `{}`.
- **Status:** Passed

### API-TC-003 — Create user
- **Method and endpoint:** POST `/users`
- **Steps:**
  1. Set the request body type to raw JSON.
  2. Send the following data:
     ```json
     {
       "name": "Nursyamsiah Fajriah",
       "username": "nursyamsiah",
       "email": "nursyamsiah@example.com"
     }
     ```
  3. Verify the HTTP status code.
  4. Verify the returned name and email.
- **Expected result:** HTTP 201; returned name and email match the submitted values.
- **Actual result:** HTTP 201; name and email validations passed.
- **Status:** Passed

### API-TC-004 — Update user
- **Method and endpoint:** PUT `/users/1`
- **Steps:**
  1. Set the request body type to raw JSON.
  2. Send the updated user data:
     ```json
     {
       "id": 1,
       "name": "Nursyamsiah Fajriah",
       "username": "nursyamsiah",
       "email": "nursyamsiah@example.com"
     }
     ```
  3. Verify the HTTP status code.
  4. Verify the returned name and email.
- **Expected result:** HTTP 200; returned name and email match the submitted values.
- **Actual result:** HTTP 200; name and email validations passed.
- **Status:** Passed

### API-TC-005 — Update email
- **Method and endpoint:** PATCH `/users/1`
- **Steps:**
  1. Set the request body type to raw JSON.
  2. Send the partial update:
     ```json
     {
       "email": "newemail@example.com"
     }
     ```
  3. Verify the HTTP status code.
  4. Verify the returned email.
- **Expected result:** HTTP 200; returned email equals `newemail@example.com`.
- **Actual result:** HTTP 200; email validation passed.
- **Status:** Passed

### API-TC-006 — Delete user (simulated)
- **Method and endpoint:** DELETE `/users/1`
- **Steps:**
  1. Send a DELETE request to `https://jsonplaceholder.typicode.com/users/1`.
  2. Verify the HTTP status code.
  3. Verify that the JSON response object is empty.
- **Expected result:** HTTP 200 and empty response object `{}`.
- **Actual result:** HTTP 200 and empty response object `{}`.
- **Status:** Passed

## Execution Notes
- The Collection Runner result recorded for this practice run was **15 Passed, 0 Failed, 0 Errors**.
- The 15 assertions are distributed across the six requests: 3 + 2 + 3 + 3 + 2 + 2.
- These results indicate that the configured assertions passed for the responses received during the run.
- JSONPlaceholder simulates write operations; do not describe POST, PUT, PATCH, or DELETE as permanently changing stored user data.
