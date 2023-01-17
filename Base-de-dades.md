# Documentació de la base de dades
![Modelo entidad relacion](https://user-images.githubusercontent.com/96046002/212939166-6597c94c-0d00-4bc9-a073-a6ba44b5cc78.png)

***

## Taules:
* **usuarios**
* **encuestas**
* **encuestas_tiene_profesor**
* **preguntas**
* **encuestas_tiene_preguntas**
* **tipos_preguntas**
* **respuestas_alumnos**
* **opciones**

### usuarios:
Aquesta taula emmagatzema un ID únic per a cada usuari, el seu correu electrònic (no és pot repetir), una contrasenya encriptada i el seu rol, que pot ser "admin" o "profesor".

