# Estrategia de Prueba Sprint 3

## Objetivo

Garantizar que la funcionalidad crítica relacionada con:
- [HU04 - Consultar la información detallada de un artista](https://github.com/AlejandroForeroG/moviles-proyecto/wiki/HU04)
- [HU09 - Comentar un álbum](https://github.com/AlejandroForeroG/moviles-proyecto/wiki/HU09)
- [HU15 - Agregar un álbum a un artista](https://github.com/AlejandroForeroG/moviles-proyecto/wiki/HU15)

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

### HU09 - Comentar un álbum

**Objetivo HU**: El usuario puede visualizar la sección de comentarios de un álbum y crear nuevos comentarios con una calificación asociada. Los comentarios deben aparecer listados inmediatamente después del envío, el formulario debe limpiarse tras un registro exitoso y la funcionalidad debe estar disponible tanto para el rol `COLECCIONISTA` como para el rol `USUARIO`.

**Tests automatizados implementados**:

#### `app/src/androidTest/java/com/proyecto/uniandes/vynils/AlbumCommentInstrumentedTest.kt`

**¿Qué valida?**

* Que la sección de comentarios del álbum se muestra correctamente en la pantalla de detalle.
* Que el formulario para agregar un comentario (texto, calificación y botón) es visible en el detalle del álbum.
* Que al enviar un comentario, este se agrega y aparece en la lista de comentarios.
* Que los comentarios ya existentes (si los hay) se visualizan en el `RecyclerView` sin errores.
* Que un comentario con calificación asociada se registra correctamente y la sección de comentarios se muestra en la UI.

#### `app/src/test/java/com/proyecto/uniandes/vynils/AlbumCommentTest.kt` (Robolectric)

**¿Qué valida?**

* Visibilidad del formulario de comentarios en el detalle de un álbum mediante pruebas en JVM.
* Visualización del `RecyclerView` de comentarios en la pantalla de detalle del álbum.
* Que al enviar un comentario este se agrega a la lista de comentarios (y el conteo de ítems aumenta).
* Que un comentario con calificación asignada se muestra en la lista.
* Que, después de enviar un comentario exitosamente, el campo de texto se limpia y la barra de calificación se reinicia.
* Que es posible agregar múltiples comentarios de forma secuencial y que todos se agregan correctamente.
* Que tanto el rol `COLECCIONISTA` como el rol `USUARIO` pueden agregar comentarios a un álbum.

### Para cada test: pasos resumidos y expectativas

#### `AlbumCommentInstrumentedTest.commentSectionIsDisplayedInAlbumDetail`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA` en el repositorio de usuario.
2. Lanza `MainActivity` mediante `ActivityScenario`.
3. Navega al detalle del primer álbum haciendo click en el primer elemento del `RecyclerView` de álbumes (`rv_albums`).
4. Realiza un swipe hacia arriba sobre el `NestedScrollView` de contenido (`nsv_content`) para mostrar la sección de comentarios.
5. Verifica, con Espresso, que el `RecyclerView` de comentarios (`rv_comments`) tiene visibilidad efectiva `VISIBLE`.

**Esperado:**

1. La sección de comentarios del álbum se muestra correctamente en la pantalla de detalle.

#### `AlbumCommentInstrumentedTest.addCommentFormIsVisibleInAlbumDetail`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer álbum.
3. Utiliza Espresso para localizar:
   * El campo de texto del comentario (`et_comment`).
   * La barra de calificación (`rb_rating`).
   * El botón de envío de comentario (`btn_submit_comment`).
4. Realiza `scrollTo()` sobre cada uno de estos componentes.
5. Verifica con Espresso que los tres componentes están visibles (`isDisplayed()`).

**Esperado:**

1. El formulario para agregar comentarios (texto, rating y botón) se muestra completo y es accesible en el detalle del álbum.

#### `AlbumCommentInstrumentedTest.addCommentSuccessfullyAddsCommentToList`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer álbum.
3. Desde `scenario.onActivity`, asigna una calificación (por ejemplo, `4f`) a la `RatingBar` (`rb_rating`).
4. Con Espresso:
   * Escribe el texto del comentario en `et_comment` usando `replaceText(...)` y `closeSoftKeyboard()`.
   * Pulsa el botón `btn_submit_comment` con `click()`.
5. Espera un corto tiempo para que la acción se procese.
6. Busca en la UI un `TextView` con el texto exacto del comentario y verifica que se muestra (`isDisplayed()`), realizando `scrollTo()` si es necesario.

**Esperado:**

1. Tras enviar el formulario, el nuevo comentario aparece en la lista de comentarios del álbum.

#### `AlbumCommentInstrumentedTest.existingCommentsAreDisplayedInAlbumDetail`

**Pasos:**

1. Guarda el usuario `USUARIO`.
2. Lanza `MainActivity` y navega al detalle del primer álbum.
3. Espera brevemente a que se carguen los datos.
4. Dentro de `scenario.onActivity`, obtiene el `RecyclerView` de comentarios (`rv_comments`).
5. Obtiene el adaptador y el `itemCount`.
6. Verifica que el número de ítems es mayor o igual a 0 (es decir, la lista puede estar vacía o contener comentarios, pero se accede sin errores).

**Esperado:**

1. La lista de comentarios del álbum se carga correctamente y es accesible (no hay fallos al consultar el adaptador).

#### `AlbumCommentInstrumentedTest.commentWithRatingIsDisplayedCorrectly`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer álbum.
3. Escribe un comentario en `et_comment` usando Espresso.
4. Interactúa con la `RatingBar` (`rb_rating`) haciendo `click()` para asignar una calificación.
5. Pulsa el botón `btn_submit_comment` para enviar el comentario.
6. Espera un breve tiempo.
7. Realiza `swipeUp()` sobre `nsv_content` y verifica que:
   * La sección de comentarios está visible.
   * El `RecyclerView` de comentarios (`rv_comments`) se muestra.

**Esperado:**

1. El comentario enviado con una calificación asociada se registra correctamente y la sección de comentarios (incluyendo la lista) es visible en la pantalla de detalle.

---

#### (Robolectric) `AlbumCommentTest.commentFormIsVisibleInAlbumDetail`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA` usando el `UserRepository`.
2. Lanza `MainActivity` con `ActivityScenario.launch`.
3. Navega al detalle del primer álbum ejecutando `navigateToAlbumDetail()` (scroll y click sobre el primer ítem de `rv_albums`).
4. Dentro de `scenario.onActivity`, obtiene:
   * El `EditText` del comentario (`et_comment`).
   * La `RatingBar` (`rb_rating`).
   * El botón (`btn_submit_comment`).
5. Verifica que ninguno de estos componentes es nulo y que todos se encuentran visibles (`isShown`).

**Esperado:**

1. El formulario de comentarios se renderiza correctamente en el detalle del álbum en entorno JVM.

#### (Robolectric) `AlbumCommentTest.commentsRecyclerViewIsDisplayed`

**Pasos:**

1. Guarda el usuario `USUARIO`.
2. Lanza `MainActivity` y navega al detalle del primer álbum.
3. Dentro de `scenario.onActivity`, busca el `RecyclerView` de comentarios (`rv_comments`).
4. Verifica que el `RecyclerView` no es nulo y que está visible (`isShown`).

**Esperado:**

1. La lista de comentarios (`rv_comments`) se muestra correctamente en la pantalla de detalle del álbum.

#### (Robolectric) `AlbumCommentTest.addCommentSuccessfullyAddsCommentToList`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer álbum.
3. Define un texto de comentario de prueba.
4. Dentro de `scenario.onActivity`:
   * Asigna una calificación a la `RatingBar` (`rb_rating.rating = 4f`).
   * Escribe el comentario en `et_comment` (`setText(...)`).
   * Ejecuta `performClick()` sobre `btn_submit_comment`.
5. Usa la función auxiliar `waitForCommentInRecycler(...)` para esperar hasta que el texto del comentario aparezca en algún ítem del `RecyclerView` de comentarios.
6. Finalmente, dentro de `scenario.onActivity`, obtiene el `RecyclerView` (`rv_comments`) y verifica:
   * Que no es nulo.
   * Que el adaptador tiene al menos un ítem (`itemCount >= 1`).

**Esperado:**

1. Enviar un comentario desde el detalle del álbum agrega efectivamente un nuevo elemento a la lista de comentarios.

#### (Robolectric) `AlbumCommentTest.commentWithRatingIsDisplayedCorrectly`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer álbum.
3. Define un texto de comentario que incluye una calificación.
4. Dentro de `scenario.onActivity`:
   * Asigna una calificación alta a la `RatingBar` (`rating = 5f`).
   * Escribe el comentario en `et_comment`.
   * Pulsa `btn_submit_comment`.
5. Utiliza `waitForCommentInRecycler(...)` para esperar hasta que el comentario con ese texto aparezca en el `RecyclerView` de comentarios.

**Esperado:**

1. El comentario creado con una calificación se refleja en la lista de comentarios del álbum en la prueba Robolectric.

#### (Robolectric) `AlbumCommentTest.commentFormClearsAfterSuccessfulSubmission`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer álbum.
3. Define un texto de comentario.
4. Dentro de `scenario.onActivity`:
   * Asigna una calificación (por ejemplo, `3f`) a la `RatingBar`.
   * Escribe el comentario en `et_comment`.
   * Pulsa el botón `btn_submit_comment`.
5. Espera brevemente para permitir el procesamiento.
6. Nuevamente dentro de `scenario.onActivity`:
   * Verifica que el `EditText` `et_comment` quedó vacío (`text == ""`).
   * Verifica que la `RatingBar` `rb_rating` tiene valor `0f` (rating reiniciado).

**Esperado:**

1. Después de un envío exitoso, el formulario de comentario se limpia: el texto se borra y la calificación se restablece a cero.

#### (Robolectric) `AlbumCommentTest.multipleCommentsCanBeAdded`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer álbum.
3. Dentro de `scenario.onActivity`, obtiene el conteo inicial de comentarios (`initialCount`) desde el adaptador de `rv_comments`.
4. Define una lista de comentarios, por ejemplo:
   * "Primer comentario"
   * "Segundo comentario"
   * "Tercer comentario"
5. Para cada comentario en la lista:
   * Dentro de `scenario.onActivity`, asigna una calificación incrementando (1f, 2f, 3f, ...) a `rb_rating`.
   * Escribe el texto del comentario en `et_comment`.
   * Pulsa `btn_submit_comment`.
   * Llama a `waitForCommentInRecycler(...)` para asegurar que el texto aparezca en el `RecyclerView`.
6. Luego, en un bucle con timeout, consulta repetidamente el `itemCount` del adaptador hasta que sea al menos `initialCount + número_de_comentarios` o se alcance el tiempo máximo de espera.
7. Finalmente, en `scenario.onActivity`, verifica que:
   * El `RecyclerView` no es nulo.
   * El `itemCount` final es exactamente `initialCount + comments.size`.

**Esperado:**

1. Es posible agregar múltiples comentarios al mismo álbum de forma consecutiva.
2. El número total de ítems en la lista de comentarios aumenta exactamente en la cantidad de comentarios nuevos agregados.

#### (Robolectric) `AlbumCommentTest.commentCanBeAddedAsUsuario`

**Pasos:**

1. Guarda el usuario `USUARIO`.
2. Lanza `MainActivity` y navega al detalle del primer álbum.
3. Define un texto de comentario de usuario.
4. Dentro de `scenario.onActivity`:
   * Asigna una calificación a la `RatingBar` (`rb_rating.rating = 4f`).
   * Escribe el comentario en `et_comment`.
   * Pulsa el botón `btn_submit_comment`.
5. Utiliza `waitForCommentInRecycler(...)` para esperar hasta que el texto del comentario aparezca en la lista.
6. Finalmente, en `scenario.onActivity`, obtiene el `RecyclerView` de comentarios y verifica:
   * Que no es nulo.
   * Que el adaptador tiene al menos un ítem (`itemCount >= 1`).

**Esperado:**

1. El rol `USUARIO` también puede agregar comentarios sobre un álbum, y estos se reflejan correctamente en la lista de comentarios.

### HU15 - Agregar un álbum a un artista

**Objetivo HU**: El usuario con rol `COLECCIONISTA` puede asociar nuevos álbumes a un artista desde la pantalla de detalle del artista, a través de un botón que despliega un diálogo de asociación. La pantalla debe mostrar claramente la sección de álbumes asociados, manejar el caso en el que el artista no tenga álbumes y mantener una experiencia consistente en la UI mientras se cargan los datos.

**Tests automatizados implementados**:

#### `app/src/androidTest/java/com/proyecto/uniandes/vynils/AsociarAlbumArtistaInstrumentedTest.kt`

**¿Qué valida?**

* Que el botón para asociar un álbum (`btn_associate_album`) se despliega correctamente para el rol `COLECCIONISTA` en el detalle del artista.
* Que el diálogo para asociar un álbum se muestra correctamente (incluyendo el `spinner` de álbumes disponibles y el botón para confirmar la asociación).
* Que el botón de asociar dentro del diálogo incrementa (o mantiene) el número de álbumes asociados al artista.
* Que el botón de cancelar cierra el diálogo de asociación.
* Que los álbumes asociados se visualizan en el `RecyclerView` de álbumes del artista (`rv_musician_albums`).
* Que, al completar la asociación, el panel de carga se oculta y el proceso finaliza correctamente.
* Que, cuando un artista no tiene álbumes asociados, se muestra un mensaje de “sin álbumes” (`tv_no_albums`) y se oculta la lista.

#### `app/src/test/java/com/proyecto/uniandes/vynils/AsociarAlbumArtistaTest.kt` (Robolectric)

**¿Qué valida?**

* Que el botón de asociar álbum (`btn_associate_album`) se muestra en el detalle del artista para el rol `COLECCIONISTA`.
* Que la sección de álbumes asociados (`rv_musician_albums`) existe y se inicializa correctamente.
* Que, dependiendo de si hay álbumes o no, se muestra la lista o el mensaje de “sin álbumes” (`tv_no_albums`), pero no ambos al tiempo.
* Que, para un artista sin álbumes, se muestra el mensaje correspondiente y se oculta el `RecyclerView` de álbumes.
* Que el panel de carga (`loading_panel_container`) se oculta y el contenido principal (`nsv_content`) queda visible tras la carga de datos.
* Que la información básica del artista (nombre, fecha de nacimiento, descripción) se muestra correctamente en el detalle.
* Que el `RecyclerView` de álbumes asociados usa un `GridLayoutManager`.
* Que se pueden ver múltiples artistas y sus álbumes de manera secuencial, volviendo a la lista entre cada navegación.
* Que la sección de álbumes asociados tiene un título visible (`tv_albums_title`).

### Para cada test: pasos resumidos y expectativas

#### `AsociarAlbumArtistaInstrumentedTest.associateAlbumButtonIsDisplayedForCollector`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA` en el repositorio (`UserRepository`).
2. Lanza `MainActivity` con `ActivityScenario`.
3. Navega al fragmento de artistas (`navigation_artist`) y luego al detalle del primer artista:
   * Scroll al ítem 0 del `RecyclerView` `rv_artists`.
   * Click en el primer artista.
4. Espera a que cargue el detalle.
5. Con Espresso, verifica que el botón `btn_associate_album` está visible (`isDisplayed()`).

**Esperado:**

1. En el detalle del artista, el rol `COLECCIONISTA` ve claramente el botón para asociar un álbum.

#### `AsociarAlbumArtistaInstrumentedTest.associateButtonInDialogAssociatesAlbum`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer artista.
3. Dentro de `scenario.onActivity`, obtiene el `RecyclerView` `rv_musician_albums` y registra el número inicial de álbumes asociados (`initialAlbumCount`).
4. Con Espresso:
   * Pulsa el botón `btn_associate_album` para abrir el diálogo.
   * Espera brevemente.
   * Verifica que el `spinner` de álbumes (`spinner_albums`) está visible.
   * Pulsa el botón `btn_associate` dentro del diálogo.
5. Espera unos segundos a que termine el proceso.
6. Dentro de `scenario.onActivity`, vuelve a consultar el adaptador de `rv_musician_albums` y obtiene el nuevo número de elementos (`newAlbumCount`).

**Esperado:**

1. Después de confirmar la asociación, el número de álbumes asociados es mayor o igual que antes (`newAlbumCount >= initialAlbumCount`), indicando que la operación de asociación se ha ejecutado con éxito.

#### `AsociarAlbumArtistaInstrumentedTest.cancelButtonClosesDialog`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer artista.
3. Pulsa el botón `btn_associate_album` para abrir el diálogo de asociación.
4. Espera brevemente.
5. Pulsa el botón `btn_cancel` del diálogo.
6. Espera un pequeño intervalo.
7. Dentro de `scenario.onActivity`, busca un fragmento con la etiqueta `"AssociateAlbumDialog"` en el `FragmentManager`.

**Esperado:**

1. El diálogo se cierra correctamente y no existe ningún fragmento con la etiqueta `"AssociateAlbumDialog"` (es `null`).

#### `AsociarAlbumArtistaInstrumentedTest.associatedAlbumsAreDisplayedInRecyclerView`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer artista.
3. Con Espresso, verifica que el `RecyclerView` de álbumes asociados (`rv_musician_albums`) se muestra (`isDisplayed()`).

**Esperado:**

1. La lista de álbumes asociados se visualiza correctamente en la pantalla de detalle del artista.

#### `AsociarAlbumArtistaInstrumentedTest.albumAssociationCompletesSuccessfully`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer artista.
3. Dentro de `scenario.onActivity`, registra el número inicial de álbumes asociados (`initialAlbumCount`) desde `rv_musician_albums`.
4. Con Espresso:
   * Pulsa `btn_associate_album` para abrir el diálogo.
   * Verifica que `spinner_albums` está visible.
   * Pulsa el botón `btn_associate` para realizar la asociación.
5. Espera el final del proceso.
6. Dentro de `scenario.onActivity`:
   * Obtiene nuevamente el `RecyclerView` `rv_musician_albums` y calcula `newAlbumCount`.
   * Obtiene el panel de carga `loading_panel_container`.

**Esperado:**

1. El panel de carga (`loading_panel_container`) se encuentra oculto (`View.GONE`).
2. El número de álbumes asociados es mayor o igual al valor inicial (`newAlbumCount >= initialAlbumCount`), confirmando la operación.

#### `AsociarAlbumArtistaInstrumentedTest.noAlbumsMessageIsDisplayedWhenNoAlbumsAssociated`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity`.
3. Navega al fragmento de artistas (`navigation_artist`).
4. Dentro de `scenario.onActivity`:
   * Hace scroll hasta la posición 2 del `RecyclerView` `rv_artists`.
   * Realiza click en el artista de índice 2.
5. Espera a que se abra el detalle del artista.
6. Dentro de `scenario.onActivity`:
   * Obtiene el `TextView` `tv_no_albums`.
   * Obtiene el `RecyclerView` `rv_musician_albums`.
   * Si el adaptador de `rv_musician_albums` reporta 0 elementos, verifica:
     - Que `tv_no_albums` está visible.
     - Que `rv_musician_albums` está oculto (`View.GONE`).

**Esperado:**

1. Para artistas sin álbumes asociados, se muestra el mensaje de “sin álbumes” y se oculta la lista de álbumes, comunicando claramente el estado al usuario.

---

#### (Robolectric) `AsociarAlbumArtistaTest.associateAlbumButtonIsDisplayedForCollector`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` con `ActivityScenario.launch`.
3. Navega al detalle del primer artista usando `navigateToArtistDetail(...)`:
   * Navega al fragmento de artistas.
   * Espera a que el `RecyclerView` de artistas (`rv_artists`) tenga elementos.
   * Hace click en el primer artista.
   * Espera hasta que el `NavController` apunte a `artistDetailFragment`.
4. Usa `waitForCondition` para esperar hasta que exista el botón `btn_associate_album`.
5. Dentro de `scenario.onActivity`, obtiene el botón y verifica:
   * Que no es nulo.
   * Que su visibilidad es `View.VISIBLE`.

**Esperado:**

1. En entorno JVM, el detalle del artista para un `COLECCIONISTA` también muestra el botón de asociar álbum.

#### (Robolectric) `AsociarAlbumArtistaTest.artistDetailFragmentDisplaysAssociatedAlbumsSection`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer artista.
3. Usa `waitForCondition` para esperar a que el `RecyclerView` de álbumes asociados (`rv_musician_albums`) exista.
4. Espera brevemente para que termine la carga.
5. Dentro de `scenario.onActivity`, obtiene `rv_musician_albums` y verifica que no es nulo.

**Esperado:**

1. La sección de álbumes asociados se encuentra inicializada en el detalle del artista.

#### (Robolectric) `AsociarAlbumArtistaTest.artistWithAlbumsDisplaysAlbumsList`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer artista.
3. Usa `waitForCondition` para esperar a que `rv_musician_albums` exista.
4. Espera un pequeño tiempo adicional.
5. Dentro de `scenario.onActivity`:
   * Obtiene el `RecyclerView` `rv_musician_albums`.
   * Obtiene el `TextView` `tv_no_albums`.
   * Lee el número de ítems del adaptador (`albumCount`).
   * Si `albumCount > 0`:
     - Verifica que el `RecyclerView` está visible.
     - Verifica que el texto de “sin álbumes” está oculto (`View.GONE`).
   * Si `albumCount == 0`:
     - Verifica que el mensaje de “sin álbumes” está visible.
     - Verifica que el `RecyclerView` está oculto.

**Esperado:**

1. La UI se adapta correctamente tanto al caso con álbumes como al caso sin álbumes, nunca mostrando lista y mensaje simultáneamente.

#### (Robolectric) `AsociarAlbumArtistaTest.artistWithoutAlbumsDisplaysNoAlbumsMessage`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al fragmento de artistas.
3. Usa `waitForCondition` para esperar a que el `RecyclerView` `rv_artists` tenga elementos.
4. Dentro de `scenario.onActivity`:
   * Hace scroll a la posición 1 de `rv_artists`.
   * Realiza click en el artista de índice 1.
5. Espera hasta que el `NavController` apunte a `artistDetailFragment`.
6. Espera un breve tiempo adicional.
7. Dentro de `scenario.onActivity`:
   * Obtiene `tv_no_albums` y `rv_musician_albums`.
   * Obtiene `albumCount` desde el adaptador de `rv_musician_albums`.
   * Si `albumCount == 0`, verifica que:
     - `tv_no_albums` es visible.
     - `rv_musician_albums` está oculto.

**Esperado:**

1. Para artistas sin álbumes, el usuario ve el mensaje de “sin álbumes” y no ve una lista vacía.

#### (Robolectric) `AsociarAlbumArtistaTest.loadingPanelIsHiddenAfterDataLoads`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer artista.
3. Espera un tiempo suficiente para la carga de datos (por ejemplo, 1500 ms).
4. Dentro de `scenario.onActivity`, obtiene:
   * El panel de carga `loading_panel_container`.
   * El contenido principal `nsv_content`.
5. Verifica:
   * Que `loading_panel_container` tiene visibilidad `View.GONE`.
   * Que `nsv_content` tiene visibilidad `View.VISIBLE`.

**Esperado:**

1. Una vez cargados los datos del artista y sus álbumes, el panel de carga se oculta y el contenido es visible.

#### (Robolectric) `AsociarAlbumArtistaTest.artistDetailDisplaysCorrectArtistInformation`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer artista.
3. Usa `waitForCondition` para esperar hasta que `tv_artist_name` tenga texto no vacío.
4. Dentro de `scenario.onActivity`, obtiene:
   * `tv_artist_name`
   * `tv_birth_date`
   * `tv_description`
5. Verifica que:
   * Ninguno de los textos es nulo.
   * El nombre del artista no está en blanco.

**Esperado:**

1. El detalle del artista muestra información básica coherente (nombre, fecha y descripción).

#### (Robolectric) `AsociarAlbumArtistaTest.albumsRecyclerViewUsesGridLayout`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer artista.
3. Usa `waitForCondition` para esperar a que `rv_musician_albums` exista.
4. Espera brevemente.
5. Dentro de `scenario.onActivity`:
   * Obtiene el `RecyclerView` `rv_musician_albums`.
   * Verifica que no es nulo.
   * Verifica que su `layoutManager` no es nulo y es instancia de `GridLayoutManager`.

**Esperado:**

1. Los álbumes asociados al artista se presentan en un grid, asegurando un layout coherente para varias portadas de álbum.

#### (Robolectric) `AsociarAlbumArtistaTest.multipleArtistsCanBeViewedWithTheirAlbums`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al fragmento de artistas.
3. Usa `waitForCondition` para esperar a que el `RecyclerView` `rv_artists` tenga elementos.
4. Para `i` de 0 a 1 (dos artistas):
   * Dentro de `scenario.onActivity`:
     - Hace scroll hasta la posición `i`.
     - Hace click en el artista de índice `i`.
   * Espera hasta que el `NavController` apunte a `artistDetailFragment`.
   * Espera brevemente.
   * Dentro de `scenario.onActivity`:
     - Obtiene `tv_artist_name` y verifica que no es nulo ni está en blanco.
   * Llama a `activity.onBackPressed()` para regresar a la lista de artistas.
   * Espera un pequeño intervalo.

**Esperado:**

1. Se puede navegar al detalle de múltiples artistas y ver su información (incluyendo álbumes) de forma secuencial, regresando correctamente a la lista entre cada navegación.

#### (Robolectric) `AsociarAlbumArtistaTest.associatedAlbumsSectionHasCorrectTitle`

**Pasos:**

1. Guarda el usuario `COLECCIONISTA`.
2. Lanza `MainActivity` y navega al detalle del primer artista.
3. Espera brevemente para que cargue el contenido.
4. Dentro de `scenario.onActivity`, obtiene el `TextView` `tv_albums_title`.
5. Verifica que:
   * No es nulo.
   * Tiene visibilidad `View.VISIBLE`.

**Esperado:**

1. La sección de álbumes asociados tiene un título visible en el detalle del artista, ayudando a la claridad de la UI.

## TNT (Técnicas, Niveles y Tipos) de pruebas

| Nivel | Tipo | Técnica |
|---|---|---|
| Unitarias | Positiva, Funcionales, Caja gris | Robolectric + HiltTestApplication |
| Sistema | Positivas, Funcionales, Caja negra | Espresso + Hilt |
