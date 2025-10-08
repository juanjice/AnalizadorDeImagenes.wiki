AnalizadorDeImagenes wiki!
Contenido
* [Arquitectura propuesta](https://github.com/juanjice/AnalizadorDeImagenes/wiki/Arquitectura)
* [Historias de usuario ](https://github.com/juanjice/AnalizadorDeImagenes/wiki/Historias-de-usuario)
* [Metodologia ramas](https://github.com/juanjice/AnalizadorDeImagenes/wiki/Metodologia-de-trabajo)

## Uso de la aplicacion

Para acceder a la aplicacion dirigase a localhost:5173(configuracion por defecto),la aplicacion siempre nos mostrara el componente de drag and drop en la pagina de inicio por defecto, se puede arrastrar la imagen o hacer click en elegir imagen. Observe que cuando se abre por medio de "Elegir imagen" , el explorador de archivos solo mostrar los archivos validos como imagen, de igual forma cuando se intente arrastrar un archivo que no coincida con la extension se nos indicara un mensaje de error, la misma validacion aplica pra el tamaño del archivo el cual no puede superar los 10MB. En la misma pestaña encontrara un boton pra limpiar, en caso de querer cambiar la imagen, como paso final al hacer click en analizar imagen la imagen se guardara en el backend y empezara el procesamiento.

1. Pagina principal (Tambien se puede navegar a ella en la barra superior haciendo click en inicio o en subir)
<img width="934" height="619" alt="image" src="https://github.com/user-attachments/assets/232137b0-1cc3-4254-bfd7-daade6018400" />
2. Elegir imagen
<img width="936" height="773" alt="image" src="https://github.com/user-attachments/assets/16dafb1f-6e3b-42fe-b63c-52641a6de750" />
3. Respuesta de error en caso de seleccionar un archivo que no sea una imagen
<img width="1018" height="562" alt="image" src="https://github.com/user-attachments/assets/14f0eca9-6d32-4b1f-b1c1-4647faa492b1" />
4.Logica en codigo del frontEnd asociada
<img width="662" height="488" alt="image" src="https://github.com/user-attachments/assets/f49653af-0ec7-4179-bed6-2446e50da9f4" />

Al hacer click en analizar imagen en la parte inferior se mostrara un mensaje con la informacion de la solicitud, esto no mostrara los resultados, ya que esto dispara un encolamiento de una tarea, al hacer click en Ver estado nos dirigira a una pagina donde se hace un "polling" a un endpoint del backend verificando que la tarea de procesar la iamgen con la IA haya sido correcto, esta pagina solo se puede acceder al hacer boton en el click de ver estado asi que asegurese de guardar el id de la imagen para complementarlo en la url localhost/images/<id-imagen>, ya que el boton de historial no esta habilitado, ya que era una funcionalidad adicional que no se alcanzo a finalizar.
<img width="818" height="319" alt="image" src="https://github.com/user-attachments/assets/d67615e5-eded-4cdc-b9ad-461940ae648f" />
<img width="1198" height="861" alt="image" src="https://github.com/user-attachments/assets/73a8dd63-60df-4618-856a-f2fcf8d99fc8" />

## Importante
Tanto el frontEnd como el backend estan protegidos con validaciones y errores.
Por ejemplo si nuestro backend estuviera abajo en el frontend veriamos mensajes de este estilo:
<img width="881" height="737" alt="image" src="https://github.com/user-attachments/assets/914d99ef-d25a-4295-94a0-2d143049598a" />
Supongamos que nuestro backend esta arriba pero inducimos errores directamente en esta capa, estos errores tambien los manejamos, todo gracias a que la logica de los errores en el backend esta encapsulada en un controller advice.

1. Error en el que no se envia ninguna archivo al backend.

<img width="798" height="286" alt="image" src="https://github.com/user-attachments/assets/3257970f-ebef-40f1-8583-32a4b42937a7" />

2. Error en el que enviamos un archivo invalido.

<img width="798" height="286" alt="image" src="https://github.com/user-attachments/assets/2bd690c8-af55-4884-b11a-56f1a5cc6828" />

Para mas informaciòn consultar la documentaciòn de la API en swagger(No me da el tiempo para documentarla :cactus: ).




