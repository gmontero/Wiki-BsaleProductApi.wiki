## GET lista de stocks

* ```GET /v2/stocks.json``` retornará los stock de variantes en sucursales.


## Parámetros

* **_limit_**, limita la cantidad de items de una respuesta JSON, por defecto el limit es 25, el máximo permitido es 50.
* **_offset_**, permite paginar los items de una respuesta JSON, por defecto el offset es 0.


## Ejemplo

* ```GET /v2/stocks.json?limit=3&offset=0```


## Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json",
  "count": 2876,
  "limit": 3,
  "offset": 0,
  "data": [
    {
      "productId": 454,
      "variantId": 993,
      "code": "AR101",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=993&office=1"
      }
    },
    {
      "productId": 455,
      "variantId": 994,
      "code": "AR102",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=994&office=1"
      }
    },
    {
      "productId": 456,
      "variantId": 995,
      "code": "AR103",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=995&office=1"
      }
    }
  ],
  "next": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?limit=3&offset=3"
}
```

## GET un stock específico

* ```GET /v2/stocks.json?variant=491&office=2``` retorna un stock de variante en específico.


## Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json",
  "count": 1,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "variantId": 491,
      "quantity": 0,
      "quantityReserved": 47,
      "quantityAvailable": 0,
      "office": {
        "id": 2,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:838/v2/stocks.json?variant=491&office=2"
      }
    }
  ]
}
```

## Parámetros

* **_product_**, permite filtrar por el id de un producto.
* **_variant_**, permite filtrar por el id de una variante.
* **_office_**, permite filtrar por el id de una sucursal.


## Ejemplos

* ```GET /v2/stocks.json?office=2```
* ```GET /v2/stocks.json?product=134```


## Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json",
  "count": 98,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "variantId": 491,
      "quantity": 0,
      "quantityReserved": 47,
      "quantityAvailable": 0,
      "office": {
        "id": 2,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:838/v2/stocks.json?variant=491&office=2"
      }
    },
    {
      "variantId": 492,
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 2,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:838/v2/stocks.json?variant=492&office=2"
      }
    },
    {
      "variantId": 491,
      "quantity": 10000,
      "quantityReserved": 0,
      "quantityAvailable": 10000,
      "office": {
        "id": 4,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:838/v2/stocks.json?variant=491&office=4"
      }
    }
  ]
}
```


## GET de variantes de un documento


* ```GET /v2/stocks/documents/16.json```


## Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks/documents/16.json",
  "count": 8,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "productId": 514,
      "variantId": 1054,
      "code": "PI115",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1054&office=1"
      }
    },
    {
      "productId": 567,
      "variantId": 1120,
      "code": "AV104",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1120&office=1"
      }
    },
    {
      "productId": 514,
      "variantId": 1054,
      "code": "PI115",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 2,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1054&office=2"
      }
    },
    {
      "productId": 567,
      "variantId": 1120,
      "code": "AV104",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 2,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1120&office=2"
      }
    },
    {
      "productId": 514,
      "variantId": 1054,
      "code": "PI115",
      "quantity": 4,
      "quantityReserved": 0,
      "quantityAvailable": 4,
      "office": {
        "id": 3,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1054&office=3"
      }
    },
    {
      "productId": 567,
      "variantId": 1120,
      "code": "AV104",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 3,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1120&office=3"
      }
    },
    {
      "productId": 514,
      "variantId": 1054,
      "code": "PI115",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 4,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1054&office=4"
      }
    },
    {
      "productId": 567,
      "variantId": 1120,
      "code": "AV104",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 4,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1120&office=4"
      }
    }
  ]
}
```


## POST una recepción de stock


* ```POST /v2/stocks/receptions.json```


Se debe enviar un Json con la siguiente estructura:

```json
{
  "document": "Guía",
  "officeId": 2,
  "documentNumber": "123",
  "note": "Prueba api",
  "details": [
    {
      "quantity": 3,
      "variantId": 491,
      "cost": 1291
    }
  ]
}
```


## Respuesta

```json
{
  "code": 201,
  "data": {
    "id": 5999,
    "internalDispatchId": 0,
    "imagestionCctId": 0,
    "admissionDate": 1495497600,
    "document": "Guía",
    "documentNumber": 123,
    "office": {
      "id": 2
    },
    "imagestionCcDescription": null,
    "note": "Prueba api",
    "details": {
      "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/stocks/receptions/5999/details.json"
    },
    "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/stocks/receptions/5999.json"
  }
}
```


## POST un consumo de stock

* POST ```/v2/stocks/consumptions.json```


Se debe enviar un Json con la siguiente estructura:


```json
{
  "note": "Consumo",
  "officeId": 2,
  "details": [
    {
      "quantity": 3,
      "variantId": 491
    }
  ]
}
```


## Respuesta

```json
{
  "code": 201,
  "data": {
    "id": 1554,
    "imagestionCenterCostId": null,
    "consumptionDate": 1495497600,
    "note": "Consumo",
    "imagestionCcdescription": null,
    "office": {
      "id": 2
    },
    "details": {
      "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/stocks/consumption/1554/details.json"
    },
    "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/stocks/consumption/1554.json"
  }
}
```

* ```PUT /v2/stocks/receptions/:id.json```


Se debe enviar un Json con la siguiente estructura:

```json
{
  "document": "Guía",
  "officeId": 2,
  "documentNumber": "123",
  "note": "Prueba api",
  "details": [
    {
      "quantity": 3,
      "variantId": 491,
      "cost": 1291, 
    },
    {
      "quantity": 1,
      "variantId": 41,
      "cost": 191, 
      "serial": "IMC16-10-2018"
    }
  ]
}
```


## Respuesta

```json
{
  "code": 201,
  "data": {
    "id": 5999,
    "internalDispatchId": 0,
    "imagestionCctId": 0,
    "admissionDate": 1495497600,
    "document": "Guía",
    "documentNumber": 123,
    "office": {
      "id": 2
    },
    "imagestionCcDescription": null,
    "note": "Prueba api",
    "details": {
      "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/stocks/receptions/5999/details.json"
    },
    "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/stocks/receptions/5999.json"
  }
}
```