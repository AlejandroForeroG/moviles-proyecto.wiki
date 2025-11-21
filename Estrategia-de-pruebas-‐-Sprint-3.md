# Estrategia de Prueba Sprint 3

## Objetivo

Garantizar que la funcionalidad crítica relacionada con:
- [HU04 - Consultar la información detallada de un artista](https://github.com/AlejandroForeroG/moviles-proyecto/wiki/HU04)

funcione correctamente y cumpla con los criterios de aceptación establecidos.

## Alcance

Pruebas automatizadas implementadas en el repositorio:
- **Instrumented (Espresso + Hilt)**: tests que corren en emulador/dispositivo `app/src/androidTest`.
- **Unit (Robolectric + HiltTestApplication)**: tests que corren en JVM `app/src/test`.

## Análisis de desempeño

La aplicación utiliza Hilt como framework de inyección de dependencias, lo cual se evidencia en la anotación `@HiltAndroidApp` en la clase `VynilsApplication`. Esta implementación garantiza una gestión eficiente de las dependencias a lo largo del ciclo de vida de la aplicación, reduciendo el acoplamiento entre componentes y facilitando la inicialización lazy de objetos pesados.

### Manejo de Hilos y Concurrencia

El proyecto implementa Kotlin Coroutines para la gestión de operaciones asíncronas, permitiendo un manejo eficiente de hilos sin bloquear el hilo principal de la UI. Esto es fundamental para las llamadas a la API y consultas a la base de datos, garantizando una experiencia de usuario fluida y responsiva.

### Persistencia de Datos

La aplicación utiliza Room como capa de persistencia local para almacenar los detalles de artistas previamente consultados. Esta estrategia de caché implementa un patrón de consulta híbrido: primero verifica si los datos existen localmente en Room y, solo si no están disponibles, realiza la petición al API remoto. Esto reduce significativamente el consumo de datos, mejora los tiempos de respuesta y permite funcionalidad offline parcial.

### Carga de Imágenes

Coil se emplea como biblioteca de carga de imágenes, optimizando el consumo de memoria mediante técnicas de caché en disco y memoria, además de realizar el redimensionamiento automático de imágenes según las dimensiones de las vistas. Esto previene OutOfMemoryErrors y mejora el rendimiento general de la interfaz gráfica.

## Componentes de la estrategia

### 1. Tipos de pruebas
- **Tests instrumentados (Espresso + Hilt)**: validar UI real en emulador/dispositivo.
- **Tests unitarios con Robolectric + Hilt**: validar lógica y navegación en JVM sin emulador.

### 2. Fixtures / Stubs
- **FakeBindAPI** (existe en `app/src/androidTest/.../di/FakeBindAPI.kt` y en `app/src/test/.../di/FakeBindAPI.kt`) — implementa un servicio de API falso con una lista in-memory que incluye datos completos de artistas para `getAllArtist()` y `getArtistById(id)`. Esto permite determinismo en los tests.
- **Mock de ResponseArtist**: datos predefinidos con todos los campos requeridos (id, nombre, imagen, descripción, fecha de nacimiento).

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

### HU04 - Consultar la información detallada de un artista

**Objetivo HU**: El usuario puede acceder a la página de detalle de un artista para ver toda su información completa y regresar a la lista de artistas.

**Tests automatizados implementados**:

#### `app/src/androidTest/java/com/proyecto/uniandes/vynils/ConsultarArtistaDetalleInstrumentedTest.kt`

**¿Qué valida?**
- Navegación desde lista de artistas hacia pantalla de detalle al hacer click en un artista.
- Que todos los campos del artista se muestren correctamente:
  - Nombre del artista (`tv_artist_name`)
  - Imagen (`iv_artist_image` - imagen visible)
  - Fecha de nacimiento (`tv_birth_date`)
  - Descripción (`tv_description`)
- Que el botón de retroceso (back button del sistema) funciona correctamente y regresa a la lista de artistas.
- Que se puede navegar al detalle de múltiples artistas correctamente.
- Que el panel de carga (`loading_panel`) se muestra y oculta adecuadamente.

#### `app/src/test/java/com/proyecto/uniandes/vynils/ConsultarArtistaDetalleTest.kt` (Robolectric)

**¿Qué valida?**
- Navegación mediante NavController en JVM.
- Visualización correcta de datos del artista sin emulador.
- Comportamiento del botón de retroceso.
- Navegación secuencial a través de múltiples artistas.

### Para cada test: pasos resumidos y expectativas

#### `ConsultarArtistaDetalleInstrumentedTest.artistDetailFragmentIsOpenedWhenArtistIsClicked`

**Pasos:**
1. Guarda usuario `USUARIO` en repo de usuario (fixture).
2. Lanza MainActivity.
3. Navega al fragmento de artistas mediante NavController (`navigation_artist`).
4. Espera carga de lista (~1000ms).
5. Hace scroll a posición 0 del RecyclerView de artistas.
6. Click en el primer artista de la lista.
7. Espera navegación (~500ms).
8. Verifica que NavController apunta a `artistDetailFragment`.

**Esperado:**
1. La aplicación navega correctamente a la pantalla de detalle del artista seleccionado.

#### `ConsultarArtistaDetalleInstrumentedTest.artistDetailFragmentDisplaysCorrectArtistData`

**Pasos:**
1. Guarda usuario `USUARIO`.
2. Lanza MainActivity y navega al fragmento de artistas (~1000ms).
3. Hace scroll y click en el primer artista.
4. Espera navegación y carga de datos (~1000ms).
5. Verifica contenido de todos los campos mediante Espresso:
   - `tv_artist_name`: "Shakira"
   - `tv_birth_date`: "1977-02-02"
   - `tv_description`: "Cantante y compositora colombiana"

**Esperado:**
1. Todos los datos del primer artista mock se muestran correctamente en la UI.

#### `ConsultarArtistaDetalleInstrumentedTest.artistDetailFragmentDisplaysArtistImage`

**Pasos:**
1. Guarda usuario `USUARIO`.
2. Lanza MainActivity y navega a detalle del primer artista.
3. Espera navegación y carga (~1000ms).
4. Verifica que `iv_artist_image` está visible (isDisplayed).
5. Verifica que `iv_artist_image` tiene visibilidad efectiva VISIBLE.

**Esperado:**
1. La imagen del artista se muestra correctamente en el ImageView en la parte superior.

#### `ConsultarArtistaDetalleInstrumentedTest.backButtonNavigatesBackToArtistFragment`

**Pasos:**
1. Guarda usuario `USUARIO`.
2. Lanza MainActivity y navega a detalle del primer artista.
3. Espera navegación (~500ms).
4. Verifica que está en `artistDetailFragment`.
5. Presiona el botón back del sistema (pressBack).
6. Espera navegación de regreso (~500ms).
7. Verifica que NavController apunta a `navigation_artist`.

**Esperado:**
1. El botón de retroceso del sistema regresa correctamente a la pantalla de lista de artistas.

#### `ConsultarArtistaDetalleInstrumentedTest.allArtistsCanBeViewedIndividually`

**Pasos:**
1. Guarda usuario `USUARIO`.
2. Lanza MainActivity y navega a artistas (~1000ms).
3. Define datos esperados:
   - Nombres: ["Shakira", "Juanes", "Carlos Vives"]
   - Fechas de nacimiento: ["1977-02-02", "1972-08-09", "1961-08-07"]
4. Para cada uno de los 3 artistas (índices 0 a 2):
   - Hace scroll a la posición i
   - Click en el artista
   - Espera carga (~1000ms)
   - Verifica nombre y fecha de nacimiento del artista
   - Presiona back
   - Espera regreso a lista (~500ms)

**Esperado:**
1. Se puede navegar exitosamente al detalle de cada uno de los 3 artistas mock.
2. Cada artista muestra su nombre y fecha de nacimiento correctos.
3. La navegación de regreso funciona para cada artista.

#### `ConsultarArtistaDetalleInstrumentedTest.loadingPanelIsShownWhileFetchingArtistDetail`

**Pasos:**
1. Guarda usuario `USUARIO`.
2. Lanza MainActivity y navega a detalle del primer artista.
3. Espera carga completa (~1000ms).
4. Verifica estado final de los componentes:
   - `loading_panel`: visibilidad GONE
   - `nsv_content`: visibilidad VISIBLE

**Esperado:**
1. El panel de carga se oculta después de cargar los datos.
2. El contenido del artista es visible una vez completada la carga.

#### (Robolectric) `ConsultarArtistaDetalleTest.artistDetailFragmentIsOpenedWhenArtistIsClicked`

**Pasos:**
1. Inicializa con HiltTestApplication y guarda usuario `USUARIO`.
2. Lanza MainActivity con ActivityScenario.
3. Navega al fragmento de artistas mediante NavController.
4. Espera mediante `waitForCondition` hasta que RecyclerView tenga items.
5. Hace scroll a posición 0 y ejecuta performClick() en la vista del primer item.
6. Espera mediante `waitForCondition` hasta que NavController apunte a `artistDetailFragment`.
7. Verifica mediante assertion que el destino actual es `artistDetailFragment`.

**Esperado:**
1. La navegación al detalle funciona correctamente en JVM sin emulador.

#### (Robolectric) `ConsultarArtistaDetalleTest.artistDetailFragmentDisplaysCorrectArtistData`

**Pasos:**
1. Lanza MainActivity, navega a artistas, espera items en RecyclerView y navega al detalle.
2. Espera navegación a `artistDetailFragment`.
3. Espera mediante `waitForCondition` hasta que `tv_artist_name` tenga texto.
4. Verifica mediante findViewById y assertEquals:
   - `tv_artist_name`: "Shakira"
   - `tv_birth_date`: "1977-02-02"
   - `tv_description`: "Cantante y compositora colombiana" (assertNotNull y assertEquals)

**Esperado:**
1. Todos los campos muestran los datos correctos del artista mock en Robolectric.

#### (Robolectric) `ConsultarArtistaDetalleTest.artistDetailFragmentDisplaysArtistImage`

**Pasos:**
1. Navega al detalle del primer artista.
2. Espera navegación a `artistDetailFragment`.
3. Espera hasta que `iv_artist_image` exista.
4. Verifica que ImageView no es nulo (assertNotNull).
5. Verifica que visibilidad es VISIBLE.

**Esperado:**
1. El ImageView de la imagen del artista está presente y visible en Robolectric.

#### (Robolectric) `ConsultarArtistaDetalleTest.backButtonNavigatesBackToArtistFragment`

**Pasos:**
1. Navega al detalle del primer artista.
2. Espera hasta que NavController apunte a `artistDetailFragment`.
3. Ejecuta navigateUp() en el NavController.
4. Espera mediante `waitForCondition` hasta que NavController apunte a `navigation_artist`.
5. Verifica que el destino actual es `navigation_artist`.

**Esperado:**
1. El método navigateUp() del NavController navega correctamente de regreso a la lista en Robolectric.

#### (Robolectric) `ConsultarArtistaDetalleTest.allArtistsCanBeViewedIndividually`

**Pasos:**
1. Navega al fragmento de artistas.
2. Espera hasta que RecyclerView tenga exactamente 3 items.
3. Define artistas esperados:
   - Nombres: ["Shakira", "Juanes", "Carlos Vives"]
   - Fechas: ["1977-02-02", "1972-08-09", "1961-08-07"]
4. Para cada índice de 0 a 2:
   - Scroll a posición, click en item
   - Espera navegación a detalle
   - Espera que `tv_artist_name` tenga texto
   - Verifica nombre y fecha con assertEquals (incluye mensaje descriptivo)
   - Ejecuta navigateUp()
   - Espera regreso a `navigation_artist`

**Esperado:**
1. Los 3 artistas pueden navegarse secuencialmente en Robolectric.
2. Cada uno muestra sus datos correctos.
3. La navegación de ida y vuelta funciona para todos.

#### (Robolectric) `ConsultarArtistaDetalleTest.loadingPanelIsShownWhileFetchingArtistDetail`

**Pasos:**
1. Navega al detalle del primer artista.
2. Espera navegación a `artistDetailFragment`.
3. Espera hasta que `loading_panel` y `nsv_content` existan.
4. Espera hasta que `nsv_content` tenga visibilidad VISIBLE.
5. Verifica que `loading_panel` tiene visibilidad GONE.

**Esperado:**
1. El estado final muestra contenido visible y loading oculto en Robolectric.

## TNT (Técnicas, Niveles y Tipos) de pruebas

| Nivel | Tipo | Técnica |
|---|---|---|
| Unitarias | Positiva, Funcionales, Caja gris | Robolectric + HiltTestApplication |
| Sistema | Positivas, Funcionales, Caja negra | Espresso + Hilt |
