# Api methods description

### getAccount
Get information about an account, bound to the *token* provided

|Method|Address|
|------|-------|
|GET|/api/v\<api_version\>/accounts/|

|Parameter|Type|Required|Description|
|---|---|---|---|
|token|string|true|Authorization token of the account|

Response:
    
    {
        "result": {
            "firstName": null,
            "lastName": null,
            "patronymic": null,
            "role": "ghost",
            "studyGroup": null,
            "tgId": null,
            "username": "max"
        },
        "status": "ok"
    }

### createAccount
Create new account

|Method|Address|
|------|-------|
|POST|/api/v\<api_version\>/accounts/|

|Parameter|Type|Required|Description|
|---|---|---|---|
|username|string|true|Account username|
|password|string|true|Account password|

Response:
    
    {
      "result": {
        "id": "575b3581aa87dd1cd0e137ab",
        "token": "cQY85mgmSxZl9G3t1B5ZpbsmWWj0bMxb",
        "username": "max"
      },
      "status": "ok"
    }

### exists
Check whether an account, bound to the *token* given, exists

|Method|Address|
|------|-------|
|GET|/api/v\<api_version\>/accounts/\<token\>/exists|

|Parameter|Type|Required|Description|
|---|---|---|---|
|token|string|true|Account token|

Response:
    
    {
        "result": true,
        "status": "ok"
    }


