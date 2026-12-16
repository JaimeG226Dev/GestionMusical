# GestionMusical

Aplicación de escritorio para gestionar las ventas y el stock de una tienda de instrumentos musicales. Está hecha en Java con Swing, usa una base de datos SQLite y tiene una interfaz moderna gracias a FlatLaf.

## Funcionalidades

- **Inicio de sesión** con usuarios y roles (administrador y empleado). Las contraseñas se guardan cifradas con SHA-256.
- **Productos y categorías**: precio de venta, proveedor, stock actual y stock mínimo, con aviso de los productos que están por debajo del mínimo.
- **Clientes**: alta, edición y consulta.
- **Ventas**: líneas de venta, cobro y actualización automática del stock.
- **Devoluciones** asociadas a una venta concreta.
- **Informes** que se pueden exportar a **PDF** y a **Excel**.
- **Copias de seguridad** de la base de datos.

## Tecnologías

- Java 17 con Swing
- SQLite mediante `sqlite-jdbc`
- [FlatLaf](https://www.formdev.com/flatlaf/) para el aspecto de la interfaz
- iText 5 para PDF y Apache POI para Excel
- JUnit 5 para los tests

## Estructura

```
src/com/gestionmusical/
  model/        Clases del dominio: Producto, Venta, Cliente, Usuario…
  dao/          Acceso a la base de datos (un DAO por tabla)
  database/     Creación de las tablas y conexión con SQLite
  controller/   Lógica de inicio de sesión
  view/         Ventanas y paneles de Swing
  util/         Tema de la interfaz
test/           Tests de UsuarioDAO (hash de contraseñas e inicio de sesión)
```

## Cómo ejecutarlo

1. Abre la carpeta `GestionMusical` con **NetBeans** (es un proyecto Ant).
2. Las librerías van en la carpeta `lib/`. El repositorio incluye `sqlite-jdbc` y `flatlaf`; descarga también estas y cópialas en `lib/`:
   - `itextpdf-5.5.13.3.jar`
   - `poi-5.2.3.jar` y `poi-ooxml-5.2.3.jar`
   - Para los tests: `junit-jupiter-api-5.10.0.jar`, `junit-platform-engine-1.10.0.jar`, `junit-platform-console-standalone-1.10.0.jar` y `opentest4j-1.3.0.jar`
3. Ejecuta el proyecto. La primera vez se crea la base de datos `gestion_musical.db`.

Usuario de prueba: **admin** / **admin123**. Cámbialo si vas a usar la aplicación con datos reales.

## Licencia

[CC0 1.0](LICENSE): dominio público.
