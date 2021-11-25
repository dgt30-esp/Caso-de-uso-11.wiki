El evento es la parte principal de esta API de ingesta de datos. Con este evento se podrá actualizar la información de cada aparcamiento.

## Evento

- Method: PUT

- URL: {baseUrl}/v1/parking

- Actualiza los datos de un aparcamiento (municipalityIneCode, parkingId, freeCapacity, totalCapacity)
  
  ```json
  [
      {
      "municipalityIneCode":50297,
      "parkingId":1,
      "freeCapacity":6,
      "totalCapacity":5
      }
  ]
  ```
  
  **\* = Campo requerido**

- municipalityIneCode (número entero): identificador del municipio donde se genera el evento según el [INE](https://www.ine.es/daco/daco42/codmun/cod_provincia_estandar.htm)

- parkingId (número entero): identificador del aparcamiento

- freeCapacity (número entero): plazas libres del aparcamiento

- totalCapacity (número entero): capacidad total del aparcamiento