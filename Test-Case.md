OBJETIVO
Realizar un Plan de pruebas para nuestro software y comprender la relación que existe entre cada uno de los elementos que lo conforman.

DESARROLLO
Haciendo uso del estándar MOPROSOFT, se definen las actividades a seguir para obtener el plan de pruebas necesario para validar nuestro sistema.

Realización de la fase de inicio:
Revisar con los miembros del equipo de trabajo el plan de desarrollo actual para lograr un entendimiento común y obtener su compromiso con el proyecto.
1.2 Elaborar el reporte de actividades registrado de las actividades realizadas, fecha de inicio y fin, responsables por actividad y mediciones requeridas.

Realización de la fase de requerimientos.
2.1 Distribuir tareas a los miembros del equipo de trabajo según el rol, de acuerdo con el plan de desarrollo actual.
2.2 Documentar o modificar la especificación de requerimientos
- Identificar y consultar fuentes de información para obtener nuevos
requerimientos
- Analizar los requerimientos identificados para delimitar y su factibilidad,
considerando las restricciones del ambiente de los negocios del cliente o del
proyecto
- Elaborar o modificar el prototipo de la interfaz con el usuario.
- Generar o actualizar la especificación de los requerimientos 
- Validar la especificación de requerimientos.

Realización de la fase de análisis y diseño.
3.1 Distribuir tareas a los miembros del equipo de trabajo según su rol.
3.2 Documentar o modificar el análisis y diseño
- Analizar la especificación de requerimientos para generar la descripción de
la estructura interna del sistema y su descomposición en subsistema y estos a su
vez en componentes, definiéndolas interfaces entre ellos.
- Describir el detalle de la apariencia y el comportamiento de la interfaz con la
base de la especificación de requerimientos de forma que se pueda prever los
recursos para la implementación.
- Generar o actualizar el análisis y diseño.
3.3 validar el análisis y diseño
Realización de la fase de construcción.
4.1 distribuir tareas a los miembros del equipo de trabajo según el rol, de acuerdo
al plan de desarrollo actual.
4.2 construir o modificar componentes de software.
- Implementar o modificar componentes con la base a la parte detallada del
análisis y diseño.
- Definir y aplicar pruebas unitarias para verificar que el funcionamiento de
cada componente.
Realización de la fase de integración y pruebas.
5.1 realizar integración y pruebas
- Integrar los componentes en subsistemas o en el sistema del software y aplicar pruebas. 


# 1.- Primero accedemos a la página de TestRail, le damos click en prueba TestRail.

![1](https://user-images.githubusercontent.com/61942126/104852624-b0054580-58c1-11eb-9e6c-968761c9ea12.png)

# 2.-Completamos nuestros datos para el registro y seleccionamos la primera opción para una prueba local

![2](https://user-images.githubusercontent.com/61942126/104852630-babfda80-58c1-11eb-994a-2545e2c691a9.png)

# 3.- para completar la creación, le damos clic en donde dice no soy un robot 

![3](https://user-images.githubusercontent.com/61942126/104852633-bd223480-58c1-11eb-9cc2-b453664a4106.png)

# 4.- Una vez confirmamos nuestro correo para poder acceder a nuestra cuenta de testRail.

![4](https://user-images.githubusercontent.com/61942126/104852636-c01d2500-58c1-11eb-8d63-feafc4ae9da8.png)

# 5.- Después ingresamos nuestro nombre para que pueda identificar la persona.

![5](https://user-images.githubusercontent.com/61942126/104852663-dc20c680-58c1-11eb-8dbb-3d80e45d3a14.png)

# 6. -Despues añadimos un caso mas de nombre NombreUsuario el cual se evaluara el dato si cumple con los requisitos de nuestra validacion. Lo rellenamos de la siguiente manera. 

![6](https://user-images.githubusercontent.com/61942126/104852643-c90df680-58c1-11eb-9f31-ae6e58b8d2f5.png)

# 7.- En esta ventana se agrego el login, para ingresar datos de usuario 

![7](https://user-images.githubusercontent.com/61942126/104852675-f22e8700-58c1-11eb-9c30-a7b69ae1c79d.png)

# 8.- En esta ventana nos muestra, cuando se agregó los datos del docente.

![8](https://user-images.githubusercontent.com/61942126/104852679-fce91c00-58c1-11eb-9bf7-3e6d774f96e6.png)

# 9.- Una vez registrado nuestros requisitos funcionales empezaremos a realizar las pruebas de cada uno de los RF para ver que funcionen correctamente y no tengamos detalles de funcionamiento.

![9](https://user-images.githubusercontent.com/61942126/104852683-02defd00-58c2-11eb-902d-c0ba85900ae0.png)


# 10.- asignamos el nombre de la prueba de la ejecución para realizar cada una de ellas.

![10](https://user-images.githubusercontent.com/61942126/104852686-0a9ea180-58c2-11eb-8df2-8299d98d08fb.png)

# 11.- Realizamos la prueba con registro de usuario.

![11](https://user-images.githubusercontent.com/61942126/104852691-0d999200-58c2-11eb-8c14-335ef1eee557.png)

# 12.- Visualizamos los defectos y podemos ver que no tenemos ningún defecto y continuamos con el siguiente.

![12](https://user-images.githubusercontent.com/61942126/104852698-125e4600-58c2-11eb-937c-58359981cc84.png)

# 13.- Verificamos el registro en l BD y podemos notar que iniciar sesión con el administrador no registraba los datos en la tabla del BD.

![13](https://user-images.githubusercontent.com/61942126/104852702-15f1cd00-58c2-11eb-95b7-f189d4e4e1ef.png)

# 14.- Solucionamos error de conexión con la BD.

![14](https://user-images.githubusercontent.com/61942126/104852708-1b4f1780-58c2-11eb-8c1e-e4ecd5dd7605.png)


# 16.- Los resultados de las pruebas.

![16](https://user-images.githubusercontent.com/61942126/104852713-27d37000-58c2-11eb-877c-156fcb125901.png)

# 17.-Realizamos la prueba de validación del usuario profesor y no tuvimos ningún error al registrar e ingresar al sistema.

![17](https://user-images.githubusercontent.com/61942126/104852719-2bff8d80-58c2-11eb-9d01-c68612d58c7a.png)

# 18.- Al cambiar la contraseña del docente, pudimos notar que no se cambia la contraseña y pudimos notar otro bug.

![18](https://user-images.githubusercontent.com/61942126/104852733-420d4e00-58c2-11eb-9326-16478fa6e5b2.png)

# 19.- Actualizamos los repositorios en github para poder solucionar el error en docentes que no cambia la contraseña.

![19](https://user-images.githubusercontent.com/61942126/104852735-46396b80-58c2-11eb-954d-1570c1cb44aa.png)

# 20.- Ahora al cambiar la contraseña del usuario docente si se nos actualiza correctamente.

![20](https://user-images.githubusercontent.com/61942126/104852740-4df91000-58c2-11eb-85ba-24dab4b3a36d.png)

# 21.- Continuamos con las pruebas y nos apareció un error en el RF creación de materia.

![21](https://user-images.githubusercontent.com/61942126/104852745-505b6a00-58c2-11eb-9773-cbe3d54217a8.png)

# 22.- Aquí podemos notar que al crear una materia no se nos crea dentro del sistema.

![22](https://user-images.githubusercontent.com/61942126/104852755-59e4d200-58c2-11eb-9ac3-13d961c340c7.png)

# 23.-Actualizamos los repositorios y solucionamos el error de creación de una materia.

![23](https://user-images.githubusercontent.com/61942126/104852763-6701c100-58c2-11eb-9741-c15c99070b8d.png)

# 24.-Aquí podemos observar que ya se puede registrar una clase y el error ya esta resuelto que no se creaban las clases.

![24](https://user-images.githubusercontent.com/61942126/104852768-6b2dde80-58c2-11eb-9d58-e519bc2f5af7.png)

# 25.-Una vez finalizada las pruebas de los RF nos muestra 100% y en verde esto quiere decir que todo está funcionando correctamente.

![25](https://user-images.githubusercontent.com/61942126/104852770-6ff29280-58c2-11eb-8c6e-df2820569fc8.png)

# 26.-Damos clic en informe para visualizar los datos obtenidos.

![26](https://user-images.githubusercontent.com/61942126/104852775-741eb000-58c2-11eb-8d8a-2fad5e377383.png)

# 27.-Visualizamos el informe que nos muestra.

![27](https://user-images.githubusercontent.com/61942126/104852791-8567bc80-58c2-11eb-8af3-f899ff5587a0.png)

# 28.-Visualizamos los resultados obtenidos del los RF.

![28](https://user-images.githubusercontent.com/61942126/104852795-8a2c7080-58c2-11eb-97b6-ffab8539b12e.png)