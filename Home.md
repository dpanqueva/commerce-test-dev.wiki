# Diseño Funcional Ecommerce

## Índice


- [Diseño Funcional ecommerce test](#ecommerce-test)
  - [Índice](#índice)
  - [1. Descripción ](#1-descripción)
  - [2. Diseño Funcional](#2-diseño-funcional)
  - [2.1. Operación consulta por fechas, producto y marca](#2-1-operacin-entrega-resultados-cambio-clave-wifi-yo-ssid)
    - [2.1.1. Descripción](#2-1-1-descripción)
    - [2.1.2. Diagrama de secuencia](#2-1-2-diagrama-de-secuencia)
    - [2.1.3. Características](#2-1-3-características)
    - [2.1.4. Estructura del mensaje](#2-1-4-estructura-del-mensaje)
    - [2.1.5. Ejemplos Mensajes](#2-1-5-ejemplos-mensajes)
  - [3. Modelo entidad relación](#3-modelo-entidad-relacin)
  - [4. Mapeo de errores](#4-mapeo-de-errores)


---

## 1. Descripción

Servicio para consultar los valores prioritarios para ofertar el valor o precio final de acuerdo a los rangos de fechas asignadas.

[Volver al Índice](#índice)

---

## 2. Diseño Funcional

## 2.1. Operación valores prioritarios para ofertar

Integración
![Diagrama](https://github.com/dpanqueva/commerce-test-dev/blob/master/documentacion/wiki/arquitectura/diagrama-hexagonal.drawio.png)

## 2.1.1. Descripción
Esta operación recibe el request compuesto por un rango de fechas, marca y producto, con el cual hará la búsqueda de la información para traernos el valor o precio final de acuerdo a su nivel de prioridad. 

## 2.1.2 Diagrama de secuencia

A continuación, se relaciona el diagrama de secuencia objeto de este diseño.

Diagrama General

![Diagrama](https://github.com/dpanqueva/commerce-test-dev/blob/master/documentacion/wiki/arquitectura/diagrama-secuencial.png)

[Volver al Índice](#índice)

---

## 2.1.3. Características

|**Característica**|**Descripción**|
| :-: | :-: |
|**Iniciador**|Consumidor interno/externo|
|**Método de transferencia**|REST|
|**Sintaxis**|JSON|
|**Método HTTP**|POST|
|**Path interno**|<p>/api/v1/search</p>|

## 2.1.4. Estructura del Mensaje
|**(I/O)**|**Type**|**Field Name**|**Child Fields**|**Description**|**Type**|**Required?**|
| :- | :- | :- | :- | :- | :- | :- |
|**I**|Body|startDate|NA|Fecha inicial, fecha de búsqueda|date|Y|
|**I**|Body|endDate|NA|Fecha final, fecha de búsqueda|date|O|
|**I**|Body|product|NA|Objeto de producto|Object|Y|
|**I**|Body|productId|NA|Número del producto principal a buscar|numeric|Y|
|**I**|Body|brand|NA|Objeto de marca|Object|Y|
|**I**|Body|brandId|NA|Número de la marca principal a buscar |STRING|Y|
|**O**|Body|product|NA|Objeto asociado al producto encontrado|Object|Y|
|**O**|Body|productId|NA|Número del producto principal|numeric|O|
|**O**|Body|name|NA|Nombre del producto encontrado|Object|O|
|**O**|Body|brand|NA|Objeto asociado a la marca encontrado|Object|Y|
|**O**|Body|brandId|NA|Número de la marca encontrado |numeric|O|
|**O**|Body|name|NA|Nombre de la marca encontrada|STRING|O|


## 2.1.5. Ejemplos Mensajes

Request \[URL/body]
POST /api/v1/search
```json
{
	"startDate":"2020-06-14-10.00.00",
	"endDate":"2020-06-14-10.00.00",
	"product":{
		"productId":"35455"
	},
	"brand":{
		"brandId":1
	}
}
```
Response body

```json
{
	"product": {
		"productId": 35455,
		"name": "JEAN"
	},
	"brand": {
		"brandId": 1,
		"name": "ZARA"
	},
	"price": 25.45,
	"startDate": "2020-06-14T20:00:00.000+00:00",
	"endDate": "2020-06-14T23:30:00.000+00:00"
}
```

[Volver al Índice](#índice)

---
### 3. Modelo entidad relación

![Diagrama](https://github.com/dpanqueva/commerce-test-dev/blob/master/documentacion/wiki/arquitectura/diagrama-secuencial.png)

### 4. Mapeo de Errores
Response body
status 500
```json
{
	"Message": "UPS! Unexpected error, contact system administrator"
}
```

```json
{
	"Message": "Incorrect format "
}
```

[Volver al Índice](#índice)
---