|Resource Action|Description|
|---------------|------------
|[PUT - Put service](#put-services)|Register a service and its endpoints
|[GET - Get services](#get-services)|Get all services
|[GET - Get service](#get-servicesservice_name)|Get a specific service
|[GET - Get endpoints](#get-endpoints)|Get all existing endpoints
|[GET - Get service endpoints](#get-servicesservice_nameendpoints)|Get endpoints for a service
|[PATCH - Patch service endpoints](#patch-servicesservice_nameendpoints)|Update endpoints for a service
## Services API
#### `PUT /services`
###### ***Request body***
```python
    {
        "name": "obi_wan",
        "protocols": {"http": {"host": "http://obiwan"}},
        "squad": "council",
        "meta": {"master": true},
        "endpoints": [{"path": "/api/highground", "methods": ["post", "get"]},
                      {"path": "/api/hello_there", "methods": ["get"]}]
    }


* Required: "name", "protocols", "endpoints"
```

###### ***Response body***
```python
    {
        "name": "obi_wan",
        "protocols": {"http": {"host": "http://obiwan"}},
        "squad": "council",
        "meta": {"master": true},
        "endpoints": "{host}/services/obi_wan/endpoints"
    }
```
#### `GET /services`
###### ***Response body***
```python
  {
    "services": [
        {
            "name": "anakin",
            "protocols": {"http": {"host": "http://anakin.skywalker"}},
            "squad": "council",
            "meta": {"master": false},
            "endpoints": "{host}/services/anakin/endpoints"
        },
        ...
    ]
   }
```
#### `GET /services/{service_name}`
###### ***Response body***
```python
    {
        "name": "anakin",
        "protocols": {"http": {"host": "http://anakin.skywalker"}},
        "squad": "council",
        "meta": {"master": false},
        "endpoints": "{host}/services/anakin/endpoints"
    }
```

## Endpoints API
#### `GET /endpoints`
###### ***Response body***
```python
    {
        "endpoints": [
            {
                "id": "123ABC",
                "service": "anakin",
                "path": "/api/younglings",
                "methods": ["get", "put"],
                "deprecated": true
            },
            {
                "id": "ABC123",
                "service": "luke_skywalker",
                "path": "/api/",
                "methods": ["get"],
                "deprecated": false
            },
            ...
        ]
    }
```
#### `GET /services/{service_name}/endpoints`
###### ***Response***
```python
    {
        "endpoints": [
            {
                "id": "ABC123",
                "service": "luke_skywalker",
                "path": "/api/",
                "methods": ["get"],
                "deprecated": false
            },
            ...
        ]
    }
```
#### `PATCH /services/{service_name}/endpoints`
###### ***Request body***
```python
    {
        "endpoints": [
            {"path": "/api/highground", "locked": false},
            {"path": "/api/hello_there", "deprecated": true},
            {"path": "/api/gonk_droids", "toggle": "gonk_droid"},
            ...
        ]
    }


* Required: "endpoints"
```
###### ***Response body***
```python
    {
        "endpoints": [
            {
              "id": "123ABC",
              "service": "obi_wan",
              "path": "/api/hello_there",
              "methods": ["get", "put"],
              "deprecated": true
            },
            ...
        ]
    }
```