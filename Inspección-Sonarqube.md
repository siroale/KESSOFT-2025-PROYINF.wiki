## Quality Issue de Seguridad

![quality issue security block level](https://github.com/user-attachments/assets/71e7a322-5142-4389-bb81-ab0ae376bb31)

**Importancia:** Block (No se puede subir a producción el proyecto)

La llave secreta que Django ocupa está expuesta en el repositorio de forma pública, con está llave se puede acceder al backend de forma externa sin el permiso de los administradores. Esta llave fue originalmente subida al repositorio por simplicidad, para que el proyecto se pudiera llegar y ejecutar.

La recomendación de Sonarqube es borrar la llave secreta del repositorio y cambiarla, nosotros la vamos a sacar del repositorio, pero no la vamos a cambiar, debido a que el proyecto es solo una demostración, vamos a dejarla incluida en el README para que los ayudantes puedan correr el proyecto.

## Quality Issue de Fiabilidad

![quality issue reliability major level](https://github.com/user-attachments/assets/a26a4eb1-0a5c-4a1e-a582-d7195e9f7f61)

**Importancia:** Major

Todo <label> tag en html debe de estar asociado a un correspondiente control, esto es importante por temas de accesibilidad ya que lectores de pantallas dependen de esta asociación, y mantención porque que estén bien asociados ayuda mantener una estructura clara en el código para futuras lecturas.

La recomendación de Sonarqube es asociar los <label> tags con su respectivo control, y es lo que vamos a hacer como equipo con el objetivo de que el proyecto sea más accesible.