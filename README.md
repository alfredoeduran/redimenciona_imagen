# Redimensionador de Imágenes

## Descripción

Esta aplicación web permite redimensionar imágenes a un tamaño fijo de 800x400 píxeles, utilizando la técnica `object-fit: cover` para garantizar que las imágenes se ajusten perfectamente al tamaño deseado sin distorsión y sin espacios vacíos.

## Características

- **Redimensionamiento con recorte perfecto**: Las imágenes se escalan y recortan automáticamente para llenar completamente el canvas de 800x400 píxeles.
- **Preservación de la relación de aspecto**: La aplicación mantiene la proporción original de la imagen, recortando las partes que no encajan en el formato 800x400.
- **Opciones de borde**: Posibilidad de añadir un borde personalizable alrededor de la imagen redimensionada.
- **Vista previa en tiempo real**: Visualización instantánea de cómo quedará la imagen con las opciones seleccionadas antes de descargarla.
- **Interfaz intuitiva**: Diseño moderno y responsive utilizando Tailwind CSS.

## Proceso de Desarrollo

### Fase 1: Implementación Inicial

En la primera versión, se implementó un redimensionador que utilizaba la técnica `object-fit: contain`, que mantenía la imagen completa dentro del canvas de 800x400 píxeles, añadiendo un fondo de color para rellenar los espacios vacíos.

### Fase 2: Cambio a Object-Fit: Cover

En la segunda versión, se modificó el algoritmo para utilizar la técnica `object-fit: cover`, que permite que la imagen cubra completamente el canvas, recortando las partes que no encajan en la proporción 800x400.

Los cambios principales fueron:

1. **Modificación del algoritmo de escalado**:
   ```javascript
   // Antes (object-fit: contain)
   const scale = Math.min(newWidth / img.width, newHeight / img.height);
   
   // Después (object-fit: cover)
   const scale = Math.max(newWidth / img.width, newHeight / img.height);
   ```

2. **Eliminación del fondo de relleno**:
   ```javascript
   // Antes
   ctx.fillStyle = bgColorPicker.value;
   ctx.fillRect(0, 0, newWidth, newHeight);
   
   // Después
   ctx.clearRect(0, 0, newWidth, newHeight);
   ```

3. **Ajuste del borde**:
   ```javascript
   // Antes
   ctx.strokeRect(x, y, img.width * scale, img.height * scale);
   
   // Después
   ctx.strokeRect(0, 0, newWidth, newHeight);
   ```

### Fase 3: Mejoras en la Interfaz de Usuario

Se realizaron varias mejoras en la interfaz de usuario:

1. **Eliminación del selector de color de fondo**: Ya no es necesario al utilizar `object-fit: cover`.
2. **Actualización de la descripción**: Se modificó para reflejar que ahora se realiza un recorte perfecto.
3. **Implementación de vista previa en tiempo real**: Permite ver cómo quedará la imagen antes de descargarla.

## Tecnologías Utilizadas

- **HTML5**: Estructura básica de la aplicación.
- **CSS3 con Tailwind CSS**: Estilos modernos y responsive.
- **JavaScript**: Lógica de redimensionamiento y manipulación de imágenes.
- **Canvas API**: Para el procesamiento y redimensionamiento de imágenes.

## Cómo Usar

1. Haz clic en "Seleccionar Imágenes" para elegir una o varias imágenes.
2. Las imágenes seleccionadas aparecerán en la parte inferior.
3. Haz clic en una imagen para ver una vista previa de cómo quedará después del redimensionamiento.
4. Configura las opciones de borde si lo deseas.
5. Haz clic en "Redimensionar y Descargar" para procesar y descargar todas las imágenes seleccionadas.

## Conclusiones

Este proyecto demuestra cómo utilizar la API de Canvas de HTML5 para implementar diferentes técnicas de redimensionamiento de imágenes, específicamente `object-fit: cover`, que permite obtener imágenes perfectamente ajustadas a un tamaño específico sin distorsión y sin espacios vacíos.