# Where can I find this API?

The API is exposed by the Login Server.

# API Routes

The API exposes the following routes:

## Authentication
Make a POST request to `/api/auth`

```json
{
    "username": "coolusername",
    "password": "yourpasswordinplaintext"
}
```

If successful, you will receive a session token, which you have to use as a **Bearer** token

```json
{
    "success": true,
    "token": "session"
}
```

Otherwise, you will receive an error message:

```json
{
    "success": false,
    "error": "GENERIC_ERROR_CODE",
    "message": "Error Message"
}
```

## Get all sessions for this user
Make a GET request to `/api/sessions` \
You must have the `Authentication: Bearer <token>` header, otherwise you will fail to authenticate

No parameters are required.

If successful, you will receive a list of sessions

```json
{
    "success": true,
    "sessions": ["session_uid_1", "session_uid_2"]
}
```

Errors look like above.

## Get information about the current user
Make a GET request to `/api/me` \
You must have the `Authentication: Bearer <token>` header, otherwise you will fail to authenticate

No parameters are required.

If successful, you will receive some information about the user.

```json
{
    "success": true,
    "user": {
        "id": 2,
        "username": "r0neko",
        "email": "talnacialexandru@yahoo.com",
        "firstName": "Talnaci",
        "lastName": "Alexandru"
    }
}
```

Errors look like above.

## Inject a packet
Make a POST request to `/api/session/<SESSION_UID>` \
You must have the `Authentication: Bearer <token>` header, otherwise you will fail to authenticate

This is a sample payload which will send a packet with Command ID **11(HAS_MAIL)**, status **1(SERVER_ACK)** and the field **9** that has the value **"727"** - in this case, it represents the number of mails received.

```json
{
    "payload": {
        "command": 11,
        "status": 1,
        "fields": [
            {
                "key": 9,
                "value": "727"
            }
        ]
    }
}
```

Errors look like the first.