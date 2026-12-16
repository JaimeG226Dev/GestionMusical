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
- Maven para compilar y gestionar las librerías

## Estructura

```
GestionMusical/
  src/com/gestionmusical/
    model/        Clases del dominio: Producto, Venta, Cliente, Usuario…
    dao/          Acceso a la base de datos (un DAO por tabla)
    database/     Creación de las tablas y conexión con SQLite
    controller/   Lógica de inicio de sesión
    view/         Ventanas y paneles de Swing
    util/         Tema de la interfaz
  test/           Tests de UsuarioDAO (hash de contraseñas e inicio de sesión)
  pom.xml         Proyecto Maven: librerías, versiones y generación del .jar
```

## Descargar y usar

Descarga **`GestionMusical.jar`** desde la página de [**Releases**](../../releases/latest). Lleva todas las librerías dentro y solo necesita **Java 17 o posterior**:

```bash
java -jar GestionMusical.jar
```

La base de datos `gestion_musical.db` se crea en la carpeta desde la que la ejecutas.

Usuario de prueba: **admin** / **admin123**. Cámbialo si vas a usar la aplicación con datos reales.

## Compilar desde el código

El proyecto usa **Maven**, que descarga solo las librerías que hacen falta. Necesitas Java 17 o posterior y Maven.

```bash
cd GestionMusical
mvn package          # compila, ejecuta los tests y genera target/GestionMusical.jar
java -jar target/GestionMusical.jar
```

- `mvn test` ejecuta solo los tests.
- NetBeans, IntelliJ IDEA y VS Code abren la carpeta `GestionMusical` directamente como proyecto Maven.
- La carpeta incluye una base de datos de ejemplo con productos, clientes y ventas. Si la borras, la aplicación crea una vacía con el usuario de prueba.

## Licencia

[CC0 1.0](LICENSE): dominio público.
