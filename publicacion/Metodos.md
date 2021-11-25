Estos *endpoints* son métodos del caso de uso que tienen el objetivo de obtener información, actualizar o eliminar un aparcamiento.

#### Obtener información de los aparcamientos

- Method: GET

- URL: {baseUrl}/v1/parking

- Obtiene información de los datos de un aparcamiento (municipalityIneCode, parkingId, freeCapacity, totalCapacity)
  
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

*<u>Nota:</u> En la URL del método GET, no es necesario especificar el número de identificación del parking ({baseUrl}/v1/parking/{municipalityIneCode}) o el código de municipio ({baseUrl}/v1/parking)*

#### Actualizar aparcamiento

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

#### Borrar aparcamiento

- Method: DEL

- URL: {baseUrl}/v1/parking/{municipalityIneCode}/{parkingId}

- Borra los datos de un aparcamiento
