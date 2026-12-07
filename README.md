# ¿Dónde queda?

**El camino más corto entre dos lugares del campus de la UNLaM, desde el celular.**

👉 **Probá el MVP:** <https://donde-queda.unlam.workers.dev>

_¿Dónde queda?_ es una aplicación web pensada para ingresantes y estudiantes de primer año que todavía no conocen bien el campus. Elegís desde dónde salís y a dónde vas (un aula, un laboratorio, la Biblioteca, el Buffet), y la app dibuja sobre el plano el recorrido más corto, evitando los pasillos y accesos que estén cerrados y, si llueve, priorizando los tramos bajo techo.

No hace falta registrarse ni instalar nada, y la app no usa tu ubicación.

> **Esto es un MVP.** Es la primera versión funcional del producto, construida para validar la idea con usuarios reales. Algunas piezas están simuladas o simplificadas (el clima, la carga de cierres, los pisos): el detalle está en [Qué no hace (todavía)](#qué-no-hace-todavía).

---

## Cómo se usa

1. **Elegí desde dónde salís.** Una de las entradas al campus, un lugar de referencia (Biblioteca, Buffet, Gimnasio, Rectorado…) o el aula en la que estás. La app recuerda tu último punto de partida y te lo sugiere, pero te pide que lo confirmes.
2. **Buscá a dónde vas.** Podés escribir el número del aula (`121`), el nombre del lugar (`biblioteca`) un alias (`lab de física`) o el departamento (`derecho`). La búsqueda no distingue tildes ni mayúsculas y muestra el departamento y el edificio de cada resultado.
3. **Seguí la línea azul.** La ruta se calcula sola en cuanto están el origen y el destino. El mapa se encuadra para mostrarla completa y el aula de destino se pinta de rojo sobre el plano.

Para volver a empezar, tocá **Finalizar viaje**. El botón **Ayuda** explica los pasos y lo que significa cada símbolo del mapa.

## Qué hace

### Ruta más corta sobre el plano del campus

Todo parte de un plano vectorial del campus en **SVG** (`src/mapa-unlam.svg`), redibujado por el equipo. Ese mismo archivo lleva adentro, en una capa aparte, el **grafo de caminos** por los que se puede caminar:

- **Nodos:** cada `<circle>` es un punto del campus: la puerta de un aula, un cruce de pasillos, la entrada a un edificio o un acceso al campus. Son unos 670.
- **Aristas:** cada `<line>` une dos puntos vecinos por los que se puede pasar directo. Su peso es la longitud en metros, y se marca si el tramo es bajo techo o al aire libre.

Antes de compilar la app, un script extrae el grafo del SVG, lo valida (que no haya puntos sueltos ni zonas desconectadas) y lo publica como JSON. La app dibuja el plano con Leaflet y, cuando elegís origen y destino, busca el camino más corto en ese grafo con el algoritmo **A\***:

- A\* explora el grafo desde el origen, pero en lugar de avanzar a ciegas en todas las direcciones prioriza los puntos que, sumando lo ya recorrido más una estimación de lo que falta, prometen el camino más corto.
- Como estimación usa la **distancia Manhattan** (la suma de la distancia horizontal y la vertical hasta el destino). Los pasillos del plano son horizontales o verticales, así que esa estimación nunca se pasa de la distancia real y A\* siempre encuentra el camino óptimo, revisando muchos menos puntos que una búsqueda completa.
- El cálculo corre **en el navegador**, en milisegundos, sin consultar a ningún servidor.
- Se calcula con dos criterios: el que minimiza los **metros totales** y el que minimiza los **metros al aire libre** (ver [Rutas adaptadas al clima](#rutas-adaptadas-al-clima)). Los tramos cerrados se sacan del grafo antes de buscar.

El resultado es la lista de puntos del recorrido, que se dibuja como una línea sobre el plano.

- **Lugares con varias puertas:** la Biblioteca, el Gimnasio o el Rectorado tienen más de un acceso. Vos elegís el lugar y la app te lleva por la puerta que deja el mejor recorrido.
- **Primer piso:** la galería de laboratorios, el Comedor y los salones deportivos del primer piso se alcanzan por la escalera junto a la Radio.
- **Tramos al aire libre a la vista:** en el mapa se distinguen los tramos bajo techo de los que van por veredas descubiertas.

### Rutas adaptadas al clima

Casi cualquier recorrido entre departamentos pasa por un tramo al aire libre, así que la app calcula dos rutas en paralelo:

- **Más rápida:** la de menor distancia.
- **Más resguardada** (o **Techada**, si no tiene nada al aire libre): la que menos metros te hace caminar a la intemperie.

| Clima | Qué muestra la app |
| --- | --- |
| No llueve | La más rápida. |
| Llueve | Recomienda la más resguardada y deja la más rápida dibujada en gris: si la tocás, pasa a ser la elegida. |
| No se pudo consultar | Avisa, muestra las dos opciones con sus minutos y metros al aire libre, y te deja elegir. Nunca supone que no llueve. |

Si las dos rutas coinciden, se muestra una sola y se aclara que ya es techada o que es la más resguardada posible.

> El servicio de clima de esta versión es **simulado**: la app lo consulta por red como si fuera una API real, pero las respuestas (seco, lluvia, error o respuesta lenta) son archivos fijos. La interfaz del servicio está separada para poder reemplazarla por una API meteorológica real sin tocar el resto.

### Cierres temporales

Una obra, una puerta cerrada o un pasillo cortado se cargan en un archivo de cierres que se publica con la app. Cada cierre indica qué puntos o tramos cierra, el motivo y, opcionalmente, desde cuándo y hasta cuándo rige.

- El cálculo **nunca** pasa por un tramo cerrado, con cualquier criterio y cualquier clima.
- Si la ruta habitual pasaba por ahí, la app avisa: _«Evitamos un tramo cerrado: …»_.
- Los tramos cerrados se ven en el mapa con una línea roja punteada y un ícono de paso prohibido. Al tocarlos aparece el motivo.
- Si un lugar queda inaccesible desde todas las entradas del campus, aparece como **«Sin acceso ahora»** en la búsqueda, antes de pedir la ruta.
- Si no hay ningún camino posible, la app lo dice y explica por qué.

### Funciona con señal irregular

En el campus la señal de datos móviles va y viene, así que la app es una **PWA**:

- Después de la primera visita **abre sin conexión**. El plano completo, el grafo y el catálogo de lugares quedan guardados en el dispositivo.
- La ruta se calcula **100 % en el navegador**, también sin conexión.
- Si se corta la red, aparece _«Sin conexión»_ con **Reintentar**, sin borrar el origen, el destino ni la ruta que estabas mirando.
- El recorrido en curso sobrevive a una recarga o a que el sistema cierre la pestaña.
- Los cierres se piden primero a la red. Si no hay red, se usa la última copia guardada y la app avisa desde qué hora no se actualizan.
- Se puede **instalar** en la pantalla de inicio en Android e iOS.
- Cuando hay una versión nueva, la app ofrece **Actualizar**, pero nunca en medio de un recorrido.

### Pensada para el celular

- Mapa a pantalla completa con pellizcar para hacer zoom, doble toque, arrastre con inercia y botón para recentrar.
- Barra de búsqueda flotante y hoja inferior con tres alturas. En escritorio, la hoja pasa a ser un panel lateral.
- Cada capa (búsqueda, ficha, panel) se cierra con el botón **Atrás** del navegador o de Android.
- Objetivos táctiles de al menos 44 px, contraste WCAG AA y soporte de las áreas seguras de iOS. La accesibilidad se verifica automáticamente con axe.

## Cómo está hecha

```
┌──────────────────────── Navegador ────────────────────────┐
│  React + Leaflet (interfaz y mapa)                        │
│      │                                                    │
│      ├── búsqueda de lugares (índice local)               │
│      ├── A* sobre el grafo del campus ◄── cierres vigentes│
│      ├── recomendación según el clima ◄── servicio clima  │
│      └── service worker (caché sin conexión)              │
└───────────────────────────────────────────────────────────┘
                 ▲ archivos estáticos
┌────────────────┴──────────────────────────────────────────┐
│  Cloudflare Workers: app + grafo, lugares, plano, cierres │
└───────────────────────────────────────────────────────────┘
```

- **Sin backend.** Es una SPA estática: los datos del campus son archivos JSON y SVG y toda la lógica corre en el dispositivo.
- **Stack:** React 19, TypeScript, Vite, Leaflet (`react-leaflet`) y `vite-plugin-pwa`.
- **Lógica separada de la interfaz:** el cálculo de rutas, el clima, los cierres y el manejo de la conexión son módulos de TypeScript puro, sin React, en `src/src/rutas`, `clima`, `cierres` y `conexion`. Los componentes viven en `src/src/ui`.
- **Datos del campus generados a partir del plano:** el plano (`src/mapa-unlam.svg`) lleva el grafo de navegación adentro. Un pipeline (`npm run datos:build`) lo extrae, lo valida (que sea conexo, sin tramos sueltos ni ids repetidos) y genera los archivos que consume la app. Si el grafo está roto, el build se frena.
- **Pruebas:** tests unitarios con Vitest y recorridos de punta a punta con Playwright en un celular emulado (Chromium y WebKit), incluida una suite sin conexión.
- **Deploy continuo:** cada push corre lint, tipos, tests, la validación de cierres y los e2e en GitHub Actions. Un push a `main` que pasa todo se publica solo en Cloudflare Workers.

## Correrla en local

Requiere **Node 24 LTS** (fijado en `src/.nvmrc`).

```sh
cd src
npm ci
npm run dev        # http://localhost:5173
```

Otros comandos útiles:

```sh
npm test           # tests unitarios
npm run test:e2e   # recorridos con Playwright (antes: npx playwright install chromium webkit)
npm run build      # build de producción en dist/
npm run preview    # sirve el build (con el service worker activo)
```

Para probar escenarios sin esperar a que pasen de verdad:

- `?clima=lluvia` (o `seco`, `error`, `lento`) fuerza el clima simulado.
- `?ahora=2026-11-05T10:00-03:00` simula la fecha y hora, para ver cierres programados.

Más detalle técnico (scripts, estructura de carpetas, cómo cambiar el plano o cargar un cierre) en [`src/README.md`](src/README.md) y [`src/docs/cierres.md`](src/docs/cierres.md).

## Qué no hace (todavía)

- **No usa GPS** ni sigue tu posición: vos indicás desde dónde salís.
- **Pisos limitados:** el único primer piso modelado es el que se alcanza por la escalera de la Radio; el resto de los pisos superiores no está en el grafo.
- **Sin indicaciones paso a paso:** la ruta se sigue sobre el mapa.
- El **clima es simulado** y los **cierres los carga el equipo** editando un archivo del repositorio (no hay panel de administración).

## Equipo

**Summate**: Agasi Alejo, Huergo Estefanía, Naspleda Julián, Panigazzi Agustín y Rios Cristian.

Desarrollado en la materia Gestión Aplicada al Desarrollo de Software II, Ingeniería Informática, UNLaM.

- Repositorio original: <https://github.com/gadsii-unlam/gadsii-summate>
- MVP: <https://donde-queda.unlam.workers.dev>
