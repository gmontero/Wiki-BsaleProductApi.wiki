## Estructura JSON

Al realizar una petición HTTP, el servicio retornara un JSON con la siguiente estructura:

```json
{
  "id": 160,
  "name": "Calzado",
  "isEditable": 1,
  "state": 0,
  "imagestionCategoryId": 0,
  "prestashopCategoryId": 1,
  "href": "http://ec2-54-219-172-93.us-west-1.compute.amazonaws.com:8181/v2/product_types/160.json"
}
```


* **_id_**, identificador único del tipo de producto (Integer).
* **_name_**, nombre del del tipo de producto (String).
* **_isEditable_**, indica si el tipo de producto se puede editar No(0) o Si (1) (Boolean).
* **_state_**, estado del tipo de producto activo(0) o inactivo (1) (Boolean).
* **_imagestionCategoryId_**, identificador en imagestion (Integer).
* **_prestashopCategoryId_**, identificador en prestashop (Integer).
* **_href_**, url del tipo de producto (String).


## GET un tipo de producto

GET ```/v2/product_types/2.json``` retornará un tipo de producto específico.


## Respuesta

```json
{
  "code": 200,
  "data": {
    "id": 2,
    "name": "ARDO",
    "isEditable": 1,
    "state": 99,
    "imagestionCategoryId": 0,
    "prestashopCategoryId": 1,
    "href": "http://ec2-54-183-147-121.us-west-1.compute.amazonaws.com:8383/v2/product_types/2.json"
  }
}
```
