AnalizadorDeImagenes wiki!
Contenido
* Metodologia 
* Historias de usuario
* [Arquitectura propuesta ](https://github.com/juanjice/AnalizadorDeImagenes/wiki/Arquitectura)

Historias de usuario

| Equiqueta Historia  | Historia | 
|---|---|
| HU01  |Como usuario final quiero seleccionar una imagen y pedir que se analice para posteriormente obtener las etiquetas que describen su conentido   |   
| HU02  | Como usuario final quiero ver el progreso del analisis de la imagen , para saber si cuando estara el resultado del progreso de la iamgen  |
| HU03  | Como usuario final quiero ver el resultado del analisis de la imagen , para saber que resultado detecto la IA   |
| HU04  | Como usuario final quiero ver el historial de las imagenes analizadas a la fecha para revisar que resultados pasados se analizaron  |   

Criterios de acceptation
HU01
* Formato y tamaño
  * Dado que estoy en la pantalla principal
Cuando selecciono un archivo .jpg/.jpeg/.png/.webp ≤ 10 MB
Entonces el sistema acepta el archivo; de lo contrario muestra “formato/tamaño no permitido”.
* Solicitud de anàlisis(202 Accepted)
  * Dado que hice clic en “Analizar”
Cuando el backend recibe el multipart/form-data
Entonces responde 202 con { jobId, statusUrl } y NO bloquea esperando a la IA.
* Persistencia de la imagen
  * Dado que la imagen es válida
Cuando se crea el job
Entonces el archivo queda almacenado en el object storage (p. ej., MinIO/S3) con un key único y el job queda pending. 