## todo-list-aws-config staging

### Separacion configuracion

Crear otro repositorio en GitHub, en el que solo  se guarda un fichero, el fichero “samconfig.toml”. 
Este fichero tiene una versión en la rama “staging”.
Cada fichero tiene unos contenidos diferentes y exclusivos del entorno.
Cuando estemos desplegando en el entorno de staging, es decir, cuando estemos ejecutando el Jenkinsfile de la rama develop, deberemos descargar además este 
fichero samconfig.toml de la rama “staging”.