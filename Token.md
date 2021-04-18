
| Protocol | Method | URL|
|:--------------:|:-------------:|:-------------:|
| HTTP| POST |  https://beta-api.crunchyroll.com/auth/v1/token |

## Headers
### Authorization  
Requires a Basic type authorization.

## Cookies
### session_id
### etp_rt

## Arguments
### grant_type  
Unknown.

## Response
```
{
  "access_token": string,
  "expires_in": integre,
  "token_type": string,
  "scope": string,
  "country": string
}
```