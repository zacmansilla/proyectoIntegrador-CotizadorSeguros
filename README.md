# Workshop - Cotizador de Seguros del Hogar

Este proyecto es una aplicación web diseñada para calcular el costo estimado de una póliza de seguro para distintas propiedades. El documento HTML estructura el formulario de captura de datos, vincula los estilos visuales y conecta la lógica de programación necesaria para realizar el cálculo en tiempo real.

---

## Estructura del Proyecto y Archivos Vinculados

Para que este archivo `index.html` funcione correctamente, requiere de tres archivos complementarios alojados en el mismo directorio:

* **`style.css`**: Contiene las reglas de diseño, distribución y estilos visuales (clases como `.center`, `.separate`, `.div-quote`, `.button-outline` y `.price`).
* **`variables.js`**: Almacena las constantes, factores de multiplicación o tarifas base necesarias para el cálculo.
* **`app.js`**: Contiene la lógica principal, la captura de eventos del DOM y las funciones matemáticas que procesan los datos ingresados por el usuario.

---

## Desglose del Código y sus Funciones

### 1. Configuración del Documento (`<head>`)
* **`<!DOCTYPE html>` y `<html lang="es">`**: Declaran el tipo de documento como HTML5 y establecen el español como idioma principal para navegadores y motores de búsqueda.
* **`<meta charset="UTF-8">`**: Garantiza la correcta visualización de caracteres especiales (tildes, eñes, símbolos monetarios).
* **`<meta name="viewport" ...>`**: Configura la escala inicial para que la interfaz sea adaptable (*responsive*) en dispositivos móviles.
* **`<script defer src="...">`**: El atributo `defer` asegura que los scripts (`variables.js` y `app.js`) se descarguen en paralelo pero **se ejecuten únicamente después de que todo el HTML haya terminado de cargarse**. Esto evita errores al intentar manipular elementos del DOM que aún no existen.

### 2. Interfaz y Formulario de Cotización (`<body>`)
El cuerpo del documento está envuelto principalmente en un contenedor `<div class="div-quote">`, el cual agrupa los controles de entrada de datos:

* **Selector de Tipo de Propiedad (`<select id="propiedad">`)**:
  * Permite al usuario elegir entre 7 categorías (Casa, P.H., Dto. Edificio, Barrio Privado, Oficina, Local comercial, Depósito logística).
  * **Función**: Cada `<option>` posee un atributo `value` numérico (ej. `1.009`, `1.092`) que representa el **factor de riesgo o coeficiente multiplicador** asociado al tipo de inmueble. La primera opción (`...`) está deshabilitada (`disabled`) por defecto para obligar al usuario a realizar una selección válida.

* **Selector de Ubicación (`<select id="ubicacion">`)**:
  * Permite seleccionar la zona geográfica de la propiedad (CABA, Tandil, Costa Atlántica, Patagonia Argentina).
  * **Función**: Al igual que el selector anterior, asigna un **coeficiente numérico por zona** mediante el atributo `value` (ej. `1.013` para CABA, `1.000` para Patagonia).

* **Campo de Superficie (`<input type="number" id="metros2">`)**:
  * Campo numérico restringido a un rango específico mediante los atributos `min="20"` y `max="500"`, con un valor inicial por defecto de `20`.
  * **Función**: Captura la cantidad de metros cuadrados a asegurar para multiplicarlos por el costo base y los factores previos.

### 3. Procesamiento y Salida de Resultados
* **Botón de Acción (`<button class="button button-outline">Cotizar</button>`)**:
  * **Función**: Actúa como el disparador (*trigger*) del evento en `app.js` para validar los campos, tomar los valores seleccionados y ejecutar la fórmula de cotización.

* **Visualización del Precio (`<span id="valorPoliza">0.00</span>`)**:
  * **Función**: Funciona como contenedor dinámico de salida. Inicia mostrando `0.00` y, una vez ejecutado el cálculo en JavaScript, su contenido de texto es reemplazado por el valor final estimado en dólares (U$D).

---

## Observaciones Técnicas (Mejoras Sugeridas)
* **Etiqueta sin cerrar**: En la línea del resultado (`<p class="price">Precio estimado: U$D <span id="valorPoliza">0.00</span>`), falta la etiqueta de cierre `</p>` antes del cierre del `</div>`. Aunque los navegadores modernos lo corrigen automáticamente, es recomendable cerrarla explícitamente para mantener un código válido.
