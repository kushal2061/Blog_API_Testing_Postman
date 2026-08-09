# Blog REST API — Manual API Testing

## Project Overview

This project demonstrates manual API testing of a RESTful Blog API built with Django REST Framework (DRF).

The API was tested using Postman to validate authentication, CRUD operations, request validation, response behavior, pagination, filtering, and authorization.

The goal of this project was to practice a complete API testing workflow and document the testing process using professional QA artifacts.

## API Under Test

**Base URL:**
https://blogapi-vby2.onrender.com/api

**Technology:** Django REST Framework

## Testing Scope

The following API modules were tested:

* Authentication
* Categories
* Posts
* Comments

### Testing Areas

* GET, POST, PUT, PATCH, and DELETE requests
* Positive and negative testing
* Request validation
* Authentication and authorization
* CRUD operations
* Invalid and non-existing IDs
* Required and optional fields
* Invalid data types
* Pagination
* Filtering
* Response status codes
* Response data validation
* Relationship validation between posts, categories, and comments

## Tools Used

* **Postman** — API request execution and validation
* **Microsoft Excel** — Test case design and test execution documentation
* **Git & GitHub** — Version control and project documentation
* **Django REST Framework** — API under test

## Test Documentation

### Test Cases

The test cases are maintained in:

`Test Cases/API_Test_Cases.xlsx`

The workbook contains separate sheets for:

* Authentication
* Categories
* Posts
* Comments

Each test case includes information such as:

* Test Case ID
* Test Scenario
* HTTP Method
* Endpoint
* Preconditions
* Test Data
* Test Steps
* Expected Result
* Actual Result
* Status

## Postman Collection

The Postman collection contains the API requests used during testing, organized by module.

```text
Postman/
└── Blog_API_Testing.postman_collection.json
```

The collection can be imported into Postman to reproduce the API testing performed during the project.

## Bug Reports

Potential unexpected behaviors were investigated against the API implementation before being classified as defects.

Behaviors that were confirmed as expected serializer/API behavior were not reported as bugs.

This follows a defect-reporting approach where only reproducible behavior that violates the expected application behavior is classified as a defect.

## Project Structure

```text
Blog_API_Testing/
│
├── Test Cases/
│   └── API_Test_Cases.xlsx
│
├── Postman/
│   └── Blog_API_Testing.postman_collection.json
│
├── Screenshots/
│
└── README.md
```

## Testing Approach

The testing process followed these steps:

1. Explored the available API endpoints.
2. Identified supported HTTP methods and API resources.
3. Designed positive and negative test cases.
4. Executed test cases manually using Postman.
5. Recorded actual results and test status in Excel.
6. Tested authentication and authorization behavior.
7. Tested validation and edge cases.
8. Investigated unexpected API behavior against the API implementation.
9. Organized the testing artifacts for reproducibility and documentation.

## Key QA Skills Demonstrated

* Manual API Testing
* REST API Testing
* Test Case Design
* Positive & Negative Testing
* API Validation
* Authentication & Authorization Testing
* CRUD Testing
* HTTP Methods & Status Codes
* Pagination & Filtering Testing
* Defect Investigation
* Test Documentation
* Postman
* GitHub

## Author

**Kushal Kandel**

GitHub: https://github.com/kushal2061

LinkedIn: https://linkedin.com/in/kushal-kandel
