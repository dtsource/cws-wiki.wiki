## API

The usage of the API for end-users and developers alike.

*************************************
## 1.1 Developers:

## API Code Structure:
From a pure structural perspective the API should be kept separate in the code from the current "non-api" code.

`app/controllers/api/v1`

All controllers which exist inside of the API **must** inherit from `Api::V1::ApplicationController`

Note: we do not inherit from the web based application controller - this is because there are numerous actions in the application controller which the API does not need.

## Versioning:

Notice `v1` in the directory structure - we will utilise versioning for our API so end-users can continue to use version 1 whilst we develop version 2, allowing for a seamless transition between versions.

## Documentation:

We need to provide clear documentation.
For every new request that we develop we must add documentation to the "Usage" section below in the following format:

*******************

REQUEST

```

Method: POST

Path: http://localhost:3000/api/v1/add_user

Headers:

Content-Type: application/json

Authorization: Bearer <JWT>

Body:

{"user":
	{
	"first_name":"danny",
	"last_name":"aaa",
	"date_of_birth": "01/01/2015",
	"spouse": "Manny Smith",
	"child1": "jermain",
	"child2": "mickey",
	"grandchild1": "max"
	}
}

```


Note: You can add up to 10 children and grandchildren. Those not added, their value will automatically default to null

Expectations: Requires JWT for authentication, received in response header after log-in.

RESPONSE

If creation is successful the response status will be 201. If unsuccessful the response status will be 422. Newly created data returned as JSON.

**************************************************

## API Requests:

Use postman to make requests in development. All requests should maintain a consistent structure and be documented in the usage section below.

## API Responses:

We will respond with JSON to a given request. Responses should be consistent and documented in the usage section below.

In the controller rendering JSON response will look something like this, with the status and message first, then followed by the necessary data:

```
render json: {
      status: 200,
      message: "Successfully created users.",
      user: @user.as_json(only: [:first_name, :last_name], include: { bookings: { only: [:title] } })
    }, status: 200
```

Note: We declare `status` twice. One is inside the actual JSON, the other is for the actual response `response.status`.

## Authentication

We will be using JSON Web Tokens (JWT) and OAuth 2.0 protocol for secure authentication.

1. User logs-in and authenticates - authentication will be handled by devise, but we have created a separate API sessions controller `app\controllers\api\v1\sessions_controller.rb` so any modifications do not affect the current sessions controller for web access.

2. If the authentication is successful Devise will send back in the response a JWT - this will be sent back in the response header.

3. This JWT will contain information in the payload about the user such as `user_id`. This allows you to use devise's built in helper method `current_user` in the controller.

4. The user will have to send this JWT on future requests - this JWT is expected to be in the request header in a key/value format: `Authorization: Bearer <JWT>`. Using OAuth 2.0 protocol.

5. This token tells the server on every request that this user is authenticated and contains the `user_id` in the payload.

6. We will have two ways of destroying the token, either after a certain amount of time has expired (currently 1 hour), or through the user making an HTTP request to our API sessions controller `api_deauthentication` method.

We will be using this gem to configure devise to create and send a JWT and then use it for authentication on future requests:
https://github.com/waiting-for-dev/devise-jwt

**For additional security the API will only be able to be accessed by users in the database who have a role of global admin**. If a user who is not a global admin tries to access the API with their credentials they will receive a `403 Forbidden` response:

```
{
    "status": 403,
    "message": "Access only granted to Global Admins"
}
```

**********************
**********************
**********************

## 1.2 End Users:


## Authentication

REQUEST

Authenticating with the API (log-in)

```

Method: POST

Path: /api/v1/api_authentication

Headers:

Content-Type: application/json


Body:

{"user":
	{
	"email":"user1234@gmail.com",
	"password":"Password1234"
	}
}

```

Note: For initial authentication (log-in) you do not need any authentication.

RESPONSE

If log-in is successful the response status will be 201. You will also receive a JWT in the response header `Authorization`. If unsuccessful the response status will be 401 and the error will be returned as JSON.

**You will need to use this JWT for all requests to the API, it will expire automatically after 1Hour, after which you will have to log-in again to receive another JWT.**

**************************************************

REQUEST

De-authenticating with the API (log-out)

```

Method: DELETE

Path: /api/v1/api_deauthentication

Headers:

Authorization: Bearer <JWT>

```

Note: This will securely revoke the token and deny access to the API using the given token. Authenticate again to generate a new token.

RESPONSE

The response status will be a 204 no content.

************************************************

## Finance Codes

## 1. Cost Codes

REQUEST

Adding and Updating Cost Codes

```
Method: POST

Path: /api/v1/cost_codes

Headers:

Content-Type: application/json

Authorization: Bearer <JWT>

Body:

{"cost_codes":
	[
		{
			"code":"10001001",
			"description":"my description",
			"date_effective" :"2011-08-01",
			"date_non_effective":"2099-12-31",
			"departments":[
				"1234"
			]
		},
		{
			"code":"5678",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": [
				"1234",
				"240491"
			]
		},
		{
			"code":"56789",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": []
		},
		{
			"code":"1234",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": []
		},
		{
			"code":"4567",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": [
				"240491",
				"240492"
			]
		}
	]
}

```

**Note**: All values must be present except for departments. If you do not want to send through any departments you must send an empty array as shown in the examples above.

RESPONSE

If request is successful you will receive a response with status 201 and a JSON message response with the amount of codes created and updated.

e.g.
```
{
    "status": 201,
    "message": "0 new cost codes have been created. 5 existing cost codes have been updated."
}
```

If request is unsuccessful, you will receive a response with status 400 and JSON returning the objects which caused the errors along with their error messages.

e.g.
```
{
    "status": 400,
    "message": "One or more cost codes were invalid, no cost codes were created or updated.",
    "json_errors": [
        {
            "code": "10001001",
            "description": "",
            "date_effective": "2011-08-01T00:00:00.000+01:00",
            "date_non_effective": "2099-12-31T00:00:00.000+00:00",
            "errors": [
                "Description can't be blank"
            ]
        },
        {
            "code": "5678",
            "description": "my description",
            "date_effective": "2020-11-01T00:00:00.000+00:00",
            "date_non_effective": "2019-12-31T00:00:00.000+00:00",
            "errors": [
                "Date effective cannot be greater than expiry date."
            ]
        }
    ]
}
```
********************
## 2. Budget Codes

REQUEST

Adding and Updating Budget Codes

```
Method: POST

Path: /api/v1/budget_codes

Headers:

Content-Type: application/json

Authorization: Bearer <JWT>

Body:

{"budget_codes":
	[
		{
			"code":"10001001",
			"description":"my description",
			"date_effective" :"2011-08-01",
			"date_non_effective":"2099-12-31",
			"departments":[
				"1234"
			]
		},
		{
			"code":"5678",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": [
				"1234",
				"240491"
			]
		},
		{
			"code":"56789",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": []
		},
		{
			"code":"1234",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": []
		},
		{
			"code":"4567",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": [
				"240491",
				"240492"
			]
		}
	]
}

```

**Note**: All values must be present except for departments. If you do not want to send through any departments you must send an empty array as shown in the examples above.

RESPONSE

If request is successful you will receive a response with status 201 and a JSON message response with the amount of codes created and updated.

e.g.
```
{
    "status": 201,
    "message": "0 new budget codes have been created. 5 existing budget codes have been updated."
}
```

If request is unsuccessful, you will receive a response with status 400 and JSON returning the objects which caused the errors along with their error messages.

e.g.
```
{
    "status": 400,
    "message": "One or more budget codes were invalid, no budget codes were created or updated.",
    "json_errors": [
        {
            "code": "10001001",
            "description": "",
            "date_effective": "2011-08-01T00:00:00.000+01:00",
            "date_non_effective": "2099-12-31T00:00:00.000+00:00",
            "errors": [
                "Description can't be blank"
            ]
        },
        {
            "code": "5678",
            "description": "my description",
            "date_effective": "2020-11-01T00:00:00.000+00:00",
            "date_non_effective": "2019-12-31T00:00:00.000+00:00",
            "errors": [
                "Date effective cannot be greater than expiry date."
            ]
        }
    ]
}
```

*********************
## 3. GL Codes

REQUEST

Adding and Updating GL Codes

```
Method: POST

Path: /api/v1/gl_codes

Headers:

Content-Type: application/json

Authorization: Bearer <JWT>

Body:

{"gl_codes":
	[
		{
			"code":"10001001",
			"description":"my description",
			"date_effective" :"2011-08-01",
			"date_non_effective":"2099-12-31",
			"departments":[
				"1234"
			]
		},
		{
			"code":"5678",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": [
				"1234",
				"240491"
			]
		},
		{
			"code":"56789",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": []
		},
		{
			"code":"1234",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": []
		},
		{
			"code":"4567",
			"description":"my description",
			"date_effective":"2018-11-01",
			"date_non_effective":"2019-12-31",
			"departments": [
				"240491",
				"240492"
			]
		}
	]
}

```

**Note**: All values must be present except for departments. If you do not want to send through any departments you must send an empty array as shown in the examples above.

RESPONSE

If request is successful you will receive a response with status 201 and a JSON message response with the amount of codes created and updated.

e.g.
```
{
    "status": 201,
    "message": "0 new gl codes have been created. 5 existing gl codes have been updated."
}
```

If request is unsuccessful, you will receive a response with status 400 and JSON returning the objects which caused the errors along with their error messages.

e.g.
```
{
    "status": 400,
    "message": "One or more gl codes were invalid, no gl codes were created or updated.",
    "json_errors": [
        {
            "code": "10001001",
            "description": "",
            "date_effective": "2011-08-01T00:00:00.000+01:00",
            "date_non_effective": "2099-12-31T00:00:00.000+00:00",
            "errors": [
                "Description can't be blank"
            ]
        },
        {
            "code": "5678",
            "description": "my description",
            "date_effective": "2020-11-01T00:00:00.000+00:00",
            "date_non_effective": "2019-12-31T00:00:00.000+00:00",
            "errors": [
                "Date effective cannot be greater than expiry date."
            ]
        }
    ]
}
```

************************************************

## Payrolls

REQUEST

### Getting the most recent payroll

**Note** how we append to the end of the path `?subsidiary[code]=123`. This is how we pass parameters to the API inside the GET request URL.

```
Method: GET

Path: /api/v1/payrolls?subsidiary[code]=123

Headers:

Content-Type: application/json

Authorization: Bearer <JWT>

```

RESPONSE

If request is successful you will receive a response with status 200 and a JSON message response with information about the most recent payroll.

e.g.
```
{
    "status": 200,
    "message": "Successfully retrieved most recent payroll.",
    "payroll": {
        "payroll_date": "2018-12-18T12:50:26.050+00:00",
        "csv_file": "<link>",
        "subsidiary_name": "LSE",
        "subsidiary_code": "123",
        "processed_by": "Adam"
    }
}
```

There are 2 main reasons why your request may be unsuccessfull. A subsidiary with that code does not exist or there are no payrolls for that subsidiary. If either of these are the case you will receive a response to notify you.

e.g.
```
{
  "status": 206,
  "message": "Unable to find payrolls for that subsidiary"
}
```

or

```
{
  "status": 404,
  "message": "Unable to find subsidiary with that code"
}
```

************************************************

## User Events

There are following ways you can access user events:
1. Date Dependent Request
2. Event ID Request

### Date Dependent Request

A date dependent request will retrieve all user-events since the given date or the last time you made a request if no date is given. When no date is given, this request will never return user events that have been returned in the past. It will only return user events that have occurred since the last time a request was made.

#### 1. User events since you made the last request

When the GET Request is made with only the subsidiary code params appended to the end of the URL e.g. `/api/v1/user_events/created?subsidiary[code]=123`. The sever will return user events that have occurred since the last time a request was made.

#### 2. User events since the given date

When the GET Request is made with the subsidiary code and since params appended to the end of the URL e.g. `/api/v1/user_events/created?subsidiary[code]=123&since=2019-12-15`. The sever will return user events since the given date.

### Event ID Request

An EIR does not care for dates. It will simply retrieve all the user-events for the given subsidiary from the given `event_id`. The URL format for this request looks as follows: `/api/v1/user_events/created?subsidiary[code]=123&user_events[event_id]=150`.

The server will detect the additional `user_events` parameter in the request and return all created user-events from id 150 (inclusive).

****************************
## Getting the created workers for a given subsidiary

**Note** how we append to the end of the path `?subsidiary[code]=123`. This is how we pass parameters to the API inside the GET request URL. **`subsidiary[code]=123` is required**.

```
Method: GET

Path: /api/v1/user_events/created?subsidiary[code]=123
Path: /api/v1/user_events/created?subsidiary[code]=123&since=2019-12-15

Headers:

Content-Type: application/json

Authorization: Bearer <JWT>


```

RESPONSE

If request is successful you will receive a response with status 200 and a JSON message response with information about the newly created users.

e.g.
```
{
  "status": 200,
  "message": "Successfully retrieved all created user events since the last time you made a request on 2018-12-24 13:47:51 +0000",
  "subsidiary_code": "123",
  "events_count": 2,
  "user_events": [
    {
      "event_id": 817,
      "time": "2018-12-27T15:42:32.615+00:00",
      "user_id": 1137,
      "event": "created",
      "active": true,
      "status": "Approved",
      "roles": "Worker",
      "personal_details": {
        "title": "mr",
        "first_name": "James",
        "last_name": "Smith",
        "current_address": {
          "address1": "Flat 86 The Stables",
          "address2": "Bridge Lane",
          "city": "London",
          "county": "Buckinghamshire",
          "postcode": "N129JU"
        },
        "correspondence_address": null,
        "primary_email": "js@gmail.com",
        "secondary_email": null,
        "mobile": "07963489631",
        "date_of_birth": "1985-03-16T00:00:00.000+00:00",
        "gender": "male",
        "national_insurance_no": "jm123456p"
        },
        "passport_details": {
          "passport_no": null,
          "passport_expiry": null,
          "issuing_country": "international"
        },
        "work_permission": {
          "visa_expiry": "2019-01-11T00:00:00.000+00:00",
          "visa_number": null
        },
        "equal_opportunity": {
          "ethnic_origin": "White - Other",
          "nationality": "Angolan",
          "disabled": "decline_to_answer"
        },
        "emergency_contact": {
          "name": "Jenny Smith",
          "address": null,
          "phone": "7963484521"
        },
        "bank_detail": {
          "account_name": "a",
          "bank_name": null,
          "account_number": "22222227",
          "sort_code": "111111",
          "roll_number": null,
          "branch_name": "a"
        },
        "pay_grade_detail": {
            "expiry_date": null,
            "payroll_no": "056289",
            "staff_no": null
        }
      }
    },
    {
      "event_id": 818,
      "time": "2018-12-27T15:42:32.615+00:00",
      "user_id": 1137,
      "event": "created",
      "active": true,
      "status": "Approved",
      "roles": "Worker",
      "personal_details": {
        "title": "mr",
        "first_name": "Gary",
        "last_name": "Bloggs",
        "current_address": {
          "address1": "84 Umbridge Drive",
          "address2": null,
          "city": "London",
          "county": "Cambridgeshire",
          "postcode": "NW785JU"
        },
        "correspondence_address": null,
        "primary_email": "gb@gmail.com",
        "secondary_email": null,
        "mobile": "079634897521",
        "date_of_birth": "1984-03-15T00:00:00.000+00:00",
        "gender": "male",
        "national_insurance_no": "jm123456l"
        },
        "passport_details": {
          "passport_no": null,
          "passport_expiry": null,
          "issuing_country": null
        },
        "work_permission": {
          "visa_expiry": null,
          "visa_number": null
        },
        "equal_opportunity": {
          "ethnic_origin": null,
          "nationality": null,
          "disabled": null
        },
        "emergency_contact": null,
        "bank_detail": null,
        "pay_grade_detail": {
            "expiry_date": null,
            "payroll_no": "056289",
            "staff_no": null
        }
      }
    }
  ]
}
```

Note: you will only receive newly created users who have been created since the last time you made this request or since the given date for the given subsidiary. Any fields which do not have a value will display as `null`.

There are 2 main reasons why your request may be unsuccessful. A subsidiary with that code does not exist or there are no newly created users since the last time you made this request. If either of these are the case you will receive a response to notify you.

e.g.
```
{
  "status": 404,
  "message": "Unable to find subsidiary with code 12354"
}
```

or

```
{
  "status": 206,
  "message": "There are no new created user events since the last time you made a request on 2019-01-02 11:44:11 +0000 for subsidiary with code 123"
}
```

****************************

## Getting the created workers for a given subsidiary from a given `event_id`

**Note** how we append to the end of the path `?subsidiary[code]=123&user_events[event_id]=150`. This is how we pass parameters to the API inside the GET request URL. **`subsidiary[code]=123` is required**.

```
Method: GET

Path: /api/v1/user_events/created?subsidiary[code]=123&user_events[event_id]=150

Headers:

Content-Type: application/json

Authorization: Bearer <JWT>


```

RESPONSE

If request is successful you will receive a response with status 200 and a JSON message response with information about the created users from event_id 150.

e.g.
```
{
  "status": 200,
  "message": "Successfully retrieved all created user events from event_id #150",
  "subsidiary_code": "123",
  "events_count": 2,
  "user_events": [
    {
      "event_id": 817,
      "time": "2018-12-27T15:42:32.615+00:00",
      "user_id": 1137,
      "event": "created",
      "active": true,
      "status": "Approved",
      "roles": "Worker",
      "personal_details": {
        "title": "mr",
        "first_name": "James",
        "last_name": "Smith",
        "current_address": {
          "address1": "Flat 86 The Stables",
          "address2": "Bridge Lane",
          "city": "London",
          "county": "Buckinghamshire",
          "postcode": "N129JU"
        },
        "correspondence_address": null,
        "primary_email": "js@gmail.com",
        "secondary_email": null,
        "mobile": "07963489631",
        "date_of_birth": "1985-03-16T00:00:00.000+00:00",
        "gender": "male",
        "national_insurance_no": "jm123456p"
        },
        "passport_details": {
          "passport_no": null,
          "passport_expiry": null,
          "issuing_country": "international"
        },
        "work_permission": {
          "visa_expiry": "2019-01-11T00:00:00.000+00:00",
          "visa_number": null
        },
        "equal_opportunity": {
          "ethnic_origin": "White - Other",
          "nationality": "Angolan",
          "disabled": "decline_to_answer"
        },
        "emergency_contact": {
          "name": "Jenny Smith",
          "address": null,
          "phone": "7963484521"
        },
        "bank_detail": {
          "account_name": "a",
          "bank_name": null,
          "account_number": "22222227",
          "sort_code": "111111",
          "roll_number": null,
          "branch_name": "a"
        },
        "pay_grade_detail": {
            "expiry_date": null,
            "payroll_no": "056289",
            "staff_no": null
        }
      }
    },
    {
      "event_id": 818,
      "time": "2018-12-27T15:42:32.615+00:00",
      "user_id": 1137,
      "event": "created",
      "active": true,
      "status": "Approved",
      "roles": "Worker",
      "personal_details": {
        "title": "mr",
        "first_name": "Gary",
        "last_name": "Bloggs",
        "current_address": {
          "address1": "84 Umbridge Drive",
          "address2": null,
          "city": "London",
          "county": "Cambridgeshire",
          "postcode": "NW785JU"
        },
        "correspondence_address": null,
        "primary_email": "gb@gmail.com",
        "secondary_email": null,
        "mobile": "079634897521",
        "date_of_birth": "1984-03-15T00:00:00.000+00:00",
        "gender": "male",
        "national_insurance_no": "jm123456l"
        },
        "passport_details": {
          "passport_no": null,
          "passport_expiry": null,
          "issuing_country": null
        },
        "work_permission": {
          "visa_expiry": null,
          "visa_number": null
        },
        "equal_opportunity": {
          "ethnic_origin": null,
          "nationality": null,
          "disabled": null
        },
        "emergency_contact": null,
        "bank_detail": null,
        "pay_grade_detail": {
            "expiry_date": null,
            "payroll_no": "056289",
            "staff_no": null
        }
      }
    }
  ]
}
```

Note: Any fields which do not have a value will display as `null`.

There are 2 main reasons why your request may be unsuccessful. A subsidiary with that code does not exist or there are no newly created users since the given event_id. If either of these are the case you will receive a response to notify you.

e.g.
```
{
  "status": 404,
  "message": "Unable to find subsidiary with code 12354"
}
```

or

```
{
    "status": 206,
    "message": "There are no created user events since event_id #150000, for subsidiary with code 123"
}
```

****************************

## Getting the deactivated workers for a given subsidiary

**Note** how we append to the end of the path `?subsidiary[code]=123`. This is how we pass parameters to the API inside the GET request URL. **`subsidiary[code]=123` is required**.

```
Method: GET

Path: /api/v1/user_events/deactivated?subsidiary[code]=123
Path: /api/v1/user_events/deactivated?subsidiary[code]=123&since=2019-12-15

Headers:

Content-Type: application/json

Authorization: Bearer <JWT>

```

RESPONSE

If request is successful you will receive a response with status 200 and a JSON message response with information about the newly created users.

e.g.
```
{
  "status": 200,
  "message": "Successfully retrieved all deactivated user events since the last time you made a request on 2018-12-24 13:47:51 +0000",
  "subsidiary_code": "123",
  "events_count": 2,
  "user_events": [
    {
      "event_id": 817,
      "time": "2018-12-27T15:42:32.615+00:00",
      "user_id": 1137,
      "event": "created",
      "active": true,
      "status": "Approved",
      "roles": "Worker",
      "personal_details": {
        "title": "mr",
        "first_name": "James",
        "last_name": "Smith",
        "current_address": {
          "address1": "Flat 86 The Stables",
          "address2": "Bridge Lane",
          "city": "London",
          "county": "Buckinghamshire",
          "postcode": "N129JU"
        },
        "correspondence_address": null,
        "primary_email": "js@gmail.com",
        "secondary_email": null,
        "mobile": "07963489631",
        "date_of_birth": "1985-03-16T00:00:00.000+00:00",
        "gender": "male",
        "national_insurance_no": "jm123456p"
        },
        "passport_details": {
          "passport_no": null,
          "passport_expiry": null,
          "issuing_country": "international"
        },
        "work_permission": {
          "visa_expiry": "2019-01-11T00:00:00.000+00:00",
          "visa_number": null
        },
        "equal_opportunity": {
          "ethnic_origin": "White - Other",
          "nationality": "Angolan",
          "disabled": "decline_to_answer"
        },
        "emergency_contact": {
          "name": "Jenny Smith",
          "address": null,
          "phone": "7963484521"
        },
        "bank_detail": {
          "account_name": "a",
          "bank_name": null,
          "account_number": "22222227",
          "sort_code": "111111",
          "roll_number": null,
          "branch_name": "a"
        },
        "pay_grade_detail": {
            "expiry_date": null,
            "payroll_no": "056289",
            "staff_no": null
        },
        "deactivation_reason": "graduated",
        "payroll_no": "15656415641",
        "subsidiaries": [
            "123",
            "456"
        ]
      }
    },
    {
      "event_id": 818,
      "time": "2018-12-27T15:42:32.615+00:00",
      "user_id": 1137,
      "event": "created",
      "active": true,
      "status": "Approved",
      "roles": "Worker",
      "personal_details": {
        "title": "mr",
        "first_name": "Gary",
        "last_name": "Bloggs",
        "current_address": {
          "address1": "84 Umbridge Drive",
          "address2": null,
          "city": "London",
          "county": "Cambridgeshire",
          "postcode": "NW785JU"
        },
        "correspondence_address": null,
        "primary_email": "gb@gmail.com",
        "secondary_email": null,
        "mobile": "079634897521",
        "date_of_birth": "1984-03-15T00:00:00.000+00:00",
        "gender": "male",
        "national_insurance_no": "jm123456l"
        },
        "passport_details": {
          "passport_no": null,
          "passport_expiry": null,
          "issuing_country": null
        },
        "work_permission": {
          "visa_expiry": null,
          "visa_number": null
        },
        "equal_opportunity": {
          "ethnic_origin": null,
          "nationality": null,
          "disabled": null
        },
        "emergency_contact": null,
        "bank_detail": null,
        "pay_grade_detail": {
            "expiry_date": null,
            "payroll_no": "056289",
            "staff_no": null
        },
        "deactivation_reason": "graduated",
        "payroll_no": null,
        "subsidiaries": null
      }
    }
  ]
}
```

Note: you will only receive deactivated users who have been deactivated since the last time you made this request or since the given date for the given subsidiary. Any fields which do not have a value will display as `null`.

There are 2 main reasons why your request may be unsuccessful. A subsidiary with that code does not exist or there are no deactivated users since the last time you made this request. If either of these are the case you will receive a response to notify you.

e.g.
```
{
  "status": 404,
  "message": "Unable to find subsidiary with code 12354"
}
```

or

```
{
  "status": 206,
  "message": "There are no new deactivated user events since the last time you made a request on 2019-01-02 11:44:11 +0000 for subsidiary with code 123"
}
```


****************************
## Getting the approved workers

**Note** how we append to the end of the path `?subsidiary[code]=123`. This is how we pass parameters to the API inside the GET request URL. **`subsidiary[code]=123` is required**.

It will return all approved workers in the company or approved workers since the given date therefore you can provide code of any subsidiary but subsidiary[code] parameter must be provided.

```
Method: GET

Path: /api/v1/user_events/approved?subsidiary[code]=123
Path: /api/v1/user_events/approved?subsidiary[code]=123&since=2019-12-15

Headers:

Content-Type: application/json

Authorization: Bearer <JWT>

```

RESPONSE

If request is successful you will receive a response with status 200 and a JSON message response with information about the newly created users.

e.g.
```
{
  "status": 200,
  "message": "Successfully retrieved all approved user events since the last time you made a request on 2018-12-24 13:47:51 +0000",
  "subsidiary_code": "123",
  "events_count": 2,
  "user_events": [
    {
      "user_id": 1137,
      "event": "created",
      "active": true,
      "status": "Approved",
      "roles": "Worker",
      "personal_details": {
        "title": "mr",
        "first_name": "James",
        "last_name": "Smith",
        "current_address": {
          "address1": "Flat 86 The Stables",
          "address2": "Bridge Lane",
          "city": "London",
          "county": "Buckinghamshire",
          "postcode": "N129JU"
        },
        "correspondence_address": null,
        "primary_email": "js@gmail.com",
        "secondary_email": null,
        "mobile": "07963489631",
        "date_of_birth": "1985-03-16T00:00:00.000+00:00",
        "gender": "male",
        "national_insurance_no": "jm123456p"
        },
        "passport_details": {
          "passport_no": null,
          "passport_expiry": null,
          "issuing_country": "international"
        },
        "work_permission": {
          "visa_expiry": "2019-01-11T00:00:00.000+00:00",
          "visa_number": null
        },
        "equal_opportunity": {
          "ethnic_origin": "White - Other",
          "nationality": "Angolan",
          "disabled": "decline_to_answer"
        },
        "emergency_contact": {
          "name": "Jenny Smith",
          "address": null,
          "phone": "7963484521"
        },
        "bank_detail": {
          "account_name": "a",
          "bank_name": null,
          "account_number": "22222227",
          "sort_code": "111111",
          "roll_number": null,
          "branch_name": "a"
        },
        "pay_grade_detail": {
            "expiry_date": null,
            "payroll_no": "056289",
            "staff_no": null
        }
      }
    },
    {
      "user_id": 1137,
      "event": "created",
      "active": true,
      "status": "Approved",
      "roles": "Worker",
      "personal_details": {
        "title": "mr",
        "first_name": "Gary",
        "last_name": "Bloggs",
        "current_address": {
          "address1": "84 Umbridge Drive",
          "address2": null,
          "city": "London",
          "county": "Cambridgeshire",
          "postcode": "NW785JU"
        },
        "correspondence_address": null,
        "primary_email": "gb@gmail.com",
        "secondary_email": null,
        "mobile": "079634897521",
        "date_of_birth": "1984-03-15T00:00:00.000+00:00",
        "gender": "male",
        "national_insurance_no": "jm123456l"
        },
        "passport_details": {
          "passport_no": null,
          "passport_expiry": null,
          "issuing_country": null
        },
        "work_permission": {
          "visa_expiry": null,
          "visa_number": null
        },
        "equal_opportunity": {
          "ethnic_origin": null,
          "nationality": null,
          "disabled": null
        },
        "emergency_contact": null,
        "bank_detail": null,
        "pay_grade_detail": {
            "expiry_date": null,
            "payroll_no": "056289",
            "staff_no": null
        }
      }
    }
  ]
}
```

Note: you will only receive deactivated users who have been deactivated since the last time you made this request or since the given date for the given subsidiary. Any fields which do not have a value will display as `null`.

There are 2 main reasons why your request may be unsuccessful. A subsidiary with that code does not exist or there are no deactivated users since the last time you made this request. If either of these are the case you will receive a response to notify you.

e.g.
```
{
  "status": 404,
  "message": "Unable to find subsidiary with code 12354"
}
```

or

```
{
  "status": 206,
  "message": "There are no new deactivated user events since the last time you made a request on 2019-01-02 11:44:11 +0000 for subsidiary with code 123"
}
```
****************************

## Getting the updates a worker has made for a given subsidiary

**Note** how we append to the end of the path `?subsidiary[code]=123`. This is how we pass parameters to the API inside the GET request URL. **`subsidiary[code]=123` is required**.

```
Method: GET

Path: /api/v1/user_events/updated?subsidiary[code]=123
Path: /api/v1/user_events/updated?subsidiary[code]=123&since=2019-12-15

Headers:

Content-Type: application/json

Authorization: Bearer <JWT>


```

RESPONSE

If request is successful you will receive a response with status 200 and a JSON message response with information about the updates users have made.

e.g.
```
{
    "status": 200,
    "message": "Successfully retrieved all updated user events since the last time you made a request on 2019-01-02 14:26:20 +0000",
    "subsidiary_code": "123",
    "events_count": 4,
    "user_events": [
        {
            "user_id": 1137,
		    "event": "created",
		    "active": true,
		    "status": "Approved",
		    "roles": "Worker",
            "profile_section": "personal detail",
            "changes": [
                {
                    "id": 870,
                    "field_name": "first_name",
                    "previous": "Joseph",
                    "current": "Joe"
                }
            ],
            "payroll_no": "156"
        },
        {
            "user_id": 1137,
		    "event": "created",
		    "active": true,
		    "status": "Approved",
		    "roles": "Worker",
            "profile_section": "bank detail",
            "changes": [
                {
                    "id": 871,
                    "field_name": "account_number",
                    "previous": "22222225",
                    "current": "22222226"
                },
                {
                    "id": 872,
                    "field_name": "sort_code",
                    "previous": "111114",
                    "current": "111115"
                }
            ],
            "payroll_no": "156"
        },
        {
            "user_id": 1137,
	        "event": "created",
	        "active": true,
	        "status": "Approved",
	        "roles": "Worker",
            "profile_section": "qualification",
            "changes": [
                {
                    "id": 869,
                    "field_name": "year_of_study",
                    "previous": "1",
                    "current": "2"
                }
            ],
            "payroll_no": "156"
        },
        {
            "user_id": 1137,
	        "event": "created",
	        "active": true,
	        "status": "Approved",
	        "roles": "Worker",
            "profile_section": "qualification",
            "changes": [
                {
                    "id": 873,
                    "field_name": "kind",
                    "previous": "BA",
                    "current": "MA"
                },
                {
                    "id": 874,
                    "field_name": "course_title",
                    "previous": "sociology",
                    "current": "Sociology"
                },
                {
                    "id": 875,
                    "field_name": "institution",
                    "previous": "UCL",
                    "current": "University College London"
                },
                {
                    "id": 876,
                    "field_name": "other_info",
                    "previous": "in depth-study",
                    "current": "empty"
                },
                {
                    "id": 877,
                    "field_name": "department_name",
                    "previous": "social sciences",
                    "current": "Social Sciences"
                }
            ],
            "payroll_no": "156"
        }
    ]
}
```

Note: you will only receive updated users who have made an update since the last time you made this request or since the given date for the given subsidiary. If the user submitted a blank field on the form, this will be displayed as `"empty"` in the JSON returned.

There are 2 main reasons why your request may be unsuccessful. A subsidiary with that code does not exist or there are no updated users since the last time you made this request. If either of these are the case you will receive a response to notify you.

e.g.
```
{
  "status": 404,
  "message": "Unable to find subsidiary with code 12354"
}
```

or

```
{
  "status": 206,
  "message": "There are no new updated user events since the last time you made a request on 2019-01-02 11:44:11 +0000 for subsidiary with code 123"
}
```

*********************************************************************************************************
*********************************************************************************************************
*********************************************************************************************************

