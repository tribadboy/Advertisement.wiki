# Prepare
### Get access token by user authentication，then generate session and api.
`user_0 => access_token_0`

`access_token_0 = 'xxx'  `  
`access_token_1 = 'xxx'`  
`access_token_2 = 'xxx'`  

`session_0 = FacebookSession(`  
    `app_id=my_app_id,`  
    `app_secret=my_app_secret,`  
    `proxies=proxies,`  
    `timeout=timeout,`  
    `access_token=access_token_0`  
`)`  

`api_0 = FacebookAdsApi(session=session_0,api_version=api_version)`  

`my_account = AdAccount(fbid=ad_account_id,api=api_0)`  

***

# Feature
## Detailed Targeting
[refer to api document](https://developers.facebook.com/docs/marketing-api/targeting-search)
* Search  
* Suggestions  
* Browse  
* Validation  

**Code Example**   

`params1 = { 'q':'harvard' , ... }`  
`my_account.get_targeting_search(params=params1) `  
 
`params2 = {  'targeting_list': [{'type':'interests','id':6003283735711}] , ...}`
`my_account.get_targeting_suggestions(params=params2)`

`params3 = {...}`  
`my_account.get_targeting_browse(params3)`

**Params Spec**  
param1:

| Name  | Type | Description |	Required |  
| --------   | :-----:  | :----: | :----: |
| q        | string      |   Query string    |    Yes    |
| limit        | integer      |   Number of results    |  No      |
| limit_type       | string     |   Limit the type of audience to retrieve. Default to all types    |   No     |
|  locale     |   string    |   The locale to display audience names and descriptions, if available. Default to ad account's locale    |    No  |
 
param2:
 
| Name  | Type | Description |	Required |  
| --------   | :-----:  | :----: | :----: |
| targeting_list      | Array of {'type':'{TYPE}', 'id':{ID}}      |  Pairs as input audience for suggestions   |    Yes    |
| limit        | integer      |   Number of results    |  No      |
| limit_type       | string     |   Limit the type of audience to retrieve. Default to all types    |   No     |
|  locale     |   string    |   The locale to display audience names and descriptions, if available. Default to ad account's locale    |    No  |

param3:

| Name  | Type | Description |	Required |  
| --------   | :-----:  | :----: | :----: |
| limit_type       | string     |   Limit the type of audience to retrieve. Default to all types    |   No     |
|  locale     |   string    |   The locale to display audience names and descriptions, if available. Default to ad account's locale    |    No  |

**Response**   
> {  
&emsp;  "data": [  
&emsp;&emsp;     {  
&emsp;&emsp;&emsp;      "id": "6003283735711",  
&emsp;&emsp;&emsp;      "name": "Harvard University",  
&emsp;&emsp;&emsp;      "type": "interests",  
 &emsp;&emsp;&emsp;     "path": [  
 &emsp;&emsp;&emsp;       "Interests",  
  &emsp;&emsp;&emsp;      "Additional Interests",  
  &emsp;&emsp;&emsp;      "Harvard University"  
 &emsp;&emsp;&emsp;     ],  
&emsp;&emsp;      "audience_size": 22821890  
&emsp;    },  
 &emsp;    ......  
}  

> **Only TargetingBrowse can get audience description.**

<br> 

**Code Example**  

`params4 = {'targeting_list':  
[{'type':'interests','id':6003283735711}, {'type':'relationship_statuses','id':100}]}`
`my_account.get_targeting_validation(params=params4)`

**Params Spec**  


| Name  |	Type	 |  Description  |
| ----  |  ------- |   ------- |
| targeting_list | Array of {'type':'{TYPE}', 'id':{ID}} | Array of {'type':'{TYPE}', 'id':{ID}} pairs for validation. Perferred. |
| id_list | array of strings | Array of IDs for validation. Succeeds only if an ID is uniquely identifiable in our audience database |
| name_list | array of strings | Array of Strings for validation. Interests only, case insensitive |
| locale | string | Locale to display audience names and descriptions. Defaults to ad account's locale |

> Please provide at least one of the targeting_list, id_list and name_list parameters.

**Response** 
> [ {  
 &emsp;   "audience_size": 13288480,  
 &emsp;   "id": "6003283735711",  
  &emsp;  "name": "Harvard University",  
   &emsp; "path": [  
  &emsp;&emsp;      "Interests",  
  &emsp;&emsp;      "Additional Interests",  
   &emsp;&emsp;     "Harvard University"  
   &emsp; ],  
   &emsp; "type": "interests",  
   &emsp; "valid": true  
},{  
  &emsp;  "id": "100",  
  &emsp;  "type": "relationship_statuses",  
   &emsp; "valid": false  
}]