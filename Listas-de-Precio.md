## GET una lista precio

* GET ```/v2/price_lists/1.json``` retornará una lista de precio en específico


## Parámetros

* **_expand_**, permite expandir instancias y colecciones (currency,details)


## Ejemplos

* GET ```/v2/price_lists/9.json```


## Respuesta

```json
{
  "code": "200",
  "data": {
    "id": 9,
    "name": "Lista de Precios Base",
    "description": "",
    "state": 0,
    "currency": {
      "id": 1,
      "href": "https://product-api-benjamin007.c9users.io:8081/v2/currency/1.json"
    },
    "details": {
      "id": 9,
      "href": "https://product-api-benjamin007.c9users.io:8081/v2/price_lists/9/details.json"
    },
    "href": "https://product-api-benjamin007.c9users.io:8081/v2/price_lists/9.json"
  }
}
```


## GET listas de precio

* GET ```/v2/price_lists.json``` retornará todas las listas de precio


## Parámetros

* **_limit_**, limita la cantidad de items de una respuesta JSON, por defecto el limit es 25, el máximo permitido es 50
* **_offset_**, permite paginar los items de una respuesta JSON, por defecto el offset es 0
* **_currency_**, filtra por la moneda
* **_office_**, filtra por sucursal
* **_state_**, booleano (0 o 1) indica si las listas de precio están activas(0) inactivas (1)


## Ejemplos

* GET ```/v2/price_lists.json?limit=10&offset=0```
* GET ```/v2/price_lists.json?currency=1```
* GET ```/v2/price_lists.json?office=2```


## Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists.json",
  "count": 11,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "id": 9,
      "name": "Lista de Precios Base",
      "description": "",
      "state": 0,
      "currency": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/currency/1.json"
      },
      "details": {
        "id": 9,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details.json"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9.json"
    },
    {
      "id": 10,
      "name": "Salcobrand",
      "description": null,
      "state": 0,
      "currency": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/currency/1.json"
      },
      "details": {
        "id": 10,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/10/details.json"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/10.json"
    },
    {
      "id": 11,
      "name": "Lista Precios Mayorista",
      "description": null,
      "state": 0,
      "currency": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/currency/1.json"
      },
      "details": {
        "id": 11,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/11/details.json"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/11.json"
    },
    {
      "id": 12,
      "name": "Lista Precios Convenio Neto",
      "description": "",
      "state": 0,
      "currency": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/currency/1.json"
      },
      "details": {
        "id": 12,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/12/details.json"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/12.json"
    },
    {
      "id": 13,
      "name": "UC Marcoleta",
      "description": null,
      "state": 0,
      "currency": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/currency/1.json"
      },
      "details": {
        "id": 13,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/13/details.json"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/13.json"
    },
    {
      "id": 14,
      "name": "Dávila",
      "description": null,
      "state": 0,
      "currency": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/currency/1.json"
      },
      "details": {
        "id": 14,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/14/details.json"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/14.json"
    },
    {
      "id": 15,
      "name": "Expo Bebe 2015",
      "description": null,
      "state": 1,
      "currency": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/currency/1.json"
      },
      "details": {
        "id": 15,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/15/details.json"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/15.json"
    },
    {
      "id": 16,
      "name": "EXPO BEBE OCT 2015",
      "description": null,
      "state": 1,
      "currency": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/currency/1.json"
      },
      "details": {
        "id": 16,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/16/details.json"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/16.json"
    },
    {
      "id": 17,
      "name": "Expo Bebe 2016",
      "description": null,
      "state": 1,
      "currency": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/currency/1.json"
      },
      "details": {
        "id": 17,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/17/details.json"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/17.json"
    },
    {
      "id": 18,
      "name": "Expo Bebé 2017",
      "description": "",
      "state": 0,
      "currency": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/currency/1.json"
      },
      "details": {
        "id": 18,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/18/details.json"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/18.json"
    },
    {
      "id": 19,
      "name": "Sitios de marca",
      "description": null,
      "state": 0,
      "currency": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/currency/1.json"
      },
      "details": {
        "id": 19,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/19/details.json"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/19.json"
    }
  ]
}
```


## GET detalles de una lista de precio

* GET ```/v2/price_lists/1/details.json```


## Parámetros

* **_variant_**, filtra por el identificador de la variante (Integer)
* **_product_**, filtra por el identificador de un producto (Integer)
* **_expand_**, permite expandir instancias y colecciones (variant,product)


## Ejemplos

* GET ```/v2/price_lists/1/details.json?variant=5```
* GET ```/v2/price_lists/1/details.json?product=51```


## Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details.json",
  "count": 5260,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "variantId": 1085,
      "code": "OLD: NU101",
      "variantValue": 73100.8403361345,
      "variantValueWithTaxes": 86990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2562.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1085.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/540.json"
      }
    },
    {
      "variantId": 1086,
      "code": "OLD: NU102",
      "variantValue": 32764.7058823529,
      "variantValueWithTaxes": 38990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2563.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1086.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/541.json"
      }
    },
    {
      "variantId": 1101,
      "code": "OLD: NU113",
      "variantValue": 5453.78151260504,
      "variantValueWithTaxes": 6490,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2578.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1101.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/549.json"
      }
    },
    {
      "variantId": 1114,
      "code": "OLD: NU130",
      "variantValue": 168058.823529412,
      "variantValueWithTaxes": 199990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2591.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1114.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/561.json"
      }
    },
    {
      "variantId": 1119,
      "code": "OLD: AV103",
      "variantValue": 9235.29411764706,
      "variantValueWithTaxes": 10990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2596.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1119.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/566.json"
      }
    },
    {
      "variantId": 1121,
      "code": "OLD: AV105",
      "variantValue": 34445.3781512605,
      "variantValueWithTaxes": 40990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2598.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1121.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/568.json"
      }
    },
    {
      "variantId": 1122,
      "code": "OLD: AV106",
      "variantValue": 59655.462184874,
      "variantValueWithTaxes": 70990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2599.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1122.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/569.json"
      }
    },
    {
      "variantId": 1123,
      "code": "OLD: AV107",
      "variantValue": 93268.9075630252,
      "variantValueWithTaxes": 110990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2600.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1123.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/570.json"
      }
    },
    {
      "variantId": 1124,
      "code": "OLD: AV108",
      "variantValue": 118478.991596639,
      "variantValueWithTaxes": 140990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2601.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1124.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/571.json"
      }
    },
    {
      "variantId": 1134,
      "code": "OLD: AV118",
      "variantValue": 34445.3781512605,
      "variantValueWithTaxes": 40990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2611.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1134.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/578.json"
      }
    },
    {
      "variantId": 1136,
      "code": "OLD: AV119",
      "variantValue": 42848.7394957983,
      "variantValueWithTaxes": 50990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2612.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1136.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/579.json"
      }
    },
    {
      "variantId": 1139,
      "code": "OLD: AV122",
      "variantValue": 7554.6218487395,
      "variantValueWithTaxes": 8990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2615.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1139.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/582.json"
      }
    },
    {
      "variantId": 1152,
      "code": "OLD: AV135",
      "variantValue": 4193.27731092437,
      "variantValueWithTaxes": 4990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2628.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1152.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/591.json"
      }
    },
    {
      "variantId": 1156,
      "code": "OLD: AV139",
      "variantValue": 67218.487394958,
      "variantValueWithTaxes": 79990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2632.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1156.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/595.json"
      }
    },
    {
      "variantId": 1157,
      "code": "OLD: AV140",
      "variantValue": 67218.487394958,
      "variantValueWithTaxes": 79990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2633.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1157.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/596.json"
      }
    },
    {
      "variantId": 1160,
      "code": "OLD: AV143",
      "variantValue": 151252.100840336,
      "variantValueWithTaxes": 179990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2636.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1160.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/599.json"
      }
    },
    {
      "variantId": 1164,
      "code": "OLD: ME103",
      "variantValue": 80663.8655462185,
      "variantValueWithTaxes": 95990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2641.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1164.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/603.json"
      }
    },
    {
      "variantId": 1191,
      "code": "OLD: ME130",
      "variantValue": 58815.1260504202,
      "variantValueWithTaxes": 69990,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2668.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1191.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/627.json"
      }
    },
    {
      "variantId": 1259,
      "code": "1400253728",
      "variantValue": 0.840336134453782,
      "variantValueWithTaxes": 1,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/3268.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1259.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/665.json"
      }
    },
    {
      "variantId": 1264,
      "code": "1404340429",
      "variantValue": 6294.11764705882,
      "variantValueWithTaxes": 7490,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/3283.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1264.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/632.json"
      }
    },
    {
      "variantId": 1271,
      "code": "1401902384",
      "variantValue": 0.840336134453782,
      "variantValueWithTaxes": 1,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/3304.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1271.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/668.json"
      }
    },
    {
      "variantId": 1285,
      "code": "OLD: PI142",
      "variantValue": 1077,
      "variantValueWithTaxes": 1282,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/3346.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1285.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/680.json"
      }
    },
    {
      "variantId": 1317,
      "code": "1410453572",
      "variantValue": 3941.17647058824,
      "variantValueWithTaxes": 4690,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/3442.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1317.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/705.json"
      }
    },
    {
      "variantId": 1350,
      "code": "1414688580",
      "variantValue": 7302.52100840336,
      "variantValueWithTaxes": 8690,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/3962.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1350.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/480.json"
      }
    },
    {
      "variantId": 997,
      "code": "AR105",
      "variantValue": 12344.5378151261,
      "variantValueWithTaxes": 14690,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/6387.json",
      "variant": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/997.json"
      },
      "product": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/458.json"
      }
    }
  ],
  "next": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details.json?limit=25&offset=25"
}
```


## PUT precio de una variante

* PUT ```/v2/price_lists/1/details.json```


Se debe enviar un Json con la siguiente estructura:

```json
{
  "variantValue": 1000,
  "variantId": 25404
}
```


## Respuesta

```json
{
  "code": "200",
  "data": {
    "variantId": 25404,
    "variantValue": 1000,
    "variantValueWithTaxes": 1190,
    "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/price_lists/1/details/1900501.json",
    "variant": {
      "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/variants/25404.json"
    },
    "product": {
      "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/products/952.json"
    }
  }
}
```

## GET detalles de un item en una lista de precio

* GET ```/v2/price_lists/9/details/2562.json```

## Ejemplos

* GET ```/v2/price_lists/9/details/2562.json```

## Respuesta

```json
{
  "code": 200,
  "data": {
    "variantId": 1085,
    "code": null,
    "variantValue": 73100.8403361345,
    "variantValueWithTaxes": 86990,
    "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/9/details/2562.json",
    "variant": {
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1085.json"
    },
    "product": {
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/540.json"
    }
  }
}
```