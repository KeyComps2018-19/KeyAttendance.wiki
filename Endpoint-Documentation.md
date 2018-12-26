## /api/attendance
### GET
Given parameters `day`, `startdate` and `enddate`, returns matching attendance items.
### DELETE
Given a parameter `key`, removes a matching attendance item
### POST
Given a body of the format 
`
{
	"student_id":1234,
	"activity_id":7,
	"date":"2018-11-5",
	"time":"23:00:00"
}
`, creates a new attendance item with matching data.

## /api/activities
### GET
Returns all activity names and ids in the database

## /api/students
### GET
Returns all student information in the database. If parameter `id` is present, attempts to return a matching student given id.
### PATCH
Given a body of the format `{
    "first_name": "John",
    "last_name": "Doe",
    "id": 4929,
    "first_attendance": "2017-01-01",
    "number_visits": 25
}`, finds a student with a matching id and modifies the student object's information.
### POST
Given a body of the format `{
    "first_name": "John",
    "last_name": "Doe",
    "id": 4929,
    "first_attendance": "2017-01-01",
    "number_visits": 25
}`, creates a new student with matching information

## /api/users
### GET
Returns all usernames in the database.
### POST
Given a body of the format 
`{
	"username":"test",
	"password":"test"
}`, creates a new user with matching username and password.

## /api/login
### POST
Given a body of the format 
`{
	"username":"test",
	"password":"test"
}`, validates the supplied credentials. If valid, returns HTTP 200 and a valid authentication token for the user in the body of the response. If invalid, returns HTTP 400.

## Misc Information
All endpoints require that a token is present in the authorization header. Tokens can be acquired by submitting valid credentials via `POST /api/login`