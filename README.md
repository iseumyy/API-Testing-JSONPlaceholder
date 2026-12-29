# API Testing – JSONPlaceholder

## Project Overview
This project demonstrates basic REST API testing using Postman and the JSONPlaceholder practice API. It covers common HTTP methods, response validation, and automated assertions written with Postman test scripts.

## Tools & Technologies
- **Postman** – API requests, collection management, and test execution
- **JSONPlaceholder** – practice REST API
- **JavaScript** – assertions in Postman test scripts

## API Under Test
Base URL: `https://jsonplaceholder.typicode.com`

## Testing Scope
| Method | Request | Scenario |
|---|---|---|
| GET | `/users/1` | Retrieve an existing user |
| GET | `/users/999` | Verify user-not-found response |
| POST | `/users` | Submit a new user payload |
| PUT | `/users/1` | Submit a full user update |
| PATCH | `/users/1` | Submit a partial email update |
| DELETE | `/users/1` | Submit a delete request |

## Test Execution Summary
The recorded Postman Collection Runner result for this practice run was:

- **Assertions passed:** 15
- **Assertions failed:** 0
- **Errors:** 0

See [`03_Test_Execution/Test_Execution_Report.md`](03_Test_Execution/Test_Execution_Report.md) for details.

## Project Structure
```text
API-Testing-JSONPlaceholder/
├── README.md
├── 01_Postman_Collection/
│   └── JSONPlaceholder.postman_collection.json
├── 02_Test_Cases/
│   └── API_Test_Cases_JSONPlaceholder.md
├── 03_Test_Execution/
│   └── Test_Execution_Report.md
├── 04_Evidence/
│   └── README.md
└── 05_Final_Report/
    └── Final_API_Testing_Report.md
```

## Important Note
JSONPlaceholder is a simulated API for learning and testing. POST, PUT, PATCH, and DELETE requests return simulated responses; changes are not permanently stored.

## Author

**Nursyamsiah Fajriah**

Informatics Engineering Graduate

- GitHub: https://github.com/iseumyy
- Portfolio: https://izeemi.vercel.app/
