Allows you to retrieve profile information.
| Protocol | Method | URL|
|:--------------:|:-------------:|:-------------:|
| HTTP| GET |  https://beta-api.crunchyroll.com/accounts/v1/me/profile |

## Headers
### Authorization  
Requires a Bearer type authorization.

## Arguments
Unknown.

## Response
```
{
  "avatar": string,
  "cr_beta_opt_in": boolean,
  "crleg_email_verified": boolean,
  "email": string,
  "maturity_rating": string,
  "opt_out_android_in_app_marketing": boolean,
  "opt_out_free_trials": boolean,
  "opt_out_new_media_queue_updates": boolean,
  "opt_out_newsletters": boolean,
  "opt_out_pm_updates": boolean,
  "opt_out_promotional_updates": boolean,
  "opt_out_queue_updates": boolean,
  "opt_out_store_deals": boolean,
  "preferred_content_subtitle_language": string,
  "qa_user": boolean,
  "username": string
}
```