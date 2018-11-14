## GET un producto

* GET ```/v2/products/134.json``` retornará un producto específico.


## Parámetros

* **_expand_**, permite expandir instancias y colecciones (productType, marketInfo, variantInfo y stockInfo).


## Ejemplos

* GET ```/v2/products/134.json?expand=[productTaxes]```


## Respuesta

```json
{
  "code": 200,
  "data": {
    "id": 134,
    "prestashopProductId": 0,
    "prestashopAttributeId": 0,
    "name": "Chaleco Verde XL",
    "description": null,
    "classification": 0,
    "basePrice": 22000,
    "state": 0,
    "ledgerAccount": null,
    "costCenter": null,
    "allowDecimal": 0,
    "stockControl": 1,
    "printDetailPack": 0,
    "href": "https://product-api-benjamin007.c9users.io:8081/v2/products/134.json",
    "productType": {
      "id": 1,
      "href": "https://product-api-benjamin007.c9users.io:8081/v2/product_types/1.json"
    },
    "productTaxes": [
      {
        "id": 1,
        "name": "IVA",
        "percentage": 19,
        "forAllProducts": 1,
        "ledgerAccount": null,
        "code": 14,
        "state": 0
      }
    ],
    "variantInfo": {
      "href": "https://product-api-benjamin007.c9users.io:8081/v2/products/134/variants.json"
    },
    "stockInfo": {
      "href": "https://product-api-benjamin007.c9users.io:8081/v2/stocks.json?product=134"
    },
    "priceListsDetailsInfo": [
      {
        "href": "https://product-api-benjamin007.c9users.io:8081/v2/price_lists/1/details.json?product=134"
      }
    ],
    "discounts": {
      "href": "https://product-api-benjamin007.c9users.io:8081/v2/products/134/discounts.json"
    }
  }
}
```


* **_id_**, identificador único del producto (Integer).
* **_prestashopProductId_**, identificador del producto en prestashop en el caso de existir la integración.
* **_presashopAttributeId_**, identificador del producto en prestashop en el caso de existir la integración.
* **_name_**, nombre del producto (String).
* **_description_**, descripción del producto (String).
* **_classification_**, indica la clase del producto 0 es producto, 1 es servicio y 3 si es un pack o promocion(* Integer).
* **_basePrice_**, precio base del producto.
* **_state_**, estado del producto activo(0) o inactivo (1) (Boolean).
* **_ledgerAccount_**, cuenta contable del producto (String).
* **_costCenter_**, centro de costo del producto (String).
* **_allowDecimal_**, indica si el producto permite trabajar con decimales No(0) o Si (1) (Boolean).
* **_stockControl_**, indica si el producto controlara stock No(0) o Si (1) (Boolean).
* **_printDetailPack_**, indica si se muestra el detalle del pack No(0) o Si (1) (Boolean).
* **_href_**, url del producto (String).
* **_productType_**, nodo que indica la relación con el tipo de producto.
* **_productTaxes_**, nodo que indica los impuestos asociados al producto.
* **_marketInfo_**, nodo que indica los datos web del producto.
* **_variantInfo_**, nodo que indica las variantes del producto.
* **_priceInfo_**, nodo que indica los precios del producto.
* **_stockInfo_**, nodo que indica el stock del producto.
* **_integration_**, nodo que indica variables de integración.


## GET Lista Productos

* GET ```/v2/products.json``` retornará todos los productos.


## Parámetros

* **_limit_**, limita la cantidad de items de una respuesta JSON, por defecto el limit es 25, el máximo permitido es 50.
* **_offset_**, permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **_state_**, boolean (0 o 1) indica si los productos están activos(0) inactivos (1).
* **_producttype_**, permite filtrar por tipo de producto.


## Ejemplos

* GET ```/v2/products.json?limit=10&offset=0```
* GET ```/v2/products.json?state=1```
* GET ```/v2/products.json?producttype=2```


## Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products.json",
  "count": 2948,
  "limit": 0,
  "offset": "1",
  "data": [
    {
      "id": 4,
      "prestashopProductId": 0,
      "prestashopAttributeId": 0,
      "name": "Beach",
      "description": "test",
      "classification": 0,
      "basePrice": 10000,
      "state": 0,
      "ledgerAccount": "",
      "costCenter": "",
      "allowDecimal": 0,
      "stockControl": 1,
      "printDetailPack": 0,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/4.json",
      "productType": {
        "id": 79,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/product_types/79.json"
      },
      "productTaxes": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/4/product_taxes.json"
      },
      "variantInfo": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/4/variants.json"
      },
      "stockInfo": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?product=4"
      },
      "priceListsDetailsInfo": [
        {
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/price_lists/1/details.json?product=4"
        }
      ],
      "discounts": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/4/discounts.json"
      }
    }
  ],
  "next": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products.json?limit=0&offset=1"
}
```

## POST un producto

POST ```/v2/products.json```

Se debe enviar un Json con la siguiente estructura.

```json
{
  "name": "Calcetines",
  "description": "Multiples colores de calcetines",
  "allowDecimal": 0,
  "ledgerAccount": "Calcetas",
  "costCenter": "23",
  "stockControl": 1,
  "variants": [
    {
      "description": "xl",
      "state": 0
    },
    {
      "description": "sm",
      "state": 1
    }
  ]
}
```

## Respuesta

```json
{
    "code": 200,
    "data": {
        "id": 3506,
        "prestashopProductId": 0,
        "prestashopAttributeId": 0,
        "name": "Calcetines",
        "description": "Multiples colores de calcetines",
        "classification": 0,
        "basePrice": 0.840336134453782,
        "state": 0,
        "ledgerAccount": "Calcetas",
        "costCenter": "23",
        "allowDecimal": 0,
        "stockControl": 1,
        "printDetailPack": 0,
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/products/3506.json",
        "productType": {
        "id": 1,
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/product_types/1.json"
        },
        "productTaxes": {
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/products/3506/product_taxes.json"
        },
        "marketInfo": {
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/products/3506/market_info.json"
        },
        "variantInfo": {
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/products/3506/variants.json"
        },
        "stockInfo": {
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/stocks.json?product=3506"
        },
        "priceListsDetailsInfo": {
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/price_lists.json?product=3506"
        },
        "integration": null
    }
}
```

## PUT un producto

PUT ```/v2/products/3506.json```

Se debe enviar un Json con la siguiente estructura.

```json
{
  "name": "Calcetines",
  "description": "Multiples colores"
}
```

## Respuesta

```json
{
    "code": 200,
    "data": {
        "id": 3506,
        "prestashopProductId": 0,
        "prestashopAttributeId": 0,
        "name": "Calcetines",
        "description": "Multiples colores",
        "classification": 0,
        "basePrice": 0.840336134453782,
        "state": 0,
        "ledgerAccount": "Calcetas",
        "costCenter": "23",
        "allowDecimal": 0,
        "stockControl": 1,
        "printDetailPack": 0,
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/products/3506.json",
        "productType": {
        "id": 1,
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/product_types/1.json"
        },
        "productTaxes": {
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/products/3506/product_taxes.json"
        },
        "marketInfo": {
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/products/3506/market_info.json"
        },
        "variantInfo": {
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/products/3506/variants.json"
        },
        "stockInfo": {
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/stocks.json?product=3506"
        },
        "priceListsDetailsInfo": {
        "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:9292/v2/price_lists.json?product=3506"
        },
        "integration": null
    }
}
```


## GET un marketInfo

GET ```/v2/products/3552/market_info.json``` retornará los datos de un producto en market.



## Ejemplos

GET ```/v2/products/3552/market_info.json```


Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/3552/market_info.json",
  "count": 1,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "id": 48,
      "name": "Balones Adidas (test no ofertar)",
      "state": 1,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/48.json"
    }
  ]
}
```

## POST un market info

POST ```/v2/products/market_info.json```

Se debe enviar un Json con la siguiente estructura.

```json
{
  "idVariantDefault": 25473,
  "name": "Zapatilla azul 38",
  "description": "Zapatilla color azul talla 38",
  "descriptions": [
    {
      "descriptionId": 1,
      "html": "descripcion <b>detalles</b>"
    },
    {
      "descriptionId": 2,
      "html": "descripcion <b>detalles 2</b>"
    }
  ],
  "displayNotice": "notice",
  "state": 1,
  "urlImg": "http://image_url.jpg",
  "pictures": [
    {
      "href": "http://image_url.jpg",
      "state": 0,
      "legendImage": "foto producto/variante"
    }
  ],
  "urlVideo": "video",
  "shippingUnit": 1,
  "width": 2.1,
  "depth": 3.2,
  "length": 4.3,
  "collections": [
    {
      "collectionId": 2
    }
  ],
  "integration": {
    "idintegration": 1
  }
}
```

## PUT un market info

PUT ```/v2/products/market_info/318.json```

Se debe enviar un Json con la siguiente estructura.

```json
{
  "name": "Zapatilla azul 38,5",
  "description": "Zapatilla color azul talla 38"
}
```

Respuesta

```json
{
  "code": 201,
  "data": {
    "id": 318,
    "productId": 553,
    "idVariantDefault": 1105,
    "urlSlug": "zapatilla-azul-38-5",
    "name": "Zapatilla azul 38,5",
    "description": "Zapatilla color azul talla 38",
    "descriptions": {
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/318.json?expand=[descriptions]"
    },
    "displayNotice": "notice",
    "state": 1,
    "mkProductType": "virtual",
    "productType": {
      "id": 3,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/product_types/3.json"
    },
    "productTaxes": {
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/553/product_taxes.json"
    },
    "urlImg": "http://image_url.jpg",
    "pictures": [
      {
        "id": 2008,
        "href": "http://image_url.jpg",
        "state": 1,
        "legendImage": "foto producto/variante"
      }
    ],
    "urlVideo": "video",
    "shippingUnit": 1,
    "width": 2.1,
    "depth": 3.2,
    "length": 4.3,
    "baseInfo": {
      "id": 553,
      "prestashopProductId": 0,
      "prestashopAttributeId": 0,
      "name": "Calcetines",
      "description": "Multiples colores de calcetines XL",
      "classification": 0,
      "basePrice": 0.840336134453782,
      "state": 0,
      "ledgerAccount": "Calcetas",
      "costCenter": "23",
      "allowDecimal": 1,
      "stockControl": 1,
      "printDetailPack": 0,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/553.json"
    },
    "variants": [
      {
        "id": 1105,
        "productId": 553,
        "description": "Azul estrellas rayadas",
        "unlimitedStock": 0,
        "allowNegativeStock": 0,
        "showInEcommerce": 1,
        "state": 0,
        "barCode": "1431633523",
        "code": "NU121",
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
            "value": "Alimentación",
            "required": 0,
            "integration": null
          },
          {
            "id": 2,
            "name": "Subcategoria",
            "value": "Mamaderas plásticas",
            "required": 0,
            "integration": null
          },
          {
            "id": 3,
            "name": "Marca",
            "value": "NUK",
            "required": 0,
            "integration": null
          }
        ],
        "prices": [],
        "discounts": [],
        "stockInfo": {
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1105"
        },
        "shipping": {
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/318.json?expand=[shipping]"
        },
        "marketDescription": null,
        "pictures": null,
        "integration": null,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1105.json"
      }
    ],
    "relatedVariants": [
      {
        "id": 1105,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1105.json"
      },
      {
        "id": 1479,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1479.json"
      },
      {
        "id": 1480,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1480.json"
      },
      {
        "id": 1481,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1481.json"
      },
      {
        "id": 6343,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/6343.json"
      }
    ],
    "collections": [
      {
        "id": 2,
        "name": "Sacaleches Manuales",
        "urlSlug": "sacaleches-manuales",
        "state": 1,
        "description": null,
        "lyId": null,
        "mkId": 1,
        "tdId": 10,
        "integration": null,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/collections/2.json"
      }
    ],
    "discounts": [],
    "stocks": [
      {
        "productId": 553,
        "variantId": 1105,
        "code": "NU121",
        "quantity": 0,
        "quantityReserved": 0,
        "quantityAvailable": 0,
        "office": {
          "id": 1,
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1105&office=1"
        }
      },
      {
        "productId": 553,
        "variantId": 1105,
        "code": "NU121",
        "quantity": 0,
        "quantityReserved": 0,
        "quantityAvailable": 0,
        "office": {
          "id": 2,
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1105&office=2"
        }
      },
      {
        "productId": 553,
        "variantId": 1105,
        "code": "NU121",
        "quantity": 2,
        "quantityReserved": 0,
        "quantityAvailable": 2,
        "office": {
          "id": 3,
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1105&office=3"
        }
      },
      {
        "productId": 553,
        "variantId": 1105,
        "code": "NU121",
        "quantity": 0,
        "quantityReserved": 0,
        "quantityAvailable": 0,
        "office": {
          "id": 4,
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1105&office=4"
        }
      }
    ],
    "integration": {
      "idintegration": "1"
    }
  }
}
```

GET ```/v2/products/3552/product_taxes.json``` retornará impuestos aplicable al producto.



## Ejemplos

GET ```/v2/products/3552/product_taxes.json```


Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/3552/product_taxes.json",
  "count": 1,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "id": 1,
      "name": "IVA",
      "percentage": 19,
      "forAllProducts": 1,
      "ledgerAccount": null,
      "code": 14,
      "state": 0
    }
  ]
}
```


## GET las variantes de un producto

GET ```/v2/products/3552/variants.json``` retornará las viarntes del producto.



## Ejemplos

GET ```/v2/products/3552/variants.json```


Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/3552/variants.json",
  "count": 2,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "id": 25520,
      "productId": 3552,
      "description": "Confederaciones N 5",
      "unlimitedStock": 0,
      "allowNegativeStock": 0,
      "showInEcommerce": 1,
      "state": 0,
      "barCode": "1510331109845",
      "code": "1510331109845",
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
      "attributeValues": [],
      "prices": [],
      "discounts": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/25520/discounts.json"
      },
      "stockInfo": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=25520"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/25520.json",
      "integration": {
        "meli": "18583068793"
      }
    },
    {
      "id": 25521,
      "productId": 3552,
      "description": "Tango Sala ",
      "unlimitedStock": 0,
      "allowNegativeStock": 0,
      "showInEcommerce": 1,
      "state": 0,
      "barCode": "1510331140026",
      "code": "1510331140026",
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
      "attributeValues": [],
      "prices": [],
      "discounts": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/25521/discounts.json"
      },
      "stockInfo": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=25521"
      },
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/25521.json",
      "integration": {
        "meli": "18583068795"
      }
    }
  ]
}
```

## GET descuentos de un producto

GET ```/v2/products/3552/discounts.json``` retornará los descuentos del producto.



## Ejemplos

GET ```/v2/products/3552/discounts.json```


Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/134/discounts.json",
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

## GET Información de producto web

GET ```/v2/products/3552/discounts.json``` retornará los descuentos del producto.

## Parámetros

* **_limit_**, limita la cantidad de items de una respuesta JSON, por defecto el limit es 25, el máximo permitido es 50.
* **_offset_**, permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **_expand_**, permite expandir la informacion de discounts, stockInfo, prices o productTaxes.

## Ejemplos

GET ```/v2/products/market_info/23.json?expand=[discounts,stockInfo,productTaxes]```


Respuesta

```json
{
  "code": 200,
  "data": {
    "id": 23,
    "productId": 484,
    "idVariantDefault": 1024,
    "urlSlug": "unimom-mezzo-sacaleches-manual",
    "name": "Unimom Mezzo Sacaleches manual",
    "description": "<p>Sacaleches manual.</p>",
    "descriptions": {
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/23.json?expand=[descriptions]"
    },
    "displayNotice": "Mezzo",
    "state": 1,
    "mkProductType": "normal",
    "productType": {
      "id": 3,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/product_types/3.json"
    },
    "productTaxes": [
      {
        "id": 1,
        "name": "IVA",
        "percentage": 19,
        "forAllProducts": 1,
        "ledgerAccount": null,
        "code": 14,
        "state": 0
      }
    ],
    "urlImg": "https://dojiw2m9tvv09.cloudfront.net/1680/product/home-productos-250441.jpg",
    "pictures": [
      {
        "id": 438,
        "href": "https://s3.amazonaws.com/bsalemarket/1680/1/UN101 0.jpg",
        "state": 1,
        "legendImage": " "
      },
      {
        "id": 439,
        "href": "https://s3.amazonaws.com/bsalemarket/1680/1/UN101 4.JPG",
        "state": 1,
        "legendImage": " "
      },
      {
        "id": 440,
        "href": "https://s3.amazonaws.com/bsalemarket/1680/1/UN101 3.JPG",
        "state": 1,
        "legendImage": " "
      },
      {
        "id": 441,
        "href": "https://s3.amazonaws.com/bsalemarket/1680/1/UN101 1.JPG",
        "state": 1,
        "legendImage": " "
      },
      {
        "id": 442,
        "href": "https://s3.amazonaws.com/bsalemarket/1680/1/UN101 2.JPG",
        "state": 1,
        "legendImage": " "
      },
      {
        "id": 1781,
        "href": "https://dojiw2m9tvv09.cloudfront.net/1680/product/home-productos-250441.jpg",
        "state": 1,
        "legendImage": " "
      }
    ],
    "urlVideo": "https://youtu.be/_s3Kv6hiDA4",
    "shippingUnit": 1,
    "width": 0,
    "depth": 0,
    "length": 0,
    "baseInfo": {
      "id": 484,
      "prestashopProductId": 0,
      "prestashopAttributeId": 0,
      "name": "Unimom Mezzo Sacaleches manual",
      "description": null,
      "classification": 0,
      "basePrice": 0.840336134453782,
      "state": 0,
      "ledgerAccount": "",
      "costCenter": "",
      "allowDecimal": 0,
      "stockControl": 1,
      "printDetailPack": 0,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/484.json"
    },
    "variants": [
      {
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
        "discounts": [
          {
            "id": 119,
            "discountId": 31,
            "name": "Unimom Mezzo Sacalec",
            "percent": 10.005003,
            "state": 0,
            "autoApply": 1,
            "minimumQuantity": 1
          }
        ],
        "stockInfo": [
          {
            "productId": 484,
            "variantId": 1024,
            "code": "UN101",
            "quantity": 0,
            "quantityReserved": 0,
            "quantityAvailable": 0,
            "office": {
              "id": 1,
              "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=1"
            }
          },
          {
            "productId": 484,
            "variantId": 1024,
            "code": "UN101",
            "quantity": 188,
            "quantityReserved": 187,
            "quantityAvailable": 1,
            "office": {
              "id": 2,
              "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=2"
            }
          },
          {
            "productId": 484,
            "variantId": 1024,
            "code": "UN101",
            "quantity": 10,
            "quantityReserved": 3,
            "quantityAvailable": 7,
            "office": {
              "id": 3,
              "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=3"
            }
          },
          {
            "productId": 484,
            "variantId": 1024,
            "code": "UN101",
            "quantity": 0,
            "quantityReserved": 0,
            "quantityAvailable": 0,
            "office": {
              "id": 4,
              "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=4"
            }
          }
        ],
        "shipping": {
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/23.json?expand=[shipping]"
        },
        "marketDescription": null,
        "pictures": null,
        "integration": null,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1024.json"
      }
    ],
    "relatedVariants": [
      {
        "id": 1024,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1024.json"
      }
    ],
    "collections": [
      {
        "id": 2,
        "name": "Sacaleches Manuales",
        "urlSlug": "sacaleches-manuales",
        "state": 1,
        "lyId": null,
        "mkId": 1,
        "tdId": 10,
        "integration": null
      },
      {
        "id": 61,
        "name": "Productos destacados",
        "urlSlug": "productos-destacados",
        "state": 1,
        "lyId": null,
        "mkId": 1,
        "tdId": 2,
        "integration": null
      },
      {
        "id": 78,
        "name": "Productos",
        "urlSlug": "productos",
        "state": 1,
        "lyId": null,
        "mkId": 5,
        "tdId": null,
        "integration": null
      }
    ],
    "discounts": [
      {
        "id": 119,
        "discountId": 31,
        "name": "Unimom Mezzo Sacalec",
        "percent": 10.005003,
        "state": 0,
        "autoApply": 1,
        "minimumQuantity": 1
      }
    ],
    "stocks": [
      {
        "productId": 484,
        "variantId": 1024,
        "code": "UN101",
        "quantity": 0,
        "quantityReserved": 0,
        "quantityAvailable": 0,
        "office": {
          "id": 1,
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=1"
        }
      },
      {
        "productId": 484,
        "variantId": 1024,
        "code": "UN101",
        "quantity": 188,
        "quantityReserved": 187,
        "quantityAvailable": 1,
        "office": {
          "id": 2,
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=2"
        }
      },
      {
        "productId": 484,
        "variantId": 1024,
        "code": "UN101",
        "quantity": 10,
        "quantityReserved": 3,
        "quantityAvailable": 7,
        "office": {
          "id": 3,
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=3"
        }
      },
      {
        "productId": 484,
        "variantId": 1024,
        "code": "UN101",
        "quantity": 0,
        "quantityReserved": 0,
        "quantityAvailable": 0,
        "office": {
          "id": 4,
          "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=4"
        }
      }
    ],
    "integration": null
  }
}
```


## GET obtiene el setock de producto web según variante y sucursal


GET ```/v2/products/market_info/23/stocks.json``` retornará el setock de producto web según variante y sucursal.



## Ejemplos

GET ```/v2/products/market_info/23/stocks.json```


Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/23/stocks.json",
  "count": 4,
  "limit": 0,
  "offset": 25,
  "data": [
    {
      "productId": 484,
      "variantId": 1024,
      "code": "UN101",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 1,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=1"
      }
    },
    {
      "productId": 484,
      "variantId": 1024,
      "code": "UN101",
      "quantity": 188,
      "quantityReserved": 187,
      "quantityAvailable": 1,
      "office": {
        "id": 2,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=2"
      }
    },
    {
      "productId": 484,
      "variantId": 1024,
      "code": "UN101",
      "quantity": 10,
      "quantityReserved": 3,
      "quantityAvailable": 7,
      "office": {
        "id": 3,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=3"
      }
    },
    {
      "productId": 484,
      "variantId": 1024,
      "code": "UN101",
      "quantity": 0,
      "quantityReserved": 0,
      "quantityAvailable": 0,
      "office": {
        "id": 4,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=1024&office=4"
      }
    }
  ]
}
```


## GET Variantes de un producto web

GET ```/v2/products/market_info/23/variants.json``` retornará las variantes del producto web.



## Ejemplos

GET ```/v2/products/market_info/23/variants.json```


Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/23/variants.json",
  "count": 1,
  "limit": 0,
  "offset": 25,
  "data": [
    {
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
      "shipping": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/23.json?expand=[shipping]"
      },
      "marketDescription": null,
      "pictures": null,
      "integration": null,
      "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/variants/1024.json"
    }
  ]
}
```

## GET Imagenes de un producto web

GET ```/v2/products/market_info/23/pictures.json``` retornará las imagenes del producto web.



## Ejemplos

GET ```/v2/products/market_info/23/pictures.json```


Respuesta

```json
{
  "code": 200,
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/23/pictures.json",
  "count": 6,
  "limit": 0,
  "offset": 25,
  "data": [
    {
      "id": 438,
      "href": "https://s3.amazonaws.com/bsalemarket/1680/1/UN101 0.jpg",
      "state": 1,
      "legendImage": " "
    },
    {
      "id": 439,
      "href": "https://s3.amazonaws.com/bsalemarket/1680/1/UN101 4.JPG",
      "state": 1,
      "legendImage": " "
    },
    {
      "id": 440,
      "href": "https://s3.amazonaws.com/bsalemarket/1680/1/UN101 3.JPG",
      "state": 1,
      "legendImage": " "
    },
    {
      "id": 441,
      "href": "https://s3.amazonaws.com/bsalemarket/1680/1/UN101 1.JPG",
      "state": 1,
      "legendImage": " "
    },
    {
      "id": 442,
      "href": "https://s3.amazonaws.com/bsalemarket/1680/1/UN101 2.JPG",
      "state": 1,
      "legendImage": " "
    },
    {
      "id": 1781,
      "href": "https://dojiw2m9tvv09.cloudfront.net/1680/product/home-productos-250441.jpg",
      "state": 1,
      "legendImage": " "
    }
  ]
}
```

## GET Los productos de un market

GET ```/v2/markets/1/products/market_info.json``` retornará los producto web market.


## Parámetros

* **_limit_**, limita la cantidad de items de una respuesta JSON, por defecto el limit es 25, el máximo permitido es 50.
* **_offset_**, permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **_collId_**, permite filtar por coleccion id.
* **_productWfId_**, permite filtrar por porducto web id.
* **_productId_**, permite filtrar por porducto id.
* **_brand_**, permite filtrar por marca id.
* **_brand_static_**, permite filtar por nombre de marca.
* **_minPrice_**, permite filtrar por el minimo de precio.
* **_maxPrice_**, permite filtrar por el maximo de precio.
* **_search_text_**, permite buscar por el texto que coincida.
* **_attr_*_**, permite filtar por los distintos atributos dinamicos del cliente.
* **_order_**, permite ordenar acendente o decendente.
* **_way_**, permite ordenar por nombre, id o precio.

## Ejemplos

GET ```/v2/markets/1/products/market_info.json```


Respuesta

```json
{
  "code": "200",
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/markets/1/products/market_info.json",
  "count": 264,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "id": 5,
      "productId": 454,
      "idVariantDefault": 993,
      "urlSlug": "ardo-calypso-sacaleche-electrico",
      "name": "Ardo Calypso Sacaleche eléctrico",
      "description": "<p>Sacaleches eléctrico de una copa, ampliable para uso doble.</p>",
      "descriptions": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/5.json?expand=[descriptions]"
      },
      "displayNotice": "Calypso",
      "state": 1,
      "mkProductType": "normal",
      "productType": {
        "id": 3,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/product_types/3.json"
      },
      "productTaxes": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/454/product_taxes.json"
      },
      "urlImg": "https://dojiw2m9tvv09.cloudfront.net/1680/product/ar101-01166.jpg",
      "pictures": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/5/pictures.json"
      },
      "urlVideo": "https://youtu.be/DkPQ91NSz1I",
      "shippingUnit": null,
      "width": null,
      "depth": null,
      "length": null,
      "baseInfo": {
        "id": 3499,
        "name": "Ardo Calypso Sacaleche eléctrico",
        "classification": 0,
        "stockControl": 0,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/454.json"
      },
      "variant": {
        "id": 993,
        "price": 126042.016806723,
        "finalPrice": 119990,
        "unlimitedStock": 0,
        "allowDecimal": 0,
        "allowNegativeStock": 0,
        "code": "AR101",
        "discount": {
          "percent": 20.001333,
          "minimumQuantity": 1
        }
      },
      "variants": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/5/variants.json"
      },
      "discounts": null,
      "stocks": [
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
          "productId": 454,
          "variantId": 993,
          "code": "AR101",
          "quantity": 39,
          "quantityReserved": 0,
          "quantityAvailable": 39,
          "office": {
            "id": 2,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=993&office=2"
          }
        },
        {
          "productId": 454,
          "variantId": 993,
          "code": "AR101",
          "quantity": 10,
          "quantityReserved": 0,
          "quantityAvailable": 10,
          "office": {
            "id": 3,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=993&office=3"
          }
        },
        {
          "productId": 454,
          "variantId": 993,
          "code": "AR101",
          "quantity": 0,
          "quantityReserved": 0,
          "quantityAvailable": 0,
          "office": {
            "id": 4,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=993&office=4"
          }
        }
      ]
    },
    ...
  ]
}
```


## GET Atributos del market

GET ```/v2/markets/1/products/market_info/attributes.json``` retornará los atributos del market filtrados.

## Parámetros

* **_collId_**, permite filtar por coleccion id.
* **_productWfId_**, permite filtrar por porducto web id.
* **_productId_**, permite filtrar por porducto id.
* **_brand_**, permite filtrar por marca id.
* **_brand_static_**, permite filtar por nombre de marca.
* **_search_text_**, permite buscar por el texto que coincida.
* **_attr_*_**, permite filtar por los distintos atributos dinamicos del cliente.

## Ejemplos

GET ```/v2/markets/1/products/market_info/attributes.json```


Respuesta

```json
{
  "code": "200",
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/markets/1/products/market_info/attributes.json",
  "count": 4,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "name": "Marca",
      "code": "brand_static",
      "values": [
        "Ardo",
        "Medela",
        "Pigeon",
        "Lansinoh",
        "Nuk",
        "Avent",
        "Unimom",
        "Difrax",
        "DrBrowns",
        "Tommee Tippee",
        "Twistshake",
        "Mam",
        "Bionix",
        "Maam",
        "Jollypop",
        "Nariklin",
        "Braun",
        "Cantaloop"
      ]
    },
    {
      "name": "Categoria",
      "code": "categoria",
      "values": [
        "Extracción",
        "Cuidados de la madre",
        "Almacenamiento",
        "Alimentación",
        "Alimentación4008600090076",
        "Limpieza",
        "Cuidados Madre",
        "Puericultura",
        "Ropa interior"
      ]
    },
    {
      "name": "Marca",
      "code": "marca",
      "values": [
        "Ardo",
        "Medela",
        "Pigeon",
        "Lansinoh",
        "NUK",
        "Avent",
        "Unimom",
        "Difrax",
        "Dr. Brown's",
        "Tommee Tippee",
        "Twistshake",
        "Mam",
        "Bionix",
        "Maam",
        "Jollypop",
        "Nariklin",
        "Braun",
        "Cantaloop"
      ]
    },
    {
      "name": "Subcategoria",
      "code": "subcategoria",
      "values": [
        "Sacaleches eléctricos",
        "Compresas de frío y calor",
        "Sacaleches manuales",
        "Accesorios y repuestos para sacaleches",
        "Bolsas para leche materna",
        "Botellas y recipientes",
        "Bolsos y coolers",
        "Mamaderas de vidrio",
        "Mamaderas plásticas",
        "Tetinas de silicona",
        "Tetinas de látex",
        "Accesorios y repuestos para mamaderas",
        "Alimentadores especiales",
        "Calienta mamaderas",
        "Esterilizadores",
        "Accesorios de limpieza",
        "Almohadillas absorbentes",
        "Pezoneras",
        "Cremas de lanolina",
        "Sacaleches descongestionantes",
        "Formadores de pezón",
        "Amapolas protectoras y colectoras",
        "Sets de cuidados para el pecho",
        "Parches de hidrogel",
        "Cremas anti-estrías",
        "Chupetes de entretenimiento",
        "Descongestión nasal",
        "Termómetros",
        "Sostenes",
        "Pantaletas y calzones",
        "Fajas y cinturones",
        "Unimom"
      ]
    }
  ],
  "previous": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/markets/1/products/market_info/attributes.json?limit=25&offset=25"
}
```

## GET Precio maximo y minimo del market

GET ```/v2/markets/1/products/market_info/prices.json``` retornará los precios del market filtrados.

## Parámetros

* **_collId_**, permite filtar por coleccion id.
* **_productWfId_**, permite filtrar por porducto web id.
* **_productId_**, permite filtrar por porducto id.
* **_brand_**, permite filtrar por marca id.
* **_brand_static_**, permite filtar por nombre de marca.
* **_search_text_**, permite buscar por el texto que coincida.
* **_attr_*_**, permite filtar por los distintos atributos dinamicos del cliente.

## Ejemplos

GET ```/v2/markets/1/products/market_info/prices.json```


Respuesta

```json
{
  "code": 200,
  "data": {
    "minPrice": 1,
    "maxPrice": 319990
  }
}
```

## GET Productos en el administrador

GET {{url}}/v2/admin/markets/1/products/market_info.json
Content-Type: application/json charset=UTF-8;
access_token: {{token}}

GET ```/v2/admin/markets/1/products/market_info.json``` retornará los productos en bsale y market.

## Parámetros

* **_search_**, permite bucar por nombre, sku o nombre web file.

## Ejemplos

GET ```/v2/admin/markets/1/products/market_info.json```


Respuesta

```json
{
  "code": "200",
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/admin/markets/1/products/market_info.json",
  "count": 473,
  "limit": 2,
  "offset": 0,
  "data": [
    {
      "id": 302,
      "productId": 1080,
      "idVariantDefault": null,
      "urlSlug": "nuk-absorbente-de-leche-ultra-dry-30-un",
      "name": "Nuk Absorbente de leche Ultra Dry 30 un.",
      "description": null,
      "descriptions": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/302.json?expand=[descriptions]"
      },
      "displayNotice": null,
      "state": 1,
      "mkProductType": "normal",
      "productType": {
        "id": 3,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/product_types/3.json"
      },
      "productTaxes": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/1080/product_taxes.json"
      },
      "urlImg": null,
      "pictures": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/302/pictures.json"
      },
      "urlVideo": null,
      "shippingUnit": null,
      "width": null,
      "depth": null,
      "length": null,
      "baseInfo": {
        "id": 3499,
        "name": "ABSORBENTE DE LECHE ULTRA DRY 30 UN",
        "classification": 0,
        "stockControl": 0,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/1080.json"
      },
      "variant": {},
      "variants": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/302/variants.json"
      },
      "discounts": null,
      "stocks": []
    },
    {
      "id": 48,
      "productId": 458,
      "idVariantDefault": null,
      "urlSlug": "ardo-amaryll-kombikit-para-extraccion-manual",
      "name": "Ardo Amaryll Kombikit Para extracción manual",
      "description": null,
      "descriptions": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/48.json?expand=[descriptions]"
      },
      "displayNotice": null,
      "state": 1,
      "mkProductType": "normal",
      "productType": {
        "id": 3,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/product_types/3.json"
      },
      "productTaxes": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/458/product_taxes.json"
      },
      "urlImg": null,
      "pictures": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/48/pictures.json"
      },
      "urlVideo": null,
      "shippingUnit": null,
      "width": null,
      "depth": null,
      "length": null,
      "baseInfo": {
        "id": 3499,
        "name": "Ardo Amaryll Kombikit Para extracción manual",
        "classification": 0,
        "stockControl": 0,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/458.json"
      },
      "variant": {},
      "variants": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/48/variants.json"
      },
      "discounts": null,
      "stocks": []
    }
  ],
  "next": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/admin/markets/1/products/market_info.json?limit=2&offset=2"
}
```