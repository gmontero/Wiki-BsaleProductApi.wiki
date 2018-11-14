## POST un producto en una colección

* POST ```/v2/collections/2/products.json```

## Parámetros

* **_productWfId_**, Id de producto en la web.
* **_productId_**, Id del producto, si no encuentra un producto web con id del producto lo crea.

Se debe enviar un Json con la siguiente estructura.

```json
{
  "productWfId": 5
}
```
## Respuesta

```json
{
  "code": "200",
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/collections/2/products.json",
  "count": 11,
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

## DELETE producto en una colección

* PUT ```/v2/collections/2/products/market_info/5.json```

Se debe enviar un Json con la siguiente estructura:

## Respuesta

```json
{
  "code": "200",
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/collections/2/products/market_info/5.json",
  "count": 10,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "id": 7,
      "productId": 457,
      "idVariantDefault": 996,
      "urlSlug": "ardo-amaryll-sacaleche-manual",
      "name": "Ardo Amaryll Sacaleche manual",
      "description": "<p>Sacaleches manual con opciones de copa y accesorios.</p>",
      "descriptions": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/7.json?expand=[descriptions]"
      },
      "displayNotice": "Amaryll",
      "state": 1,
      "mkProductType": "normal",
      "productType": {
        "id": 3,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/product_types/3.json"
      },
      "productTaxes": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/457/product_taxes.json"
      },
      "urlImg": "https://dojiw2m9tvv09.cloudfront.net/1680/product/ar104-00374.jpg",
      "pictures": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/7/pictures.json"
      },
      "urlVideo": "https://youtu.be/ojohbSyD1Xg",
      "shippingUnit": null,
      "width": null,
      "depth": null,
      "length": null,
      "baseInfo": {
        "id": 3499,
        "name": "Ardo Amaryll Sacaleche manual",
        "classification": 0,
        "stockControl": 0,
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/457.json"
      },
      "variant": {
        "id": 996,
        "price": 33605.0420168067,
        "finalPrice": 29990,
        "unlimitedStock": 0,
        "allowDecimal": 0,
        "allowNegativeStock": 0,
        "code": "AR104",
        "discount": {
          "percent": 25.006251,
          "minimumQuantity": 1
        }
      },
      "variants": {
        "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/products/market_info/7/variants.json"
      },
      "discounts": null,
      "stocks": [
        {
          "productId": 457,
          "variantId": 996,
          "code": "AR104",
          "quantity": 0,
          "quantityReserved": 0,
          "quantityAvailable": 0,
          "office": {
            "id": 1,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=996&office=1"
          }
        },
        {
          "productId": 457,
          "variantId": 6639,
          "code": "1511788641",
          "quantity": 0,
          "quantityReserved": 0,
          "quantityAvailable": 0,
          "office": {
            "id": 1,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=6639&office=1"
          }
        },
        {
          "productId": 457,
          "variantId": 6642,
          "code": "1513007218",
          "quantity": 0,
          "quantityReserved": 0,
          "quantityAvailable": 0,
          "office": {
            "id": 1,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=6642&office=1"
          }
        },
        {
          "productId": 457,
          "variantId": 996,
          "code": "AR104",
          "quantity": 3,
          "quantityReserved": 0,
          "quantityAvailable": 3,
          "office": {
            "id": 2,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=996&office=2"
          }
        },
        {
          "productId": 457,
          "variantId": 6639,
          "code": "1511788641",
          "quantity": 0,
          "quantityReserved": 0,
          "quantityAvailable": 0,
          "office": {
            "id": 2,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=6639&office=2"
          }
        },
        {
          "productId": 457,
          "variantId": 6642,
          "code": "1513007218",
          "quantity": 0,
          "quantityReserved": 0,
          "quantityAvailable": 0,
          "office": {
            "id": 2,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=6642&office=2"
          }
        },
        {
          "productId": 457,
          "variantId": 996,
          "code": "AR104",
          "quantity": 13,
          "quantityReserved": 0,
          "quantityAvailable": 13,
          "office": {
            "id": 3,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=996&office=3"
          }
        },
        {
          "productId": 457,
          "variantId": 6639,
          "code": "1511788641",
          "quantity": 0,
          "quantityReserved": 0,
          "quantityAvailable": 0,
          "office": {
            "id": 3,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=6639&office=3"
          }
        },
        {
          "productId": 457,
          "variantId": 6642,
          "code": "1513007218",
          "quantity": 0,
          "quantityReserved": 0,
          "quantityAvailable": 0,
          "office": {
            "id": 3,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=6642&office=3"
          }
        },
        {
          "productId": 457,
          "variantId": 996,
          "code": "AR104",
          "quantity": 0,
          "quantityReserved": 0,
          "quantityAvailable": 0,
          "office": {
            "id": 4,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=996&office=4"
          }
        },
        {
          "productId": 457,
          "variantId": 6639,
          "code": "1511788641",
          "quantity": 0,
          "quantityReserved": 0,
          "quantityAvailable": 0,
          "office": {
            "id": 4,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=6639&office=4"
          }
        },
        {
          "productId": 457,
          "variantId": 6642,
          "code": "1513007218",
          "quantity": 0,
          "quantityReserved": 0,
          "quantityAvailable": 0,
          "office": {
            "id": 4,
            "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/stocks.json?variant=6642&office=4"
          }
        }
      ]
    },
    ...
  ]
}
```
