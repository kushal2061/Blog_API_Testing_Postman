# Blog REST API — API Test Plan

## 1. Project Overview

This project focuses on testing the Blog REST API built using Django REST Framework (DRF).

The purpose of testing is to verify that the API endpoints behave correctly under valid, invalid, and unauthorized requests and that they return appropriate HTTP status codes, response data, validation errors, and authorization behavior.

**API Base URL:**  
https://blogapi-vby2.onrender.com/api/

**API Framework:** Django REST Framework

**Testing Tool:** Postman

---

## 2. Testing Objectives

The main objectives of API testing are to:

- Verify that API endpoints return the expected HTTP status codes.
- Validate request and response data.
- Verify CRUD operations for supported resources.
- Test authentication and authorization behavior.
- Validate required-field and invalid-input handling.
- Verify filtering, searching, ordering, and pagination where supported.
- Identify and document API defects.
- Verify that unauthorized users cannot access restricted operations.
- Validate API responses for both positive and negative scenarios.

---

## 3. Scope

### In Scope

The following API resources will be tested:

- Categories
- Posts
- Comments

Testing will cover:

- GET requests
- POST requests
- PUT/PATCH requests where supported
- DELETE requests where supported
- Request validation
- Authentication
- Authorization
- CRUD operations
- Negative testing
- Boundary and edge cases
- HTTP status codes
- Response payload validation
- Search and filtering where supported
- Pagination where supported
- Response-time checks

### Out of Scope

The following areas are outside the scope of this project:

- Frontend/UI testing
- Performance/load testing
- Infrastructure testing
- Database administration
- Production deployment testing

---

## 4. API Endpoints

### Categories

`/categories/`

Used to manage blog categories.

Planned testing:

- Retrieve categories
- Create category
- Update category
- Delete category
- Invalid category data
- Duplicate category handling
- Unauthorized operations

### Posts

`/posts/`

Used to manage blog posts.

Planned testing:

- Retrieve posts
- Retrieve individual posts
- Create post
- Update post
- Delete post
- Required-field validation
- Authorization
- Search
- Filtering
- Ordering
- Pagination

### Comments

`/comments/`

Used to manage comments associated with posts.

Planned testing:

- Retrieve comments
- Create comment
- Update comment
- Delete comment
- Invalid input
- Authorization
- Post relationship validation

---

## 5. Testing Types

The following testing techniques will be applied:

### Functional Testing

Verify that each API endpoint performs its intended functionality.

### Positive Testing

Send valid requests and verify successful responses.

### Negative Testing

Send invalid, incomplete, or unexpected data and verify appropriate error handling.

### Authentication Testing

Verify behavior when valid, invalid, expired, or missing authentication credentials are provided.

### Authorization Testing

Verify that users can only perform operations permitted by their roles or ownership.

### CRUD Testing

Validate Create, Read, Update, and Delete operations.

### Validation Testing

Verify required fields, invalid formats, invalid values, and boundary conditions.

### Regression Testing

Re-run previously executed tests after changes to ensure existing functionality continues to work.

---

## 6. Test Environment

| Item | Details |
|---|---|
| API | Blog REST API |
| Framework | Django REST Framework |
| Environment | Deployed API |
| Base URL | https://blogapi-vby2.onrender.com/api/ |
| Testing Tool | Postman |
| API Format | JSON |
| Authentication | JWT / Token-based authentication where applicable |
| Browser | Edge |
| Documentation | DRF Browsable API |

---

## 7. Entry Criteria

Testing will begin when:

- API endpoints are accessible.
- Required test accounts or credentials are available.
- API resources are responding successfully.
- Test data can be created or accessed.
- Postman environment is configured.

---

## 8. Exit Criteria

Testing will be considered complete when:

- All planned test cases have been executed.
- Critical and high-severity defects have been documented.
- Failed test cases have been investigated.
- Regression testing has been completed for fixed issues.
- Test results have been summarized.
- Postman collection and test documentation are complete.

---

## 9. Deliverables

The following artifacts will be maintained in the GitHub repository:

- API Test Plan
- API Test Cases
- Postman Collection
- Postman Environment
- API Bug Reports
- Test Execution Results
- Newman Test Report
- Screenshots / Testing Evidence
- Test Summary Report
- README Documentation

---

## 10. Risks

Potential testing risks include:

- API availability issues in the deployed environment.
- Authentication token expiration during testing.
- Changes to API behavior during testing.
- Insufficient test data.
- Network-related response delays.
- Dependencies between posts, categories, and comments.

---

## 11. Success Criteria

The API will be considered successfully tested when the documented functional requirements are covered by test cases and the API consistently returns expected responses for valid, invalid, and unauthorized requests.