# Account

Returns json data for user's account.

Your API key is the same as your Google Authenticator Secret. You must enable Two Factor Authentication to use API.

URL

/api.php?key=key

* Method:

GET

* URL Params

**Required:**

key=[string]

* Success Response:

  * Code: 200
    Content: { "id": "12", "username": "admin", "balance": "1.72", "address": "1EpoYVs32ojtgENUsDr3fwGm8QLch8ux1b", "supportpin": "16672" "twofactor_enabled": "1" "admin": "1" }
 Error Response:

* Code: 401 UNAUTHORIZED 
Content: { error : "API Key invalid" }
