Estos *endpoints* son métodos del caso de uso que tienen el objetivo de actualizar o eliminar un aparcamiento.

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
