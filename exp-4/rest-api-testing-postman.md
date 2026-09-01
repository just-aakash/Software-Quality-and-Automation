# Experiment 04: REST API Testing Using Postman

## Title
Test the GET, POST, PUT, and DELETE methods of a sample API using Postman. Check response data and status codes.

## Aim
To test GET, POST, PUT, and DELETE requests using Postman and verify the API response, status code, and submitted data.

## Requirements
- Postman
- Internet connection
- Sample API: Postman Echo (`https://postman-echo.com`)

## Theory

| Method or status code | Purpose |
|---|---|
| GET | Retrieves data |
| POST | Sends or submits data |
| PUT | Sends data to update or replace a resource |
| DELETE | Requests deletion of a resource |
| 200 OK | Request was successful |
| 401 Unauthorized | Request was not authorized |
| 404 Not Found | Resource was not found |
| 500 Internal Server Error | Server returned an error response |

## Test environment
- API: Postman Echo
- Tool: Postman
- Record the actual date, Postman version, and environment used for your run.

## Test cases

### TC-API-01: GET request
- **Method:** GET
- **URL:** `https://postman-echo.com/get`
- **Query parameters:** `name=TestUser`, `role=Developer`, `hobby=Cricket`
- **Expected result:** HTTP 200 OK. The response should include the submitted query parameters.

### TC-API-02: POST request
- **Method:** POST
- **URL:** `https://postman-echo.com/post`
- **Body:** Raw JSON

```json
{
  "name": "Akash Tiwari",
  "profession": "QA Tester"
}
```

- **Expected result:** HTTP 200 OK. The response should include the submitted JSON data.

### TC-API-03: PUT request
- **Method:** PUT
- **URL:** `https://postman-echo.com/put`
- **Body:** Raw JSON

```json
{
  "name": "Akash",
  "profession": "Student"
}
```

- **Expected result:** HTTP 200 OK. The response should include the submitted data.

### TC-API-04: DELETE request
- **Method:** DELETE
- **URL:** `https://postman-echo.com/delete`
- **Body:** A JSON body may be included for demonstration.

```json
{
  "name": "Test User"
}
```

- **Expected result:** HTTP 200 OK.

### TC-API-05: Unauthorized status response
- **Method:** GET
- **URL:** `https://postman-echo.com/status/401`
- **Expected result:** HTTP 401 Unauthorized.
- **Note:** This URL deliberately returns 401. It does not verify whether authentication credentials are correct.

### TC-API-06: Not-found status response
- **Method:** GET
- **URL:** `https://postman-echo.com/status/404`
- **Expected result:** HTTP 404 Not Found.

### TC-API-07: Server-error status response
- **Method:** GET
- **URL:** `https://postman-echo.com/status/500`
- **Expected result:** HTTP 500 Internal Server Error.
- **Note:** This URL simulates a 500 response; it does not show that the Echo service has actually failed.

## Authentication note
The source demonstrates Basic Auth while requesting `/status/401`. Because that route is designed to return 401, this only demonstrates a status-code response; it does not prove that the credentials were checked.

To test authentication properly, use an authorized endpoint that requires authentication. Never include real passwords, API keys, or tokens in screenshots or GitHub files.

## Results recorded in the source

| Request | Expected status | Status recorded in source |
|---|---:|---:|
| GET `/get` | 200 | 200 |
| POST `/post` | 200 | 200 |
| PUT `/put` | 200 | 200 |
| DELETE `/delete` | 200 | 200 |
| GET `/status/401` | 401 | 401 |
| GET `/status/404` | 404 | 404 |
| GET `/status/500` | 500 | 500 |

Update the results using your own Postman run. Do not copy these as your actual results unless you observed them.

## Conclusion
The GET, POST, PUT, and DELETE requests were tested using Postman. The response data and status codes were checked. Postman Echo is a demonstration service and does not permanently create, update, or delete data.