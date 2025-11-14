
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

El database inspector

<img width="2540" alt="image" src="https://github.com/user-attachments/assets/a95fd945-f11e-406a-8469-d41342f0084e" />
<img width="2543" alt="image" src="https://github.com/user-attachments/assets/ed6ae2a3-4cfe-4877-abc6-cf324ce7a825" />
<img width="2556" alt="image" src="https://github.com/user-attachments/assets/6b847a22-ba72-4d05-82c6-8979fd3d674c" />
<img width="2560" alt="image" src="https://github.com/user-attachments/assets/63354a8b-89fa-4b7c-b877-a398c13b70aa" />
