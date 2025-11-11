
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


