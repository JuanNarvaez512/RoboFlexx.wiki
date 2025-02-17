# RoboFlex ##(Brazo Robótico Controlado por Botones y Bluetooth con ESP32 y Arduino)

<img src="https://cdn.thingiverse.com/renders/33/72/7c/da/ba/70b639100d28083dffa3de198c7714a1_display_large.JPG" width="300">
<img src="https://cdn.thingiverse.com/renders/30/25/57/c7/94/55d0a9598215d0b61d296acb0aa32dd2_display_large.jpg" width="200">
<img src="https://cdn.thingiverse.com/renders/40/76/e4/e1/31/81b65afcc5694298a5e610125f306c5a_display_large.JPG" width="300">

## 1. Descripción General
Este proyecto consiste en un **brazo robótico** que puede moverse mediante botones físicos y, como mejora,
también puede ser controlado a través de **Bluetooth** mediante una app creada en **MIT App Inventor**.

El sistema está basado en **ESP32 y Arduino**, donde el **ESP32 recibe comandos de la app y envía instrucciones al Arduino**, 
que mueve los **cinco servomotores** del brazo. Además, el proyecto integra una **caja musical**, la cual genera sonidos con un **buzzer**,
y un **LED RGB**, que cambia de color según combinaciones binarias.

## 2. Características Clave
✅ **Control manual:** Se utilizan botones físicos conectados al Arduino para mover cada dedo del brazo robótico.  
✅ **Control Bluetooth:** Una aplicación móvil permite controlar los movimientos del brazo desde un teléfono.  
✅ **Caja musical:** Un **zumbador** genera sonidos basados en combinaciones binarias.  
✅ **LED RGB:** Ilumina con diferentes colores dependiendo de las combinaciones binarias activadas.  
✅ **Alimentación:** Se usan **baterías LiPo** para suministrar energía a los Arduinos y a las placas diseñadas.  

## 3. Componentes Necesarios
### **Hardware**
- **ESP32-WROOM**
- **Arduino UNO o Mega**
- **5 Servomotores** (uno por dedo)
- **Botones físicos** con resistencias pull-up
- **Buzzer** (zumbador)
- **LED RGB**
- **Baterías LiPo** y reguladores de voltaje
- **Cables y conectores**

### **Software**
- **Arduino IDE** (para programar el ESP32 y Arduino)
- **MIT App Inventor** (para la app móvil)
- Bibliotecas necesarias:
  - `ServoESP32`
  - `BluetoothSerial`
  - `Servo` (para Arduino)

## 4. Funcionamiento del Sistema
### **🔹 Modo Manual (Botones)**
Los botones están conectados al **Arduino**, y cada uno controla un dedo del brazo.  
Cuando un botón es presionado, el servo correspondiente **mueve el dedo a una posición predefinida**, y al soltarlo, el dedo regresa a su posición original.

### **🔹 Modo Bluetooth (App Inventor)**
Desde la app en el móvil, el usuario selecciona un movimiento y el ESP32 **envía los datos al Arduino**, que ajusta la posición de los servos según los valores recibidos.

### **🔹 Caja Musical**
Se han programado combinaciones binarias para generar **sonidos diferentes con el buzzer**.  
Cada combinación activa una frecuencia distinta.

### **🔹 LED RGB Sincronizado**
El LED RGB **cambia de color** en función de las combinaciones binarias activadas, creando una experiencia visual interactiva.

## 5. Instalación y Configuración
### **🛠 1. Configurar Arduino y ESP32**
- Descargar **Arduino IDE** e instalar las bibliotecas necesarias.
- Cargar los códigos en el ESP32 y en el Arduino.
- Conectar los componentes correctamente según el esquema de conexiones.

### **📲 2. Configurar la Aplicación Móvil**
- Importar el archivo **.aia** en **MIT App Inventor**.
- Compilar la app y cargarla en un móvil Android.
- Conectar la app al ESP32 por **Bluetooth**.

### **🔌 3. Alimentación y Prueba**
- Conectar las **baterías LiPo** a los Arduinos y servos.
- Encender el sistema y probar el **modo manual y Bluetooth**.
- Verificar la caja musical y el cambio de colores en el LED RGB.

## 6. Conclusión
Este proyecto combina **robótica, programación y electrónica**, permitiendo a cualquier persona, incluso sin conocimientos previos,
construir y programar su propio **brazo robótico interactivo**. Su diseño modular facilita mejoras futuras, como agregar sensores o mejorar la app.

👉 **¡Con este proyecto cualquiera puede aprender sobre robótica y control de sistemas de forma sencilla y divertida!**
