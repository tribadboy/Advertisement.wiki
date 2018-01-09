### API: 
* Protocal:  HTTPS    
* Request Method:  _**GET**_ , _**PUT**_ , _**POST**_ , _**DELETE**_  
* Response Type:  JSON/XML 
* Response Code:  2XX , 3XX , 4XX  
* URL Pattern:  `https://api.keeptruckin.com/<version>/<endpoint>`     
* Params: Http Headers & Requests Parameters & Path Parameters   
eg:  https://api.keeptruckin.com/v1/users

<br>

| Header Name | Header Value |
| ----------- | ------------ |
| `X-Api-Key` | `<Company Api Key>` |
| `X-Time-Zone` | `<Time Zone>` |
| `X-Metric-Units` | `<true for metric system of units>` |
| `X-User-Id` | `<Fleet admin's user id>` |
| `Accept` | `application/json(xml)` |  
| `X-KT-Webhook-Signature` | `<Computed signature>` | 

<br>

* Appearing in the GET Requests without id  

`per_page`  int32  default 25 (<100)    
`page_no`  int32  default 1     
  
<br>

### Preparation
* KT ELD Installation  
http://support.keeptruckin.com/articles/Tutorial/Install-and-assign-the-ELD
* App Connection   
http://support.keeptruckin.com/articles/Tutorial/Connect-your-mobile-device-to-your-vehicle-s-ELD
* Data Transmition   
<img src="https://keeptruckin.wpengine.com/wp-content/uploads/2017/09/Announcing-the-KeepTruckin-ELD-with-Cellular.jpg" width="65%" height="60%"> 

url: https://keeptruckin.wpengine.com/wp-content/uploads/2017/09/Announcing-the-KeepTruckin-ELD-with-Cellular.jpg

ELD => cELD   
> In the past, our ELD’s were dependent on a driver’s mobile data plan. They were able to store data on the device itself, but that data did not transfer until a mobile device connected to the ELD and the internet. However, KeepTruckin Cell Enabled ELD’s have a built in sim card which allows the vehicle location to be updated on our servers and the fleet manager’s dashboard in real time. 

<br>

### Endpoints

#### User

* Role: Driver , Fleet_User , Admin  

| Role | Platform | Service |
| :----: | :-------: | ------- |
| Driver | Mobile App | record HOS, create inspection reports, send messages etc |
| Fleet_User/Admin | Web Dashboard | receive GPS, driver performance, vehicle fault codes, IFTA, and fuel consumption information in real time |




#### Vehicles

#### ELD  

#### Groups
> A collection of drivers or vehichles  

#### HOS 

* /available_time `List company drivers with available times`
* /hours_of_service `List company drivers with hours of service`
* /hos_violations `List company drivers' HOS violations`
* /logs `List company drivers' HOS logs`

#### Locations
* Vehicles Locations & Driver Locations & Current Driver/Vehicle

#### Messages
* 4:17'

#### Inspection Reports

#### IFTA Reports
* 4:53'

#### Fault Codes
* 6:22'

#### Driver Performance Events
* Hard Acceleration, Hard Brake, and Hard Corner 

#### Webhook

> To compute the webhook signature, take the HMAC-SHA1 hex digest of the JSON payload using the shared secret.

<br>

### Glossary
| Name | Description |
| :----: | ----------- |
| AOBRD | Automatic On-Board Recording Device |
| DOT | Department Of Transport |
| DVIR | Driver Vehicle Inspection Reports |
| ECU | Electronic Control Unit |
| ELD | Electronic Logging Device |
| EOBR | Electronic On-Board Records |
| FMCSA | Federal Motor Carrier Safety Administration |
| HOS | Hours Of Service |
| IFTA | International Fuel Tax Agreement |
| VIN | Vehicle Identification Number |





