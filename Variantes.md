## GET una variante

* GET ```/v2/variants/1024.json``` retornará una variante específica.


También es posible hacer una búsqueda por el código sku:

* GET ```/v2/variants/sku/UN101.json```


## Respuesta

```json
{
  "code": 200,
  "data": {
    "id": 1024,
    "productId": 484,
    "description": "",
    "unlimitedStock": 0,
    "allowNegativeStock": 0,
    "showInEcommerce": 1,
    "state": 0,
    "barCode": "8809224880052",
    "code": "UN101",
    "imagestionCenterCost": 0,
    "imagestionAccount": 0,
    "imagestionConceptCod": 0,
    "imagestionProyectCod": 0,
    "imagestionCategoryCod": 0,
    "imagestionProductId": 0,
    "serialNumber": 0,
    "prestashopCombinationId": 0,
    "prestashopValueId": 0,
    "prestashopSync": 0,
    "booticValueId": 0,
    "booticSync": 0,
    "attributeValues": [
      {
        "id": 1,
        "name": "Categoria",
        "value": "Extracción",
        "required": 0,
        "integration": null
      },
      {
        "id": 2,
        "name": "Subcategoria",
        "value": "Sacaleches manuales",
        "required": 0,
        "integration": null
      },
      {
        "id": 3,
        "name": "Marca",
        "value": "Unimom",
        "required": 0,
        "integration": null
      }
    ],
    "prices": [],
    "discounts": {
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1024/discounts.json"
    },
    "stockInfo": {
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024"
    },
    "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1024.json",
    "integration": null
  }
}
```


## Parámetros

* **_expand_**, permite expandir instancias y colecciones.


## Ejemplos

* GET ```/v2/variants/530.json?expand=[prices]```


## Respuesta

```json
{
  "code": 200,
  "data": {
    "id": 1024,
    "productId": 484,
    "description": "",
    "unlimitedStock": 0,
    "allowNegativeStock": 0,
    "showInEcommerce": 1,
    "state": 0,
    "barCode": "8809224880052",
    "code": "UN101",
    "imagestionCenterCost": 0,
    "imagestionAccount": 0,
    "imagestionConceptCod": 0,
    "imagestionProyectCod": 0,
    "imagestionCategoryCod": 0,
    "imagestionProductId": 0,
    "serialNumber": 0,
    "prestashopCombinationId": 0,
    "prestashopValueId": 0,
    "prestashopSync": 0,
    "booticValueId": 0,
    "booticSync": 0,
    "attributeValues": [
      {
        "id": 1,
        "name": "Categoria",
        "value": "Extracción",
        "required": 0,
        "integration": null
      },
      {
        "id": 2,
        "name": "Subcategoria",
        "value": "Sacaleches manuales",
        "required": 0,
        "integration": null
      },
      {
        "id": 3,
        "name": "Marca",
        "value": "Unimom",
        "required": 0,
        "integration": null
      }
    ],
    "prices": [
      {
        "priceListId": 11,
        "variantValue": 10920,
        "variantValueWithTaxes": 12995,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/11/details/4702.json"
      },
      {
        "priceListId": 12,
        "variantValue": 11420,
        "variantValueWithTaxes": 13590,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/12/details/5488.json"
      },
      {
        "priceListId": 10,
        "variantValue": 10080,
        "variantValueWithTaxes": 11995,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/10/details/5579.json"
      },
      {
        "priceListId": 13,
        "variantValue": 0.840336134453782,
        "variantValueWithTaxes": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/13/details/6363.json"
      },
      {
        "priceListId": 14,
        "variantValue": 0.840336134453782,
        "variantValueWithTaxes": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/14/details/7322.json"
      },
      {
        "priceListId": 15,
        "variantValue": 13436.974789916,
        "variantValueWithTaxes": 15990,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/15/details/8176.json"
      },
      {
        "priceListId": 16,
        "variantValue": 14277.3109243697,
        "variantValueWithTaxes": 16990,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/16/details/8637.json"
      },
      {
        "priceListId": 17,
        "variantValue": 13436.974789916,
        "variantValueWithTaxes": 15990,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/17/details/9783.json"
      },
      {
        "priceListId": 9,
        "variantValue": 16798.3193277311,
        "variantValueWithTaxes": 19990,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/9815.json"
      },
      {
        "priceListId": 18,
        "variantValue": 13436.974789916,
        "variantValueWithTaxes": 15990,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/18/details/35606.json"
      },
      {
        "priceListId": 19,
        "variantValue": 16798.3193277311,
        "variantValueWithTaxes": 19990,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/19/details/39687.json"
      }
    ],
    "discounts": {
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1024/discounts.json"
    },
    "stockInfo": {
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024"
    },
    "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1024.json",
    "integration": null
  }
}
```


## GET Lista Variantes

* GET ```/v2/variants.json``` retornará todas las variantes.


## Parámetros

* _**limit**_, limita la cantidad de items de una respuesta JSON, por defecto el limit es 25, el máximo permitido es 50.
* _**offset**_, permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* _**product**_, filtra variantes por el id del producto.
* _**state**_, boolean (0 o 1) indica si las variantes están activas(0) o inactivas (1).


## Ejemplos

* GET ```/v2/variants.json?limit=10&offset=0```
* GET ```/v2/variants.json?state=0```
* GET ```/v2/variants.json?product=26```


## Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants.json",
  "count": 777,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "id": 993,
      "productId": 454,
      "description": "",
      "unlimitedStock": 0,
      "allowNegativeStock": 0,
      "showInEcommerce": 1,
      "state": 0,
      "barCode": "7640109053304",
      "code": "AR101",
      "imagestionCenterCost": 0,
      "imagestionAccount": 0,
      "imagestionConceptCod": 0,
      "imagestionProyectCod": 0,
      "imagestionCategoryCod": 0,
      "imagestionProductId": 0,
      "serialNumber": 0,
      "prestashopCombinationId": 0,
      "prestashopValueId": 0,
      "prestashopSync": 0,
      "booticValueId": 0,
      "booticSync": 0,
      "attributeValues": [
        {
          "id": 1,
          "name": "Categoria",
          "value": "Extracción",
          "required": 0,
          "integration": null
        },
        {
          "id": 2,
          "name": "Subcategoria",
          "value": "Sacaleches eléctricos",
          "required": 0,
          "integration": null
        },
        {
          "id": 3,
          "name": "Marca",
          "value": "Ardo",
          "required": 0,
          "integration": null
        }
      ],
      "prices": [],
      "discounts": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/993/discounts.json"
      },
      "stockInfo": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=993"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/993.json",
      "integration": null
    },
    ...
  ],
  "next": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants.json?limit=25&offset=25"
}
```


## POST una variante

* POST ```/v2/variants.json```

Se debe enviar un Json con la siguiente estructura.

```json
{
  "productId": 457,
  "description": "Nintendo Switch Pro Controller",
  "integration": {
    "id": 3252
  }
}
```

## Valor de los atributos

Si el tipo de producto al que pertenece la variante posee atributos, se deben enviar los valores que estos van a tener, junto con el "id" del atributo.

```json
"attribute_values": [
  {
    "description": "Nintendo",
    "attributeId": 17
  }
]
```


* _**description**_, Valor del atributo (String).
* _**attributeId**_, identificador único del [atributo] esto viene del tipo de producto (Integer). 


## Ejemplo de estructura JSON

```json
{
  "productId": 457,
  "description": "Nintendo Switch Pro Controller",
  "attribute_values": [
    {
      "description": "Nintendo",
      "attributeId": 17
    }
  ]
}
```


## Respuesta

```json
{
  "code": 201,
  "data": {
    "id": 25388,
    "productId": 457,
    "description": "Nintendo Switch Pro Controller",
    "unlimitedStock": 1,
    "allowNegativeStock": 0,
    "showInEcommerce": 1,
    "state": 0,
    "barCode": "1494946645",
    "code": "1494946645",
    "imagestionCenterCost": 0,
    "imagestionAccount": 0,
    "imagestionConceptCod": 0,
    "imagestionProyectCod": 0,
    "imagestionCategoryCod": 0,
    "imagestionProductId": 0,
    "serialNumber": 0,
    "prestashopCombinationId": 0,
    "prestashopValueId": 0,
    "prestashopSync": 0,
    "booticValueId": 0,
    "booticSync": 0,
    "attributeValues": [
      {
        "id": 17,
        "name": "Perfil",
        "value": "Nintendo",
        "required": 0,
        "integration": null
      }
    ],
    "prices": [],
    "discounts": {
      "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/variants/25388/discounts.json"
    },
    "stockInfo": {
      "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/stocks.json?variant=25388"
    },
    "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/variants/25388.json",
    "integration": null
  }
}
```


## PUT una variante

* PUT ```/v2/variants/25387.json```

Se debe enviar un Json con la siguiente estructura:

```json
{
  "description": "Nintendo Wii U Basic Controller",
  "attribute_values": [
    {
      "description": "Nintendo",
      "attributeId": 46
    },
    {
      "description": "Wii U",
      "attributeId": 47
    }
  ]
}
```

## Respuesta

```json
{
  "code": 201,
  "data": {
    "id": 25387,
    "productId": 457,
    "description": "Nintendo Wii U Basic Controller",
    "unlimitedStock": 1,
    "allowNegativeStock": 0,
    "showInEcommerce": 1,
    "state": 0,
    "barCode": "1494890185",
    "code": "1494890185",
    "imagestionCenterCost": 0,
    "imagestionAccount": 0,
    "imagestionConceptCod": 0,
    "imagestionProyectCod": 0,
    "imagestionCategoryCod": 0,
    "imagestionProductId": 0,
    "serialNumber": 0,
    "prestashopCombinationId": 0,
    "prestashopValueId": 0,
    "prestashopSync": 0,
    "booticValueId": 0,
    "booticSync": 0,
    "attributeValues": [
      {
        "id": 46,
        "name": "Fabricante",
        "value": "Nintendo",
        "required": 0,
        "integration": null
      },
      {
        "id": 47,
        "name": "Sistema",
        "value": "Wii U",
        "required": 0,
        "integration": null
      }
    ],
    "prices": [],
    "discounts": {
      "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/variants/25387/discounts.json"
    },
    "stockInfo": {
      "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/stocks.json?variant=25387"
    },
    "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/variants/25387.json",
    "integration": {
      "idmeli": "321654"
    }
  }
}
```

## GET un descuento de una variante

* GET ```/v2/variants/1024/discounts.json``` retornará una variante específica.


También es posible hacer una búsqueda por el código sku:

* GET ```/v2/variants/1024/discounts.json```


## Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1024/discounts.json",
  "count": 1,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "id": 119,
      "discountId": 31,
      "name": "Unimom Mezzo Sacalec",
      "percent": 10.005003,
      "state": 0,
      "autoApply": 1,
      "minimumQuantity": 1
    }
  ]
}
```