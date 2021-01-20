
Realización de la fase de inicio:

1.1	Revisar con los miembros del equipo de trabajo el plan de desarrollo actual para lograr un entendimiento común y obtener su compromiso con el proyecto.

1.2	Elaborar el reporte de actividades registrado de las actividades realizadas, fecha de inicio y fin, responsables por actividad y mediciones requeridas.

Realización de la fase de requerimientos

2.1	Distribuir tareas a los miembros del equipo de trabajo según el rol, de acuerdo con el plan de desarrollo actual.
2.2	Documentar o modificar la especificación de requerimientos
-	Identificar y consultar fuentes de información para obtener nuevos requerimientos
-	Analizar los requerimientos identificados para delimitar y su factibilidad, considerando las restricciones del ambiente de los negocios del cliente o del proyecto
-	Elaborar o modificar el prototipo de la interfaz con el usuario.
-	Generar o actualizar la especificación de los requerimientos
 
-	Validar la especificación de requerimientos.


Realización de la fase de análisis y diseño.

3.1	Distribuir tareas a los miembros del equipo de trabajo según su rol.
3.2	Documentar o modificar el análisis y diseño
-	Analizar la especificación de requerimientos para generar la descripción de la estructura interna del sistema y su descomposición en subsistema y estos a su vez en componentes, definiéndolas interfaces entre ellos.
-	Describir el detalle de la apariencia y el comportamiento de la interfaz con la base de la especificación de requerimientos de forma que se pueda prever los recursos para la implementación.
-	Generar o actualizar el análisis y diseño.
3.3	validar el análisis y diseño

Realización de la fase de construcción.
4.1	distribuir tareas a los miembros del equipo de trabajo según el rol, de acuerdo al plan de desarrollo actual.
4.2	construir o modificar componentes de software.
-	Implementar o modificar componentes con la base a la parte detallada del análisis y diseño.
-	Definir y aplicar pruebas unitarias para verificar que el funcionamiento de cada componente.
Realización de la fase de integración y pruebas.
5.1 realizar integración y pruebas
-	Integrar los componentes en subsistemas o en el sistema del software y aplicar pruebas.



3.	COMPLEJIDAD CICLOMATICA

Es una medida, que permite medir la complejidad del código. Es inversamente proporcional a la facilidad de mantener el código.
Por complejidad ciclomatica, entendemos el valor obtenido tras el recuento del número de caminos lógicos individuales que un programa debe evaluar hasta obtener un resultado o, dicho de otro modo, es el cálculo metódico de la complejidad lógica de un programa. Este sistema, con una gran aceptación entre la comunidad, tiene la característica de que fue diseñado para aplicarse con independencia de los lenguajes de programación aplicados. Esto, significa que es aplicable a cualquier otro entorno.
 
Los números colocados en los comentarios, representan las instrucciones, nodos o sentencias a cumplir por el programa. La presencia de dos condicionales
 
determinan que existen 3 caminos posibles para completar la secuencia que cubre desde el nodo 1 al 6:

Camino 1: ambos condicionales se cumplen; se ejecutan las sentencias 1,2, 3, y 5
Camino 2: se cumple el primer condicional pero no el segundo; se ejecutan las sentencias 1, 2 y 5
Camino 3: no se cumplen ninguno de los condicionales; se ejecuta únicamente la sentencia 1
Este fragmento tendría un valor de 3, lo que indica que estamos ante un programa simple con un índice de riesgo bajo.


Para calcular el valor tenemos que:
a) Restar las aristas menos los nodos + 2 Entonces
Numero de Aristas= 7 Numero de Nodos=6 Tenemos que:
Aristas – Nodos + 2 =Valor 7 – 6 + 2 = 3
Comprobamos que el valor es correcto.


¿Cómo sabemos el índice de riesgo de nuestro código?
Bueno el rango de complejidad sistemática está determinado por ciertos valores en donde:
Complejidad ciclomatica
1-10 es de bajo riesgo o simple
11-20 riesgo medio o algo complejo 21-50 riesgo alto o
