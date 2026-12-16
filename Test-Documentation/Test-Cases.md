# Test Cases – E-commerce API Testing

## 1. Product Information
- Retrieve a single product by ID.
- Retrieve all available products.
- Verify product properties, data types, and response structure.

## 2. Product Search & Filtering
- Search products using a search keyword.
- Retrieve products by category.
- Retrieve products using pagination parameters.
- Retrieve selected product fields using the `select` parameter.

## 3. Reviews & Metadata
- Retrieve product review data.
- Validate review structure and required properties.
- Validate review ratings and dates.
- Validate product creation and update dates.

## 4. Negative Testing
- Request a product using a non-existing ID.
- Request a product using an invalid ID.
- Access an invalid API endpoint.
- Validate appropriate error responses.

## 5. Product Mutations

### POST – Add Product
- Submit a new product with valid data.
- Verify the response status and returned product properties.

### PUT – Update Product
- Submit a complete product update.
- Verify updated fields in the response.

### PATCH – Partial Update
- Update selected product fields.
- Verify modified and unchanged properties where applicable.

### DELETE – Delete Product
- Send a product deletion request.
- Verify the response status and deletion confirmation.

## 6. Test Case Design Notes
Test scenarios cover positive testing, negative testing, data validation, response validation, and basic API behavior.

Each Postman request contains JavaScript assertions using `pm.test()` and `pm.expect()` to validate expected response results.

The detailed test scripts and test results are available in the exported Postman Collection.
