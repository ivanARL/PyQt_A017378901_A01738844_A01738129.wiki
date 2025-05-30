
## Descripción:

En esta actividad se desarrolló una aplicación con interfaz gráfica utilizando Python y la biblioteca PyQt5, cuyo objetivo fue permitir al usuario crear un archivo de texto, escribir en él una frase repetida un número determinado de veces y analizar su contenido para contar cuántas vocales y consonantes contiene, la interfaz fue diseñada en Qt Designer e incluyó campos para ingresar el nombre del archivo, el texto a escribir y el número de repeticiones, así como un botón para ejecutar el análisis y campos de salida para mostrar los resultados, el archivo .ui generado se convirtió a código Python mediante el comando pyuic5 interfaz.ui -o interfaz.py, y posteriormente se implementó en el archivo main.py la lógica del programa al hacer clic en el botón “Analizar”, se crea el archivo con el texto indicado, se analiza su contenido y se muestran automáticamente las cantidades de vocales y consonantes, para esto la aplicación fue ejecutada desde la terminal de una Raspberry Pi mediante el comando python main.py, verificando su correcto funcionamiento y cumplimiento de los objetivos planteados.

![act1](https://github.com/user-attachments/assets/6c6a0c35-90a6-463e-960d-5228b226986d)

## Herramientas utilizadas:

* Raspberry Pi
* PyQt5
* Qt Designer
* * Editor de código (VS Code)

## Metodología:

**Para llevar a cabo la práctica, se desarrolló una interfaz gráfica básica utilizando PyQt5 para ser ejecutada en una Raspberry Pi, el procedimiento seguido fue el siguiente:**

Diseño de la interfaz gráfica: Se utilizó Qt Designer para crear visualmente una interfaz gráfica compuesta por campos de texto para ingresar el nombre del archivo, el contenido a escribir y el número de repeticiones; un botón denominado "Analizar"; y dos campos adicionales para mostrar los resultados del conteo de vocales y consonantes.

Generación del archivo de interfaz: Con el comando pyuic5 interfaz.ui -o interfaz.py, se generó automáticamente un archivo Python a partir del archivo .ui creado en Qt Designer. Este archivo define la estructura visual de la interfaz y se integró como módulo en el código principal.

Desarrollo de la lógica funcional: Se programó una clase principal llamada VentanaPrincipal, que hereda de QWidget, donde se instancia la interfaz gráfica a través de la clase Ui_MainWindow y se define la funcionalidad del botón "Analizar". Al hacer clic, el programa valida que los campos estén correctamente llenos, crea un archivo de texto con el nombre indicado y escribe en él la frase ingresada el número de veces especificado.

Procesamiento del archivo: Una vez creado el archivo, el programa lo abre, lee su contenido línea por línea y realiza un análisis caracter por caracter para contar la cantidad total de vocales y consonantes presentes. Los resultados se presentan automáticamente en los campos correspondientes de la interfaz gráfica.

Ejecución en entorno real: El programa fue ejecutado desde la terminal de la Raspberry Pi mediante el comando python main.py, permitiendo verificar su funcionamiento completo en un entorno real con interacción directa por parte del usuario.

**Por otro lado, nuestras condiciones de operación, fueron:**

Compatibilidad del entorno: El programa fue ejecutado en una Raspberry Pi con sistema operativo compatible con Python 3 y PyQt5, asegurando una correcta integración entre el entorno gráfico y el hardware.

Requisitos de entrada del usuario: Todos los campos de texto deben estar completos antes de presionar el botón "Analizar", y el número de repeticiones debe ser un valor numérico entero positivo para evitar errores en la creación del archivo, en caso de errores de entrada o escritura, el programa muestra mensajes de advertencia o error utilizando QMessageBox.

## Análisis del código:

**interfaz.py**

```python
from PyQt5.QtWidgets import QApplication, QWidget, QMessageBox
from interfaz import Ui_MainWindow
import sys

class VentanaPrincipal(QWidget):

```
Se importan los módulos necesarios y la clase Ui_MainWindow desde el archivo interfaz.py, luego se define la clase principal VentanaPrincipal, que será la ventana que aparece al ejecutar el programa.

***

```python
def __init__(self):
    super().__init__()
    self.ui = Ui_MainWindow()
    self.ui.setupUi(self)
    self.ui.pushButton.clicked.connect(self.analizar_texto)

```
Este es el constructor de la ventana principal, aquí se carga la interfaz, se dibujan los elementos y se conecta el botón "Analizar" a la función analizar_texto, que ejecutará toda la lógica.

***

```python
nombre_archivo = self.ui.lineEdit.text().strip()
texto = self.ui.lineEdit_2.text().strip()
repeticiones_str = self.ui.lineEdit_3.text().strip()

if not nombre_archivo or not texto or not repeticiones_str.isdigit():
    QMessageBox.warning(self, "Error", "Por favor llena todos los campos correctamente.")
    return

```
Se recuperan los datos ingresados por el usuario y luego se verifica que los campos no estén vacíos y que el número de repeticiones sea un número válido.

***

```python
nombre_archivo = self.ui.lineEdit.text().strip()
texto = self.ui.lineEdit_2.text().strip()
repeticiones_str = self.ui.lineEdit_3.text().strip()

if not nombre_archivo or not texto or not repeticiones_str.isdigit():
    QMessageBox.warning(self, "Error", "Por favor llena todos los campos correctamente.")
    return

```
Se recuperan los datos ingresados por el usuario y luego se verifica que los campos no estén vacíos y que el número de repeticiones sea un número válido.

***

```python
with open(nombre_archivo, 'w', encoding='utf-8') as archivo:
    for _ in range(int(repeticiones_str)):
        archivo.write(texto + '\n')


```
Se crea el archivo de texto con el nombre ingresado, y se escribe la frase el número de veces indicado.

***

```python
vocales = 'aeiouAEIOU'
contador_vocales = 0
contador_consonantes = 0

with open(nombre_archivo, 'r', encoding='utf-8') as archivo:
    for linea in archivo:
        for caracter in linea:
            if caracter.isalpha():
                if caracter in vocales:
                    contador_vocales += 1
                else:
                    contador_consonantes += 1



```
Se abre nuevamente el archivo y se cuentan cuántas vocales y consonantes hay, se usa isalpha() para asegurarse de contar solo letras.

***

```python
self.ui.lineEdit_4.setText(str(contador_vocales))
self.ui.lineEdit_5.setText(str(contador_consonantes))

```
Se colocan los resultados del conteo directamente en los campos de la interfaz para mostrarlos al usuario.

***

```python
if __name__ == "__main__":
    app = QApplication(sys.argv)
    ventana = VentanaPrincipal()
    ventana.show()
    sys.exit(app.exec_())


```
Este bloque se encarga de iniciar el programa, crea una instancia de la aplicación Qt, muestra la ventana y mantiene el programa corriendo hasta que se cierre.

***

**main.py**

```python
from PyQt5.QtWidgets import QApplication, QWidget, QMessageBox
from interfaz import Ui_MainWindow
import sys

```
Importa los elementos necesarios para crear una aplicación gráfica (QApplication, QWidget, QMessageBox), el diseño de la interfaz generado desde Qt Designer (Ui_MainWindow) y sys para ejecutar el programa desde la terminal.

***

```python
class VentanaPrincipal(QWidget):
    def __init__(self):
        super().__init__()
        self.ui = Ui_MainWindow()
        self.ui.setupUi(self)
        self.ui.pushButton.clicked.connect(self.analizar_texto)


```
Define la clase que contiene toda la lógica del programa.

* Ui_MainWindow() carga la interfaz gráfica.

* setupUi(self) dibuja los elementos en la ventana.

* Se conecta el botón "Analizar" a la función analizar_texto, que se ejecutará cuando se presione.

***

```python
def analizar_texto(self):
    nombre_archivo = self.ui.lineEdit.text().strip()
    texto = self.ui.lineEdit_2.text().strip()
    repeticiones_str = self.ui.lineEdit_3.text().strip()

    if not nombre_archivo or not texto or not repeticiones_str.isdigit():
        QMessageBox.warning(self, "Error", "Por favor llena todos los campos correctamente.")
        return

    repeticiones = int(repeticiones_str)

```
Recoge los valores introducidos por el usuario en los campos:

* lineEdit → nombre del archivo.

* lineEdit_2 → texto a escribir.

* lineEdit_3 → número de repeticiones.

Valida que:

* No estén vacíos.

* El número de repeticiones sea un entero positivo.

* Si algo está mal, muestra un mensaje de advertencia.

***

```python
try:
    with open(nombre_archivo, 'w', encoding='utf-8') as archivo:
        for _ in range(repeticiones):
            archivo.write(texto + '\n')
except Exception as e:
    QMessageBox.critical(self, "Error al escribir archivo", str(e))
    return


```
Crea un archivo con el nombre ingresado y escribe la frase la cantidad de veces indicada y si ocurre un error muestra un mensaje de error crítico.

***

```python
vocales = 'aeiouAEIOU'
contador_vocales = 0
contador_consonantes = 0

try:
    with open(nombre_archivo, 'r', encoding='utf-8') as archivo:
        for linea in archivo:
            for caracter in linea:
                if caracter.isalpha():
                    if caracter in vocales:
                        contador_vocales += 1
                    else:
                        contador_consonantes += 1
except Exception as e:
    QMessageBox.critical(self, "Error al leer archivo", str(e))
    return

```
Lee el archivo recién creado y cuenta:

* Vocales (usando el string 'aeiouAEIOU').

* Consonantes (cualquier letra no vocal).

Se asegura de contar solo caracteres alfabéticos con .isalpha().

***

```python
self.ui.lineEdit_4.setText(str(contador_vocales))
self.ui.lineEdit_5.setText(str(contador_consonantes))

```
Muestra el número de vocales y consonantes en los campos de la interfaz gráfica, lineEdit_4 → muestra el total de vocales y lineEdit_5 → muestra el total de consonantes.

***
```python
if __name__ == "__main__":
    app = QApplication(sys.argv)
    ventana = VentanaPrincipal()
    ventana.show()
    sys.exit(app.exec_())


```
Lanza la aplicación gráfica:

* Crea una instancia de la aplicación (QApplication).

* Muestra la ventana (ventana.show()).

* Inicia el bucle principal de eventos (app.exec_()), que mantiene la interfaz funcionando hasta que el usuario la cierre.


***
## Resultados:

Resultado esperado:

Al ejecutar el programa con el comando python main.py en la Raspberry Pi, se espera que se despliegue una ventana gráfica compuesta por campos de texto para ingresar el nombre del archivo, el contenido a escribir y el número de repeticiones, además de un botón "Analizar" y dos campos adicionales para mostrar resultados y una vez completados los campos y presionado el botón, el sistema debe crear un archivo con el contenido indicado, escribirlo las veces solicitadas, leer dicho archivo y contar la cantidad de vocales y consonantes, mostrando estos valores en la misma interfaz, este comportamiento confirmaría que la interfaz fue correctamente generada con PyQt5, que los archivos se crean y procesan adecuadamente y que el entorno de ejecución en la Raspberry Pi es funcional.

Resultado obtenido:

Durante la ejecución del programa, la interfaz gráfica se desplegó correctamente en la Raspberry Pi, al ingresar los datos solicitados (nombre de archivo, texto y número de repeticiones) y presionar el botón "Analizar", el archivo lo generado con éxito y el conteo de vocales y consonantes se realizó adecuadamente, mostrando los resultados en los campos esperados.

Errores detectados y calibración:

Durante el desarrollo, uno de los primeros inconvenientes fue la instalación de las librerías necesarias, especialmente PyQt5, ya que en la Raspberry Pi no fue posible instalarla directamente con pip debido a problemas de compatibilidad. Para resolverlo, se utilizó el gestor de paquetes apt con el comando sudo apt install python3-pyqt5, lo que permitió instalar una versión compatible del entorno gráfico.

[Link de video prueba:](https://youtu.be/BM_33e4D-qQ)

## Conclusión:

La implementación de este proyecto permitió poner en práctica el diseño y desarrollo de una interfaz gráfica en PyQt5, ejecutada exitosamente en una Raspberry Pi, se demostró la integración de componentes visuales diseñados con Qt Designer con lógica funcional en Python, permitiendo la interacción del usuario con el sistema a través de una interfaz intuitiva, además se pudo crear un archivo de texto con información ingresada por el usuario, realizar un análisis de su contenido y mostrar los resultados directamente en la misma interfaz.



