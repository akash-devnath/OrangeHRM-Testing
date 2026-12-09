# API Testing Report

**Project:** OrangeHRM Web Application Testing  
**Testing Tool:** Postman  
**Testing Type:** API Testing  
**Execution Date:** 09-Dec-2026

## 1. Testing Scope

API testing was performed to validate employee data retrieval from OrangeHRM and practise common HTTP methods using Postman.

## 2. API Test Results

| Test ID | Method | Operation | Status |
|---|---|---|---|
| API-01 | GET | Get All Users | Practised |
| API-02 | GET | Get Employees | 200 OK |
| API-03 | POST | Create Post (JSONPlaceholder) | 201 Created |
| API-04 | PUT | Update Post (JSONPlaceholder) | 200 OK |
| API-05 | DELETE | Delete Post (JSONPlaceholder) | 200 OK |

*Note: POST, PUT and DELETE were practised using JSONPlaceholder, not the OrangeHRM application.*

## 3. Automated API Assertions

Seven automated assertions were implemented for the OrangeHRM employee GET request.

1. Verify HTTP status code is 200.
2. Verify response time is below 3000 ms.
3. Verify response is valid JSON.
4. Verify response contains a data array.
5. Verify response contains metadata and total count.
6. Verify employee array length does not exceed the requested limit.
7. Verify employee records contain empNumber, firstName and lastName.

**Result: 7/7 assertions passed** during the successful authenticated request.

## 4. Authentication Testing

The OrangeHRM employee API required an authenticated session.

An expired session returned HTTP 401 with the message "Session expired". After refreshing the browser session and importing the authenticated request, the API returned employee data successfully.

## 5. Conclusion

Practised GET, POST, PUT and DELETE requests using Postman. Successfully retrieved OrangeHRM employee data and implemented seven automated response validation assertions.

This exercise provided practical experience with HTTP methods, JSON responses, API authentication, status codes and automated API testing.
