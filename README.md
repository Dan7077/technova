# TechNova

Tienda online de tecnología (móviles, portátiles y tablets). Proyecto del módulo M04 (Endterm).

- Repositorio: https://github.com/Dan7077/technova
- Web publicada: https://technova-five-omega.vercel.app

## Tabla de planificación

| Requisito | Respuesta |
|---|---|
| Temática | Tienda online de tecnología (móviles, portátiles y tablets) |
| Objetivo | Buscar y filtrar productos por nombre y categoría, comparar precios en una tabla y enviar una consulta o pedido con un formulario |
| Target | Población en general entre 16 y 45 años o más que quiere comprar tecnología a buen precio |
| Alcance | Nacional |
| Nombre del sitio | TechNova |
| Logo del sitio | ![Logo de TechNova](assets/logo.png) |
| Paleta de colores | Primario Índigo #4F46E5 (botones y enlaces), primario oscuro #4338CA (al pasar el ratón), texto principal azul marino #0A2540, texto secundario gris azulado #425466, fondo blanco #FFFFFF, fondo alterno #F6F9FC, bordes #E3E8EE |
| Nombre y URL API externa | DummyJSON: https://dummyjson.com/products/category/smartphones, https://dummyjson.com/products/category/laptops y https://dummyjson.com/products/category/tablets |
| Tipografía principal | Poppins, H1: 32px (48px en escritorio), H2: 24px, H3: 20px |
| Tipografía secundaria | Roboto, párrafo 16px |
| Repositorio GitHub | https://github.com/Dan7077/technova |
| Despliegue Vercel | https://technova-five-omega.vercel.app |

## Bocetos

Boceto para móvil:

![Boceto móvil](assets/boceto-mobile.png)

Boceto para escritorio:

![Boceto escritorio](assets/boceto-desktop.png)

## Cómo funciona la web

### Inicio y productos

Al abrir la web, los productos (móviles, portátiles y tablets) se piden a la API de DummyJSON y se enseñan en tarjetas con foto, nombre y precio. Mientras cargan sale el mensaje "Cargando productos..." y, si falla la conexión, sale un aviso de error.

![Captura de inicio](assets/captura-inicio.png)

### Buscador y filtro

La caja de búsqueda filtra los productos mientras se escribe. La lista de categorías permite ver solo móviles, portátiles o tablets. Si no hay resultados, sale un mensaje.

![Captura del buscador](assets/captura-buscador.png)

### Botones Menú y Modo oscuro

El botón **Menú** oculta y muestra el menú de navegación. El botón **Modo oscuro** cambia los colores de la página, y al pulsarlo otra vez vuelve al modo claro. El menú marca en violeta la sección elegida.

![Captura del modo oscuro](assets/captura-oscuro.png)

### Formulario de contacto

El formulario tiene tres campos obligatorios: nombre, email y producto de interés. Los campos se marcan en rojo o en verde según lo escrito, y el botón **Enviar** está en gris hasta que el formulario esté completo.

![Captura del formulario](assets/captura-formulario.png)

## Estructura del proyecto

- index.html: página principal
- README.md: documentación del proyecto
- css/styles.css: hoja de estilos
- js/main.js: botones Menú y Modo oscuro, y menú con la sección activa
- js/productos.js: carga de productos desde la API
- js/buscador.js: buscador y filtro por categoría
- assets/: logo, bocetos y capturas de pantalla

## Declaración Transparente de IA

He usado la IA como ayuda durante todo el proyecto, para estas tareas:

- Crear los bocetos para móvil y escritorio.
- Escribir y revisar el código de HTML, CSS y JavaScript, explicado paso a paso.
- Desplegar la web en Vercel y revisar la entrega.

El tema, el nombre, el logo y los colores los elegí yo. He copiado, probado y subido el código yo misma, y he comprobado que la web funciona.
