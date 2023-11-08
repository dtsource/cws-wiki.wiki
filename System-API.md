## API
[1 Authentication](#authentication)

[2 Finance Codes](#finance-codes)

[2.1 Cost Codes](#1-cost-codes)

[2.2 Budget Codes](#2-budget-codes)

[2.3 GL Codes](#3-gl-codes)

[3 Payrolls](#payrolls)

[4 User Events](#user-events)

[4.1 Getting the created workers for a given subsidiary](#getting-the-created-workers-for-a-given-subsidiary)

[4.2 Getting the created workers for a given subsidiary from a given event_id](#getting-the-created-workers-for-a-given-subsidiary-from-a-given-event_id)

[4.3 Getting the deactivated workers for a given subsidiary](#getting-the-deactivated-workers-for-a-given-subsidiary)

[4.4 Getting the approved workers](#getting-the-approved-workers)

[4.5 Getting the updates a worker has made for a given subsidiary](#getting-the-updates-a-worker-has-made-for-a-given-subsidiary)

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

If log-in is successful the response status will be 201. **You will also receive a JWT in the response header `Authorization`**. If unsuccessful the response status will be 401 and the error will be returned as JSON.

**You will need to use this JWT for all requests to the API, it will expire automatically after 1Hour, after which you will have to log-in again to receive another JWT.**

**For additional security the API will only be able to be accessed by users in the database who have a role of global admin**. If a user who is not a global admin tries to access the API with their credentials they will receive a `403 Forbidden` response:

```
{
    "status": 403,
    "message": "Access only granted to Global Admins"
}
```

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

When the GET Request is made with only the subsidiary code params appended to the end of the URL e.g. `/api/v1/user_events/created?subsidiary[code]=123`. The server will return user events that have occurred since the last time a request was made.

#### 2. User events since the given date

When the GET Request is made with the subsidiary code and since params appended to the end of the URL e.g. `/api/v1/user_events/created?subsidiary[code]=123&since=2019-12-15`. The server will return user events since the given date.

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
      "roles": [
                "Worker"
      ],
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
                "account_name": "Charles Darwin",
                "bank_name": "bank",
                "roll_number": "roll",
                "branch_name": "branch",
                "has_account": true,
                "company_id": 1,
                "validated_at": "2023-09-18T14:31:14.711+01:00",
                "bank_address": "ss",
                "bank_number": null,
                "swift_code": null,
                "bic_code": null,
                "routing_number": null,
                "non_uk_bank_details_document_file_name": null,
                "non_uk_bank_details_document_content_type": null,
                "non_uk_bank_details_document_file_size": null,
                "non_uk_bank_details_document_updated_at": null,
                "account_number": "11111111",
                "sort_code": "100000",
                "non_uk_account_number": null,
                "iban": null          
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
    },
    {
            "event_id": 36059,
            "time": "2023-10-31T15:26:00.681+00:00",
            "user_id": 125,
            "event": "created",
            "active": true,
            "status": "Interview scheduled",
            "roles": [
                "Worker"
            ],
            "personal_details": {
                "title": "mr",
                "first_name": "Worker 15",
                "last_name": "DT",
                "current_address": {
                    "address1": "Loughborough University",
                    "address2": "Brixton Road",
                    "city": "Loughborough",
                    "postcode": "LE113TU",
                    "country_id": null,
                    "company_id": 1,
                    "county_id": 10000
                },
                "correspondence_address": {
                    "address1": "Loughborough University",
                    "address2": "Brixton Road",
                    "city": "Loughborough",
                    "postcode": "LE113TU",
                    "country_id": null,
                    "company_id": 1,
                    "county_id": 10000
                },
                "primary_email": "euser007-dw15@yahoo.com",
                "secondary_email": "euser007-dw15@yahoo.com",
                "mobile": "07889743314",
                "date_of_birth": "1986-11-16T00:00:00.000+00:00",
                "gender": {
                    "id": 27,
                    "name": "Male",
                    "deleted": false,
                    "created_at": "2019-01-17T18:44:14.960+00:00",
                    "updated_at": "2019-01-17T18:44:15.013+00:00",
                    "company_id": 1
                },
                "national_insurance_no": "JG462182K"
            },
            "passport_details": {
                "passport_no": "16CR86354",
                "passport_expiry": "2022-01-31T00:00:00.000+00:00",
                "issuing_country": "uk"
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
            "emergency_contact": {
                "name": "sada",
                "address": "sad",
                "phone": "07879843313",
                "company_id": 1
            },
            "bank_detail": null,
            "pay_grade_detail": null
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
      "roles": [
                "Worker"
      ],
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
          "account_name": "Account name",
                "bank_name": "bank",
                "roll_number": "roll",
                "branch_name": "branch",
                "has_account": true,
                "company_id": 1,
                "validated_at": "2023-09-18T14:31:14.711+01:00",
                "bank_address": "ss",
                "bank_number": null,
                "swift_code": null,
                "bic_code": null,
                "routing_number": null,
                "non_uk_bank_details_document_file_name": null,
                "non_uk_bank_details_document_content_type": null,
                "non_uk_bank_details_document_file_size": null,
                "non_uk_bank_details_document_updated_at": null,
                "account_number": "11111111",
                "sort_code": "100000",
                "non_uk_account_number": null,
                "iban": null 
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
    },
    {
            "event_id": 36059,
            "time": "2023-10-31T15:26:00.681+00:00",
            "user_id": 125,
            "event": "created",
            "active": true,
            "status": "Interview scheduled",
            "roles": [
                "Worker"
            ],
            "personal_details": {
                "title": "mr",
                "first_name": "Worker 15",
                "last_name": "DT",
                "current_address": {
                    "address1": "Loughborough University",
                    "address2": "Brixton Road",
                    "city": "Loughborough",
                    "postcode": "LE113TU",
                    "country_id": null,
                    "company_id": 1,
                    "county_id": 10000
                },
                "correspondence_address": {
                    "address1": "Loughborough University",
                    "address2": "Brixton Road",
                    "city": "Loughborough",
                    "postcode": "LE113TU",
                    "country_id": null,
                    "company_id": 1,
                    "county_id": 10000
                },
                "primary_email": "euser007-dw15@yahoo.com",
                "secondary_email": "euser007-dw15@yahoo.com",
                "mobile": "07867743314",
                "date_of_birth": "1986-11-16T00:00:00.000+00:00",
                "gender": {
                    "id": 27,
                    "name": "Male",
                    "deleted": false,
                    "created_at": "2019-01-17T18:44:14.960+00:00",
                    "updated_at": "2019-01-17T18:44:15.013+00:00",
                    "company_id": 1
                },
                "national_insurance_no": "JG462182K"
            },
            "passport_details": {
                "passport_no": "16CR86354",
                "passport_expiry": "2022-01-31T00:00:00.000+00:00",
                "issuing_country": "uk"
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
            "emergency_contact": {
                "name": "sada",
                "address": "sad",
                "phone": "07898743313",
                "company_id": 1
            },
            "bank_detail": null,
            "pay_grade_detail": null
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
      "event": "deactivated",
      "active": false,
      "status": "Approved",
      "roles": [
                "Worker"
      ],
      "personal_details": {
        "title": "mr",
        "first_name": "James",
        "last_name": "Smith",
        "current_address": {
                    "address1": "15882 Hessel Village",
                    "address2": "Apt. 693",
                    "city": "Hahnland",
                    "postcode": "DA67 3YH",
                    "country_id": 28255,
                    "company_id": 1,
                    "county_id": 9998         
        },
        "correspondence_address": {
                    "address1": "15882 Hessel Village",
                    "address2": "Apt. 693",
                    "city": "Hahnland",
                    "postcode": "DA67 3YH",
                    "country_id": 28255,
                    "company_id": 1,
                    "county_id": 9998
                },
        "primary_email": "js@gmail.com",
        "secondary_email": null,
        "mobile": "07963489631",
        "date_of_birth": "1985-03-16T00:00:00.000+00:00",
        "gender": {
                    "id": 28,
                    "name": "Female",
                    "deleted": false,
                    "created_at": "2019-01-17T18:44:14.962+00:00",
                    "updated_at": "2019-01-17T18:44:15.014+00:00",
                    "company_id": 1
        },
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
          "phone": "7963484521",
          "company_id": 1
        },
        "bank_detail": {
                "account_name": "Kymberly Friesen",
                "bank_name": "Bank of England",
                "roll_number": "123456",
                "branch_name": "South Yorkshire",
                "has_account": true,
                "company_id": 1,
                "validated_at": null,
                "bank_address": "200 Samuel Unions",
                "bank_number": null,
                "swift_code": null,
                "bic_code": null,
                "routing_number": null,
                "non_uk_bank_details_document_file_name": null,
                "non_uk_bank_details_document_content_type": null,
                "non_uk_bank_details_document_file_size": null,
                "non_uk_bank_details_document_updated_at": null,
                "account_number": "12345678",
                "sort_code": "123456",
                "non_uk_account_number": null,
                "iban": null
        },
        "pay_grade_detail": {
            "expiry_date": null,
            "payroll_no": "056289",
            "staff_no": null,
            "company_id": 1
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
      "event": "deactivated",
      "active": false,
      "status": "Approved",
      "roles": [
                "Worker"
      ],
      "personal_details": {
        "title": "mr",
        "first_name": "Gary",
        "last_name": "Bloggs",
        "current_address": {
          "address1": "84 Umbridge Drive",
          "address2": null,
          "city": "London",
          "county": "Cambridgeshire",
          "postcode": "NW785JU",
          "country_id": 28255,
          "company_id": 1,
          "county_id": 9998
        },
        "correspondence_address": null,
        "primary_email": "gb@gmail.com",
        "secondary_email": null,
        "mobile": "079634897521",
        "date_of_birth": "1984-03-15T00:00:00.000+00:00",
        "gender": {
                    "id": 28,
                    "name": "Female",
                    "deleted": false,
                    "created_at": "2019-01-17T18:44:14.962+00:00",
                    "updated_at": "2019-01-17T18:44:15.014+00:00",
                    "company_id": 1
                },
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

If request is successful you will receive a response with status 200 and a JSON message response with information about the approved users.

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
      "event": "approved",
      "active": true,
      "status": "Approved",
      "roles": [
                "Worker"
      ],
      "personal_details": {
        "title": "mr",
        "first_name": "James",
        "last_name": "Smith",
        "current_address": {
          "address1": "Flat 86 The Stables",
          "address2": "Bridge Lane",
          "city": "London",
          "county": "Buckinghamshire",
          "postcode": "N129JU",
          "country_id": 28255,
          "company_id": 1,
          "county_id": 10005
        },
        "correspondence_address": null,
        "primary_email": "js@gmail.com",
        "secondary_email": null,
        "mobile": "07963489631",
        "date_of_birth": "1985-03-16T00:00:00.000+00:00",
        "gender": {
                    "id": 43,
                    "name": "Prefer not to say",
                    "deleted": false,
                    "created_at": "2019-04-05T11:27:10.681+01:00",
                    "updated_at": "2019-04-05T11:27:10.681+01:00",
                    "company_id": 1
        },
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
          "phone": "7963484521",
          "company_id": 1
        },
        "bank_detail": {
                "account_name": null,
                "bank_name": "Barclays Bank",
                "roll_number": null,
                "branch_name": null,
                "has_account": false,
                "company_id": 1,
                "validated_at": null,
                "bank_address": "60780 Wolf Trail",
                "bank_number": "123456",
                "swift_code": "123456",
                "bic_code": "123456",
                "routing_number": "123456",
                "non_uk_bank_details_document_file_name": null,
                "non_uk_bank_details_document_content_type": null,
                "non_uk_bank_details_document_file_size": null,
                "non_uk_bank_details_document_updated_at": null,
                "account_number": null,
                "sort_code": null,
                "non_uk_account_number": "123456",
                "iban": "123456"
        },
        "pay_grade_detail": {
            "expiry_date": null,
            "payroll_no": "056289",
            "staff_no": null,
            "company_id": 1
        }
      }
    },
    {
      "user_id": 1137,
      "event": "approved",
      "active": true,
      "status": "Approved",
      "roles": [
                "Worker"
      ],
      "personal_details": {
        "title": "mr",
        "first_name": "Gary",
        "last_name": "Bloggs",
        "current_address": {
          "address1": "84 Umbridge Drive",
          "address2": null,
          "city": "London",
          "county": "Cambridgeshire",
          "postcode": "NW785JU",
          "country_id": 28255,
          "company_id": 1,
          "county_id": 10068
        },
        "correspondence_address": null,
        "primary_email": "gb@gmail.com",
        "secondary_email": null,
        "mobile": "079634897521",
        "date_of_birth": "1984-03-15T00:00:00.000+00:00",
        "gender": {
                    "id": 28,
                    "name": "Female",
                    "deleted": false,
                    "created_at": "2019-01-17T18:44:14.962+00:00",
                    "updated_at": "2019-01-17T18:44:15.014+00:00",
                    "company_id": 1
        },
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

Note: you will only receive approved users who have been approved since the last time you made this request or since the given date for the given subsidiary. Any fields which do not have a value will display as `null`.

There are 2 main reasons why your request may be unsuccessful. A subsidiary with that code does not exist or there are no approved users since the last time you made this request. If either of these are the case you will receive a response to notify you.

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
  "message": "There are no new approved user events since the last time you made a request on 2019-01-02 11:44:11 +0000 for subsidiary with code 123"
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
		    "event": "updated",
                    "event_id": 35932, 
                    "time": "2022-10-19T11:57:29.628+01:00",
		    "active": true,
		    "status": "Approved",
		    "roles": [
                             "Worker"
                    ],
            "profile_section": "personal detail",
            "changes": [
                {
                    "id": 870,
                    "field_name": "first_name",
                    "previous": "Joseph",
                    "current": "Joe"
                }
            ],
            "profile_section": "eligibility",
            "changes": [
                {
                    "id": 16421,
                    "field_name": "has_different_hour_restrictions_during_termtime",
                    "previous": "t",
                    "current": "empty",
                    "company_id": 1
                },
                {
                    "id": 16420,
                    "field_name": "has_working_hour_restrictions",
                    "previous": "t",
                    "current": "empty",
                    "company_id": 1
                },
                {
                    "id": 16419,
                    "field_name": "has_limited_leave_to_remain",
                    "previous": "t",
                    "current": "empty",
                    "company_id": 1
                },
                {
                    "id": 16418,
                    "field_name": "share_code_details",
                    "previous": "asdasdasdas",
                    "current": "empty",
                    "company_id": 1
                },
                {
                    "id": 16417,
                    "field_name": "share_code",
                    "previous": "asdasdsad",
                    "current": "empty",
                    "company_id": 1
                },
                {
                    "id": 16416,
                    "field_name": "hours_permitted_out_term_time",
                    "previous": "35.0",
                    "current": "empty",
                    "company_id": 1
                },
                {
                    "id": 16415,
                    "field_name": "hours_permitted_term_time",
                    "previous": "20.0",
                    "current": "empty",
                    "company_id": 1
                },
                {
                    "id": 16414,
                    "field_name": "documentation_type",
                    "previous": "share_code_or_online_right_to_work_check",
                    "current": "passport",
                    "company_id": 1
                },
                {
                    "id": 16413,
                    "field_name": "passport_expiry",
                    "previous": "empty",
                    "current": "2025-10-29 00:00:00 +0000",
                    "company_id": 1
                },
                {
                    "id": 16412,
                    "field_name": "passport_no",
                    "previous": "empty",
                    "current": "221321412",
                    "company_id": 1
                },
                {
                    "id": 16411,
                    "field_name": "passport_type",
                    "previous": "empty",
                    "current": "international",
                    "company_id": 1
                },
                {
                    "id": 16410,
                    "field_name": "has_passport",
                    "previous": "f",
                    "current": "t",
                    "company_id": 1
                },
                {
                    "id": 16409,
                    "field_name": "updated_at",
                    "previous": "2023-10-19 11:57:29 +0100",
                    "current": "2023-10-31 14:07:35 +0000",
                    "company_id": 1
                }
            ],
            "payroll_no": "156"
        },
        {
            "user_id": 115,
            "event": "updated",
            "event_id": 36019,
            "time": "2023-10-31T14:09:17.383+00:00",
            "active": true,
            "status": "Interview scheduled",
            "roles": [
                "Worker"
            ],
            "profile_section": "eligibility",
            "changes": [
                {
                    "id": 16444,
                    "field_name": "visa_check_date",
                    "previous": "empty",
                    "current": "2023-10-31 00:00:00 +0000",
                    "company_id": 1
                },
                {
                    "id": 16443,
                    "field_name": "visa_checked_by",
                    "previous": "empty",
                    "current": "John",
                    "company_id": 1
                },
                {
                    "id": 16442,
                    "field_name": "hours_permitted_out_term_time",
                    "previous": "empty",
                    "current": "40.0",
                    "company_id": 1
                },
                {
                    "id": 16441,
                    "field_name": "hours_permitted_term_time",
                    "previous": "empty",
                    "current": "20.0",
                    "company_id": 1
                },
                {
                    "id": 16440,
                    "field_name": "visa_number",
                    "previous": "empty",
                    "current": "123123123",
                    "company_id": 1
                },
                {
                    "id": 16439,
                    "field_name": "rtw_check_date",
                    "previous": "empty",
                    "current": "2023-10-27 00:00:00 +0100",
                    "company_id": 1
                },
                {
                    "id": 16438,
                    "field_name": "rtw_checked_by",
                    "previous": "empty",
                    "current": "John",
                    "company_id": 1
                },
                {
                    "id": 16437,
                    "field_name": "visa_type_id",
                    "previous": "empty",
                    "current": "8",
                    "company_id": 1
                },
                {
                    "id": 16436,
                    "field_name": "visa_expiry_date",
                    "previous": "2023-10-26 00:00:00 +0100",
                    "current": "2025-10-31 00:00:00 +0000",
                    "company_id": 1
                },
                {
                    "id": 16435,
                    "field_name": "updated_at",
                    "previous": "2023-10-31 14:07:35 +0000",
                    "current": "2023-10-31 14:09:17 +0000",
                    "company_id": 1
                }
            ],
            "payroll_no": "gsdgasdad"
        },
        {
            "user_id": 1137,
		    "event": "updated",
                    "event_id": 35934, 
                    "time": "2022-10-19T11:57:30.111+01:00",
		    "active": true,
		    "status": "Approved",
		    "roles": [
                      "Worker"
                    ],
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
            "profile_section": "tax detail",
            "changes": [
                {
                    "id": 16400,
                    "field_name": "statement_applied",
                    "previous": "f",
                    "current": "empty",
                    "company_id": 1
                },
                {
                    "id": 16399,
                    "field_name": "loan_type_id",
                    "previous": "8",
                    "current": "empty",
                    "company_id": 1
                },
                {
                    "id": 16398,
                    "field_name": "has_loan",
                    "previous": "t",
                    "current": "empty",
                    "company_id": 1
                },
                {
                    "id": 16397,
                    "field_name": "starter_declaration_id",
                    "previous": "18",
                    "current": "empty",
                    "company_id": 1
                }
            ],
            "payroll_no": "156"
        },
        {
            "user_id": 1137,
	        "event": "updated",
                "event_id": 35939, 
                "time": "2022-10-19T11:57:30.111+01:00",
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
	        "event": "updated",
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

