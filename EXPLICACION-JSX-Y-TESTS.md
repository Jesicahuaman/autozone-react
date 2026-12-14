# AUTOZONE: explicación de cada JSX y sus tests

Guía basada en los archivos del proyecto revisados el 21 de octubre de 2026. Léela junto con el código: estudia primero un componente y después su prueba. Incluye los 24 archivos JSX de la aplicación y los 23 archivos de tests, de los cuales 18 son `.test.jsx` y 5 son `.test.js`.

## Antes de comenzar: cómo leer un componente

Un archivo `.jsx` contiene JavaScript que puede describir la interfaz mediante etiquetas JSX. En este proyecto, la mayoría exporta un componente: una función que recibe información y devuelve qué debe mostrarse. `main.jsx` es el punto de entrada que monta la aplicación.

Estas ideas se repiten:

| Concepto | Significado | Ejemplo del proyecto |
|---|---|---|
| Props | Datos o funciones que entrega el componente padre | `producto`, `usuario`, `onCerrar` |
| Estado: `useState` | Información que React conserva entre renderizados | Categoría elegida o ventana abierta |
| Función actualizadora | Solicita cambiar el estado y actualizar la interfaz | `setVentana("detalle")` |
| Evento | Acción que dispara una función | `onClick`, `onChange`, `onSubmit` |
| `return` del componente | Describe la interfaz que corresponde mostrar | Tarjetas, formularios, tablas |
| `.map()` | Recorre una lista y produce otra | Una tarjeta por vehículo |
| `.filter()` | Conserva elementos que cumplen una condición | Vehículos de una categoría |
| `.find()` | Devuelve el primer elemento que cumple una condición | Vehículo con determinado ID |
| `===` | Compara valor y tipo sin convertirlos | `ventana === "detalle"` |
| `condicion && contenido` | En estos ejemplos, muestra contenido si la condición se cumple | Una ventana cuando hay selección |
| `condicion ? A : B` | Elige entre dos resultados | Mostrar formulario o confirmación |
| `...objeto` / `...lista` | Copia propiedades o incorpora elementos a una nueva estructura | Crear una versión actualizada de un producto |
| `?.` | Permite acceder a una propiedad si el valor previo existe | `usuarioInicial?.id` |
| `key` | Identifica elementos entre renderizados; cambiarla puede reiniciar un componente | `key={producto.id}` |

El estado de React y `localStorage` cumplen funciones distintas: actualizar estado permite reflejar cambios en pantalla; guardar en `localStorage` permite conservarlos tras recargar. Uno no actualiza automáticamente al otro.

## Cómo leer un archivo `.test.jsx`

La extensión que buscas es `.test.jsx`. Los tests montan componentes en un entorno de prueba, simulan acciones y comprueban resultados. Los `.test.js` del proyecto comprueban funciones y un hook sin escribir JSX.

| Instrucción | Qué hace |
|---|---|
| `describe(...)` | Agrupa pruebas relacionadas |
| `it(...)` | Define un caso de prueba |
| `it.each([...])` | Ejecuta el mismo caso con distintos datos |
| `render(<Componente />)` | Monta un componente en el documento simulado |
| `screen.getByRole(...)` | Busca un elemento por su función y nombre accesible |
| `screen.getByLabelText(...)` | Busca un campo por su etiqueta |
| `screen.queryBy...` | Permite comprobar que un elemento no existe, devolviendo `null` si falta |
| `within(elemento)` | Limita las búsquedas a una parte de la pantalla |
| `fireEvent.click/change(...)` | Simula un clic o un cambio de campo |
| `expect(resultado)` | Inicia una comprobación |
| `.toBe(...)` | Comprueba igualdad exacta; en objetos compara su identidad |
| `.toEqual(...)` | Compara la estructura y los valores de objetos o listas |
| `.toBeInTheDocument()` | Comprueba que un elemento esté en el documento |
| `vi.fn()` | Crea una función de prueba que registra sus llamadas |
| `vi.spyOn(...)` | Observa una función y permite sustituir su comportamiento |
| `waitFor(...)` | Reintenta una comprobación hasta que se cumpla o se agote el tiempo |
| `MemoryRouter` | Proporciona navegación en memoria para probar rutas |
| `beforeEach` / `afterEach` | Preparan o limpian cada caso |
| `rerender(...)` | Actualiza las props del componente montado |
| `unmount()` | Retira el componente del documento de prueba |

El patrón habitual es: **preparar datos → realizar una acción → comprobar el resultado**. Una función creada con `vi.fn()` suele reemplazar un callback del padre; eso no significa que todo el componente sea simulado.

## 1. Arranque y organización general

### `main.jsx`

Archivo: [abrir main.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/main.jsx).

**Qué hace:** inicia React y carga los estilos de Bootstrap y del proyecto.

**Cómo:** localiza el elemento `root` del HTML y usa `createRoot(...).render(...)` para colocar allí la aplicación. Envuelve `<App />` con `BrowserRouter`, que habilita las herramientas de navegación, y con `StrictMode`, que añade comprobaciones de desarrollo.

**Para explicarlo:** “Es el punto de entrada: conecta React con el HTML, carga los estilos y habilita el enrutador”.

**Prueba relacionada:** no tiene un archivo `main.test.jsx`. Las pruebas de aplicación montan `App` directamente con `MemoryRouter`, así que no comprueban por sí solas toda la inicialización de `main.jsx`.

### `App.jsx`

Archivo: [abrir App.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/App.jsx).

**Qué hace:** organiza las rutas, el menú, el pie de página y el usuario con sesión iniciada.

**Cómo:** inicializa `usuario` con `obtenerSesion()`. `iniciarSesion` guarda la sesión y actualiza el estado; `salir` elimina la sesión, pone el usuario en `null` y navega al inicio. En `<Routes>`, cada `<Route>` relaciona una dirección con una página. `/admin` queda envuelta en `RutaProtegida` con el rol `Admin`; `*` muestra la página 404.

**Para explicarlo:** “Es el componente central que coordina navegación y sesión; entrega datos y funciones a los demás componentes”.

**Su test:** [abrir App.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/App.test.jsx).

Monta la aplicación en distintas rutas y comprueba navegación desde el menú, redirección al login cuando falta sesión, acceso con una sesión de administrador, cierre de sesión y página 404. Antes de probar el acceso autorizado prepara una sesión con `guardarSesion`. Al cerrar comprueba tanto la eliminación en almacenamiento como el cambio visible en el menú. El caso de navegación comprueba el cambio de contenido dentro del enrutador simulado.

## 2. Páginas del sitio

### `Inicio.jsx`

Archivo: [abrir Inicio.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/pages/Inicio.jsx).

**Qué hace:** presenta la portada y hasta tres vehículos destacados.

**Cómo:** obtiene productos y aplica `.slice(0, 3)`. Reutiliza `TarjetaVehiculo`. Los botones navegan a `/vehiculos?auto=ID` para abrir el detalle o a `/vehiculos?auto=ID&contacto=1` para abrir el contacto. Los destacados son los primeros productos de la lista, no una selección aleatoria.

**Para explicarlo:** “La portada reutiliza las tarjetas del catálogo y envía al usuario al vehículo elegido mediante parámetros de URL”.

**Su test:** [abrir Inicio.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/pages/Inicio.test.jsx).

Comprueba la portada, el enlace al catálogo, las tres tarjetas y las direcciones a las que llevan los botones. Un componente auxiliar muestra la ruta actual para poder verificarla después del clic.

### `Vehiculos.jsx`

Archivo: [abrir Vehiculos.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/pages/Vehiculos.jsx).

**Qué hace:** coordina el catálogo, el filtro de categoría, los favoritos y las ventanas de detalle y contacto.

**Cómo:** utiliza estado para productos, categoría, favoritos, ID seleccionado y tipo de ventana. `.find()` obtiene el vehículo seleccionado; `.filter()` calcula los visibles. `new Set(...)` elimina categorías repetidas. `abrir` selecciona vehículo y ventana; `cerrarTodo` limpia la selección y, si corresponde, los parámetros de URL. `alternarFavorito` añade o elimina un ID y guarda la lista.

La expresión `seleccionado && ventana === "detalle" && (...)` muestra la ficha cuando existe un vehículo seleccionado y la ventana elegida es detalle. Los parámetros de URL se usan para inicializar qué ventana abrir.

**Para explicarlo:** “Esta página conserva las decisiones del usuario y decide qué tarjetas y qué ventana mostrar”.

**Su test:** [abrir Vehiculos.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/pages/Vehiculos.test.jsx).

Comprueba las cuatro tarjetas iniciales, filtrado por categoría, apertura desde parámetros de URL, envío de una solicitud desde una tarjeta, paso del detalle al contacto, cierre y guardado de favoritos. También verifica que el catálogo no presente botones de compra ni carrito. Estos son flujos de varios componentes trabajando juntos.

### `Nosotros.jsx`

Archivo: [abrir Nosotros.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/pages/Nosotros.jsx).

**Qué hace:** muestra la presentación de AUTOZONE, sus valores y un enlace al catálogo.

**Cómo:** contiene información fija y genera las tarjetas de valores mediante `.map()`. No necesita estado porque no mantiene una interacción propia que cambie su contenido.

**Para explicarlo:** “Es una página informativa que genera tarjetas a partir de una lista”.

**Prueba relacionada:** no hay `Nosotros.test.jsx`. `App.test.jsx` navega hasta esta página y comprueba su encabezado; eso verifica su integración básica, no todos sus textos y tarjetas.

### `Blogs.jsx`

Archivo: [abrir Blogs.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/pages/Blogs.jsx).

**Qué hace:** presenta artículos y permite leer su contenido completo en una ventana.

**Cómo:** importa la lista de artículos y usa `.map()` para crear tarjetas. El estado `articuloAbierto` empieza en `null`. “Leer artículo” guarda el artículo en ese estado y hace aparecer la ventana; cerrar o volver lo devuelve a `null`.

**Para explicarlo:** “El artículo seleccionado queda en el estado y determina si se muestra la ventana de lectura”.

**Su test:** [abrir Blogs.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/pages/Blogs.test.jsx).

Comprueba las dos tarjetas iniciales, abre un artículo, verifica parte del contenido completo y comprueba que el diálogo desaparezca al volver.

### `Contacto.jsx`

Archivo: [abrir Contacto.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/pages/Contacto.jsx).

**Qué hace:** muestra los datos de la empresa y un formulario de contacto general.

**Cómo:** `useFormulario` administra los campos y usa `validarContacto`. Al enviar evita la recarga con `preventDefault`, valida y guarda el mensaje con tipo `contacto`. Después reinicia los campos y activa una confirmación mediante el estado `enviado`.

**Para explicarlo:** “Valida y registra mensajes generales en el almacenamiento local, y muestra una confirmación”. El texto de confirmación no representa un correo enviado: el proyecto guarda el mensaje en el navegador.

**Su test:** [abrir Contacto.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/pages/Contacto.test.jsx).

Comprueba datos de contacto, errores por asunto o mensaje demasiado cortos y ausencia de registros ante datos inválidos. Con datos válidos verifica el mensaje guardado, la confirmación y la limpieza de los campos.

### `Login.jsx`

Archivo: [abrir Login.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/pages/Login.jsx).

**Qué hace:** permite iniciar sesión y alternar a la pantalla de recuperación de contraseña.

**Cómo:** valida los campos y llama a `autenticar`. Si no encuentra usuario muestra un error general. Si lo encuentra, llama a `onLogin`, la función que entrega `App`, y navega al panel si el rol es `Admin` o al inicio para los demás. Puede mostrar el mensaje que envía Registro mediante el estado de navegación.

La recuperación valida el formato del correo y muestra un mensaje. Actualmente no modifica contraseñas ni envía correos.

**Para explicarlo:** “La página recoge credenciales y coordina validación, autenticación local y navegación según el rol”.

**Su test:** [abrir Login.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/pages/Login.test.jsx).

Comprueba campos inválidos, contraseña incorrecta, llamada a `onLogin` con un administrador, navegación al panel y acceso a la recuperación. `onLogin` se sustituye por `vi.fn()` para comprobar qué usuario entrega la página. El test de recuperación verifica un mensaje en pantalla, no el envío de un correo.

### `Registro.jsx`

Archivo: [abrir Registro.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/pages/Registro.jsx).

**Qué hace:** registra una cuenta de cliente con nombre, correo, teléfono y contraseña confirmada.

**Cómo:** genera campos desde una lista, administra sus valores con `useFormulario` y valida con `validarRegistro`. Después llama a `registrarUsuario`. Si el correo ya existe, coloca el error en ese campo; si se registra, navega al login con un mensaje de éxito. Registrarse no inicia la sesión automáticamente.

**Para explicarlo:** “Primero valida los datos del formulario y después verifica si se puede crear la cuenta”.

**Su test:** [abrir Registro.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/pages/Registro.test.jsx).

Comprueba campos vacíos, contraseñas distintas, guardado correcto del cliente, navegación al login con confirmación y rechazo de un correo duplicado.

### `Admin.jsx`

Archivo: [abrir Admin.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/pages/Admin.jsx).

**Qué hace:** coordina las vistas de resumen, productos, usuarios y solicitudes.

**Cómo:** carga listas en estado y, al modificarlas, actualiza tanto el estado como `localStorage`. Para crear añade objetos; para editar usa `.map()`; para eliminar usa `.filter()` después de una confirmación. Cambia solicitudes entre `Pendiente` y `Atendida` y calcula cuántas quedan pendientes.

Los estados `productoEditando` y `usuarioEditando` tienen tres significados: `undefined` cierra el formulario, `null` lo abre para crear y un objeto lo abre para editar. La `key` permite reiniciar el formulario al cambiar de registro. Los usuarios creados aquí reciben una contraseña inicial de demostración.

**Para explicarlo:** “El panel administra listas y delega la presentación y captura de datos a tablas y formularios reutilizables”.

**Su test:** [abrir Admin.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/pages/Admin.test.jsx).

Comprueba contadores, cambio de vista, creación y edición de productos, eliminación confirmada y cancelada, creación de usuario con validación del RUN, edición y eliminación de usuarios, bloqueo de autoeliminación, listado de solicitudes y marcado como atendidas. `window.confirm` se sustituye para controlar si la persona acepta o cancela. Verifica resultados visibles y datos guardados.

### `NoEncontrada.jsx`

Archivo: [abrir NoEncontrada.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/pages/NoEncontrada.jsx).

**Qué hace:** muestra el mensaje 404 cuando no existe la ruta solicitada.

**Cómo:** devuelve contenido fijo con un enlace al inicio. `App` la utiliza en la ruta `*`.

**Para explicarlo:** “Ofrece una salida al usuario cuando entra a una dirección que la aplicación no reconoce”.

**Pruebas relacionadas:** se comprueba en `App.test.jsx` mediante una ruta inexistente y en [Footer.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/components/Footer.test.jsx), que también contiene un grupo dedicado a `NoEncontrada`. Ahí se verifica el mensaje y el enlace para volver.

## 3. Componentes compartidos

### `Navbar.jsx`

Archivo: [abrir Navbar.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/Navbar.jsx).

**Qué hace:** muestra el menú superior y las opciones de sesión.

**Cómo:** genera enlaces desde una lista. `NavLink` permite marcar la página actual. El estado `menuAbierto` controla la clase `show` del menú móvil y se cierra al seleccionar enlaces. Según la prop `usuario`, muestra iniciar sesión o saludo y cierre; el enlace al panel aparece para el rol `Admin`. Al cerrar sesión llama al callback del padre.

**Para explicarlo:** “El menú adapta sus opciones a la sesión y usa estado para desplegarse en pantallas pequeñas”.

**Su test:** [abrir Navbar.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/components/Navbar.test.jsx).

Comprueba enlaces, página activa, apertura y cierre del menú, opciones sin sesión, opciones de administrador, callback de cierre y ausencia del enlace al panel para clientes. La prueba del menú verifica estado y atributos; no reproduce visualmente una pantalla móvil real.

### `Footer.jsx`

Archivo: [abrir Footer.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/Footer.jsx).

**Qué hace:** muestra información de AUTOZONE, enlaces de navegación, contacto y derechos reservados.

**Cómo:** utiliza columnas de Bootstrap y calcula el año con `new Date().getFullYear()`. No necesita estado propio.

**Para explicarlo:** “Centraliza el pie común a las páginas y obtiene el año automáticamente”.

**Su test:** [abrir Footer.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/components/Footer.test.jsx).

Comprueba enlaces de navegación y año actual. El mismo archivo contiene, además, el caso de prueba de la página 404 mencionado antes.

### `RutaProtegida.jsx`

Archivo: [abrir RutaProtegida.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/RutaProtegida.jsx).

**Qué hace:** decide si debe mostrarse el contenido protegido o enviarse al usuario al login.

**Cómo:** recibe `usuario`, `rol` y `children`. Si no hay usuario o no cumple el rol exigido devuelve `<Navigate to="/login" replace />`. Si cumple devuelve `children`, que es la página envuelta por este componente.

**Para explicarlo:** “Revisa la sesión y el rol antes de mostrar el panel”. Es un control de navegación del frontend; la autorización de una aplicación con backend también debe comprobarse en el servidor.

**Su test:** [abrir RutaProtegida.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/components/RutaProtegida.test.jsx).

Prepara tres situaciones: sin usuario, usuario cliente y administrador. Comprueba redirección al login en las dos primeras y contenido protegido en la tercera.

### `TarjetaVehiculo.jsx`

Archivo: [abrir TarjetaVehiculo.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/TarjetaVehiculo.jsx).

**Qué hace:** presenta el resumen de un vehículo, su imagen, precio, ficha y acciones.

**Cómo:** recibe el objeto `producto`. Usa funciones auxiliares para formatear precio y calcular disponibilidad. Genera la ficha con `.map()`. Sus botones llaman a `onVerDetalle(producto)` y `onContactar(producto)`. Si recibe `onFavorito`, muestra un corazón y envía el ID al pulsarlo. El padre decide qué acción realizar y cómo guardar el resultado.

**Para explicarlo:** “La tarjeta muestra datos y comunica clics al padre; por eso puede reutilizarse en Inicio y Vehículos”.

**Su test:** [abrir TarjetaVehiculo.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/components/TarjetaVehiculo.test.jsx).

Comprueba los datos recibidos por props, llamadas de botones con el producto correcto, interacción y presentación del favorito y etiquetas según stock. Usa funciones `vi.fn()` para observar los callbacks.

### `DetalleVehiculo.jsx`

Archivo: [abrir DetalleVehiculo.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/DetalleVehiculo.jsx).

**Qué hace:** muestra la ficha completa del vehículo en una ventana.

**Cómo:** recibe `producto`, `onCerrar` y `onContactar`. Presenta especificaciones, precio, stock, descripción y, si existe, la nota sobre las fotos. Si hay interiores, construye una lista con la imagen exterior y `...producto.imagenesInterior` para pasarla al carrusel; si no hay, muestra una imagen simple. El contacto se delega al padre y WhatsApp utiliza un enlace preparado.

**Para explicarlo:** “Construye la ficha a partir del vehículo seleccionado y permite seguir al formulario o a WhatsApp”.

**Su test:** [abrir DetalleVehiculo.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/components/DetalleVehiculo.test.jsx).

Comprueba la ficha, las acciones de contactar y cerrar, el enlace de WhatsApp y el texto cuando no hay stock. También verifica la ausencia de compra directa. Las galerías tienen pruebas adicionales en el archivo siguiente.

### `CarruselVehiculo.jsx`

Archivo: [abrir CarruselVehiculo.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/CarruselVehiculo.jsx).

**Qué hace:** permite recorrer las imágenes de un vehículo con transición de desvanecimiento.

**Cómo:** recibe `imagenes` y `nombre`. `useId` genera un identificador para conectar controles y carrusel. `useRef` conserva la referencia al elemento HTML. Después de montarlo, `useEffect` crea una instancia de `Carousel` de Bootstrap con avance automático desactivado; su función de limpieza llama a `dispose()` cuando corresponde retirar esa instancia. El arreglo vacío indica que el efecto no depende de valores cambiantes. En desarrollo, `StrictMode` puede repetir preparación y limpieza para comprobarlas.

El JSX genera una diapositiva por imagen, marca la primera como activa y añade etiquetas cuando existen. Los atributos `data-bs-target` y `data-bs-slide` conectan los botones con la lógica de Bootstrap.

**Para explicarlo:** “React construye las diapositivas y conecta el elemento con el carrusel de Bootstrap mediante un efecto”.

**Su test:** [abrir CarruselVehiculo.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/components/CarruselVehiculo.test.jsx).

Aunque se llama como el carrusel, monta `DetalleVehiculo` y usa `obtenerProductos`: comprueba también la integración de la galería con el catálogo. Verifica reemplazo de fotos antiguas de Mercedes y Toyota respetando fotos personalizadas y precio; avance, retroceso y recorrido circular del BMW; imagen simple sin galería; incorporación de interiores a datos guardados antiguos de Audi, Mercedes y Toyota.

`waitFor` espera a que la diapositiva reciba la clase `active`, porque las transiciones no terminan inmediatamente. El test comprueba funcionamiento y clases, no la calidad visual de las fotografías.

**Los tres puntos de este test:**

```js
const producto = {
    ...obtenerProductos().find((auto) => auto.id === "audi"),
    imagenesInterior: []
};
```

Primero busca el Audi, copia sus propiedades en un objeto nuevo y después reemplaza `imagenesInterior` por una lista vacía. Así prepara el caso “vehículo sin interiores” sin cambiar el objeto original. La copia es superficial: las propiedades que sean objetos o listas siguen compartidas salvo que se reemplacen. Los `../` que aparecen en imports indican subir carpetas y son una sintaxis diferente.

### `ContactoVendedor.jsx`

Archivo: [abrir ContactoVendedor.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/ContactoVendedor.jsx).

**Qué hace:** recoge una solicitud sobre un vehículo específico y ofrece WhatsApp y llamada.

**Cómo:** prepara un mensaje con el vehículo y recupera los datos de contacto recordados. `useFormulario` administra campos y validación; el estado `enviada` determina si aparece el formulario o la confirmación. Al enviar valida, guarda o elimina el contacto recordado y registra una solicitud con vehículo e información de financiamiento. Excluye la opción `recordar` del mensaje guardado porque pertenece a la preferencia del navegador.

**Para explicarlo:** “Relaciona una consulta con un vehículo y registra los datos del interesado”. Actualmente registra la solicitud localmente; no avisa a un vendedor remoto.

**Su test:** [abrir ContactoVendedor.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/components/ContactoVendedor.test.jsx).

Comprueba mensaje inicial, rechazo de campos vacíos, corrección de errores al escribir, solicitud con financiamiento y confirmación. Para comprobar “Recordar mi información” envía, desmonta y vuelve a montar el componente: los datos deben aparecer completados. También verifica enlaces externos y callback de cierre.

### `CampoFormulario.jsx`

Archivo: [abrir CampoFormulario.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/CampoFormulario.jsx).

**Qué hace:** dibuja un campo reutilizable con etiqueta, valor y mensajes de validación.

**Cómo:** elige entre `input`, `textarea`, `select` y `checkbox` según `tipo`. Recibe valor y `onChange`, por lo que los datos se controlan desde el formulario. La casilla utiliza `checked`; los demás campos utilizan `value`. Usa `htmlFor` y atributos `aria` para relacionar etiquetas y mensajes. Según `error` y `validado`, muestra error o confirmación.

**Para explicarlo:** “Uniforma los campos de todos los formularios; muestra los resultados de validación que recibe”. Las reglas de validación se definen en las utilidades y se aplican desde el formulario, no dentro de este componente.

**Su test:** [abrir CampoFormulario.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/components/CampoFormulario.test.jsx).

Comprueba asociación entre etiqueta y campo, mensaje y clase de error, `aria-invalid`, estado correcto, llamada a `onChange` y generación de `select` y `textarea`. No debe interpretarse como una prueba independiente de todas las variantes posibles del componente.

## 4. Componentes del panel de administración

### `FormularioProducto.jsx`

Archivo: [abrir FormularioProducto.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/admin/FormularioProducto.jsx).

**Qué hace:** captura datos para crear o editar vehículos.

**Cómo:** comienza con campos vacíos o datos del producto recibido. Usa `useFormulario` y `validarProducto`. Al guardar valida, elimina espacios externos de textos y convierte precio y existencias a números. Entrega el resultado mediante `onGuardar`; Admin realiza el guardado en estado y almacenamiento. El campo de imagen recibe una ruta, no sube archivos.

**Para explicarlo:** “Valida y prepara los datos del vehículo antes de entregarlos al panel”.

**Su test:** [abrir FormularioProducto.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/components/admin/FormularioProducto.test.jsx).

Comprueba rechazo de stock crítico mayor que el stock, ausencia de llamada a guardar en ese caso, entrega de valores numéricos con datos válidos, carga de datos en edición y callback de cancelar.

### `FormularioUsuario.jsx`

Archivo: [abrir FormularioUsuario.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/admin/FormularioUsuario.jsx).

**Qué hace:** captura datos personales y rol para crear o editar usuarios desde el panel.

**Cómo:** comienza vacío o con un usuario. La función de validación recibe la lista de usuarios y el ID editado para detectar correos repetidos sin rechazar el correo del mismo registro. Presenta opciones de rol y región; comuna y dirección son campos de texto. Antes de llamar a `onGuardar`, normaliza correo, nombre y apellidos. No decide por sí mismo dónde se guardan los datos.

**Para explicarlo:** “Permite mantener usuarios y aplica validaciones antes de entregar los datos al administrador”.

**Pruebas relacionadas:** no existe un `FormularioUsuario.test.jsx` dedicado. `Admin.test.jsx` lo utiliza al crear y editar un usuario, incluida la corrección de un RUN inválido. `validaciones.test.js` verifica reglas de usuario, correo duplicado y edición con el mismo correo. Esto no implica cobertura de todas las interacciones de sus campos.

### `TablaProductos.jsx`

Archivo: [abrir TablaProductos.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/admin/TablaProductos.jsx).

**Qué hace:** presenta vehículos en una tabla con precio, stock y acciones.

**Cómo:** recorre `productos`, formatea precios y destaca stock cuando es menor o igual al nivel crítico. Si la lista está vacía muestra un mensaje. Editar y eliminar envían el producto al padre mediante callbacks.

**Para explicarlo:** “Muestra productos y avisa qué registro se quiere editar o eliminar; el panel ejecuta la operación”.

**Su test está en:** [abrir Tablas.test.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/components/admin/Tablas.test.jsx).

El grupo `TablaProductos` comprueba lista vacía, precios, stock crítico y callbacks con el producto correcto.

### `TablaUsuarios.jsx`

Archivo: [abrir TablaUsuarios.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/admin/TablaUsuarios.jsx).

**Qué hace:** muestra usuarios, RUN, correo, rol y acciones.

**Cómo:** recorre la lista, muestra un guion cuando no hay RUN y presenta el rol en mayúsculas. Desactiva eliminar cuando el ID coincide con el usuario que tiene la sesión abierta. Los botones habilitados llaman a los callbacks del padre.

**Para explicarlo:** “Presenta las cuentas y evita que el administrador conectado se elimine desde esa tabla”.

**Su test está en `Tablas.test.jsx`:** el grupo `TablaUsuarios` comprueba roles, RUN ausente, botón desactivado para el usuario conectado y llamada de eliminación para otro usuario.

### `TablaSolicitudes.jsx`

Archivo: [abrir TablaSolicitudes.jsx](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/src/components/admin/TablaSolicitudes.jsx).

**Qué hace:** presenta solicitudes sobre vehículos y mensajes de contacto general.

**Cómo:** copia la lista con `[...mensajes]` antes de ordenarla para no modificar la recibida. Muestra primero los mensajes recientes, formatea fechas y adapta las columnas según el tipo. Para solicitudes muestra vehículo y financiamiento; para contacto general, asunto. El botón de estado entrega el mensaje a `onCambiarEstado`; Admin actualiza y guarda el estado.

**Para explicarlo:** “Ordena y presenta las consultas, y permite pedir al panel que cambie su estado”.

**Su test está en `Tablas.test.jsx`:** el grupo `TablaSolicitudes` verifica lista vacía, orden por fecha, contenido según tipo, representación de financiamiento y callback del botón de estado, incluida la clase de una solicitud atendida. El archivo `Tablas.test.jsx` reúne, por tanto, pruebas de tres componentes.

## 5. Los cinco archivos `.test.js` que completan las pruebas

También conviene conocerlos porque verifican la lógica utilizada por los JSX.

### `useFormulario.test.js`

Archivo: [abrir useFormulario.test.js](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/hooks/useFormulario.test.js).

Prueba el hook compartido de formularios con `renderHook`. Comprueba valores iniciales, ausencia inicial de errores, cambios de texto y casillas, validación al intentar enviar, corrección de errores mientras se escribe después de ese intento y reinicio con valores iniciales o nuevos. `act` agrupa las actualizaciones de React que el test provoca directamente en el hook.

**Para explicarlo:** “Prueba la lógica que comparten los formularios sin tener que montar cada página completa”.

### `almacenamiento.test.js`

Archivo: [abrir almacenamiento.test.js](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/services/almacenamiento.test.js).

Prueba los servicios de `localStorage`: carga de cuatro vehículos iniciales, recuperación ante JSON dañado, combinación de datos guardados e iniciales, existencia del administrador, registro y rechazo de duplicados, autenticación, sesión sin contraseña, cierre, solicitudes pendientes, contacto recordado y favoritos.

En autenticación comprueba que el correo ignore mayúsculas y que la contraseña deba coincidir exactamente. Algunas pruebas usan espías sobre `Storage.prototype` para comprobar llamadas. La eliminación de la contraseña se refiere a la copia de sesión: la lista de usuarios de este prototipo guarda contraseñas localmente.

**Para explicarlo:** “Comprueba que la capa de almacenamiento conserve y recupere los datos según las reglas del proyecto”.

### `validaciones.test.js`

Archivo: [abrir validaciones.test.js](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/utils/validaciones.test.js).

Prueba reglas de correo, nombre, teléfono, contraseña, confirmación, RUN y formularios completos. Incluye RUN con dígito K, datos inválidos, precio mayor que cero, existencias enteras no negativas, stock crítico y correos de usuarios repetidos. Comprueba que editar el mismo usuario permita conservar su correo.

Una cadena vacía representa ausencia de error en las validaciones individuales; un objeto vacío representa ausencia de errores en la validación de un formulario completo.

**Para explicarlo:** “Prueba las reglas de negocio con entradas válidas e inválidas, independientemente de los campos que se ven en pantalla”.

### `formato.test.js`

Archivo: [abrir formato.test.js](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/utils/formato.test.js).

Comprueba precios con formato de pesos chilenos y el resultado para un precio no definido. Verifica los estados de stock: disponible, últimas unidades y agotado.

**Para explicarlo:** “Comprueba que precios y disponibilidad se presenten de forma consistente”.

### `contacto.test.js`

Archivo: [abrir contacto.test.js](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/utils/contacto.test.js).

Comprueba título con año, mensaje inicial con versión y precio, URL de WhatsApp con mensaje codificado y enlace telefónico `tel:`. Usa `decodeURIComponent` para recuperar el mensaje incluido en la URL y compararlo. No llama por teléfono ni envía mensajes reales.

**Para explicarlo:** “Verifica que se construyan correctamente los textos y enlaces de contacto”.

## 6. Archivos que preparan los tests

Estos archivos no son casos de prueba individuales, pero hacen que las pruebas funcionen de manera consistente.

- [setup.js](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/support/setup.js): añade comprobaciones como `toBeInTheDocument`; después de cada prueba desmonta los componentes y limpia `localStorage` para que un caso no contamine el siguiente.
- [datosPrueba.js](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/support/datosPrueba.js): proporciona datos compartidos de ejemplo para no repetir objetos en muchos archivos.
- [vitest.config.js](C:/Users/torre/OneDrive/Escritorio/Autozone-React/autozone-react/packages/tests/vitest.config.js): configura el entorno `jsdom`, la ubicación de las pruebas, la preparación y la cobertura. `jsdom` simula APIs y documento del navegador; no representa visualmente una página como Chrome.

Puedes ejecutar la suite desde la raíz de la aplicación con `npm run test:run`. No necesitas memorizar cada comprobación: debes comprender qué comportamiento protege cada archivo. Una prueba que pasa respalda el caso que se escribió; no garantiza que toda la aplicación esté libre de errores.

## 7. Un flujo para conectar todo lo estudiado

### Consultar por un vehículo

```text
main monta App
  → App muestra Vehiculos según la ruta
  → Vehiculos obtiene productos y genera TarjetaVehiculo
  → una tarjeta avisa al padre al pulsar Ver detalles
  → el padre actualiza selección y ventana
  → DetalleVehiculo muestra ficha y CarruselVehiculo
  → Contactar vendedor cambia la ventana
  → ContactoVendedor usa CampoFormulario y useFormulario
  → valida y guarda una solicitud mediante almacenamiento
  → Admin la presenta con TablaSolicitudes
  → el administrador puede marcarla como atendida
```

Ese flujo local presupone el mismo navegador y origen. No hay sincronización de solicitudes entre computadores porque no existe un backend compartido.

### Cómo se comprueba ese flujo

Las pruebas de tarjeta comprueban el aviso al padre; las de Vehículos comprueban la apertura y el envío desde la página; las de contacto comprueban validación y registro; las de almacenamiento comprueban persistencia; las de Admin comprueban atención de la solicitud. Cada nivel observa una parte o una integración diferente.

## 8. Cómo dividir esta guía para estudiarla

1. **Sesión 1:** `main`, `App`, `Navbar`, `Footer`, `RutaProtegida` y sus pruebas.
2. **Sesión 2:** `Inicio`, `Vehiculos`, `TarjetaVehiculo`, `DetalleVehiculo`, `CarruselVehiculo` y sus pruebas.
3. **Sesión 3:** `CampoFormulario`, `ContactoVendedor`, `Contacto`, `Login`, `Registro`, hook y validaciones.
4. **Sesión 4:** `Admin`, formularios y tablas administrativas, almacenamiento y sus pruebas.
5. **Sesión 5:** `Blogs`, `Nosotros`, `NoEncontrada`, utilidades y ensayo del flujo completo.

Al terminar cada archivo intenta responder sin leer: **qué recibe, qué recuerda, qué muestra, qué hace ante un clic y qué comprueba su test**. En los componentes sin estado, explica de dónde vienen los datos; en los que solo presentan información, reconoce que el guardado lo realiza otro archivo.
