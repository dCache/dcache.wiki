

| Common task    |      HTTP method (by path)      |  Status |
|----------|:-------------|:------:|
|Get list of Capabilities | GET /api/v1/qos-manegment/qos | |
|Get  of Capability  |  GET /api/v1/qos-manegment/{name} | |
|Get Current Satus   | GET /api/v1/qos-manegment/namespace | |
|Update CDMI Object   | POST /api/v1/qos-manegment/namespace | |

Status: Implemented, Test, Production

###  1. Get list of Capabilities
Get the  list of available capabilities corresponding to some specific quality of services supported by dCache bak-end. For example, storage requirements such as flexible allocation of disk or tape storage space.

#####  Prerequisites

The user must have granted access to the specified item. ????

#####  HTTP request
####  

```
GET /api/v1/qos-manegment/qos/
```
#####  Response headers
####  
....
#####  Response message body
####  
```
{
   "status" : "200",
   "message" : "successful",
   "name" : ["DISK", "TAPE", "DISK + TAPE"]
}
```


#####   Response status
###
|name| Value |Description |
|----------|:-------------|:------|
| status | String |  "200" |
| message  | String | "successful" |
| name  | String | List of available capabilities|

#####  Error Response status
###
|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |
###

#####  EXample
### 2. GET Capability
###

Query data for a specific capability.
A capabilities is described by the mean of structures listed in the following table.


|BackendCapability| Type |Description |
|----------|:-------------|:------|
| name | String |  This structure describes the name of a capability. For example storage requirements such as flexible allocation of DISK or TAPE, or both DISK + TAPE storage space. |
| metadata |JSON Object | Data describing capability, for example latency, bandwidth etc.|
| targets | Array | Indicates possible transition status, for example object stored on TAPE could be stored as well on the DISK.   |


#####  Prerequisites

The user must have granted read access to the specified item. ????

#####  Response headers

##### HTTP request
##### 

```
GET /avi/v1/qos-managment/qos/{DISK|TAPE|DISK+TAPE}
```

##### Response message body


###### "DISK"
#### 
```
{
  "status" : "200",
  "message" : "successful"
  "BackendCapability" : 
  {
   "name" : "DISK",
   "metadata" : {
        "latency" : "30",
        "bandwidth": "70"
        }
   "targets" : ["TAPE", "DISK + TAPE"]
  }
  ```
###### "TAPE"
#### 
  ```
  {
    "status" : "200",
    "message" : "successful"
    "BackendCapability" : 
    "name" : "TAPE",
    "metadata" : {
        "latency" : "30",
        "bandwidth": "70"
         }
   "targets" : ["DISK"]
  }
  
  ```
###### "DISK + TAPE"
#### 
  ```
  {
    "status" : "200",
    "message" : "successful"
    "BackendCapability" : {
            "name" : "DISK + TAPE",
            "metadata" : {
                "latency" : "30",
                "bandwidth": "70"
            }
            "targets" : ["TAPE"]
            }
  
}
```
##### Response status
###
|name|  |Description |
|----------|:-------------|:------|
| status | String |  "200" |
| message  | String | "successful" |

##### Error Response status 
###


The user is not authorized to make this transition.

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |


The capabilities is not known or supported.


|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "404" |
| error  | String | "Not supported" |


The path does not exist.


|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "400" |
| error  | String | "Bad Request" |

Internal Server Error

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "500" |
| error  | String | "ineternal Server Error" |

##### Example


###  Get Current Satus 

Gets the current status of the object, (including transition status),  for the object specified by path.

#####  Prerequisites

The user must have granted read access to the specified item. ????

##### HTTP request
  
```
GET /avi/v1/qos-managment/namespace/{path}
```

##### Response message body

```
{
"status" : "200",
"message" : "successful",
"status" : "TAPE"

}
```


##### Error Response status
###


The user is not authorized to make this transition

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |


The capabilitiesUri is not known/supported


|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "404" |
| error  | String | "Not supported" |

The specific transition is not supported

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "404" |
| error  | String | "Not known" |

The path does not exist

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "400" |
| error  | String | "Bad Request" |

or

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "404" |
| error  | String | "Not Found" |

Internal Server Error

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "500" |
| error  | String | "ineternal Server Error" |


##### Example


# Update CDMI Object 

###

 Starts a  object transition to the specified capabilities. ????
  
#####  Prerequisites

The user must have granted read access to the specified item. ????

#####  HTTP request

```
POST /avi/v1/qos-managment/namespace/{path}
```

#####  Request Body
```
{
"name" : "TAPE"
}
```

###  Response status
```
{
"status" : "200"
"message" : "Transition was successful"
}
```

###
|name|  |Description |
|----------|:-------------|:------|
| status | String |  "200" |
| message  | String | "successful" |

#####  Error Response 
###


The user is not authorized to make this transition

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |


The capabilitiesUri is not known/supported


|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "404" |
| error  | String | "Not supported" |

The specific transition is not supported

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "501" |
| error  | String | "Not Implemented" |

The path does not exist
|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "400" |
| error  | String | "Bad Request" |

or

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "404" |
| error  | String | "Not Found" |

Internal Server Error

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "500" |
| error  | String | "ineternal Server Error" |


#####  Example



# END
`




