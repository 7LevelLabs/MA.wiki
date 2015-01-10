_This wiki is under construction_

##User
####Create
Request:
```json
{
  "data1": "email",
  "data2": "password"
}
```

Response succesfull:
```json
{
  "headers": {},
  "body": {
    "message": "",
    "statusCode": "OK",
    "data1": 1
  },
  "statusCode": "OK"
}
```

where data1 - id of the new user record.

Response error, for example:

```json
{
  "headers": {},
  "body": {
    "message": "User already exists",
    "statusCode": "NOT_VALID_REQUEST",
    "data1": 0
  },
  "statusCode": "BAD_REQUEST"
}
```

####Update user data (name, nick)

####Change user password

####Change user email

##Category

####Create

####Update category data (name, description)

####List categories for the User


##Expense

####Create
USD only - for now.

####List
For the User & Category, Paging

####Currancy rates
System-wide, for now.

####Reports
