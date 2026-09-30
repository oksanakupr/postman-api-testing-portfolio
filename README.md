# REST API Testing Portfolio – Postman

## About the Project

This project demonstrates practical REST API testing using Postman.

The goal of the project is to demonstrate my understanding of API testing concepts including CRUD operations, positive and negative testing, authentication, dynamic variables, request chaining, response validation, and basic performance checks.

The project uses the RESTful API available at RESTful-API.dev.

## Tools & Technologies

- Postman
- REST API
- JSON
- JavaScript assertions
- Postman Collection Runner
- Git & GitHub

## API Operations Tested

The collection covers the main CRUD operations:

- **POST** – Create an object
- **GET** – Retrieve an object
- **PATCH** – Partially update an object
- **PUT** – Update/replace an object
- **DELETE** – Delete an object

## Automated Test Flow

The collection executes the following workflow:

1. Create a new object using POST.
2. Save the returned object ID as a Postman collection variable.
3. Retrieve and validate the created object using GET.
4. Update the object using PATCH.
5. Verify the PATCH update using GET.
6. Update the object using PUT.
7. Test missing API key authentication.
8. Test invalid API key authentication.
9. Delete the object using DELETE.
10. Verify that the deleted object returns **404 Not Found**.
11. Test retrieval of a nonexistent object.
12. Send malformed JSON and verify **400 Bad Request**.

The generated object ID is saved dynamically:

```javascript
pm.collectionVariables.set("object_id", jsonData.id);
```

Subsequent requests use `{{object_id}}`, avoiding hard-coded object IDs.

## Negative Testing

The project includes negative test scenarios for:

- Nonexistent object → **404 Not Found**
- Missing API key → **403 Forbidden**
- Invalid API key → **403 Forbidden**
- Malformed JSON request body → **400 Bad Request**

The tests validate both HTTP status codes and returned error messages.

## Automated Assertions

Postman After-response scripts validate:

- HTTP status codes
- Response properties
- Exact response values
- Dynamically generated object IDs
- Nested JSON data
- Data types
- Error messages
- Response time

Example:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Year is a number", function () {
    pm.expect(jsonData.data.year).to.be.a("number");
});

pm.test("Response time is below 1000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(1000);
});
```

## Authentication

Authenticated requests use an API key passed through the `x-api-key` header.

The real API key is **not stored in this repository**. Requests reference a Postman environment variable:

```text
{{api_key}}
```

Anyone running the project must generate their own API key and configure the `api_key` variable locally in Postman.

## Project Structure

```text
REST API Testing Portfolio
│
├── Positive Tests
│   ├── Create Object
│   ├── Get Object by ID
│   ├── Update Object - PATCH
│   ├── Verify PATCH Update
│   ├── Update Object
│   ├── Missing API Key
│   ├── Invalid API Key
│   ├── Delete Object
│   └── Verify Object Deleted
│
└── Negative Tests
    ├── Nonexistent Object
    └── Invalid Request Body
```

The authentication negative tests are executed before deletion because they use the dynamically created object and therefore require it to still exist.

## Test Run Result

Final Postman Collection Runner execution:

- **47 tests**
- **47 passed**
- **0 failed**
- **0 errors**
- **1 iteration**
- Average response time: **275 ms**

All automated tests completed successfully.
<img width="979" height="741" alt="Screenshot 2026-09-30 at 4 36 35 PM" src="https://github.com/user-attachments/assets/c07805d1-abf4-46de-b8c4-65650e7ba6cc" />


## What I Practiced

Through this project I practiced:

- Understanding HTTP methods and status codes
- Creating and sending REST API requests
- Working with JSON request and response bodies
- Writing automated Postman assertions with JavaScript
- Positive and negative API testing
- API authentication testing
- Using environment and collection variables
- Chaining requests using dynamically generated IDs
- Debugging failed automated tests
- Using the Postman Console
- Handling JSON and plain-text API responses
- Basic response-time validation
- Understanding API rate limiting and HTTP **429 Too Many Requests**
- Using Git and GitHub for version control

## Security

API keys and other secrets should never be committed to a Git repository.

This project uses Postman variables so authentication credentials remain outside the collection and repository.
