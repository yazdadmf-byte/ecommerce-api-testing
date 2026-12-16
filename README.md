# E-commerce API Testing – Postman

A practical REST API testing project using **Postman**, **JavaScript Assertions**, and the public **DummyJSON API**.

## Project Overview

This project demonstrates practical API testing skills through testing an e-commerce product API.

The project includes 16 Postman requests organized into 5 testing modules, covering product information, search and filtering, reviews, metadata, negative scenarios, and product mutation operations.

## Tools & Technologies

- Postman
- REST API
- HTTP Methods (GET, POST, PUT, PATCH, DELETE)
- JavaScript
- JSON
- GitHub
- DummyJSON API

## Project Structure

```text
ecommerce-api-testing/
│
├── README.md
│
├── Postman/
│   ├── E-commerce-API-Testing.postman_collection.json
│   └── README.md
│
├── Test-Documentation/
│   ├── README.md
│   ├── Test-Plan.md
│   ├── Test-Cases.md
│   └── Test-Execution-Report.md
│
└── Evidence/
    └── README.md
```

## Test Modules

| Module | Requests | Coverage |
|---|---:|---|
| Product Information | 2 | Single and all products |
| Product Search & Filtering | 4 | Search, categories, pagination, selected fields |
| Reviews & Metadata | 3 | Reviews, dates, metadata |
| Negative Testing | 3 | Invalid IDs and endpoints |
| Product Mutations | 4 | POST, PUT, PATCH, DELETE |
| **Total** | **16** | |

## Testing Approach

The project uses Postman to send API requests and JavaScript assertions to validate:

- HTTP status codes
- Response body structure
- Data types and expected values
- Nested JSON properties
- Product and review data
- Negative scenarios and error responses

## Test Results

- Total Requests: 16
- Completed Requests: 16
- Failed Assertions: 0
- Final Execution Status: PASS

## Documentation

- [Test Plan](Test-Documentation/Test-Plan.md)
- [Test Cases](Test-Documentation/Test-Cases.md)
- [Test Execution Report](Test-Documentation/Test-Execution-Report.md)
- [Postman Collection](Postman/E-commerce-API-Testing.postman_collection.json)
- [Test Evidence](Evidence/README.md)

## API Under Test

**DummyJSON:** https://dummyjson.com/docs/products

DummyJSON is a public demonstration API. Product mutation operations (POST, PUT, PATCH, DELETE) are simulated and do not permanently modify server data.

## Project Purpose

This project was developed as a practical learning and portfolio project to demonstrate foundational skills in REST API testing, Postman, test case design, response validation, and test documentation.
