# Proyecto Ágape

## Contexto

Cada quien tiene un grupo de amigos al que le gustaría cuidar mejor de lo que lo cuida. Se olvidan cumpleaños, se regala dos veces lo mismo, se organiza una carne asada sin acordarse de que uno del grupo es alérgico al camarón y otro no come picante. No es falta de cariño, es falta de un lugar donde esté anotado.

La Organización Mundial de la Salud señala que la soledad afecta a 1 de cada 6 personas en el mundo (World Health Organization, 2025a) y que entre el 17 % y el 21 % de las personas de 13 a 29 años dice sentirla (World Health Organization, 2025b). En México, entre la población de 18 años y más, el 7.1 % se sintió sola la mayor parte o todo el tiempo en el último mes, el 35.4 % pocas o algunas veces y el 8.4 % no convivió con familiares ni amistades en ese periodo (Instituto Nacional de Estadística y Geografía [INEGI], 2026). El esfuerzo cuenta: un estudio de 18 meses con personas en un cambio importante de vida encontró que invertir más en las amistades frenaba su deterioro (Roberts y Dunbar, 2015). Además, solemos subestimar cuánto aprecian los demás que los busquemos (Liu et al., 2023).

Ágape es una agenda personal de amistades que atiende una parte concreta de ese problema. Guarda el cumpleaños, los gustos, las alergias, los regalos entregados, la meta y la última interacción de cada amigo. Con esos datos avisa con quién llevas más de 15 días sin hablar (un límite elegido para este proyecto) y muestra el calendario del mes con sus cumpleaños.

## Instrucciones

Descargar la carpeta del proyecto, abrir una terminal dentro de ella y ejecutar:

```
python3 programa_principal.py
```

En algunas computadoras el comando es `python`. El programa pide la fecha de hoy y después muestra el menú:

| Opción | Qué hace |
|---|---|
| 1. Resumen de conexiones | Indica con quién llevas más de 15 días sin hablar |
| 2. Ver calendario de cumpleaños | Muestra el mes actual y sus cumpleaños |
| 3. Agregar nuevo amigo | Pide sus datos y los guarda |
| 4. Actualizar información del amigo | Agrega un gusto o un regalo, o cambia su meta |
| 5. Registrar conversación o saludo | Marca hoy como última interacción |
| 6. Ver expediente del amigo | Muestra gustos, alergias, regalos y meta |
| 7. Salir | Cierra el programa |

En las opciones 4, 5 y 6 se escribe el nombre completo del amigo; no importan las mayúsculas, pero los acentos sí. El archivo `amigos.txt` incluye 8 amigos ficticios de prueba. Solo se usan bibliotecas propias y de la biblioteca estándar de Python.

## Estructura del proyecto

| Archivo | Contenido |
|---|---|
| `programa_principal.py` | Programa principal: fecha, menú y guardado de cambios |
| `constantes.py` | Constantes compartidas |
| `entradas.py` | Pide datos al usuario y los valida |
| `fechas.py` | Cálculos con fechas y nombres de los meses |
| `mensajes.py` | Arma los textos que se muestran |
| `lista_amigos.py` | Busca y actualiza amigos en la lista |
| `matrices.py` | Crea y muestra la matriz del calendario |
| `pantalla.py` | Imprime el menú y el expediente |
| `opciones.py` | Funciones de las opciones 1 a 6 del menú |
| `archivos.py` | Carga y guarda `amigos.txt` |
| `amigos.txt` | Datos de los amigos |

## Herramientas que usé y no vi en clase

| Herramienta | Archivo | Qué hace | Para qué la usé |
|---|---|---|---|
| `import calendar` y `calendar.monthrange(anio, mes)` | `matrices.py` | Devuelve el día de la semana en que empieza el mes (0 es lunes) y cuántos días tiene | Armar el calendario |
| `.rjust(2)` | `matrices.py` | Alinea un texto a la derecha, rellenando con espacios hasta medir 2 | Que las columnas del calendario queden parejas |
| `.strip()` | `matrices.py` | Quita los espacios al inicio y al final de un texto | Saber si un renglón del calendario está vacío |
| `.rstrip()` | `matrices.py` | Quita los espacios solo al final | Imprimir cada renglón sin espacios sobrantes |
| `.isdecimal()` | `entradas.py` | Devuelve `True` si el texto no está vacío y todos sus caracteres son dígitos | Revisar el dato antes de usar `int()` |
| `encoding="utf-8"` | `archivos.py` | Indica la codificación con la que se escribe y lee el archivo | Guardar bien los acentos y la ñ |
| Dos textos seguidos sin `+` | `opciones.py` | Python une en uno solo dos textos escritos uno después del otro entre comillas | Partir un mensaje largo en dos líneas |
| `.read()` | `archivos.py` | Lee todo el archivo como un solo texto | Cargar los datos guardados |
| `.split("\n")` | `archivos.py` | Separa un texto en una lista, cortando en cada salto de línea | Obtener una línea por cada campo |
| `//` | `archivos.py` | División entera: descarta los decimales cuando los números son positivos | Contar cuántos amigos completos hay en el archivo |

## Referencias

Instituto Nacional de Estadística y Geografía. (2026, 14 de julio). *Encuesta Nacional de Bienestar Autorreportado (ENBIARE) 2025* [Comunicado de prensa 38/26]. https://inegi.org.mx/contenidos/saladeprensa/boletines/2026/enbiare/ENBIARE2025_CP.pdf

Liu, P. J., Rim, S., Min, L., & Min, K. E. (2023). The surprise of reaching out: Appreciated more than we think. *Journal of Personality and Social Psychology, 124*(4), 754-771. https://doi.org/10.1037/pspi0000402

Roberts, S. G. B., & Dunbar, R. I. M. (2015). Managing relationship decay: Network, gender, and contextual effects. *Human Nature, 26*(4), 426-450. https://doi.org/10.1007/s12110-015-9242-7

World Health Organization. (2025a). *From loneliness to social connection: Charting a path to healthier societies*. https://www.who.int/publications/i/item/978240112360

World Health Organization. (2025b, 30 de junio). *Social connection linked to improved health and reduced risk of early death* [Comunicado de prensa]. https://who.int/news/item/30-06-2025-social-connection-linked-to-improved-heath-and-reduced-risk-of-early-death
