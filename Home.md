## Bienvenido a la wiki del proyecto de Laboratorio de Computación 3!

### Integrantes

* Cepeda, Marcelo Damián - Legajo: 53022 - Correo: marcelo.cepeda17@gmail.com
* Peturro, Nicolás Ezequiel - Legajo: 53181 - Correo: npeturro@gmail.com
* Rabbia, Alexis Miguel - Legajo: 53057 - Correo: alexisrabbia@gmail.com
* Volpe, Matias Gabriel - Legajo: 53138 - Correo: mati.clc.volpe@gmail.com  

### Introducción
### Prototipo

Se utilizo la herramienta Figma para la creación del prototipado.
* [Prototipo Desktop](https://www.figma.com/proto/e1JTV2BA7evKO4lzKAaIDU/Proyecto-LCIII?type=design&node-id=9-132&t=hT4EMG0F9ofUoXBf-0&scaling=scale-down&page-id=0%3A1&starting-point-node-id=9%3A132)

### Estructura del proyecto

* Desarrollo Frontend: Los desarrolladores trabajan en la aplicación React, creando componentes y servicios.
* Desarrollo Backend: Los desarrolladores de backend implementan los controladores y servicios en .NET, asegurando que la API esté bien estructurada y documentada.
* Integración: El frontend interactúa con la API .NET a través de servicios HTTP.
* Despliegue: La aplicación se despliega en la VM utilizando el pipeline de CI/CD configurado.
* Mantenimiento: La aplicación se mantiene y monitorea para asegurar un rendimiento óptimo y resolver cualquier problema que surja.

### Roles de Usuario

**1. Cliente**

* **Descripción**: El Cliente es un usuario normal con permisos básicos para navegar y comprar productos.

**Permisos**:

* Navegar por la tienda y ver productos.
* Añadir productos al carrito y realizar compras.
* Ver su historial de compras.

**2. Admin**

* **Descripción**: El Admin tiene permisos adicionales para gestionar productos y ver el historial de compras.

**Permisos**:

* Todos los permisos de Cliente.
* Cargar nuevos productos al catálogo.
* Ver y editar los detalles de productos existentes.
* Ver el historial de compras de todos los usuarios.

**3. SuperAdmin**
* **Descripción**: El SuperAdmin tiene permisos completos para gestionar productos, usuarios y ver el historial de compras.

**Permisos**:

* Todos los permisos de Admin.
* Cargar y ver usuarios.
* Editar detalles de usuarios existentes.

### Documentación de uso

**Descripción General**

Esta documentación de usabilidad está diseñada para guiar a los usuarios a través de la experiencia de compra en el e-commerce. La aplicación incluye una interfaz intuitiva con carruseles de productos destacados, un menú de categorías desplegable, un sistema de carrito de compras, opciones de pago en efectivo o Mercado Pago y opciones de envíos.

#### Vista Inicial

* **Carruseles de Productos Destacados**: En la página principal, los usuarios verán varios carruseles que muestran productos destacados. Los carruseles permiten a los usuarios desplazarse horizontalmente para explorar diferentes productos.

* **Productos Destacados**: Debajo de los carruseles, se mostrarán productos destacados con sus imágenes, nombres y precios. Estos productos están seleccionados por su popularidad o promociones especiales.

#### Menú Desplegable

* **Ubicación del Menú**: El menú desplegable está ubicado a la izquierda de la vista inicial.

* **Categorías de Productos**: Los usuarios pueden hacer clic en el menú para desplegar una lista de categorías de productos. Al seleccionar una categoría, se mostrarán todos los productos correspondientes a esa categoría.

* **Ver Todos los Productos**: Una opción en el menú permite a los usuarios ver todos los productos disponibles en la tienda.
Carrito de Compras

#### Añadir Productos al Carrito

* **Botón de Añadir al Carrito**: Cada producto tiene un botón "Añadir al Carrito" que permite a los usuarios agregar productos a su carrito de compras siempre y cuando se encuentre logueado en la aplicación.

* **Visualización del Carrito**: El ícono del carrito en la esquina superior derecha de la pantalla muestra el número de productos añadidos.

#### Revisión del Carrito

* **Acceso al Carrito**: Los usuarios pueden hacer clic en el ícono del carrito para ver una lista de los productos que han añadido.
Modificar Cantidades: En la vista del carrito, los usuarios pueden modificar las cantidades de los productos o eliminar productos del carrito.

#### Completar la Compra

* **Requisito de Iniciar Sesión**: Para proceder con la compra, los usuarios deben iniciar sesión en la aplicación. Si no están autenticados, se les redirigirá a la página de inicio de sesión.

* **Proceso de Pago**: Una vez autenticados, los usuarios pueden proceder a la página de pago.

#### Opciones de Pago

1. Pago en Efectivo

* **Selección de Pago en Efectivo**: Los usuarios pueden seleccionar la opción de pago en efectivo en la página de pago.

2. Pago con Mercado Pago

* **Selección de Mercado Pago**: Alternativamente, los usuarios pueden seleccionar Mercado Pago como método de pago.

* **Proceso de Pago**: Al seleccionar Mercado Pago, los usuarios serán redirigidos a la plataforma de Mercado Pago para completar la transacción.

* **Confirmación de Pago**: Una vez completado el pago, los usuarios serán redirigidos de vuelta a la tienda con una confirmación de la compra.

#### Funcionalidades Adicionales

1. Registro e Inicio de Sesión

* **Registro**: Los nuevos usuarios pueden registrarse creando una cuenta proporcionando un correo electrónico y una contraseña.
* **Inicio de Sesión**: Los usuarios existentes pueden iniciar sesión con su correo electrónico y contraseña.

2. Historial de Compras

* **Acceso al Historial**: Los usuarios autenticados pueden acceder a su historial de compras desde su perfil.
* **Detalles de Compras Pasadas**: El historial muestra detalles de las compras anteriores, incluyendo productos comprados, fechas y métodos de pago.
Consideraciones de Usabilidad

1. Interfaz Intuitiva

* **Diseño Claro**: La interfaz está diseñada para ser clara y fácil de navegar, con botones y enlaces bien definidos.
* **Feedback Visual**: Se proporciona feedback visual (como cambios de color o mensajes) para acciones importantes, como añadir productos al carrito o completar una compra.
* **Modo oscuro**: La interfaz puede variar según necesidades del usuario.

2. Accesibilidad

* **Soporte para Navegadore**s: La aplicación es compatible con los navegadores web más comunes.

3. Seguridad

* **Autenticación Segura**: El proceso de inicio de sesión y las transacciones están protegidas para asegurar la privacidad y seguridad de los usuarios.