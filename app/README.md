# 📱 Shake Detector - Contador de Sacudidas

Aplicación de Android desarrollada en **Kotlin** y **Jetpack Compose** que utiliza el acelerómetro para detectar y contar cuántas veces se agita el dispositivo.

## ✨ Características

* **Contador de Sacudidas**: Registra y muestra el número total de agitaciones detectadas.
* **Interfaz en Rojo**: Diseño limpio y minimalista enfocado en la legibilidad, utilizando tonos rojos vibrantes.
* **Optimización de Batería**: Registro inteligente del sensor que se activa en `onResume` y se libera en `onPause`.
* **Notificaciones Instantáneas**: Muestra un aviso (*Toast*) en pantalla cada vez que se registra una sacudida válida.

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Kotlin
* **UI Framework:** Jetpack Compose
* **API de Sensores:** `SensorManager` y `Sensor.TYPE_ACCELEROMETER`

## ⚙️ Funcionamiento Técnico

Aunque la interfaz solo muestra el contador, la lógica interna sigue estos pasos:

1. **Cálculo de magnitud**: Se obtiene la aceleración total mediante la fórmula:
   $$\text{aceleración} = \sqrt{x^2 + y^2 + z^2}$$
2. **Umbral de detección**: Se activa cuando la fuerza detectada supera el límite configurado (`shakeThreshold`).
3. **Control de tiempo (Cooldown)**: Incluye una pausa de 1000ms entre detecciones para evitar falsos positivos y asegurar que el conteo sea preciso.

## 🚀 Uso de la Aplicación

1. Al abrir la app, el contador aparecerá en **0**.
2. Agita el móvil con un movimiento firme.
3. El número en pantalla se incrementará automáticamente y verás un mensaje de confirmación.

---
*Práctica 12: Sensores en Android - Detección de sacudidas.*