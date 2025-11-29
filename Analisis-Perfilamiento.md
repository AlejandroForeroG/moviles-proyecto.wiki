
# Samsung SM-G998U

El perfilamiento se realizó sobre un dispositivo Samsung SM-G998U (Galaxy S21 Ultra), uno de los tres objetivos de prueba, usando las herramientas Track Memory Consumption y View Live Telemetry del Android Profiler, además de Database y Network Inspector. El hardware del SM-G998U (12–16 GB RAM) hace que los márgenes de memoria observados no provoquen presión inmediata, pero sirven para identificar patrones que en dispositivos de gama media o baja podrían convertirse en degradación de rendimiento o ANRs si no se optimizan.

## Memoria

La línea base inicial ronda los ~320 MB y hacia la fase posterior del registro se observa un ascenso cercano a ~384 MB con picos bruscos coincidiendo con cargas de imágenes (bitmaps) y navegación entre pantallas. Los puntos rosados (GC events) muestran recolecciones frecuentes pero cortas: el GC logra recuperar porciones menores, lo que sugiere objetos de vida relativamente larga (cachés de imágenes y estructuras de UI) manteniéndose retenidos. La distribución indica un componente Native significativo (bitmaps) y un bloque Java/Kotlin moderado. Las instancias de AlbumEntity son pocas (5 creadas, 1 liberada) con shallow size de 40 bytes cada una pero un retained/shallow size agregado alto (4,555,373 vs 160 en la fila del heap) que denota que la retención proviene no del objeto plano sino de la gráfica de objetos referenciada (listas en memoria, posiblemente modelos asociados a relaciones o a imágenes cargadas en memoria que aún referencian metadatos). El aviso de región sin tracking completo implica que los números de retención podrían estar parcial o ligeramente inflados; aun así, el patrón sugiere que la lógica de obtención de detalle de álbum genera estructuras que permanecen vivas más tiempo del necesario.


## Network

El inspector evidencia llamadas repetidas a endpoints albums y a imágenes (jpeg, png) con status 200 y varios 403 intercalados. Las respuestas 403 para las mismas rutas de imágenes indican reintentos o múltiples solicitaciones fallidas (quizá URL temporal expirada, error de autenticación o mal manejo de cache headers). Cada reintento de imagen genera trabajo adicional de decodificación y potencial presión sobre la memoria nativa (Coil decodifica y almacena en su memory cache). La latencia de las llamadas es baja (74–255 ms), pero la reiteración innecesaria amplifica gasto de CPU/memoria y mantiene objetos de transición hasta que se consolidan o descartan.

## Base de datos

El Database Inspector muestra dos registros en la tabla albums (ids 100 y 101), lo que confirma persistencia mínima con Room. La política actual parece almacenar listas o detalles básicos pero no evita llamadas sucesivas para la misma entidad dentro de la misma sesión; esto se alinea con el patrón de tráfico repetido observado.

<img width="2272" alt="Screenshot 2025-11-10 at 19 20 01" src="https://github.com/user-attachments/assets/c1b07953-3b7f-4b46-ba74-42a42d0cc972" />
<img width="2252" alt="Screenshot 2025-11-10 at 19 21 37" src="https://github.com/user-attachments/assets/5a718fbe-a196-4d4a-b3f6-73aed1c5d5a3" />
<img width="2262" alt="Screenshot 2025-11-10 at 19 21 43" src="https://github.com/user-attachments/assets/b5df9889-f0ea-4662-bb54-b84ca28d06ac" />
<img width="1041" alt="Screenshot 2025-11-10 at 19 24 50" src="https://github.com/user-attachments/assets/c6b207a3-4580-4dca-8d53-7ffcce00a2ef" />

# Xiaomi 13 T Pro

El perfilamiento se realizó sobre un dispositivo Xiaomi 13T Pro, uno de los tres objetivos de prueba, usando las herramientas Track Memory Consumption, View Live Telemetry del Android Profiler, además de Database Inspector y Network Inspector.
El hardware del 13T Pro (16 GB de RAM y chipset de gama alta) hace que los márgenes de memoria observados no provoquen presión inmediata, pero sirven para identificar patrones que en dispositivos de gama media o baja podrían convertirse en degradación de rendimiento o ANRs si no se optimizan.

## Memoria

La línea base inicial ronda los ~310–330 MB y hacia la fase posterior del registro se observa un ascenso cercano a ~360–380 MB, con picos que coinciden directamente con las transiciones cuando el usuario selecciona un record en la lista y se abre el fragmento de detalle correspondiente.
Los puntos rosados (GC events) muestran recolecciones frecuentes pero cortas: el GC recupera pequeñas porciones, lo que sugiere nuevamente la presencia de objetos de vida relativamente larga (cachés de imágenes, modelos asociados al detalle y estructuras de UI retenidas). Las instancias ligadas al detalle del álbum (o del record seleccionado), incluyendo AlbumDetailFragment y clases generadas por Navigation, muestran pocas creaciones pero con un retained size acumulado alto, lo que sugiere que la retención proviene de la gráfica de objetos referenciada (por ejemplo bitmaps, listas preprocesadas o contenido que queda vivo en cachés internos).

## Network

El inspector muestra llamadas repetidas al endpoint principal y a recursos asociados al detalle (imágenes individuales) con respuestas 200 mezcladas con algunos 403, lo cual indica reintentos o solicitudes repetidas a una misma URL probablemente debido a ausencia de headers de caché o a URLs expuestas que no permiten múltiples accesos en corto intervalo.
La latencia general es baja, pero la repetición innecesaria de solicitudes incrementa el costo total del flujo “lista → detalle” y contribuye al incremento gradual del consumo de memoria observado en los picos.

## Base de datos

El Database Inspector muestra los registros esperados en la tabla albums (o la tabla equivalente al tipo de record seleccionado). Los valores están correctamente persistidos con Room, pero no se observa un mecanismo que evite llamadas sucesivas para la misma entidad una vez que ya existe en la base local.

Esto coincide con el patrón visto en red: la app vuelve a solicitar el mismo contenido cuando se abre repetidamente el detalle de un mismo ítem, incrementando solicitudes, decodificación de imágenes y objetos retenidos, aun cuando la información ya fue cargada en la sesión previa.

<img width="2540" alt="image" src="https://github.com/user-attachments/assets/a95fd945-f11e-406a-8469-d41342f0084e" />
<img width="2543" alt="image" src="https://github.com/user-attachments/assets/ed6ae2a3-4cfe-4877-abc6-cf324ce7a825" />
<img width="2556" alt="image" src="https://github.com/user-attachments/assets/6b847a22-ba72-4d05-82c6-8979fd3d674c" />
<img width="2560" alt="image" src="https://github.com/user-attachments/assets/63354a8b-89fa-4b7c-b877-a398c13b70aa" />



# **Xiaomi Redmi Note 13 Pro**

El perfilamiento se realizó sobre un dispositivo **Xiaomi Redmi Note 13 Pro**, uno de los tres objetivos de prueba, usando las herramientas **View Live Telemetry**, **Track Memory Consumption**, y el inspector de threads del Android Profiler. A diferencia del Xiaomi 13T Pro y del Samsung S21 Ultra, este dispositivo pertenece a una gama más media, lo que hace más evidente la degradación de rendimiento y la sensibilidad a picos de memoria o trabajo intensivo en el hilo principal.

Esta prueba corresponde al **flujo de creación de artista**, específicamente **FINALIZAR → abrir calendario → completar formulario**, ejecutado en modo **Run** (no en debug), para observar overhead real del sistema.


## **Memoria**

En esta prueba se observa un comportamiento más estable que en la primera, con una línea base inicial cercana a los **120–140 MB**, aumentando hasta un máximo cercano a **165–180 MB** durante las interacciones más pesadas del flujo.

El desglose reportado en el punto de mayor carga es aproximadamente:

* **Java/Kotlin:** ~13.1 MB
* **Native:** ~54 MB
* **Graphics:** ~85.1 MB
* **Stack:** ~1.6 MB
* **Code:** ~17.6 MB
* **Others:** ~14.5 MB

La memoria total es más baja que en la prueba con el profiler completo, pero el patrón es el mismo:

1. **Incrementos marcados coinciden con navegación y con la apertura del DatePicker.**

2. El componente **Graphics** domina la asignación (80+ MB), señalando que la mayor carga proviene de:

   * renderizado de UI,
   * reciclaje de vistas,
   * texturas generadas al inflar fragmentos con imágenes,
   * y del calendario nativo, que infla decenas de sub-vistas.

3. El componente **Native** permanece estable, sin evidencia de fuga, pero sí con picos cuando se navega entre pantallas con imágenes (bitmaps gestionados por librerías como Coil).

El perfil muestra además **ascensos y descensos en bloques**, acompañados de ráfagas de GC (no visibles en esta vista pero consistentes con la prueba anterior). Estos GC recuperan memoria, pero **lo hacen de forma fragmentada**, manteniendo un nivel de presión constante sobre el heap cuando el calendario entra en escena.

En resumen:
La memoria es razonable para el dispositivo y no se evidencia una fuga clara, pero **la apertura del calendario y la operación de inflado de vistas generan un incremento transitorio significativo**, suficiente para producir jank visible.



## **CPU y Threads**

El hilo principal mantiene una carga baja (1–3 %) durante la mayor parte del flujo, pero se identifican **picos breves en los que el CPU de la app aumenta**, coincidiendo con:

* creación del fragmento,
* inflado de layouts complejos,
* apertura del calendario,
* validación de campos del formulario.

En paralelo se observan numerosos hilos activos del sistema (62+ threads), incluyendo:

* `RenderThread`,
* `GPU completion`,
* `ActivityHelper`,
* hilos internos del sistema Android y librerías gráficas.

Este alto número de threads no es anómalo, pero sí relevante: cuando se combina con un componente gráfico pesado (calendario) y la creación de múltiples vistas, **se incrementa la presión sobre el planificador del sistema**, haciendo al dispositivo más susceptible a pequeños bloqueos.

El comportamiento del CPU refleja que **la app no está congelando el hilo principal con operaciones largas**, pero el hinchamiento temporal del pipeline de renderizado sí genera retardos visibles en pantalla.


## **Comportamiento General del Flujo**

Durante esta prueba no se presentaron ANRs explícitos, pero sí:

* **caídas momentáneas en FPS**,
* un retraso visible al abrir el DatePicker,
* micro-congelamientos al cargar fragmentos con imágenes.

En comparación con el Xiaomi 13T Pro y el Samsung S21 Ultra, el Redmi Note 13 Pro muestra **más sensibilidad a picos de Graphics**, lo que confirma que el flujo de crear artista tiene una dependencia fuerte del renderizado pesado.

Esto significa que:

1. **No hay una fuga de memoria**,
2. **Sí hay un overhead excesivo en la construcción/renderizado de UI**,
3. **El DatePicker + listas con imágenes incrementan la presión en GPU y memoria gráfica**,
4. En gamas medias, este overhead se traduce en jank y retrasos perceptibles.

<img  alt="Screenshot 2025-11-16 111826" src="https://github.com/user-attachments/assets/d652bda5-3ff7-461b-af56-dfa244f19a3f" />
<img  alt="Screenshot 2025-11-16 111745" src="https://github.com/user-attachments/assets/de83088e-a649-4866-92ab-52ab23dae4ae" />

<img  alt="Screenshot 2025-11-16 110648" src="https://github.com/user-attachments/assets/6f9a698a-fbca-4c3c-90e4-b70e6583a2d8" />

## **Conclusión de esta primera prueba aislada (Run sin depuración)**

La app se comporta estable en términos de memoria y CPU, pero **el patrón visual indica que el flujo de creación de artista está realizando operaciones costosas en UI**, especialmente al:

* navegar entre pantallas,
* cargar imágenes,
* y abrir el calendario.

En dispositivos como el Redmi Note 13 Pro, estos picos son **suficientes para causar ralentizaciones** incluso sin llegar a un ANR.

