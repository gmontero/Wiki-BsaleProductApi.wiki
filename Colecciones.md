## Get una Colección

* GET ```/v2/collections/1.json``` retornará una colección específica.


## Respuesta

```json
{
  "code": 200,
  "data": {
    "id": 1,
    "name": "Sacaleches Eléctricos",
    "urlSlug": "sacaleches-electricos",
    "state": 1,
    "lyId": null,
    "mkId": 1,
    "tdId": 9,
    "integration": null
  }
}
```

## POST una Colección

* POST ```/v2/collections.json```

Se debe enviar un Json con la siguiente estructura.

```json
{
  "name": "Sacaleches Eléctricos2",
  "state": 1,
  "description": "asdasd",
  "mkId": 1,
  "tdId": 9
}
```
## Respuesta

```json
{
  "code": 201,
  "data": {
    "id": 88,
    "name": "Sacaleches Eléctricos2",
    "urlSlug": "sacaleches-electricos2",
    "state": 1,
    "description": "asdasd",
    "lyId": null,
    "mkId": 1,
    "tdId": null,
    "integration": null,
    "href": "https://product-api-benjamin007.c9users.io:8081/v2/collections/88.json"
  }
}
```

## PUT una Colección

* PUT ```/v2/collections/94.json```

Se debe enviar un Json con la siguiente estructura:

```json
{
  "name": "Mi Colección",
  "state": 1,
  "mkId": 1,
  "integration": {
    "idmeli": 123
  }
}
```

## Respuesta

```json
{
  "code": 200,
  "data": {
    "id": 94,
    "name": "Mi Colección",
    "urlSlug": "mi-coleccion",
    "state": 1,
    "mkId": 1,
    "integration": {
      "idmeli": 123
    }
  }
}
```
## DELETE una Colección

* DELETE ```/v2/collections/87.json```

## Respuesta

```json
{
  "code": 201,
  "data": {
    "id": 87,
    "name": "Sacaleches Eléctricos3",
    "urlSlug": "sacaleches-electricos3",
    "state": 0,
    "description": "demo",
    "lyId": null,
    "mkId": 1,
    "tdId": null,
    "integration": {
      "data": "2323"
    },
    "href": "https://product-api-benjamin007.c9users.io:8081/v2/collections/87.json"
  }
}
```

## GET colecciones del market

* Get ```/v2/markets/1/collections.json```

## Parámetros

* **_limit_**, limita la cantidad de items de una respuesta JSON, por defecto el limit es 25, el máximo permitido es 50.
* **_offset_**, permite paginar los items de una respuesta JSON, por defecto el offset es 0.
* **_name_**, permite filtrar por nombre de la coleccion.
* **_urlSlug_**, permite filtrar por slug de la coleccion.
* **_active_**, permite filtrar estado activo o desactivados.
* **_allState_**, permite filtrar no filtar por estados.
* **_search_**, permite buscar por nombre.

## Respuesta

```json
{
  "code": "200",
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/markets/1/collections.json",
  "count": 40,
  "limit": 25,
  "offset": 0,
  "data": [
    {
      "id": 18,
      "name": "Accesorios de limpieza",
      "urlSlug": "accesorios-de-limpieza",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 26,
      "integration": null
    },
    {
      "id": 11,
      "name": "Accesorios y repuestos para mamaderas",
      "urlSlug": "accesorios-y-repuestos-para-mamaderas",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 19,
      "integration": null
    },
    {
      "id": 3,
      "name": "Accesorios y repuestos para sacaleches",
      "urlSlug": "accesorios-y-repuestos-para-sacaleches",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 11,
      "integration": null
    },
    {
      "id": 12,
      "name": "Alimentadores especiales",
      "urlSlug": "alimentadores-especiales",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 20,
      "integration": null
    },
    {
      "id": 22,
      "name": "Almohadillas absorbentes",
      "urlSlug": "almohadillas-absorbentes",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 28,
      "integration": null
    },
    {
      "id": 28,
      "name": "Amapolas protectoras y colectoras",
      "urlSlug": "amapolas-protectoras-y-colectoras",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 32,
      "integration": null
    },
    {
      "id": 4,
      "name": "Bolsas para leche materna",
      "urlSlug": "bolsas-para-leche-materna",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 12,
      "integration": null
    },
    {
      "id": 6,
      "name": "Bolsos y coolers",
      "urlSlug": "bolsos-y-coolers",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 14,
      "integration": null
    },
    {
      "id": 5,
      "name": "Botellas y recipientes",
      "urlSlug": "botellas-y-recipientes",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 13,
      "integration": null
    },
    {
      "id": 13,
      "name": "Calienta mamaderas",
      "urlSlug": "calienta-mamaderas",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 21,
      "integration": null
    },
    {
      "id": 15,
      "name": "Cepillos",
      "urlSlug": "cepillos",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 23,
      "integration": null
    },
    {
      "id": 59,
      "name": "Chupetes de silicona",
      "urlSlug": "chupetes-de-silicona",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": null,
      "integration": null
    },
    {
      "id": 20,
      "name": "Cojines de lactancia",
      "urlSlug": "cojines-de-lactancia",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": null,
      "integration": null
    },
    {
      "id": 23,
      "name": "Compresas de frío y calor",
      "urlSlug": "compresas-de-frio-y-calor",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 33,
      "integration": null
    },
    {
      "id": 25,
      "name": "Cremas de lanolina",
      "urlSlug": "cremas-de-lanolina",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 29,
      "integration": null
    },
    {
      "id": 31,
      "name": "Cremas y aceites antiestrías",
      "urlSlug": "cremas-y-aceites-antiestrias",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": null,
      "integration": null
    },
    {
      "id": 84,
      "name": "Cuidados e higiene del bebé",
      "urlSlug": "cuidados-e-higiene-del-bebe",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": null,
      "integration": null
    },
    {
      "id": 60,
      "name": "Descongestión nasal",
      "urlSlug": "descongestion-nasal",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": null,
      "integration": null
    },
    {
      "id": 14,
      "name": "Esterilizadores",
      "urlSlug": "esterilizadores",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 22,
      "integration": null
    },
    {
      "id": 83,
      "name": "Fajas y cinturones",
      "urlSlug": "fajas-y-cinturones",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": null,
      "integration": null
    },
    {
      "id": 27,
      "name": "Formadores de pezón",
      "urlSlug": "formadores-de-pezon",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 31,
      "integration": null
    },
    {
      "id": 16,
      "name": "Líquidos limpiadores",
      "urlSlug": "liquidos-limpiadores",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 24,
      "integration": null
    },
    {
      "id": 7,
      "name": "Mamaderas de vidrio",
      "urlSlug": "mamaderas-de-vidrio",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 15,
      "integration": null
    },
    {
      "id": 8,
      "name": "Mamaderas plásticas",
      "urlSlug": "mamaderas-plasticas",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": 16,
      "integration": null
    },
    {
      "id": 56,
      "name": "Monitores de fertilidad",
      "urlSlug": "monitores-de-fertilidad",
      "state": 1,
      "lyId": null,
      "mkId": 1,
      "tdId": null,
      "integration": null
    }
  ],
  "next": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/markets/1/collections.json?limit=25&offset=25"
}
```

## GET una Colección de un market

* GET ```/v2/markets/1/collection/1/market_info.json```

Se debe enviar un Json con la siguiente estructura:


## Respuesta

```json
{
  "code": "200",
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/markets/1/collection/1/market_info.json",
  "count": 16,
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
  ],
  "previous": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/markets/1/collection/1/market_info.json?limit=25&offset=25"
}
```

## GET los atributos de una colección

* GET ```/v2/markets/1/collection/1/attributes.json```

Se debe enviar un Json con la siguiente estructura:


## Respuesta

```json
{
  "code": "200",
  "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/markets/1/collection/1/attributes.json",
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
        "Difrax"
      ]
    },
    {
      "name": "Categoria",
      "code": "categoria",
      "values": [
        "Extracción",
        "Cuidados de la madre"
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
        "Difrax"
      ]
    },
    {
      "name": "Subcategoria",
      "code": "subcategoria",
      "values": [
        "Sacaleches eléctricos",
        "Compresas de frío y calor",
        "Unimom"
      ]
    }
  ],
  "previous": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/markets/1/collection/1/attributes.json?limit=25&offset=25"
}
```

## GET los precios maximos y maximos de una colección

* GET ```/v2/markets/1/collection/1/prices.json```

Se debe enviar un Json con la siguiente estructura:


## Respuesta

```json
{
  "code": 200,
  "data": {
    "minPrice": 1,
    "maxPrice": 319990
  }
}
```