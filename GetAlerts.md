# Get Alerts
```
/API/GetAlerts
```

Get's the top 50 closest alerts to the Latitude and Longitude entered.

## Request Types
**GET** | **POST**

## Parameters
### Required: 
```
lat [float]
lon [float]
```
* _Lat is the user's latitude_
* _Lon is the user's longitude_

##Response
###Example
```
/Protest/Find?index=0
```
###Success:
```
json {
[
  {
    "Id":1,
    "Picutre":"http://image.com/1.png",
    "Name":"Anonymous",
    "Type":0,
    "AnimalType":0,
    "Latitude":32.30124,
    "Longitude":-80.30953
  },
  {
    "Id":2,
    "Picutre":"http://image.com/2.png",
    "Name":"Dana",
    "Type":1,
    "AnimalType":0,
    "Latitude"92.24124,
    "Longitude":-50.59456
  },
  {
    "Id":3,
    "Picutre":"http://image.com/3.png",
    "Name":"Anonymous",
    "Type":0,
    "AnimalType":3,
    "Latitude":49.930,
    "Longitude":-1.30953
  }
]
}
```

###Failure/Error:
```
json {
    "error": [error message]
}
```

##Errors
Possible errors include,
```
Invalid request
```

##Notes
12/29/16: No notes.