# Estrategia de Prueba

## Objetivo

Garantizar que las funcionalidades críticas relacionadas con:
- [HU01 - Consultar catálogo de álbumes](https://github.com/AlejandroForeroG/moviles-proyecto/wiki/HU01)
- [HU07 - Crear un álbum](https://github.com/AlejandroForeroG/moviles-proyecto/wiki/HU07)

## Alcance

Pruebas automatizadas ya implementadas en el repositorio:
- Instrumented (Espresso + Hilt): tests que corren en emulador/dispositivo app/src/androidTest.
- Unit (Robolectric + HiltTestApplication): tests que corren en JVM app/src/test.

## Componentes de la estrategia

1. Tipos de pruebas
- Tests instrumentados (Espresso + Hilt): validar UI real en emulador/dispositivo.
- Tests unitarios con Robolectric + Hilt: validar lógica y navegación en JVM sin emulador.
2. Fixtures / Stubs
- TestAlbumModule (existe en app/src/androidTest/.../di/TestAlbumModule.kt y en app/src/test/.../di/TestAlbumModule.kt) — implementa un servicio de API falso con una lista in-memory y comportamiento para getAllAlbums() y createAlbum(...). Esto permite determinismo en los tests.
3. Entorno
- Para instrumented tests: emulador o dispositivo Android.
- Para unit tests Robolectric: JDK + gradle.
3. Calidad
- Build limpio (gradle build).
- Lint.
- Tests unitarios (Robolectric) pasan.
- Tests instrumentados pasan en emulador.
- Se adjuntan evidencias de resultados de la estrategia de pruebas.

## Historias de Usuario (HU) cubiertas

### HU01 - Consultar catálogo de álbumes

Objetivo HU: El usuario puede ver el catálogo de álbumes (lista de posters/nombres) y el comportamiento del FAB según tipo de usuario.
Tests automatizados implementados:
`app/src/androidTest/java/com/proyecto/uniandes/vynils/ConsultarCatalogoAlbumInstrumentedTest.kt`
**¿Qué valida?**
- Que, tras guardar un tipo de usuario, la pantalla por defecto es el fragmento álbum (navigation_album).
- Que el RecyclerView R.id.rv_albums está visible.
- Que hay exactamente 3 mock-albums al iniciar (con el TestAlbumModule).
- Verifica nombres específicos: "Buscando América", "Poeta del pueblo", "A Day at the Races".
- Verifica comportamiento del FAB:
  - fab_add_album visible para COLECCIONISTA.
  - fab_add_album oculto para USUARIO.
- `app/src/test/java/com/proyecto/uniandes/vynils/CreateAlbumTest.kt` (Robolectric) — parte de este test comprueba el conteo del RecyclerView tras creación de un álbum (ver HU07 abajo). También sirve como validación de comportamiento de la UI en JVM.

### HU07 - Crear un álbum
Objetivo HU: Permitir crear un álbum; validar los campos obligatorios, la navegación al crear, y mostrar vista previa de portada si la URL es válida.
Tests automatizados implementados:
Instrumented:
`app/src/androidTest/java/com/proyecto/uniandes/vynils/CreateAlbumInstrumentedTest.kt`
- createAlbumFormShowsErrorsWhenFieldsEmpty
  - Abre pantalla de creación (FAB). Cliquea Crear sin completar; valida errores en cada TextInputLayout:
  - nombreTextView: "El nombre es obligatorio"
  - descriptionTextField: "La descripción es obligatoria"
  - releaseDateTextView: "La fecha de lanzamiento es obligatoria"
  - urlCoverTextView: "Ingrese una URL válida"
  - generoTextView: "El género es obligatorio"
  - disqueraTextView: "La disquera es obligatoria"
- createAlbumAddsAlbumToListAndShowsCoverPreview
  - Rellena todos los campos (incluye urlCover con URL válida).
  - Espera la vista previa de la imagen (coverPreviewImageView) visible.
  - Crea el álbum y comprueba que el nombre nuevo aparece en la lista de álbumes.

- `app/src/test/java/com/proyecto/uniandes/vynils/CreateAlbumTest.kt` (Robolectric):
  - formShowsErrorsWhenFieldsEmpty (Robolectric):
    - Lanza MainActivity con HiltTestApplication, simula click en FAB, click en Crear, y comprueba directamente los errores en los TextInputLayout (sin Espresso).
   - createAlbumAddsAlbumToList:
     - Rellena campos en el Activity (setText en EditText / AutoCompleteTextView), ejecuta btnCrear.performClick() y luego valida que el RecyclerView tiene 4 elementos (3 iniciales + 1 creado) y que el último tiene el nombre esperado.

Estas pruebas permiten validar la lógica de UI y la navegación sin necesidad de emulador.

### Para cada test: pasos resumidos y expectativas
#### `ConsultarCatalogoAlbumInstrumentedTest.albumFragmentIsDisplayedByDefault`

Pasos:
   1. Guarda usuario `USUARIO` en repo de usuario (fixture).
   2. Lanza MainActivity.
   3. Espera (~500ms).
   4. Verifica NavController apunta a navigation_album.
   5. Verifica R.id.rv_albums está visible.

Esperado:
   1. Pantalla inicial es AlbumFragment y la lista de álbumes se muestra.

#### `ConsultarCatalogoAlbumInstrumentedTest.albumsAreLoadedAndDisplayed`

Pasos:
1. Guarda usuario `USUARIO`.
2. Lanza MainActivity, espera carga.
3. Verifica RecyclerView existe, adaptador no es nulo, itemCount == 3.
4. Verifica nombre "Buscando América" visible.

Esperado:
1. Los 3 álbumes mock aparecen en la UI (desde TestAlbumModule).

#### `ConsultarCatalogoAlbumInstrumentedTest.verifySpecificAlbumData`

Pasos:
1. Mismo flujo; comprobar presencia de los 3 títulos.

Esperado:
Los 3 títulos están visibles en pantalla.

#### `ConsultarCatalogoAlbumInstrumentedTest.fabIsVisibleForColeccionista / fabIsHiddenForUsuario`

Pasos:

1. Guardar userType `COLECCIONISTA` o `USUARIO`.
2. Lanza MainActivity.
3. Verificar visibilidad del FAB.

Esperado:
1. FAB visible sólo para `COLECCIONISTA`.

#### `CreateAlbumInstrumentedTest.createAlbumFormShowsErrorsWhenFieldsEmpty`

Pasos:

1. Guardar `COLECCIONISTA`, lanzar MainActivity.
2. Abrir pantalla de creación (FAB).
3. Pulsar btnCrear sin rellenar.
4. Verificar errores en TextInputLayout.

Esperado:

1. Muestra mensajes de error en las 6 entradas obligatorias.

#### `CreateAlbumInstrumentedTest.createAlbumAddsAlbumToListAndShowsCoverPreview`

Pasos:
1. Guardar `COLECCIONISTA`, abrir pantalla de creación.
2. Rellenar nombre, description, releaseDate, urlCover (URL válida), genero, disquera.
3. Esperar la vista previa (coverPreviewImageView) visible.
4. Pulsar btnCrear.
5. Esperar navegación y comprobar que el nuevo título aparece en el listado principal.

Esperado:
1. Vista previa visible cuando URL válida.
2. Álbum creado con éxito y listado actualizado (nuevo nombre visible).

#### (Robolectric)

**Se realizaron pruebas implementando la misma funcionalidad de Espresso pero a nivel de JVM esto con el fin de poder ejecutarlas desde git Actions.**

## TNT (Técnicas, Niveles y Tipos) de pruebas

| Nivel  | Tipo  | Técnica  |
|---|---|---|
| Unitarias  | Positiva, Funcionales, Caja gris | Robolectric + HiltTestApplication  |
| Sistema  | Positivas, Funcionales, Caja negra  | Espresso + Hilt |