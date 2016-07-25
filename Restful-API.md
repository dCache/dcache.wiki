
| Common task    |      HTTP method (by path)      |  Status |
|----------|:-------------|:------:|
| Get metadata for a folder | GET /api/v1/namespace/{path} | Implemented|
| Get metadata for a folder including  children | GET /api/v1/namespace/{path}/?children=true | Implemented|
| Query locality of a file | GET /api/v1/namespace/{path}/?locality=true | Implemented|
| Move  files/folder | POST /api/v1/fm/{path} | Implemented|
| Create a folder | POST /api/v1/fm/{parent-path}/ | - |

Status: Implemented, Test, Production


###  Get metadata for a folder/file

Get metadata for a folder/file on dCache by path.


##### Prerequisites

The user must have granted read access to the specified item.


##### HTTP request

```

GET /api/v1/namespace/{path}/
GET /api/v1/namespace/{path}/?children=true
GET /api/v1/namespace/{path}/?locality=true

```
* Query Parametrs

| Name    |     Value     |  Description |
|----------|:-------------|:------|
| children | boolean | When set to true supplies the contents of the folder. Set to false by default. |
| locality | boolean | When set to true returns locality of file (ONLINE/NEARLINE/ONLINE + NEARLINE). |


#####  Request headers###
####  
....



#####  Response headers
####  

```
HTTP/1.1 200 OK
Content-Type: application/json

```
#####  Response message body
#### 
###
|name| Value |Description | Requirement |
|----------|:-------------|:------|:------|
| mtime  | String | Item modification |Optional|
| fileType  | String | Item's type |Optional|
| creationTime  | String | Item creation |Optional|
| size  | String | Item size|Optional|


#####  Error Response 
###


* The user is not authorized 

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |


* Syntax error in the path

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "400" |
| error  | String | "Bad request" |

* The item does not exist


|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "404" |
| error  | String | "Not Found" |

* Internal Server Error

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "500" |
| error  | String | "internal Server Error" |



##### Examples


Here are examples of how to get the metadata of a folder.

```

1. GET /api/vi/namespace/public/ HTTP/1.1

```
The following shows successful response:

```
< HTTP/1.1 200 OK
< Date: Mon, 27 Jun 2016 13:24:38 GMT
* Server dCache/2.17.0-SNAPSHOT is not blacklisted
< Server: dCache/2.17.0-SNAPSHOT
< Content-Type: application/json
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, DELETE, PUT
< Access-Control-Allow-Headers: Content-Type, Authorization
< Vary: Accept-Encoding
< Content-Length: 101
< 
{
  "mtime" : 1466677540191,
  "fileType" : "DIR",
  "creationTime" : 1466677540191,
  "size" : 512
}

```


Here are examples of how to get the metadata of a file.

```

1.1 GET /api/vi/namespace/public/myFile/ HTTP/1.1

```
The following shows successful response:

```
< HTTP/1.1 200 OK
< Date: Mon, 27 Jun 2016 13:24:38 GMT
* Server dCache/2.17.0-SNAPSHOT is not blacklisted
< Server: dCache/2.17.0-SNAPSHOT
< Content-Type: application/json
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, DELETE, PUT
< Access-Control-Allow-Headers: Content-Type, Authorization
< Vary: Accept-Encoding
< Content-Length: 101
< 
{
  "mtime" : 1466677540191,
  "fileType" : "REGULAR",
  "creationTime" : 1466677540191,
  "size" : 512
}

```


Here are examples of how to get the metadata of a folder including its children.

```

1.2 GET /api/vi/namespace/public/?children=true HTTP/1.1

```
The following shows successful response:

```
< HTTP/1.1 200 OK
< Date: Mon, 27 Jun 2016 13:24:38 GMT
* Server dCache/2.17.0-SNAPSHOT is not blacklisted
< Server: dCache/2.17.0-SNAPSHOT
< Content-Type: application/json
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, DELETE, PUT
< Access-Control-Allow-Headers: Content-Type, Authorization
< Vary: Accept-Encoding
< Content-Length: 101
< 
{
  "children" : [ {
    "fileName" : "myFile1",
    "isUploading" : false,
    "mtime" : 1467036980970,
    "fileType" : "REGULAR",
    "creationTime" : 1467036965593,
    "size" : 378
  }, {
    "fileName" : "myFile2",
    "isUploading" : false,
    "mtime" : 1467036982178,
    "fileType" : "REGULAR",
    "creationTime" : 1467036982096,
    "size" : 378
  }
],
  "mtime" : 1467036983408,
  "fileType" : "DIR",
  "creationTime" : 1466677540191,
  "size" : 512    
}


```


Here are examples of how to query locality of a file.

```

1.3 GET /api/vi/namespace/public/myFile/?locality=true HTTP/1.1

```
The following shows successful response:

```
< HTTP/1.1 200 OK
< Date: Fri, 01 Jul 2016 09:22:28 GMT
* Server dCache/2.17.0-SNAPSHOT is not blacklisted
< Server: dCache/2.17.0-SNAPSHOT
< Content-Type: application/json
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, DELETE, PUT
< Access-Control-Allow-Headers: Content-Type, Authorization
< Vary: Accept-Encoding
< Content-Length: 136
< 
{
  "fileLocality" : "NEARLINE",
  "mtime" : 1467036980970,
  "fileType" : "REGULAR",
  "creationTime" : 1467036965593,
  "size" : 378
} 
```




###  Move folder/file



##### Prerequisites

The user must have granted read access to the specified item.


##### HTTP request

```

POST api/v1/namespace/fm/{source-path}

```




#####  Request headers
#### 
 
```

-H "Accept: application/json" 
-H "Content-Type: application/json"
```
#####  Request body
```
{
"parent": '/replica',
 "name": ''
}

```


where 

| Name    |     Value     |  Description |Requirement |
|----------|:-------------|:------|:------|
| parent | String | Destination folder where the file/folder will be moved | Mandatory |
| name | String |  User can give a new name to the moved file | Optional|

#####  Response headers
####  

```
HTTP/1.1 200 OK
Content-Type: application/json

```
#####  Response message body
#### 

|name| Value |Description | Requirement |
|----------|:-------------|:------|:------|
| status  | String | "200" |Optional|
| message  | String | Item's type |Optional|



#####  Error Response 
###


* The user is not authorized 

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |


* Syntax error in the path

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "400" |
| error  | String | "Bad request" |

* The item does not exist


|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "404" |
| error  | String | "Not Found" |

* Internal Server Error

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "500" |
| error  | String | "internal Server Error" |



##### Example

```
POST /api/vi/fm/ HTTP/1.1

 -H "Accept: application/json"
 -H "Content-Type: application/json" 
```
Request body
```
{
"parent": '/replica',
 "name": ''
}

```

The following shows successful response:


```

< HTTP/1.1 200 OK
< Date: Mon, 27 Jun 2016 13:24:38 GMT
* Server dCache/2.17.0-SNAPSHOT is not blacklisted
< Server: dCache/2.17.0-SNAPSHOT
< Content-Type: application/json
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, DELETE, PUT
< Access-Control-Allow-Headers: Content-Type, Authorization
< Vary: Accept-Encoding
< Content-Length: 101
< 
{
  "status" : "200",
  "message" : "Moved successfully",
  
}
```



### Create a new folder


Create a new folder in a specified parent item or parent path.


##### Prerequisites

To create a folder, the user must have granted the  write access to the parent folder of the new folder.


##### HTTP request


```

POST /api/v1/namespace/{parent-path}/

```


##### Request body


In the request body, supply a JSON representation of a folder.




```

{

"name" : "folderName"

}

```


##### Example


Here is an example of how to create a new folder.

```

POST /api/vi/namespace/{parent-path}

Content-Type: application/json

Accept: application/json


{

"name": "folderName"

"forceCreate": "true"

}

```


| Name   |    Value      |  Description |
|----------|:-------------|:------|
| name | String | Name of the folder to be created. |
| forceOption | String | When a folder with a matching name exists, two `forceCreate` are available: `rename` or `replace`. If `forceCreate` is not provide and the folder exists error message will be returned. |


##### Response


If successful, this method returns Json object summarizing metadata of the folder.


```

HTTP/1.1 201 Created

Content-type: application/json

{

"name" : "folderName"

}

```


##### Error response


Please check [Error Responses] section for more details about how errors are returned.


