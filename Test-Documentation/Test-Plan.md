# Test Plan – E-commerce API Testing

## 1. Project Overview
This project focuses on testing RESTful APIs for an e-commerce product system using Postman and the public DummyJSON API.

The goal is to evaluate API functionality, response structure, data accuracy, and error handling through manual API testing and automated assertions written in Postman.

## 2. Test Objectives
- Verify product retrieval and response data.
- Validate product search and category filtering.
- Verify pagination and selected-field functionality.
- Validate product reviews and metadata.
- Test invalid inputs and non-existing resources.
- Verify simulated product creation, update, and deletion operations.
- Validate HTTP status codes and response properties.

## 3. Test Scope

### In Scope
- Product Information
- Product Search and Filtering
- Reviews and Metadata
- Negative Testing
- Product Mutations (POST, PUT, PATCH, DELETE)

### Out of Scope
- User authentication and authorization
- Payment processing
- Shopping cart and checkout
- Real database persistence
- Performance and load testing
- UI testing

## 4. Test Environment

| Item | Description |
|---|---|
| API | DummyJSON |
| API Base URL | https://dummyjson.com |
| Testing Tool | Postman |
| API Type | REST |
| Data Format | JSON |
| Protocol | HTTPS |
| Test Approach | Manual API Testing with Postman Assertions |

## 5. Test Approach
Testing is performed by sending HTTP requests through Postman and validating responses using JavaScript-based test scripts.

The following HTTP methods are covered:
- GET
- POST
- PUT
- PATCH
- DELETE

Validation includes:
- HTTP status codes
- Response body structure
- Data types and values
- Required fields
- Nested JSON properties
- Negative scenarios
- Date and review data validation

## 6. Test Limitations
DummyJSON is a public demonstration API.

POST, PUT, PATCH, and DELETE operations are simulated and do not permanently modify the server's database.

The project evaluates API responses and validation behavior within the limitations of this test environment.

## 7. Test Deliverables
- Postman Collection
- Test Cases and Assertions
- Test Execution Report
- Test Evidence
- Project Documentation

## 8. Entry and Exit Criteria

### Entry Criteria
- API endpoint is accessible.
- Postman environment is ready.
- Test scenarios are defined.

### Exit Criteria
- All planned requests have been executed.
- All implemented assertions have been evaluated.
- Test results have been documented.
- Known limitations have been identified.
