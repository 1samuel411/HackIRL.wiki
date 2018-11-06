# Get Alerts
```
/API/SubmitForm
```

Get's the top 50 closest alerts to the Latitude and Longitude entered.

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
name [string]
imageUrl [string]
type [int]
animalType [int]
severity [int]
lat [float]
lon [float]
```
* _Lat is the user's latitude_
* _Lon is the user's longitude_

##Response
###Example
```
/API/SubmitForm?name=samuel&imageUrl=http://imgur.com/1.png/&type=0&animalType=0&severity=1&lat=40.304&lon=49.295
```
###Success:
```
"Success"
}
```

###Failure/Error:
```

```

##Notes
12/29/16: No notes.