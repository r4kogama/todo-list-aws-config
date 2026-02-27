## todo-list-aws-config production

### Separacion configuracion

Crear otro repositorio en GitHub, en el que solo  se guarda un fichero, el fichero “samconfig.toml”. 
Este fichero tiene una versión en la rama “production”.
Cada fichero tiene unos contenidos diferentes y exclusivos del entorno.
Cuando estemos desplegando en el entorno de production, es decir, cuando estemos ejecutando el Jenkinsfile de la rama master, deberemos descargar además este 
fichero samconfig.toml de la rama “production”.
