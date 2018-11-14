## GET una lista descriptores en un productos

* GET ```/v2/descriptors.json``` retornará una lista de descriptores en específico


## Ejemplos

* GET ```/v2/descriptors.json```


## Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/descriptors.json",
  "count": 4,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "id": 1,
      "name": "Descripción",
      "state": 1,
      "order": 1
    },
    {
      "id": 2,
      "name": "Tips de Uso",
      "state": 1,
      "order": 2
    },
    {
      "id": 3,
      "name": "Especificaciones",
      "state": 1,
      "order": 3
    },
    {
      "id": 4,
      "name": "Descripción Comercial",
      "state": 1,
      "order": 4
    }
  ]
}
```

## GET un descriptor en un productos

* GET ```/v2/descriptors/1.json``` retornará un descriptor en específico


## Ejemplos

* GET ```/v2/descriptors/1.json```


## Respuesta

```json
{
  "code": 200,
  "data": {
    "id": 1,
    "name": "Descripción",
    "state": 1,
    "order": 1
  }
}
```