# Final API Testing Report – JSONPlaceholder

## 1. Project Summary
This practice project tested representative user endpoints from JSONPlaceholder using Postman. The collection contains six requests covering GET, POST, PUT, PATCH, and DELETE methods.

## 2. Objectives
- Practice sending REST API requests with different HTTP methods.
- Validate HTTP status codes and selected response-body fields.
- Write and execute JavaScript assertions in Postman.
- Organize requests into a reusable Postman Collection.

## 3. Scope
The tested scenarios were retrieving an existing user, requesting a non-existent user, submitting a create request, submitting a full update, submitting a partial email update, and submitting a delete request.

## 4. Results
The recorded Collection Runner execution reported:
- 15 assertions passed
- 0 assertions failed
- 0 execution errors

The detailed breakdown is available in `03_Test_Execution/Test_Execution_Report.md`.

## 5. Conclusion
For the recorded practice run, all configured assertions passed. The project demonstrates basic Postman collection setup, REST API request execution, response validation, and automated test scripting.

## 6. Limitations
JSONPlaceholder is a mock API. Successful POST, PUT, PATCH, and DELETE responses are simulated and do not represent permanent data changes. The results should therefore be presented as practice against a simulated API, not as testing of a production application.

## 7. Evidence
The following screenshots are available in `04_Evidence/`:
- Collection Runner execution results
- GET Retrieve User
- GET User Not Found
- POST Create User
- PUT Update User
- PATCH Update Email
- DELETE User