# Estrategia de Prueba Sprint 2

## Objetivo

Garantizar que las funcionalidades críticas relacionadas con:
- [HU02 - Consultar la información detallada de un álbum](https://github.com/AlejandroForeroG/moviles-proyecto/wiki/HU02)
- [HU03 - Consultar el listado de artistas](https://github.com/AlejandroForeroG/moviles-proyecto/wiki/HU03)
- [HU10 - Historia de usuario detallada](https://github.com/AlejandroForeroG/moviles-proyecto/wiki/HU10)

funcionen correctamente y cumplan con los criterios de aceptación establecidos.

## Alcance

Pruebas automatizadas implementadas en el repositorio:
- **Instrumented (Espresso + Hilt)**: tests que corren en emulador/dispositivo `app/src/androidTest`.
- **Unit (Robolectric + HiltTestApplication)**: tests que corren en JVM `app/src/test`.

## Análisis de desempeño

La aplicación utiliza Hilt como framework de inyección de dependencias, lo cual se evidencia en la anotación `@HiltAndroidApp` en la clase `VynilsApplication`. Esta implementación garantiza una gestión eficiente de las dependencias a lo largo del ciclo de vida de la aplicación, reduciendo el acoplamiento entre componentes y facilitando la inicialización lazy de objetos pesados.

### Manejo de Hilos y Concurrencia

El proyecto implementa Kotlin Coroutines para la gestión de operaciones asíncronas, permitiendo un manejo eficiente de hilos sin bloquear el hilo principal de la UI. Esto es fundamental para las llamadas a la API y consultas a la base de datos, garantizando una experiencia de usuario fluida y responsiva.

### Persistencia de Datos

La aplicación utiliza Room como capa de persistencia local para almacenar los detalles de álbumes previamente consultados. Esta estrategia de caché implementa un patrón de consulta híbrido: primero verifica si los datos existen localmente en Room y, solo si no están disponibles, realiza la petición al API remoto. Esto reduce significativamente el consumo de datos, mejora los tiempos de respuesta y permite funcionalidad offline parcial.

### Carga de Imágenes

Coil se emplea como biblioteca de carga de imágenes, optimizando el consumo de memoria mediante técnicas de caché en disco y memoria, además de realizar el redimensionamiento automático de imágenes según las dimensiones de las vistas. Esto previene OutOfMemoryErrors y mejora el rendimiento general de la interfaz gráfica.

## Componentes de la estrategia

### 1. Tipos de pruebas
- **Tests instrumentados (Espresso + Hilt)**: validar UI real en emulador/dispositivo.
- **Tests unitarios con Robolectric + Hilt**: validar lógica y navegación en JVM sin emulador.

### 2. Fixtures / Stubs
- **TestAlbumModule** (existe en `app/src/androidTest/.../di/TestAlbumModule.kt` y en `app/src/test/.../di/TestAlbumModule.kt`) — implementa un servicio de API falso con una lista in-memory que incluye datos completos de álbumes para `getAllAlbums()` y `getAlbumById(id)`. Esto permite determinismo en los tests.
- **Mock de ResponseAlbum**: datos predefinidos con todos los campos requeridos (id, nombre, cover, fecha de lanzamiento, descripción, género, productora).

### 3. Entorno
- Para instrumented tests: emulador o dispositivo Android.
- Para unit tests Robolectric: JDK + gradle.

### 4. Calidad
- Build limpio (gradle build).
- Lint.
- Tests unitarios (Robolectric) pasan.
- Tests instrumentados pasan en emulador.
- Se adjuntan evidencias de resultados de la estrategia de pruebas.

## Historias de Usuario (HU) cubiertas

### HU02 - Consultar la información detallada de un álbum

**Objetivo HU**: El usuario puede acceder a la página de detalle de un álbum para ver toda su información completa y regresar a la lista de álbumes.

**Tests automatizados implementados**:

#### `app/src/androidTest/java/com/proyecto/uniandes/vynils/ConsultarAlbumDetalleTestInstrumentedTest.kt`

**¿Qué valida?**
- Navegación desde lista de álbumes hacia pantalla de detalle al hacer click en un álbum.
- Que todos los campos del álbum se muestren correctamente:
  - Nombre del álbum (`tv_album_name`)
  - Cover (`iv_album_cover` - imagen visible)
  - Fecha de lanzamiento (`tv_release_date`)
  - Descripción (`tv_description`)
  - Género (`tv_genre`)
  - Productora (`tv_producer`)
- Que el botón de retroceso (`ib_back`) funciona correctamente y regresa a la lista de álbumes.
- Que se puede navegar al detalle de múltiples álbumes correctamente.
- Que el panel de carga (`loading_panel`) se muestra y oculta adecuadamente.

#### `app/src/test/java/com/proyecto/uniandes/vynils/ConsultarAlbumDetalleTest.kt` (Robolectric)

**¿Qué valida?**
- Navegación mediante NavController en JVM.
- Visualización correcta de datos del álbum sin emulador.
- Comportamiento del botón de retroceso.
- Navegación secuencial a través de múltiples álbumes.

### Para cada test: pasos resumidos y expectativas

#### `ConsultarAlbumDetalleTestInstrumentedTest.albumDetailFragmentIsOpenedWhenAlbumIsClicked`

**Pasos:**
1. Guarda usuario `USUARIO` en repo de usuario (fixture).
2. Lanza MainActivity.
3. Espera carga de lista (~1000ms).
4. Hace scroll a posición 0 del RecyclerView.
5. Click en el primer álbum de la lista.
6. Espera navegación (~500ms).
7. Verifica que NavController apunta a `albumDetailFragment`.

**Esperado:**
1. La aplicación navega correctamente a la pantalla de detalle del álbum seleccionado.

#### `ConsultarAlbumDetalleTestInstrumentedTest.albumDetailFragmentDisplaysCorrectAlbumData`

**Pasos:**
1. Guarda usuario `USUARIO`.
2. Lanza MainActivity y espera carga (~1000ms).
3. Hace scroll y click en el primer álbum.
4. Espera navegación y carga de datos (~1000ms).
5. Verifica contenido de todos los campos mediante Espresso:
   - `tv_album_name`: "Buscando América"
   - `tv_genre`: "Salsa"
   - `tv_release_date`: "1984-08-01"
   - `tv_producer`: "Elektra"
   - `tv_description`: está visible (isDisplayed)

**Esperado:**
1. Todos los datos del primer álbum mock se muestran correctamente en la UI.

#### `ConsultarAlbumDetalleTestInstrumentedTest.albumDetailFragmentDisplaysCoverImage`

**Pasos:**
1. Guarda usuario `USUARIO`.
2. Lanza MainActivity y navega a detalle del primer álbum.
3. Espera navegación y carga (~1000ms).
4. Verifica que `iv_album_cover` está visible (isDisplayed).
5. Verifica que `iv_album_cover` tiene visibilidad efectiva VISIBLE.

**Esperado:**
1. La imagen del cover se muestra correctamente en el ImageView.

#### `ConsultarAlbumDetalleTestInstrumentedTest.backButtonNavigatesBackToAlbumFragment`

**Pasos:**
1. Guarda usuario `USUARIO`.
2. Lanza MainActivity y navega a detalle del primer álbum.
3. Espera navegación (~500ms).
4. Verifica que está en `albumDetailFragment`.
5. Hace click en botón de retroceso (`ib_back`).
6. Espera navegación de regreso (~500ms).
7. Verifica que NavController apunta a `navigation_album`.

**Esperado:**
1. El botón de retroceso regresa correctamente a la pantalla de lista de álbumes.

#### `ConsultarAlbumDetalleTestInstrumentedTest.allAlbumsCanBeViewedIndividually`

**Pasos:**
1. Guarda usuario `USUARIO`.
2. Lanza MainActivity y espera carga (~1000ms).
3. Define datos esperados:
   - Nombres: ["Buscando América", "Poeta del pueblo", "A Day at the Races"]
   - Géneros: ["Salsa", "Regional Mexicano", "Rock"]
4. Para cada uno de los 3 álbumes (índices 0 a 2):
   - Hace scroll a la posición i
   - Click en el álbum
   - Espera carga (~1000ms)
   - Verifica nombre y género del álbum
   - Click en botón de retroceso
   - Espera regreso a lista (~500ms)

**Esperado:**
1. Se puede navegar exitosamente al detalle de cada uno de los 3 álbumes mock.
2. Cada álbum muestra su nombre y género correctos.
3. La navegación de regreso funciona para cada álbum.

#### `ConsultarAlbumDetalleTestInstrumentedTest.loadingPanelIsShownWhileFetchingAlbumDetail`

**Pasos:**
1. Guarda usuario `USUARIO`.
2. Lanza MainActivity y navega a detalle del primer álbum.
3. Espera carga completa (~1000ms).
4. Verifica estado final de los componentes:
   - `loading_panel`: visibilidad GONE
   - `nsv_content`: visibilidad VISIBLE

**Esperado:**
1. El panel de carga se oculta después de cargar los datos.
2. El contenido del álbum es visible una vez completada la carga.

#### (Robolectric) `ConsultarAlbumDetalleTest.albumDetailFragmentIsOpenedWhenAlbumIsClicked`

**Pasos:**
1. Inicializa con HiltTestApplication y guarda usuario `USUARIO`.
2. Lanza MainActivity con ActivityScenario.
3. Espera mediante `waitForCondition` hasta que RecyclerView tenga items.
4. Hace scroll a posición 0 y ejecuta performClick() en la vista del primer item.
5. Espera mediante `waitForCondition` hasta que NavController apunte a `albumDetailFragment`.
6. Verifica mediante assertion que el destino actual es `albumDetailFragment`.

**Esperado:**
1. La navegación al detalle funciona correctamente en JVM sin emulador.

#### (Robolectric) `ConsultarAlbumDetalleTest.albumDetailFragmentDisplaysCorrectAlbumData`

**Pasos:**
1. Lanza MainActivity, espera items en RecyclerView y navega al detalle.
2. Espera navegación a `albumDetailFragment`.
3. Espera mediante `waitForCondition` hasta que `tv_album_name` tenga texto.
4. Verifica mediante findViewById y assertEquals:
   - `tv_album_name`: "Buscando América"
   - `tv_genre`: "Salsa"
   - `tv_release_date`: "1984-08-01"
   - `tv_producer`: "Elektra"
   - `tv_description`: no nulo (assertNotNull)

**Esperado:**
1. Todos los campos muestran los datos correctos del álbum mock en Robolectric.

#### (Robolectric) `ConsultarAlbumDetalleTest.albumDetailFragmentDisplaysCoverImage`

**Pasos:**
1. Navega al detalle del primer álbum.
2. Espera hasta que `iv_album_cover` exista.
3. Verifica que ImageView no es nulo (assertNotNull).
4. Verifica que visibilidad es VISIBLE.

**Esperado:**
1. El ImageView del cover está presente y visible en Robolectric.

#### (Robolectric) `ConsultarAlbumDetalleTest.backButtonNavigatesBackToAlbumFragment`

**Pasos:**
1. Navega al detalle del primer álbum.
2. Espera hasta que NavController apunte a `albumDetailFragment`.
3. Espera hasta que `ib_back` exista.
4. Ejecuta performClick() en el botón de retroceso.
5. Espera mediante `waitForCondition` hasta que NavController apunte a `navigation_album`.
6. Verifica que el destino actual es `navigation_album`.

**Esperado:**
1. El botón de retroceso navega correctamente de regreso a la lista en Robolectric.

#### (Robolectric) `ConsultarAlbumDetalleTest.allAlbumsCanBeViewedIndividually`

**Pasos:**
1. Espera hasta que RecyclerView tenga exactamente 3 items.
2. Define álbumes esperados (mismo arreglo que en instrumented test).
3. Para cada índice de 0 a 2:
   - Scroll a posición, click en item
   - Espera navegación a detalle
   - Espera que `tv_album_name` tenga texto
   - Verifica nombre y género con assertEquals (incluye mensaje descriptivo)
   - Espera hasta que `ib_back` exista
   - Click en back
   - Espera regreso a `navigation_album`

**Esperado:**
1. Los 3 álbumes pueden navegarse secuencialmente en Robolectric.
2. Cada uno muestra sus datos correctos.
3. La navegación de ida y vuelta funciona para todos.

#### (Robolectric) `ConsultarAlbumDetalleTest.loadingPanelIsShownWhileFetchingAlbumDetail`

**Pasos:**
1. Navega al detalle del primer álbum.
2. Espera hasta que `loading_panel` y `nsv_content` existan.
3. Espera hasta que `nsv_content` tenga visibilidad VISIBLE.
4. Verifica que `loading_panel` tiene visibilidad GONE.

**Esperado:**
1. El estado final muestra contenido visible y loading oculto en Robolectric.

### HU03 - Consultar Catálogo de Artistas

Objetivo: Como usuario visitante quiero explorar el listado de artistas para descubrir artistas y navegar sus álbumes.

Tests automatizados implementados:

Instrumentadas y Unitarias (Espresso/Robolectric)

#### `artistFragmentIsDisplayedByNavigation`

- Navega a la pestaña de artistas usando la barra de navegación inferior.
- Verifica que el fragmento de artistas se muestra y el RecyclerView de artistas es visible.

### `artistsAreLoadedAndDisplayed`

- Navega a la pestaña de artistas.
- Verifica que el RecyclerView está presente y contiene exactamente 3 artistas mock.
- Comprueba que "Shakira" aparece en la lista.

#### `verifySpecificArtistsData`

- Navega a la pestaña de artistas.
- Verifica que los nombres "Shakira", "Juanes" y "Carlos Vives" están presentes en la lista.

#### `fabIsVisibleForColeccionista`

- Inicia sesión como coleccionista.
- Navega a la pestaña de artistas.
- Verifica que el botón flotante (FAB) para agregar artista es visible para coleccionistas.

#### `fabIsHiddenForUsuario`

- Inicia sesión como usuario regular.
- Navega a la pestaña de artistas.
- Verifica que el FAB para agregar artista está oculto para usuarios regulares.


### HU10 - Agregar Artistas Favoritos

Objetivo: Como coleccionista quiero poder agregar artistas para que otros vean mis recomendaciones y gustos.

Tests automatizados implementados:

Instrumentadas y Unitarias (Espresso/Robolectric)

#### `createArtistFormShowsErrorsWhenFieldsEmpty`

- Inicia sesión como coleccionista.
- Navega a la pestaña de artistas.
- Abre la pantalla de creación de artista (FAB).
- Intenta crear un artista con todos los campos vacíos.
- Verifica que se muestran los mensajes de error en cada campo obligatorio:
- Nombre: "El nombre es obligatorio"
- Descripción: "La descripción es obligatoria"
- Fecha de nacimiento: "La fecha de nacimiento es obligatoria"
- URL de imagen: "Ingrese una URL válida"

#### `createArtistAddsArtistToListAndShowsImagePreview`

- Inicia sesión como coleccionista.
- Navega a la pestaña de artistas.
- Abre la pantalla de creación de artista (FAB).
- Completa todos los campos con datos válidos, incluyendo una URL de imagen válida.
- Verifica que la vista previa de la imagen se muestra correctamente.
- Crea el artista y comprueba que el nuevo nombre aparece en la lista de artistas.

## TNT (Técnicas, Niveles y Tipos) de pruebas

| Nivel | Tipo | Técnica |
|---|---|---|
| Unitarias | Positiva, Funcionales, Caja gris | Robolectric + HiltTestApplication |
| Sistema | Positivas, Funcionales, Caja negra | Espresso + Hilt |