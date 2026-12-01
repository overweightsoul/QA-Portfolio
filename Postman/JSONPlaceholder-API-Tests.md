# JSONPlaceholder API Tests

**Tool:** Postman  
**API:** JSONPlaceholder  
**Base URL:** `https://jsonplaceholder.typicode.com`

## TC-API-001 — GET a post

**Method:** GET

**Endpoint:** `/posts/1`

**Expected Result:**
- Status code: `200 OK`
- Response contains `userId`, `id`, `title` and `body`.
- Response format is JSON.

**Actual Result:**
- Status code: `200 OK`
- All expected fields were present.
- Response was returned in JSON format.

**Status:** Pass

## TC-API-002 — Create a post

**Method:** POST

**Endpoint:** `/posts`

**Request Body:**
```json
{
  "title": "My first API test",
  "body": "Created with Postman",
  "userId": 1
}
```

**Expected Result:**
- Status code: `201 Created`
- Response contains the submitted data.
- Response contains a generated post ID.

**Actual Result:**
- Status code: `201 Created`
- Submitted data was returned.
- Generated ID: `101`.

**Status:** Pass

## Summary

Successfully performed GET and POST requests using Postman and verified HTTP status codes and JSON responses.

**Note:** JSONPlaceholder is a fake online REST API for testing and prototyping. The POST response simulates resource creation; it does not persist a real post.
