Estos *endpoints* son métodos del caso de uso que tienen el objetivo de crear, actualizar, obtener información o eliminar un aparcamiento.

#### Crear aparcamiento

- Method: POST

- URL: {baseUrl}/v1/parking

- Body:
  
  ```json
  {
      "municipalityIneCode":50297,
      "name":"abcd",
      "parkingId":1,
      "address":"abc",
      "postalCode":1,
      "timetable":"abc",
      "totalCapacity":0,
      "geoJsonAddress":{
          "type":"Polygon",
          "coordinates":[
              [
                  [-0.864299,41.646176],[-0.864162,41.646250],
                  [-0.864135,41.646412],[-0.864408,41.646432],
                  [-0.864453,41.646200],[-0.864299,41.646176]
              ]
          ]
      }
  }
  ```

#### Actualización de un aparcamiento

El evento es la parte principal de esta API de ingesta de datos. Con este evento se podrá actualizar la información de cada aparcamiento.

- Method: PUT

- URL: {baseUrl}/v1/parking

- Actualiza los datos de un aparcamiento (municipalityIneCode, parkingId, freeCapacity, totalCapacity)
  
  ```json
  [
      {
      "municipalityIneCode":50297,
      "parkingId":1,
      "freeCapacity":5,
      "totalCapacity":6
      }
  ]
  ```
  
  *** = Campo requerido**

- municipalityIneCode (número entero): identificador del municipio donde se genera el evento según el [INE](https://www.ine.es/daco/daco42/codmun/cod_provincia_estandar.htm)

- parkingId (número entero): identificador del aparcamiento

- freeCapacity (número entero): plazas libres del aparcamiento

- totalCapacity (número entero): capacidad total del aparcamiento

#### Obtener información de los aparcamientos de un municipio

- Method: GET

- URL: {baseUrl}/v1/parking/{municipalityIneCode}

- Respuesta:
  
  ```json
  [
      {
          "municipalityIneCode": 50297,
          "name": "abcd",
          "parkingId": "99",
          "postalCode": 1,
          "address": "abc",
          "timetable": "abc",
          "totalCapacity": 0,
          "geoJsonAddress": {
              "type": "Polygon",
              "coordinates":[
                [
                    [-0.864299,41.646176],[-0.864162,41.646250],
                    [-0.864135,41.646412],[-0.864408,41.646432],
                    [-0.864453,41.646200],[-0.864299,41.646176]
                ]
              ]
           }
      },
      {
          "municipalityIneCode": 50297,
          "name": "abcd",
          "parkingId": "1",
          "postalCode": 1,
          "address": "abc",
          "timetable": "abc",
          "totalCapacity": 5,
          "freeCapacity": 4,
          "geoJsonAddress": {
              "type": "Polygon",
              "coordinates":[
                [
                    [-0.864299,41.646176],[-0.864162,41.646250],
                    [-0.864135,41.646412],[-0.864408,41.646432],
                    [-0.864453,41.646200],[-0.864299,41.646176]
                ]
              ]
          }
      }
  ]
  ```

#### Obtener información de un aparcamiento

- Method: GET

- URL: {baseUrl}/v1/parking/{municipalityIneCode}/{parkingId}

- Respuesta:
  
  ```json
  [
      {
          "municipalityIneCode": 50297,
          "name": "abcd",
          "parkingId": "1",
          "postalCode": 1,
          "address": "abc",
          "timetable": "abc",
          "totalCapacity": 0,
          "geoJsonAddress": {
              "type": "Polygon",
              "coordinates":[
                [
                    [-0.864299,41.646176],[-0.864162,41.646250],
                    [-0.864135,41.646412],[-0.864408,41.646432],
                    [-0.864453,41.646200],[-0.864299,41.646176]
                ]
              ]
           }
      }
  ]
  ```

#### Borrar aparcamiento

- Method: DEL

- URL: {baseUrl}/v1/parking/{municipalityIneCode}/{parkingId}
