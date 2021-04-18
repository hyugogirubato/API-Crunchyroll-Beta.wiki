Allows you to retrieve the account ID.
| Protocol | Method | URL|
|:--------------:|:-------------:|:-------------:|
| HTTP| GET |  https://beta-api.crunchyroll.com/accounts/v1/me |

## Headers
### Authorization  
Requires a Bearer type authorization.

## Arguments
Unknown.

## Response
```
{
  "account_id": string,
  "external_id": string,
  "email_verified": boolean,
  "created": string
}
```