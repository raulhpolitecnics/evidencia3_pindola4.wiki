Bienvenido a la documentación técnica del módulo archivo.js. A continuación se detalla la responsabilidad de cada clase, sus propiedades, métodos y el flujo general de ejecución.

📦 Clase: Producto
Representa un artículo individual dentro del catálogo de la tienda.

Propiedades
nombre (string): Nombre descriptivo del producto.

precio (number): Precio unitario del producto expresado en euros (€).

cantidad (number): Cantidad de unidades seleccionadas.

Métodos
constructor(nombre, precio, cantidad): Inicializa los datos del producto.

calcularTotal()

Retorno: number

Descripción: Devuelve el subtotal multiplicando precio * cantidad.

🛒 Clase: Carrito
Mantiene y gestiona el conjunto de productos que un comprador planea adquirir.

Propiedades
productos (Producto[]): Lista (array) de objetos de tipo Producto.

Métodos
constructor(): Crea una instancia del carrito con el listado de productos inicializado como un arreglo vacío.

agregarProducto(producto)

Parámetros: producto (instancia de Producto)

Descripción: Añade un objeto Producto a la lista.

calcularTotalCarrito()

Retorno: number

Descripción: Recorre los productos del carrito sumando sus subtotales a través de Array.prototype.reduce().

vaciarCarrito()

Descripción: Restablece el arreglo productos a una lista vacía.

👤 Clase: Usuario
Representa al cliente en el sistema y actúa como fachada para gestionar las interacciones con su carrito personal.

Propiedades
nombre (string): Nombre completo del usuario.

correo (string): Correo electrónico de contacto del usuario.

carrito (Carrito): Instancia de la clase Carrito asignada automáticamente al crear al usuario.

Métodos
constructor(nombre, correo): Crea la cuenta de usuario y le asigna una nueva instancia de Carrito.

agregarProductoAlCarrito(producto)

Parámetros: producto (instancia de Producto)

Descripción: Delega la adición del producto al método agregarProducto de su carrito.

finalizarCompra()

Descripción: Obtiene el costo total mediante carrito.calcularTotalCarrito(), imprime un resumen por consola con el importe y llama a carrito.vaciarCarrito() para resetear el carrito tras la compra.

🔄 Funcionamiento Final de archivo.js
El script ejecuta un flujo demostrativo paso a paso:

Instanciación de Productos: Se crean dos objetos Producto (Laptop con precio 1200€ y cantidad 1; Mouse con precio 20€ y cantidad 2).

Instanciación de Usuario: Se registra un Usuario ("Juan") que genera internamente su propio Carrito.

Agregado de Ítems: El usuario añade ambos productos a su carrito personal mediante el método agregarProductoAlCarrito.

Procesamiento de Compra:

Se ejecuta usuario.finalizarCompra().

El sistema calcula el total: (1200 x 1) + (20 x 2) = 1200 + 40 = 1240.

Se muestra en la consola: "Usuario Juan ha realizado una compra por un total de 1240€".

El carrito queda completamente vacío y listo para procesar una nueva compra.
