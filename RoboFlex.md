# Brazo Robótico

<img src="https://cdn.thingiverse.com/renders/33/72/7c/da/ba/70b639100d28083dffa3de198c7714a1_display_large.JPG" width="300">
<img src="https://cdn.thingiverse.com/renders/30/25/57/c7/94/55d0a9598215d0b61d296acb0aa32dd2_display_large.jpg" width="200">
<img src="https://cdn.thingiverse.com/renders/40/76/e4/e1/31/81b65afcc5694298a5e610125f306c5a_display_large.JPG" width="300">

## Descripción General
Este proyecto consiste en un **brazo robótico** que puede moverse mediante botones físicos y, como mejora,
también puede ser controlado a través de **Bluetooth** mediante una app creada en **MIT App Inventor**.

El sistema está basado en **ESP32 y Arduino**, donde el **ESP32 recibe comandos de la app y envía instrucciones al Arduino**, 
que mueve los **cinco servomotores** del brazo. Además, el proyecto integra una **caja musical**, la cual genera sonidos con un **buzzer**,
y un **LED RGB**, que cambia de color según combinaciones binarias.

<img src="https://cdn.thingiverse.com/renders/ac/74/d3/76/50/7cde7099b2ca738cb13a06063afac9ae_display_large.JPG" width="200">

## Características Clave
**-Control manual:** Se utilizan botones físicos conectados al Arduino para mover cada dedo del brazo robótico.  
**-Control Bluetooth:** Una aplicación móvil permite controlar los movimientos del brazo desde un teléfono.  
**-Caja musical:** Un **zumbador** genera sonidos basados en combinaciones binarias.  
**-LED RGB:** Ilumina con diferentes colores dependiendo de las combinaciones binarias activadas.  
**-Alimentación:** Se usan **baterías LiPo** para suministrar energía a los Arduinos y a las placas diseñadas.  

## Componentes Necesarios
### **Hardware** 
- **ESP32-WROOM**

<img src="https://www.az-delivery.de/cdn/shop/files/esp32-nodemcu-module-wlan-wifi-dev-kit-c-development-board-mit-cp2102-und-usb-c-anschluss-esp-32-esp32-wroom-32-kompatibel-mit-arduino-830819.jpg?v=1732745705&width=1200" width="150">

- **Arduino UNO o Mega** 

<img src="https://www.tibot.es/2196-large_default/arduino-uno-rev3.jpg" width="150">

- **5 Servomotores** (uno por dedo)

<img src="https://s.alicdn.com/@sc04/kf/H78f242eb20b64c9b93829d5dad82812en.jpg_720x720q50.jpg" width="150">

- **Botones Switches**

<img src="https://m.media-amazon.com/images/I/51mwo8LoItL._AC_SX679_.jpg" width="150">

- **Buzzer** (zumbador)

<img src="https://media.rs-online.com/F5168252-01.jpg" width="150">

- **LED RGB**

<img src="https://www.turibot.es/images/thumbs/0005105_diodo-led-rgb-5mm-10uds_600.jpeg" width="150">

- **Baterías LiPo** y reguladores de voltaje

<img src="https://m.media-amazon.com/images/I/61U0WZGtHtL.jpg" width="150">

- **Brazo Robótico 3D** [**LINK**](https://www.thingiverse.com/thing:2269115#google_vignette)

<img src="https://cdn.thingiverse.com/renders/33/72/7c/da/ba/70b639100d28083dffa3de198c7714a1_display_large.JPG" width="150">

### **Software**
- **Arduino IDE** (para programar el ESP32 y Arduino)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/87/Arduino_Logo.svg/1200px-Arduino_Logo.svg.png" width="100">

- **MIT App Inventor** (para la app móvil)

<img src="https://community.appinventor.mit.edu/uploads/default/51de1aad4bfd4519201315eee03607910eb0772c" width="100">

- Bibliotecas necesarias:
  - `ServoESP32`
  - `BluetoothSerial`
  - `Servo` (para Arduino)

## Funcionamiento del Sistema
### **🔹Modo Manual (Botones)**
Los botones están conectados al **Arduino**, y cada uno controla un dedo del brazo.  
Cuando un botón es presionado, el servo correspondiente **mueve el dedo a una posición predefinida**, y al volverlo a presionar, el dedo regresa a su posición original.

#### **Cómo Funciona**
1. **Cada botón está configurado con una resistencia pull-up**, lo que significa que cuando no está presionado, el estado es **HIGH (1)** y cuando se presiona, el estado cambia a **LOW (0)**.
2. En el código, se verifica el estado del botón en cada iteración del `loop()`. Si el botón cambia de **LOW a HIGH**, el programa cambia el estado del servo correspondiente.
3. **Cuando se presiona un botón, el dedo se cierra**, moviendo el servo a un ángulo predefinido (por ejemplo, **20°**).
4. **Cuando se vuelve a pulsar el botón, el dedo regresa a su posición original** (por ejemplo, **180°**).

#### **Explicación de código**
- Se definen los **pines de los servos y botones**.
- Se crea un objeto **Servo** para cada dedo.
- Se crean 2 variable para cada servo **valores de movimiento mínimos y máximos de los servos**.
- Se inicializan los servos en la posición abierta.
- En el `loop()`, se verifica el estado de cada botón y **si hubo un cambio de estado, se mueve el servo al ángulo correspondiente**.
- Se usa la función `digitalRead()` para leer el estado de los botones y `servo.write()` para mover los motores.

### **🔹Modo Bluetooth (ESP32)**
Desde la app en el móvil, el usuario selecciona un movimiento y el ESP32 **envía los datos al Arduino**, que ajusta la posición de los servos según los valores recibidos.

#### **Cómo Funciona**
1. El **ESP32** actúa como intermediario entre la **App Inventor** y el **Arduino**.
2. La **App Inventor** envía datos al ESP32 a través de Bluetooth en formato de texto.
3. El ESP32 recibe los datos y los interpreta. Cada mensaje contiene información sobre la posición de los dedos.
4. Luego, el ESP32 **convierte estos valores** a **grados** y los envía al Arduino por comunicación serial mediante los pines Rx y Tx.
5. El Arduino procesa los valores y ajusta la posición de los **servomotores** según los comandos recibidos.

#### **Explicación de código ESP32 **
- **Recibe comandos** de la aplicación móvil a través de Bluetooth.
- **Convierte valores** de los sliders de la app (0-255) a grados (0-180).
- **Envía los valores** en un mensaje estructurado al Arduino para el control de los servos.

#### **Explicación de código ARDUINO**
- **Lee los datos seriales** enviados por el ESP32.
- **Procesa los valores** y extrae los grados de cada dedo.
- **Mueve los servomotores** a la posición indicada por la app.

Este método permite un control fluido y preciso del brazo robótico desde cualquier dispositivo móvil con Bluetooth.

### **🔹MIT App Inventor**
MIT App Inventor se ha utilizado para crear una aplicación que **se conecta por Bluetooth con el ESP32** y envía comandos que permiten controlar los servomotores del brazo robótico.

##### **Bloques de Conexión Bluetooth**
Estos bloques gestionan la **búsqueda, selección y conexión** con el ESP32.

- **Bloque "DISPOSITIVOS → AntesDeSeleccionar"**: Muestra una lista de **dispositivos Bluetooth disponibles**.
- **Bloque "CONECTAR → Clic"**: Conecta al ESP32 cuando el usuario selecciona un dispositivo.
- **Bloque "Screen1 → Iniciar"**: Inicializa la interfaz y estados de conexión al abrir la app.

##### **Bloques de Control de los Servos**
Estos bloques manejan los **sliders de la aplicación**, permitiendo al usuario ajustar la posición de los dedos del brazo robótico.

- **Bloque "ÍNDICE → PosiciónCambiada"**: 
  - Convierte el valor del slider a decimal.
  - Envía el dato por Bluetooth en formato `INDICE:valor`.
- **Bloque "MENIQUE → PosiciónCambiada"**: Similar al anterior, pero para el dedo **meñique** (`MENIQUE:valor`).
- **Bloque "CORAZÓN → PosiciónCambiada"**: Controla el dedo **corazón**, enviando `CORAZON:valor`.
- **Bloque "ANULAR → PosiciónCambiada"**: Maneja el **anular**, enviando `ANULAR:valor`.

##### **Comunicación Bluetooth con ESP32**
1. **El usuario se conecta al ESP32** desde la app seleccionando el dispositivo Bluetooth.
2. **Mueve los sliders** en la interfaz para controlar los dedos.
3. **Cada ajuste de un slider genera un mensaje** como `INDICE:100`.
4. **El ESP32 recibe este mensaje**, extrae el valor y lo reenvía al Arduino.
5. **El Arduino ajusta los servomotores** en base a los valores recibidos.

# **Caja Musical**
Se han programado combinaciones binarias para generar **sonidos diferentes con el buzzer**.  
Cada combinación activa una frecuencia distinta.

### **🔹LED RGB Sincronizado**
El LED RGB **cambia de color** en función de las combinaciones binarias activadas, creando una experiencia visual interactiva.

## Instalación y Configuración
### **🛠 Configurar Arduino y ESP32**
- Descargar **Arduino IDE** e instalar las bibliotecas necesarias.
- Cargar los códigos en el ESP32 y en el Arduino.
- Conectar los componentes correctamente según el esquema de conexiones.

### **📲 Configurar la Aplicación Móvil**
- Importar el archivo **.aia** en **MIT App Inventor**.
- Compilar la app y cargarla en un móvil Android.
- Conectar la app al ESP32 por **Bluetooth**.

### **🔌 Alimentación y Prueba**
- Conectar las **baterías LiPo** a los Arduinos y servos.
- Encender el sistema y probar el **modo manual y Bluetooth**.
- Verificar la caja musical y el cambio de colores en el LED RGB.