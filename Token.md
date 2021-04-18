Get the access token.

| Protocol | Method | URL|
|:--------------:|:-------------:|:-------------:|
| HTTP| POST |  https://beta-api.crunchyroll.com/auth/v1/token |

## Headers
### Authorization  
Requires a Basic type authorization.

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