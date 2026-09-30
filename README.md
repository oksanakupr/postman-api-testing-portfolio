# REST API Testing Portfolio - Postman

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

## API Operations Tested

The collection covers the main CRUD operations:

- **POST** — Create an object
- **GET** — Retrieve an object
- **PATCH** — Partially update an object
- **PUT** — Update/replace an object
- **DELETE** — Delete an object

## Positive Test Flow

The positive workflow includes:

1. Create a new object using POST.
2. Save the returned object ID as a Postman collection variable.
3. Retrieve the created object using GET.
4. Validate the returned object data.
5. Update the object using PATCH.
6. Verify the PATCH update using GET.
7. Update the object using PUT.
8. Delete the object using DELETE.
9. Verify that the deleted object can no longer be retrieved.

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
- Object IDs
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

Anyone running the project must generate their own API key and create an `api_key` environment variable in Postman.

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
│   ├── Delete Object
│   └── Verify Object Deleted
│
└── Negative Tests
    ├── Nonexistent Object
    ├── Missing API Key
    ├── Invalid API Key
    └── Invalid Request Body
```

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

## Running the Project

1. Import the Postman collection.
2. Create or select a Postman environment.
3. Add an environment variable named `api_key`.
4. Generate your own API key from RESTful-API.dev.
5. Select the environment in Postman.
6. Run the collection using Postman Collection Runner.

## Security

API keys and other secrets should never be committed to a Git repository.

This project uses Postman variables so authentication credentials remain outside the collection and repository.
