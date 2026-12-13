**Juego de Piedra, Papel o Tijera**

**Proyecto Integrador: El impacto de las nuevas tecnologías en la sociedad: desarrollo y proyección de soluciones informáticas**
Asignatura: Lógica de Programación 1-SOF-1A — Universidad Internacional del Ecuador (UIDE)

**Integrantes**
Joel Isaías Auad Sánchez

**Fecha**
12 de diciembre de 2026

**Objetivo del sistema**

Automatizar el juego de Piedra, Papel o Tijera para dos jugadores en consola. El programa valida las jugadas, decide quién gana cada ronda y lleva el marcador, de modo que el resultado sea justo y no dependa de un árbitro humano.

**Descripción de funcionalidades**

  *Menú de opciones*: cada jugador elige 1 (Piedra), 2 (Papel) o 3 (Tijera).

  *Validación de entradas*: si un jugador ingresa un número fuera del rango 1 a 3, se muestra un mensaje de error y se le vuelve a pedir su opción (bucle while).

  *Determinación del ganador*: se compara la jugada de ambos con condicionales (if / else) y se informa si hay empate o qué usuario ganó.

  *Marcador*: se acumulan los puntos de cada usuario y se muestran al terminar cada ronda.

  *Juego repetido*: al final de cada ronda se pregunta si desean jugar otra (1 = Sí, 2 = No).

  *Marcador final*: al terminar, se muestra el puntaje total de ambos usuarios.

**Entorno de desarrollo**

  *Sistema operativo*: Windows 11

  *Editor*: Visual Studio Code

  *Herramientas*: Raptor (diagrama de flujo), Git y GitHub (control de versiones)


**Cómo abordé la solución**

  *Análisis del problema*: identifiqué las entradas, el procesoy las salidas.

  *Diseño*: dibujé el diagrama de flujo en Raptor antes de programar, con un ciclo principal de rondas, ciclos de validación y las decisiones para el empate y el ganador.
  
  *Implementación*: pasé el diagrama a Python bloque por bloque, de modo que el código sigue el mismo orden que el diagrama.

  *Pruebas*: probé casos de empate, victoria de cada usuario, opciones fuera de rango, letras y datos vacíos, y varias rondas seguidas con distintos marcadores.

  *Control de versiones*: fui subiendo los cambios a este repositorio de GitHub.

**Dificultades encontradas**

  Ciclos en Raptor: al principio no entendía cómo funciona el bloque Loop (la rama "Yes" sale del ciclo y la "No" regresa), y lo resolví probando con la opción Run.

  Mensajes en Raptor: los textos deben ir entre comillas, y hay que activar el salto de línea en cada Output para que no se junten.

  Código distinto al diagrama: mi primera versión usaba continue y tenía validaciones que no estaban en el diagrama. Rehice el código para que coincidiera con el     diagrama.

  Control de errores: en la primera versión, escribir una letra detenía el programa con ValueError. Lo resolví agregando try / except en cada entrada.
  
  Repositorios: tuve que corregir el enlace porque había creado dos repositorios.

Validaciones

**Sí controla**:

  Que cada jugador ingrese un número entre 1 y 3; si no, muestra un mensaje y vuelve a preguntar solo a ese jugador.

  Que no se ingresen letras ni datos vacíos: se controla con try / except ValueError, que muestra un mensaje y repite la pregunta en lugar de detener el programa.

  Que la respuesta a "¿Jugar otra ronda?" sea solo 1 (Sí) o 2 (No).

  Que haya empate, victoria del usuario 1 o victoria del usuario 2.

**Limitaciones y mejoras futuras**:

  El programa es solo para dos jugadores humanos; se podría agregar un modo contra la computadora.

  El código está en un solo archivo; se podría organizar en funciones.

  No se guarda el historial de partidas; se podría guardar en un archivo.

**Estructuras lógicas aplicadas**

  Repetitivas: ciclo principal de rondas (while seguir != 2) y ciclos de validación para cada jugador.

  Condicionales: comparación de jugadas, empate y victoria.

  Control de errores: try / except ValueError para entradas que no son números.
