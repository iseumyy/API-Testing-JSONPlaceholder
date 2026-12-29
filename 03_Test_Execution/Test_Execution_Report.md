# Test Execution Report – JSONPlaceholder

## 1. Execution Information
| Item | Details |
|---|---|
| Project | API Testing – JSONPlaceholder |
| Tool | Postman |
| API | `https://jsonplaceholder.typicode.com` |
| Execution type | Collection Runner – Functional |
| Iterations | 1 |
| Requests in collection | 6 |

## 2. Execution Summary
The recorded Collection Runner result was **15 Passed, 0 Failed, and 0 Errors**.

| Request | HTTP Method | Assertions | Result |
|---|---:|---:|---|
| Retrieve User | GET | 3 | Passed |
| User Not Found | GET | 2 | Passed |
| Create User | POST | 3 | Passed |
| Update User | PUT | 3 | Passed |
| Update Email | PATCH | 2 | Passed |
| Delete User | DELETE | 2 | Passed |
| **Total** | | **15** | **15 Passed** |

## 3. Validation Performed
- HTTP status code validation
- User name validation
- Email field and email value validation
- Empty JSON response object validation for the not-found and delete scenarios

## 4. Result Interpretation
All 15 configured assertions passed during the recorded run. This indicates that the responses received in that run matched the expectations encoded in the Postman test scripts.

## 5. Notes and Limitations
- JSONPlaceholder is a simulated practice API.
- POST, PUT, PATCH, and DELETE responses are simulated; these operations do not permanently modify the underlying dataset.
- The report reflects the recorded practice run and is not a claim of production-system testing.
- Attach the original Postman screenshots in `04_Evidence/` to support the execution record.
