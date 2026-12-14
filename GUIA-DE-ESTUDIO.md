# Guía de estudio y presentación — AUTOZONE React

Basada en el código actual del proyecto. Revisión: 20 de octubre de 2026.

## 1. La idea que debes explicar primero

**AUTOZONE es una aplicación web de catálogo de vehículos y gestión local de solicitudes de contacto.** El visitante consulta autos, filtra categorías, guarda favoritos, revisa imágenes y deja sus datos. El administrador gestiona vehículos, usuarios y solicitudes.

No hay compra en línea ni carrito. La aplicación está desarrollada en React y funciona como una SPA: cambia el contenido al navegar entre rutas sin recargar todo el documento.

Es un prototipo frontend. Los datos se guardan en el navegador mediante `localStorage`; no existe una base de datos remota ni un servidor de autenticación.

**Frase para comenzar:**

> “Nuestro proyecto permite explorar un catálogo de vehículos y registrar solicitudes de contacto. Organizamos la interfaz en componentes React, usamos rutas para navegar y guardamos los datos localmente para demostrar los flujos de cliente y administrador.”

## 2. Qué herramientas se usaron y para qué

| Herramienta | Función en el proyecto | Cómo explicarla |
|---|---|---|
| React | Construye la interfaz mediante componentes y estado | Divide la pantalla en piezas reutilizables y actualiza lo necesario cuando cambian los datos. |
| JSX | Describe la interfaz dentro de JavaScript | Permite escribir etiquetas y expresiones como `{producto.nombre}`. |
| React Router | Gestiona páginas y navegación | Relaciona una URL con el componente que debe mostrarse. |
| Vite | Servidor de desarrollo y compilación | Permite trabajar localmente y generar la carpeta `dist`. |
| Bootstrap | Grilla, utilidades visuales y carrusel | Facilita el diseño adaptable y aporta la lógica de transición de imágenes. |
| CSS propio | Identidad visual y ajustes de tamaño | Define colores, tarjetas, ventanas, espaciados y reglas para pantallas pequeñas. |
| localStorage | Persistencia local | Conserva datos al recargar, dentro del mismo navegador y origen. |
| Vitest | Ejecuta pruebas automatizadas | Comprueba funciones e interacciones. |
| Testing Library | Prueba componentes como los usa una persona | Busca botones, campos y textos, y simula acciones. |
| jsdom | Entorno de pruebas | Simula APIs del navegador dentro de Node; no es un navegador visual real. |
| ESLint | Revisión estática | Detecta ciertos errores y problemas de código sin ejecutar la aplicación. |
| npm workspaces | Organización de packages | Permite tener la aplicación y un package dedicado a tests dentro del mismo proyecto. |

No necesitas memorizar versiones. Debes poder explicar la responsabilidad de cada herramienta.

## 3. Mapa de carpetas

```text
autozone-react/
├── package.json                  Aplicación y comandos que delegan las pruebas
├── package-lock.json             Versiones resueltas de las dependencias
├── vite.config.js                Configuración de Vite para la aplicación
├── src/
│   ├── main.jsx                  Arranque de React, Router y estilos
│   ├── App.jsx                   Rutas y estado de la sesión
│   ├── pages/                    Pantallas completas
│   ├── components/               Piezas reutilizables
│   │   └── admin/                Tablas y formularios administrativos
│   ├── hooks/useFormulario.js    Lógica compartida de formularios
│   ├── services/almacenamiento.js Acceso a los datos del navegador
│   ├── utils/                    Validaciones, precios y enlaces de contacto
│   ├── data/                     Catálogo inicial y datos de referencia
│   └── styles/                   Hojas de estilo
├── public/img/                   Imágenes exteriores e interiores
├── packages/tests/
│   ├── package.json              Package @autozone/tests
│   ├── vitest.config.js          Configuración de pruebas y cobertura
│   ├── support/                  Preparación y datos de prueba
│   ├── components/               Pruebas de componentes
│   ├── pages/                    Pruebas de páginas
│   ├── hooks/                    Pruebas del hook
│   ├── services/                 Pruebas de almacenamiento
│   ├── utils/                    Pruebas de funciones auxiliares
│   └── App.test.jsx              Pruebas de navegación y sesión
└── dist/                         Resultado generado al compilar
```

**Diferencia entre página y componente:** `Vehiculos` organiza el catálogo completo; `TarjetaVehiculo` muestra un solo auto y se reutiliza para todos.

## 4. Cómo arranca y navega la aplicación

1. `index.html` proporciona el elemento donde se montará React.
2. `main.jsx` importa Bootstrap y los estilos propios.
3. `createRoot(...).render(...)` monta la aplicación.
4. `BrowserRouter` habilita las funciones de navegación.
5. `App` muestra `Navbar`, el contenido de la ruta y `Footer`.

`StrictMode` ayuda a detectar problemas durante el desarrollo; no es una pantalla ni una herramienta de seguridad.

| Ruta | Componente o resultado |
|---|---|
| `/` | Inicio |
| `/vehiculos` | Catálogo |
| `/nosotros` | Información de la empresa |
| `/blogs` | Contenido informativo |
| `/contacto` | Formulario de contacto general |
| `/login` | Inicio de sesión |
| `/registro` | Creación de cuenta |
| `/admin` | Panel, envuelto por `RutaProtegida` |
| Cualquier ruta desconocida | Página 404 |

`Link` permite navegar dentro de la aplicación. `useNavigate` cambia de ruta desde una función, por ejemplo después de iniciar o cerrar sesión.

## 5. Los conceptos React que debes dominar

### Componentes y props

Un componente es una función que devuelve interfaz. Las **props** son datos o funciones que recibe de su componente padre.

Ejemplo real simplificado:

```jsx
<TarjetaVehiculo
    producto={producto}
    onVerDetalle={(p) => abrir(p, "detalle")}
/>
```

La tarjeta recibe el vehículo. Al hacer clic, llama a `onVerDetalle(producto)` y el padre decide qué ventana abrir. La tarjeta no necesita controlar toda la página.

### Estado con useState

El **estado** contiene información que puede cambiar y provocar un nuevo renderizado.

```jsx
const [categoria, setCategoria] = useState("Todas");
```

`categoria` es el valor actual; `setCategoria` solicita actualizarlo. El catálogo calcula de nuevo los autos visibles a partir de ese valor.

No se debe modificar directamente un arreglo del estado con operaciones como `push`. El proyecto crea nuevos arreglos con `map`, `filter` o el operador spread.

### Renderizado de listas y condiciones

- `map` convierte la lista de autos en tarjetas.
- `key={producto.id}` ayuda a React a identificar cada tarjeta entre renderizados.
- `condicion && <Componente />` muestra una parte de la interfaz cuando corresponde.
- El operador ternario permite elegir entre dos representaciones, como carrusel o imagen única.

### Estado y persistencia no son lo mismo

`useState` controla lo que se ve durante la ejecución. `localStorage` conserva información al recargar. Guardar en `localStorage` por sí solo no actualiza automáticamente el estado de todos los componentes.

Por eso, al modificar favoritos o productos, el proyecto actualiza ambos: el estado y el almacenamiento.

## 6. Flujo del catálogo: desde el clic hasta la ficha

Archivos principales: `pages/Vehiculos.jsx`, `components/TarjetaVehiculo.jsx` y `components/DetalleVehiculo.jsx`.

```text
obtenerProductos()
    → estado de Vehiculos
    → filtro de categoría
    → tarjetas mediante map
    → clic en “Ver detalles”
    → seleccionadoId + ventana = “detalle”
    → DetalleVehiculo recibe el producto seleccionado
```

`Vehiculos` guarda la categoría, los favoritos, el identificador seleccionado y el tipo de ventana. La ficha y el formulario son ventanas renderizadas condicionalmente, no páginas independientes.

El catálogo también reconoce enlaces como `/vehiculos?auto=bmw`. Al montar la página, `useSearchParams` permite leer esos parámetros y abrir la ficha. `contacto=1` permite abrir directamente el formulario.

**Favoritos:** se guarda una lista de identificadores. Si el identificador ya existe, se elimina con `filter`; si no existe, se agrega mediante `[...favoritos, id]`.

## 7. Cómo funciona el carrusel y qué se cambió

Archivos principales: `components/CarruselVehiculo.jsx`, `components/DetalleVehiculo.jsx`, `data/productosIniciales.js` y `public/img/`.

Cada auto tiene su foto principal y un arreglo `imagenesInterior`. Cada elemento contiene:

```js
{
    src: "/img/toyota/interior-gris-v2.png",
    alt: "Toyota Corolla: interior gris bicolor",
    etiqueta: "Gris bicolor"
}
```

- `src`: ubicación de la imagen. Los archivos de `public/img` se solicitan como `/img/...`.
- `alt`: descripción accesible.
- `etiqueta`: texto visible que identifica el color.

`DetalleVehiculo` reúne la foto exterior y las tres interiores. Si no hay galería, conserva una imagen única.

Dentro del carrusel:

| Elemento | Responsabilidad |
|---|---|
| `useId` | Genera una identificación para relacionar los botones con ese carrusel. |
| `useRef` | Obtiene una referencia al elemento real del DOM. |
| `useEffect` | Inicializa Bootstrap después de que exista ese elemento. |
| `new Carousel(..., { interval: false })` | Activa el comportamiento del carrusel sin avance automático. |
| `dispose()` | Libera la instancia al desmontar el componente. |
| `carousel-fade` | Aplica la transición por desvanecimiento. |
| `active` | Identifica la primera diapositiva inicial. |
| `data-bs-target` y `data-bs-slide` | Indican a Bootstrap qué carrusel controlar y en qué dirección. |
| `object-fit: contain` | Muestra las fotos completas sin deformarlas. |

React crea la estructura y Bootstrap administra la transición. No se programó un segundo índice de diapositiva en React.

**Cambios realizados:** se agregaron galerías con distintos colores para los cuatro autos; se etiquetaron las tapicerías y se reemplazaron las fotos de Mercedes y Toyota por vistas con el volante a la izquierda. Las versiones generadas con IA fueron retiradas de las galerías activas.

Las imágenes son referencias de distintas versiones y mercados. El Audi usa referencias de años anteriores, aclaradas en la ficha. No afirmes que todas las imágenes acreditan exactamente el modelo y equipamiento anunciado. Las fuentes están registradas en `INTERIORES.md`, `interiores-fuentes.json` y los archivos de fuentes del BMW.

## 8. Formularios: cómo se evita repetir lógica

`useFormulario` centraliza tres estados: `valores`, `errores` y `validado`.

1. `manejarCambio` lee el `name` del campo para saber qué propiedad modificar.
2. En un checkbox usa `checked`; en los otros campos utiliza `value`.
3. Al enviar, `preventDefault()` evita la recarga del navegador.
4. `validarTodo()` ejecuta la función de validación recibida.
5. Si hay errores, se muestran y no se guarda la solicitud.
6. Después del primer intento de envío, se valida mientras la persona escribe.

`CampoFormulario` reutiliza la presentación de etiquetas, campos y mensajes. El hook reutiliza la lógica. Son responsabilidades diferentes.

Las reglas están en `utils/validaciones.js`: correo, nombre, teléfono, contraseñas, productos y usuarios. El RUN del formulario administrativo de usuarios se valida con módulo 11. No todos los formularios piden RUN.

**Por qué separarlas:** las funciones de validación pueden probarse sin renderizar una página. Por ejemplo, `validarCorreo("incorrecto")` devuelve un mensaje de error y un correo válido devuelve una cadena vacía.

## 9. Solicitudes, WhatsApp y llamadas

```text
ContactoVendedor
    → useFormulario + validarConsulta
    → guardarMensaje("solicitud", datos)
    → localStorage
    → Admin / Solicitudes
    → Pendiente o Atendida
```

El formulario prepara un mensaje con el vehículo y el precio. Puede recordar nombre, correo y teléfono, y registrar si el cliente necesita financiamiento.

La solicitud recibe un identificador, fecha y estado `Pendiente`. El administrador puede cambiarla a `Atendida` y viceversa.

`crearEnlaceWhatsApp` usa `encodeURIComponent` para incluir correctamente espacios y caracteres especiales en el enlace. `crearEnlaceLlamada` construye un enlace `tel:`.

**Límite real:** guardar la solicitud no envía un correo ni avisa a un vendedor remoto. WhatsApp abre una aplicación externa con un mensaje preparado; la persona decide enviarlo. El formulario de recuperación de contraseña también es una simulación: valida el correo y muestra un mensaje, pero no envía instrucciones.

## 10. Datos, sesión y panel de administración

### Almacenamiento

`services/almacenamiento.js` reúne las lecturas y escrituras. `JSON.stringify` convierte objetos a texto para guardarlos y `JSON.parse` reconstruye los datos al leerlos.

Las claves separan productos, usuarios, sesión, mensajes, contacto recordado y favoritos. Si la lectura de JSON falla, la función `leer` devuelve un valor por defecto.

El catálogo inicial se utiliza cuando no existe una lista válida guardada. Cuando ya existe, se combinan los datos iniciales con los guardados. Los cambios administrativos prevalecen y los campos nuevos que faltaban se incorporan.

También se reconocen rutas antiguas de imágenes para sustituirlas por las nuevas sin borrar precios, usuarios o fotos personalizadas. Esto resolvió que un navegador con datos previos siguiera mostrando galerías antiguas.

### Inicio de sesión

`Login` valida el formulario y llama a `autenticar`. Si encuentra un usuario, avisa a `App` mediante `onLogin`. `App` actualiza su estado y guarda la sesión.

La copia guardada como sesión no incluye la contraseña, pero las contraseñas de los usuarios sí están en los datos locales. Por eso esto no debe presentarse como autenticación segura de producción.

`RutaProtegida` comprueba que exista un usuario y que su `tipoUsuario` coincida con el rol exigido. Si no cumple, redirige a `/login`. Es un control de interfaz del frontend; una aplicación real necesita comprobar permisos en un servidor.

### CRUD administrativo

CRUD significa crear, leer, actualizar y eliminar. En `Admin`:

- Crear: agrega un objeto nuevo al arreglo.
- Leer: presenta las listas en tablas.
- Actualizar: usa `map` para reemplazar únicamente el registro correspondiente.
- Eliminar: confirma la acción y usa `filter` para excluir el registro.

Cada operación actualiza el estado y el almacenamiento. Las solicitudes tienen además un flujo de cambio de estado.

## 11. Separación de los tests en su propio package

Antes, las pruebas estaban junto a los archivos de aplicación, y la configuración de Vitest compartía `vite.config.js`.

Se trasladaron las pruebas a `packages/tests`, conservando una estructura por componentes, páginas, servicios, hooks y utilidades. También se trasladaron el archivo de preparación y los datos de prueba a `support`.

El nuevo package se llama `@autozone/tests` y tiene su propio `package.json`, dependencias de pruebas y configuración de Vitest. Se ajustaron las rutas de importación para que los tests sigan probando el código real de `src`, sin duplicarlo.

La raíz declara:

```json
"workspaces": ["packages/tests"]
```

Los comandos de la raíz delegan en ese package. Se conserva un único `package-lock.json` para el conjunto. npm puede compartir físicamente dependencias en `node_modules`; la separación es de organización y responsabilidades, no una garantía de aislamiento físico.

La configuración utiliza una raíz absoluta calculada desde el archivo de Vitest para que los patrones apunten a los mismos archivos al ejecutar desde distintos directorios.

## 12. Qué comprueban las pruebas

- Validaciones y formato de precios: entradas válidas e inválidas.
- Almacenamiento: datos iniciales, sesiones, mensajes y persistencia.
- Formularios: errores, eventos y resultado del envío.
- Componentes: textos, props, botones e interacciones.
- Navegación: rutas, acceso administrativo y página desconocida.
- Carruseles: avance, retroceso, etiquetas y actualización de fotos antiguas.

Una prueba suele seguir tres pasos: **preparar, actuar y comprobar**.

Ejemplo didáctico basado en las pruebas del carrusel:

```jsx
render(<DetalleVehiculo producto={producto} onCerrar={() => {}} onContactar={() => {}} />);
fireEvent.click(screen.getByRole("button", { name: "Foto siguiente" }));
await waitFor(() => {
    expect(screen.getByAltText(foto.alt).closest(".carousel-item")).toHaveClass("active");
});
```

Se espera porque la transición no tiene por qué finalizar inmediatamente después del clic. `vi.fn` crea funciones simuladas y `vi.spyOn` permite observar llamadas. Después de cada prueba se limpia la interfaz y el almacenamiento local para evitar contaminación entre casos.

**Cobertura:** mide qué partes del código ejecutaron los tests. No equivale a ausencia de errores. Las pruebas en jsdom tampoco demuestran por sí solas que el diseño se vea bien en un móvil real.

## 13. Comandos que debes saber explicar

Ejecuta los comandos dentro de la carpeta `autozone-react`, donde está el `package.json` principal.

```bash
npm ci               # instala lo registrado en package-lock.json
npm run dev          # inicia el servidor de desarrollo
npm test             # pruebas en modo observador
npm run test:run      # ejecuta la suite una vez
npm run coverage     # ejecuta pruebas y genera el reporte
npm run lint         # revisión estática del código
npm run build        # genera dist/
npm run preview      # sirve la compilación para revisarla localmente
```

El reporte HTML se genera en `packages/tests/coverage/index.html`. `preview` no publica la web en Internet. Para desplegar una SPA, el hosting debe resolver sus rutas hacia `index.html`.

Usa la URL que muestre Vite; el puerto habitual puede cambiar si está ocupado.

## 14. Guion sugerido para una exposición de 10 minutos

| Tiempo | Tema | Qué mostrar |
|---|---|---|
| 0:00–1:00 | Objetivo y alcance | Inicio y catálogo; explicar que se generan contactos. |
| 1:00–2:00 | Tecnologías y estructura | Árbol de carpetas y responsabilidades. |
| 2:00–3:30 | Componentes, props y estado | Tarjeta, filtro y apertura de ficha. |
| 3:30–4:30 | Carrusel | Colores, controles y estructura de datos. |
| 4:30–6:00 | Formularios y solicitudes | Error de validación y envío válido. |
| 6:00–7:30 | Sesión y administración | Acceso al panel y solicitud atendida. |
| 7:30–9:00 | Package de pruebas | Carpetas, una prueba y resultado de la suite. |
| 9:00–10:00 | Límites y mejoras | Persistencia local y pasos para una versión real. |

**Transiciones que puedes utilizar:**

> “Ahora que vimos lo que hace la página, voy a mostrar cómo se distribuyen sus responsabilidades en el código.”

> “Este clic cambia el estado del componente padre. React vuelve a renderizar y muestra la ficha del vehículo seleccionado.”

> “Para evitar repetir la validación en cada formulario, la lógica común se concentró en un hook y las reglas se separaron en funciones.”

> “Finalmente, las pruebas se organizaron como un package propio que sigue importando la aplicación real.”

## 15. Demostración práctica para ensayar

1. Inicia la aplicación y entra al catálogo.
2. Selecciona la categoría Híbrido y explica `filter`; vuelve a Todas.
3. Marca un favorito, recarga y muestra que se conserva.
4. Abre una ficha y recorre sus tres interiores. Explica datos, componente y Bootstrap.
5. Abre Contactar vendedor e intenta enviar sin completar los campos.
6. Completa nombre, correo, teléfono y mensaje con datos ficticios. Envía la solicitud.
7. Inicia sesión con la cuenta de demostración: `admin@duoc.cl` / `123456`.
8. Abre Solicitudes, encuentra la consulta y márcala como Atendida.
9. Muestra la edición de un producto de demostración y guarda un cambio sencillo.
10. Cierra sesión y visita `/admin` para mostrar la redirección.
11. En la terminal, ejecuta `npm run test:run` y explica el resultado.

Usa el mismo navegador y origen para cliente y administrador: los datos no se comparten entre navegadores, dispositivos o puertos diferentes. Ensaya con datos ficticios y conserva cualquier información que necesites antes de limpiar el almacenamiento.

## 16. Preguntas probables y respuestas breves

**¿Por qué React?** Porque permite organizar la interfaz en componentes reutilizables y relacionar su presentación con el estado.

**¿Qué diferencia hay entre props y estado?** Las props llegan desde el padre; el estado pertenece al componente y puede cambiar durante su ejecución.

**¿Por qué no hay cuatro componentes de carrusel?** La estructura es la misma. Un componente reutilizable recibe diferentes imágenes para cada vehículo.

**¿Por qué usar useEffect en el carrusel?** Bootstrap necesita un elemento del DOM ya montado. El efecto lo inicializa y su limpieza libera la instancia.

**¿Para qué sirve useRef?** Para mantener una referencia al elemento real sin usarla como estado visual ni provocar renderizados al cambiarla.

**¿Por qué dispose?** Para liberar recursos y manejadores de la instancia cuando se cierra la ficha; evita dejar instancias activas sin necesidad.

**¿Bootstrap reemplaza a React?** No. React construye la interfaz y administra el estado de la aplicación; Bootstrap aporta estilos y el comportamiento específico del carrusel.

**¿Dónde están los datos?** En localStorage. Los datos iniciales se encuentran en archivos JavaScript, pero las modificaciones se guardan en el navegador.

**¿La sesión es segura?** Es una simulación local. No hay autenticación ni autorización verificadas por un servidor.

**¿Se envía un correo al contactar?** No. Se guarda una solicitud local. WhatsApp y teléfono son enlaces externos independientes.

**¿Qué aporta el package de tests?** Separa archivos, configuración y dependencias de pruebas, manteniendo comandos cómodos desde la raíz.

**¿Por qué hay pruebas de interfaz y de funciones?** Porque las reglas pueden ser correctas y aun así estar mal conectadas a botones, campos o rutas.

**¿Qué pasa con imágenes antiguas guardadas?** El servicio reconoce las rutas antiguas incluidas por el proyecto y las sustituye, conservando los demás datos y las fotos personalizadas.

**¿Qué mejorarías para producción?** Backend y base de datos, autenticación segura, permisos del lado servidor, envío real de notificaciones, gestión de imágenes y comprobaciones visuales en navegadores reales.

## 17. Orden recomendado para estudiar el código

1. `src/main.jsx` y `src/App.jsx`: arranque, rutas y sesión.
2. `src/data/productosIniciales.js`: estructura de un vehículo.
3. `src/pages/Vehiculos.jsx`: estado, filtrado, favoritos y ventanas.
4. `src/components/TarjetaVehiculo.jsx` y `DetalleVehiculo.jsx`: props y eventos.
5. `src/components/CarruselVehiculo.jsx`: integración de Bootstrap con el ciclo de vida.
6. `src/hooks/useFormulario.js` y `src/utils/validaciones.js`: formularios y reglas.
7. `src/services/almacenamiento.js`: persistencia, sesión y compatibilidad de datos.
8. `src/pages/Admin.jsx` y `src/components/RutaProtegida.jsx`: administración y rol.
9. `packages/tests/components/CarruselVehiculo.test.jsx`: ejemplos de interacciones y migración de fotos.
10. Ambos `package.json` y `packages/tests/vitest.config.js`: organización del workspace.

Después de leer cada archivo, explícalo en voz alta: **qué recibe, qué estado tiene, qué devuelve y qué sucede cuando el usuario actúa**. Si puedes seguir un clic desde la pantalla hasta el almacenamiento y de vuelta a la interfaz, ya comprendes el flujo central del proyecto.
