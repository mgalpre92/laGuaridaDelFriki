# Titulo del proyecto.

La Guarida del Friki, es una tienda ficticia creada con WordPress y WooCommerce dedicada a la venta de productos relacionados con series, peliculas, videojuegos, programacion y libros. 
El objetivo de este proyecto es crear una tienda funcional que venda productos como camisetas, sudaderas, tazas, figuras, etc. En el ejemplo solo contamos con tazas y camisetas. Las páginas están diseñadas con Elementor.

# Descripción del proyecto.

Este proyecto consiste en el desarrollo con Wordpress y WooCommerce de una tienda online y utilizable.
La tienda cuenta con diferentes páginas donde puedes visualizar productos, seleccionar diferentes tipos de talla y colores siempre que estén disponibles, añadirlas al carrito, efectuar la compra, con sistema de pago configurado por WooCommerce y conocer al equipo que está en tienda. También da la opción de crear tu perfil de usuario para clientes que efectuen varias compras.

# Tecnolgías utilizadas.

He utilizado para este proyecto como base principal el desarrollador de WordPress.

Como tema base he optado por GeneratePress.

Como pluggins he hecho uso de:
-. WooCommerce para la creación de la tienda, el carrito y la página personal del usuario.
-. Child Theme Configurator para la creacion del tema hijo de GeneratePress.
-. Elementor para el diseño y maquetación de la web, a excepción de las páginas creadas por WooCommerce.
-. Essential Addons for Elementor para añadir algunos bloques interactivos que hagan la página más atractiva.

    ## Instalación del WordPress.
Primero descargamos Local, para crear nuestro servidor local y a partir de el poder acceder a nuestros proyectos en WordPress, todo ha sido desarrollado con MySQL. 
Configuré el idioma a Español para que la página automaticamente saliera en ese idioma, tambien configuré el usuario admin y la base de datos del proyecto.
Se accede mediante: /wp-admin.

    ## Creación del tema hijo.
Una vez descargamos el tema principal creamos el tema hijo de GeneratePress. El tema hijo hereda el diseño y la funcionalidades de su tema padre, pero nos permite modificar o añadir cosas sin tocar los archivos originales del padre, lo que ayuda a que no se dañe.
Esto es importante llevarlo a cabo ya que nos ayuda a evitar la perdida de cambios al actualizar el tema, podemos personalizar el diseño y las funciones, con un CSS personal, añadiendo plantillas y funciones que no estén preinstaladas en functions.php
Lo creé a través del pluggin Child Theme Configurator que lo crea automaticamente y te genera las carpetas de forma sencilla y automática.

    ## Instalación de WooCommerce.
WooCommerce fue instalado mediante la biblioteca de pluggins que tiene WordPress. Durante su instalación crea las páginas:
        -Tienda. (Catalogo de productos)
        -Carrito. (Porductos añadidos al carro)
        -Finalizar Compra. (Efectuación de pago y datos de envio)
        -Mi cuenta. (Permite modificar direcciones, editar datos de cuenta, ver pedidos.)

    ## Creación de productos.
Los productos creados han sido camisetas y tazas. Las camisetas han sido creadas como productos variables y las tazas como productos simples.

He creado los atributos de color y talla para que existe la opción de seleccionar que se adecua más al usuario. En los productos variables se generó de forma automática cada variación y cada una de ellas puede contar con un precio, inventario e imagen diferente.

    ## Configuración de pagos y envios.
En este proyecto solo se creo un método de pago disponible dentro de WooCommerce, que es mediante transfenrecia bancária.
Con respecto a los envios solo se hacen al territorio Español, y es de 3'99€ a excepción de un importe mínimo de compra que se configuró en 30€

    ## Diseño de páginas con Elementor.
Con Elementor he desarrollado el diseño de Inicio, Galeria, Combre Nosotros y Contactanos.
La ventaja principal que he encontrado ha sido que se maneja por contenedores, cuenta con bastante plantillas que ayuda a la creación de galerías y es bastante orientativo.

    ## Uso de shortcodes de WooCommerce.
Los shortcode son pequeños fragmento de codigos que se usan para llevar a cabo funciones, inserta funciones dinamicas sin tener que programarlas en código.

En mi proyecto existen dos apartados de shortcode uno para que me mostrase las categorias al principio de la galeria y al final otro para añadir los productos destacados dentro de la tienda.

    ## Personalización mediante CSS.
Principalmente hice uso de la personalizacion directa de la pagina, añadiendo una gama de color básica. Para el apartado de productos destacados le añadi un CSS personal directamente en la página de personalización ya que desde styles no funcionaba bien.

# Conclusiones del proyecto.
He aprendido a manejar tanto WooCommerce y Elementor, así como a tener en cuenta algunos aspectos importantes antes de crear o desarrollar una tienda virtual, por ejemplo, el tema envios, pagos, devoluciones, etc. 
De las cosas más fáciles que me he encontrado ha sido modificar y personalizar la página, con la creación de productos y con las opciones gratutitas que daba Elementor.

Más adelante, me gustaría hacer una mejora en las entradas del blog y de SEO, también mejoras en tema de visualizacion de productos y añadir más metodos de pago.


# IMÁGENES

Página de Inicio.
![Página de inicio](docs/inicio.png)

Página de Tienda.
![Página de tienda](docs/tienda.png)

Ficha de Producto.
![Ficha de producto](docs/fichaproducto.png)

Carrito de Compra.
![Carrito de compra](docs/carrito.png)

Página creada con Elementor.
![Página creada con Elementor](docs/galeria.png)