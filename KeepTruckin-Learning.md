**Date: 01/09/2018**
# Main Content
<a href="#1"> _**1.API Requirement**_ </a>  
<a href="#2"> _**2.Preparation**_ </a>  
<a href="#3"> _**3.Endpoints**_ </a>  
<a href="#4"> _**4.Glassory**_ </a>  
<a href="#5"> _**5.KeepTruckin VS HOS247**_ </a>

***

<a id="1"></a>
### API Requirement: 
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

<a id="2"></a>
### Preparation
* KT ELD Installation  
http://support.keeptruckin.com/articles/Tutorial/Install-and-assign-the-ELD
* App Connection   
http://support.keeptruckin.com/articles/Tutorial/Connect-your-mobile-device-to-your-vehicle-s-ELD
* Data Transmition   
<img src="https://keeptruckin.wpengine.com/wp-content/uploads/2017/09/Announcing-the-KeepTruckin-ELD-with-Cellular.jpg" width="65%" height="60%"> 

image url: https://keeptruckin.wpengine.com/wp-content/uploads/2017/09/Announcing-the-KeepTruckin-ELD-with-Cellular.jpg

Basic Image:    
<img src="https://github.com/tribadboy/Advertisement/blob/master/ELD%20Basic%20Solution.png" width="60%" height="60%">

image url: https://www.uscellular.com/business/eld/index.html    

Special Example: http://www.assuredtelematics.com/blog-details.php?id=908#sthash.qBbmyShc.dpbs    

ELD => cELD   
> In the past, our ELD’s were dependent on a driver’s mobile data plan. They were able to store data on the device itself, but that data did not transfer until a mobile device connected to the ELD and the internet. However, KeepTruckin Cell Enabled ELD’s have a built in sim card which allows the vehicle location to be updated on our servers and the fleet manager’s dashboard in real time. 

> **ELD collects ongoing driver performance, idle time, and fuel consumption. This information is then updated on the Fleet Manager’s dashboard in real time and the cELD will work in the United States, Canada and Mexico. Driver HoS data will still need to come from the KeepTruckin app on the driver’s cell or tablet device.**

Related Documents:   
https://keeptruckin.com/blog/keeptruckin-eld-cellular/   
http://support.keeptruckin.com/articles/FAQ/Cellular-Enabled-ELD-cELD   

<br>

<a id="3"></a>
### Endpoints

#### User

* Role: `Driver , Fleet_User , Admin`  

| Role | Platform | Service |
| :----: | :-------: | ------- |
| Driver | Mobile App | record HOS, create inspection reports, send messages etc |
| Fleet_User/Admin | Web Dashboard | receive GPS, driver performance, vehicle fault codes, IFTA, and fuel consumption information in real time |

* duty_status: `off_duty , on_duty , sleeper , driving , waiting`
* **cycle , exception , violation**
* group_id: (fleet_user access)
* group_visibility: `all/limited` (fleet_user)


#### Vehicles
> Location information, fault codes, fuel consumption, IFTA distance reports, etc.     
> In order to start tracking this information, you'll need to assign an ELD Device object to your vehicle.   

#### ELD  
> Assign an ELD device record to a Vehicle record before using the hardware otherwise the data will not be attributed to the specific vehicle.


#### Groups
> A collection of drivers or vehichles  .

#### HOS 

* /available_time    > `List company drivers with available times`    
* /hours_of_service    > `List company drivers with hours of service`    
* /hos_violations    > `List company drivers' HOS violations`    
* /logs    > `List company drivers' HOS logs`    

#### Locations
* Vehicles Locations & Driver Locations & Current Driver/Vehicle

#### Messages
* Specific users / Group Users
* Send pictures & share locations (driver)  
* 4:17'

#### Inspection Reports
* vehicle & mechanic & driver (signature)  
1. Vehicle Inspection

2. Report Defects
3. Sign Off
4. Corrective Action and Certification of Repairs 

#### IFTA Reports
* Summary / Trip
* Date , Jurisdiction , Vehicle , Distance , Odometer
* Fuel Type , Volume , Cost
* 4:53'

#### Fault Codes
* Open / Closed
* Constant / Intermittent
* 6:22'

#### Driver Performance Events
* Hard Acceleration, Hard Brake, and Hard Corner 

#### Webhook

> To compute the webhook signature, take the HMAC-SHA1 hex digest of the JSON payload using the shared secret.

<br>

<a id="4"></a>
### Glossary
| Name | Description |
| :----: | ----------- |
| AOBRD | Automatic On-Board Recording Device |
| BLE | Bluetooth Low Energy |
| CMV | Commercial Motor Vehicle |
| DOT | Department Of Transport |
| DVIR | Driver Vehicle Inspection Reports |
| ECU | Electronic Control Unit |
| ELD | Electronic Logging Device |
| EOBR | Electronic On-Board Records |
| FMCSA | Federal Motor Carrier Safety Administration |
| HOS | Hours Of Service |
| IFTA | International Fuel Tax Agreement |
| PC | Personal Conveyance |
| SB | Sleeper Berth |
| TMS | Transportation Management Systems |
| VIN | Vehicle Identification Number |
| YM | Yard Move |

> _**Yard Move**_: Yard move is designed for those moments when you’re moving your truck, but you’re not really "driving". An example of this is when you’ve been asked to move a few metres in a parking lot or you’re picking up a load and you need to get a bit closer to the loading dock. When you use the yard move feature, you will still be logged as on-duty. However, the time you spend in yard move will not cut into your available drive time.  
  
> _**Personal Conveyance**_: Personal conveyance is when you use your truck for personal transport. For example: when you’re finished work for the day (so, off-duty) and you drive your truck home. When using personal conveyance, you will be logged as off-duty driving. This will not impact your drive, shift, or cycle time at all.    

Related Document: https://blog.bigroad.com/blog/a-guide-to-understanding-personal-conveyance-and-yard-move

<br>

<a id="5"></a>
### KeepTruckin VS HOS247  

* API:   
 Temporary Consequence:   

| Function | KeepTruckin | HOS247 | HOS Description |
| :------: | :---------: | :----: | :---------: |
| `User` | ✔ | ✔ | User + Driver |
| `Vehicle` | ✔ | ✔ | -- |
| `Group` | ✔ | ✘ | -- |
| `ELD` | ✔ | ✔ | -- |
| `HOS avaiable time` | ✔ | ✔ | Latest driver statuses |
| `HOS hours of service` | ✔ | ✔ | Latest driver statuses |
| `HOS violations` | ✔ | ✔ | daily_log_summaries |
| `HOS logs` | ✔ | ✔ | hos-events |
| `Location` | ✔ | ✔ | Latest driver statuses, vehicle status |
| `Messages` | ✔ | ✘ | -- |
| `Inspection Reports` | ✔ | ✔ | -- |
| `IFTA Reports` | ✔ | ? | -- |
| `Fault Codes` | ✔ | ? | vehicle statuses |
| `Driver Performance` | ✔ | ✘ | -- |
| `Webhook` | ✔ | ✘ | -- |



