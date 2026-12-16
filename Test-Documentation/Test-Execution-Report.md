# Test Execution Report – E-commerce API Testing

## 1. Execution Summary

| Metric | Result |
|---|---:|
| Total Postman Requests | 16 |
| Total Folders | 5 |
| Test Execution Status | Completed |
| Passed Assertions | All Passed |
| Failed Assertions | 0 |

## 2. Execution Results by Module

| Module | Requests | Result |
|---|---:|---|
| Product Information | 2 | PASS |
| Product Search & Filtering | 4 | PASS |
| Reviews & Metadata | 3 | PASS |
| Negative Testing | 3 | PASS |
| Product Mutations | 4 | PASS |
| **Total** | **16** | **PASS** |

## 3. Testing Coverage

The project covers:
- Product retrieval and response validation.
- Search and category filtering.
- Pagination and selected-field responses.
- Review and metadata validation.
- Invalid IDs and endpoints.
- POST, PUT, PATCH, and DELETE operations.
- HTTP status code and JSON response validation.

## 4. Defects and Observations

No failed assertions remained in the final execution.

The following environment limitation was identified:

DummyJSON simulates product mutation operations. Changes made through POST, PUT, PATCH, and DELETE requests are not permanently stored in the server database.

## 5. Final Result

All 16 Postman requests were executed successfully, and all implemented assertions passed.

The project demonstrates practical experience in REST API testing, Postman request configuration, JavaScript assertions, positive and negative testing, and response validation.

## 6. Test Environment

- API: DummyJSON
- Tool: Postman
- Collection: E-commerce API Testing
- Execution Type: Manual execution with automated assertions
