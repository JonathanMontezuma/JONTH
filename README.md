# JMA Montezuma Web v1.0

Aplicación web instalable (PWA) desarrollada con HTML, CSS y JavaScript. Guarda los datos en IndexedDB en el dispositivo y tiene caché offline mediante Service Worker.

## Cómo abrir
1. Descomprima el ZIP.
2. Publique la carpeta en GitHub Pages, Netlify o un servidor HTTPS.
3. Abra la dirección en Chrome Android.
4. Use "Instalar aplicación" o "Agregar a pantalla principal".

Para probar localmente, use un servidor web local (no abra `index.html` directamente con `file://`, porque Service Worker y cámara requieren un origen seguro).

## Primera entrada
En la primera apertura, el formulario permite crear el administrador. Ingrese un usuario de al menos 3 caracteres y una contraseña de 4 o más caracteres. Después inicie sesión con esas credenciales.

## Funciones incluidas en esta primera base
- Inicio de sesión con teclado numérico propio.
- Registro inicial de administrador y sesión de vendedor.
- Alta de vendedores con PIN y contraseña de 4 dígitos.
- Activar/desactivar y eliminar vendedores con autorización administrativa.
- Configuración básica del negocio, moneda, ITBMS y número Yappy.
- Productos, peso neto libre, código de barras, stock y descuento.
- Clientes con cédula, nombre, apellido y correo.
- Carrito, ventas en efectivo/Yappy, cambio, confirmación manual Yappy.
- Descuento de inventario al confirmar la venta.
- Historial de ventas, comprobante imprimible/guardar como PDF.
- Exportación e importación de respaldo JSON.
- PWA y caché de archivos para uso offline una vez cargada.

## Limitaciones importantes de esta versión
- Es una primera base funcional, no una versión final certificada ni auditada.
- Los datos viven en el almacenamiento del navegador/dispositivo. No hay sincronización entre teléfonos ni recuperación automática si se borra el almacenamiento.
- Para instalar y usar cámara/Service Worker se necesita HTTPS (por ejemplo GitHub Pages).
- El escáner usa `BarcodeDetector` cuando el navegador lo admite; en otros casos permite lector Bluetooth tipo teclado o entrada manual. La linterna depende del soporte del dispositivo/navegador.
- El botón de correo prepara un mensaje `mailto:`; no adjunta automáticamente el PDF. El usuario debe guardar/adjuntar el PDF manualmente.
- Impresora Bluetooth térmica, báscula, múltiples negocios con separación integral, devoluciones/anulaciones, auditoría completa, reglas avanzadas de autorización y reportes detallados quedan para siguientes etapas.
- No sustituye un sistema de facturación fiscal electrónica.

## Seguridad
Las contraseñas se almacenan como hash SHA-256 en el navegador. Esto es una protección básica local, no equivalente a autenticación segura de servidor. No reutilice contraseñas importantes.


## Actualización v1.1
- Se usa como icono y marca de acceso la imagen original JMA roja/blanca proporcionada por el usuario (`assets/icon.png`), sin recrear sus letras.
- Se añadió pantalla de configuración de recibo con título, texto auxiliar, sitio web, nota de agradecimiento y controles de visibilidad.
- Se añadió interfaz de escáner con marco horizontal, selección de cámara, linterna cuando el dispositivo la soporta y búsqueda manual. La lectura automática depende de `BarcodeDetector` y del navegador/dispositivo.
- El comprobante usa parte de las preferencias de recibo y permite imprimir/guardar como PDF desde el navegador. El botón de correo sigue sin adjuntar automáticamente el PDF.
- No se ha certificado ni probado en todos los Android; la linterna y la lectura dependen de permisos y compatibilidad del navegador.
