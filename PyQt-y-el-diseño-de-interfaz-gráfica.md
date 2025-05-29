
## Descripción:

En esta actividad se desarrolló una aplicación con interfaz gráfica utilizando Python y la biblioteca PyQt5, cuyo objetivo fue permitir al usuario crear un archivo de texto, escribir en él una frase repetida un número determinado de veces y analizar su contenido para contar cuántas vocales y consonantes contiene, la interfaz fue diseñada en Qt Designer e incluyó campos para ingresar el nombre del archivo, el texto a escribir y el número de repeticiones, así como un botón para ejecutar el análisis y campos de salida para mostrar los resultados, el archivo .ui generado se convirtió a código Python mediante el comando pyuic5 interfaz.ui -o interfaz.py, y posteriormente se implementó en el archivo main.py la lógica del programa al hacer clic en el botón “Analizar”, se crea el archivo con el texto indicado, se analiza su contenido y se muestran automáticamente las cantidades de vocales y consonantes, para esto la aplicación fue ejecutada desde la terminal de una Raspberry Pi mediante el comando python main.py, verificando su correcto funcionamiento y cumplimiento de los objetivos planteados.

## Herramientas utilizadas:

* Raspberry Pi
* PyQt5
* Qt Designer

## Metodología:

**Para llevar a cabo la práctica, se desarrolló una interfaz gráfica básica utilizando PyQt5 para ser ejecutada en una Raspberry Pi, el procedimiento seguido fue el siguiente:**

Diseño de la interfaz gráfica: Se utilizó Qt Designer para crear visualmente una interfaz gráfica compuesta por campos de texto para ingresar el nombre del archivo, el contenido a escribir y el número de repeticiones; un botón denominado "Analizar"; y dos campos adicionales para mostrar los resultados del conteo de vocales y consonantes.

Generación del archivo de interfaz: Con el comando pyuic5, se generó automáticamente un archivo Python a partir del archivo .ui creado en Qt Designer, este archivo define la estructura visual de la interfaz y se integró como módulo en el código principal.

Desarrollo de la lógica funcional: Se programó una clase principal que hereda de QWidget, donde se instancia la interfaz gráfica y se define la funcionalidad del botón "Analizar", al hacer clic, el programa valida que los campos estén correctamente llenos, crea un archivo de texto con el nombre indicado y escribe en él la frase ingresada el número de veces especificado.

Procesamiento del archivo: Una vez creado el archivo, el programa lo abre, lee su contenido y realiza un análisis para contar la cantidad total de vocales y consonantes presentes, los resultados se presentan automáticamente en los campos correspondientes de la interfaz.

Ejecución en entorno real: El programa fue ejecutado desde la terminal de la Raspberry Pi mediante el comando python main.py, permitiendo verificar su funcionamiento completo en un entorno real con interacción directa por parte del usuario.




