El evento es la parte principal de esta API de ingesta de datos. En este elemento es donde se va a enviar a la plataforma la información del evento generado por cada uno de los dispositivos en tiempo real.

- Method: POST

- URL: {baseUrl}/v1/parking/{municipalityIneCode}/{parkingId}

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
  
  **\* = Campo requerido**
  
  - municipalityIneCode (número entero): identificador del municipio donde se genera el evento según el [INE](https://www.ine.es/daco/daco42/codmun/cod_provincia_estandar.htm)
  
  - name (texto): nombre del aparcamiento
  
  - parkingId (número entero): identificador del aparcamiento
  
  - address (texto): dirección del aparcamiento
  
  - postalCode (número entero): código postal del aparcamiento
  
  - timetable (texto): Horario aparcamiento
  
  - totalCapacity (número entero): capacidad total del aparcamiento
  
  - geoJsonAddress:
    
    - type (texto): tipo de aparcamiento
    
    - coordinates (número decimal): coordenadas de tipo WGS 84 donde se ha generado el evento

*<u>Nota:</u> En la URL de envío de evento, no es necesario especificar el número de identificación del parking ({baseUrl}/v1/parking/{municipalityIneCode}) o el código de municipio ({baseUrl}/v1/parking)*
