## URBAN GROCERS API AUTOMATION TESTING

### Description
This project contains automated 
API tests developed to validate 
critical business workflows within 
the Urban Grocers application. The 
objective is to verify the functionality, 
reliability, and integration of multiple 
REST API endpoints through automated testing.

The test suite validates user 
creation, authentication token 
generation, client kit management, 
pet registration, and delivery creation
while ensuring compliance with business
requirements and expected API behavior.

### Main Files
`Configuration.py`:  
Contains the service URL and 
configuration settings required for API requests.


`sender_stand_request.py`:  
Includes methods responsible for sending HTTP 
requests to the application's API endpoints.


`data.py`:  
Stores request payloads, test data,
and expected values used during test execution.  

`create_user_test.py`:  
Contains automated test cases used to validate
endpoint functionality and complete business workflows.

### API Endpoints Covered

- post_new_user(body):  
Creates a new user through a POST request.

- get_users_table():  
Retrieves user information through a GET request.


### Technologies and Testing Techniques Used

- Python:  
Primary language used to develop automated API tests.


- Requests:  
Used to send HTTP requests and validate API responses.


- Pytest:  
Used for test execution, assertions, and reporting.

### Testing Approaches
API Testing:  
- Validation of endpoint functionality, 
request processing, and response behavior.

Functional Testing:  
- Verification of business requirements
and expected system behavior.

Positive and Negative Testing:
- Validation of both successful and error-handling scenarios.

