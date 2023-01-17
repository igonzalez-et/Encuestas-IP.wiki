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

### encuestas:
Aquesta taula emmagatzema un ID únic per a cada enquesta, el text que és el títol de l'enquesta, la data d'inici que és exactament el dia i hora en què es crea l'enquesta, la data final que és un dia després de la creació i la ID del creador.

### encuestas_tiene_profesor:
Aquesta és una taula auxiliar que ens ajuda a fer una relacio n m entre les taules usuarios i enquestas, ja que una enquesta pot ser utilitzada per n usuaris i un usuari pot utilitzar m enquestes.

### preguntas:
Aquesta taula emmagatzema un ID únic per a cada pregunta, el text que és la pregunta en si i l'ID del tipus de dubte que és.

### encuestas_tiene_preguntas:
Aquesta és una taula auxiliar que ens ajuda a fer una relacio n m entre les taules preguntas i encuestas, ja que una pregunta pot estar en n enquestes i una enquesta té m preguntes.

### tipos_preguntas:
Aquesta taula emmagatzema un ID únic per a cada tipus de pregunta i un text que ens marca els diferents tipus de pregunta que hi ha, entre ells estan: text, numèric, simple i múltiple.

### respuestas_alumnos:
Aquesta taula emmagatzema un ID únic per a cada resposta, el text de la resposta (en cas de ser un tipus text), l'ID de la pregunta a la qual esta associada, l'ID de l'opcio (en cas de ser múltiple o simple), l'ID de l'enquesta associada i l'ID del professor associat.

### opciones:
