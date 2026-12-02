# La Esquina Geek

Proyecto semestral de una tienda web de productos geek y coleccionables, desarrollado como prototipo de frontend con HTML, CSS y JavaScript vanilla.

> **Estado del proyecto:** el repositorio contiene una interfaz de tienda estática. No incluye backend, base de datos ni una plataforma de trivias en PHP/MySQL/MVC. La descripción actual del repositorio no coincide con los archivos versionados.

## Funcionalidades disponibles

- Página de inicio con productos destacados.
- Catálogo de productos con imágenes y precios.
- Carrito con cantidades, subtotal, impuesto del 7 %, envío y total.
- Historial de compras guardado en el navegador.
- Formularios de inicio de sesión y registro de demostración.
- Interfaz adaptable con estilos CSS e imágenes locales.

Los datos del carrito y del historial se guardan en `localStorage`; no se sincronizan entre navegadores o dispositivos.

## Ejecutar localmente

No se necesitan dependencias ni un proceso de compilación. Desde la raíz del proyecto, inicia un servidor estático:

```bash
python3 -m http.server 8000
```

Abre <http://localhost:8000/Home.html> en el navegador. También puedes publicar el directorio en un servicio de hosting estático.

## Estructura

| Archivo | Descripción |
| --- | --- |
| `Home.html`, `Home.css`, `Home.js` | Inicio y productos destacados |
| `productos.html`, `productos.css`, `productos.js` | Catálogo y mini carrito |
| `carrito.html`, `carrito.css`, `carrito.js` | Carrito y resumen del pedido |
| `auth.html`, `auth.css`, `auth.js` | Formularios de acceso de demostración |
| `historial.html`, `historial.css`, `historial.js` | Historial de compras |
| `img/` | Logotipo, iconos e imágenes de productos |

## Limitaciones conocidas

- El inicio de sesión y el registro solo muestran mensajes de demostración; no autentican ni crean usuarios. Por eso, el flujo de compra que exige una sesión no se puede completar desde la interfaz actual.
- El checkout no procesa pagos: registra una compra local de prueba.
- La barra de búsqueda está presente, pero no tiene búsqueda implementada.
- El fallback `img/productos/default-product.jpg` usado si falla una imagen no existe en el repositorio.
- El contenido del repositorio no corresponde a la descripción de una plataforma de trivias con PHP, MySQL y arquitectura MVC. Si ese era el objetivo del proyecto, faltan esos componentes.
- No hay suite de pruebas, configuración de build ni backend incluidos.

Este proyecto debe considerarse un prototipo académico de frontend, no una tienda lista para producción.
