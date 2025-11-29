
# Samsung SM-G998U


El perfilamiento se realizó sobre un dispositivo Samsung SM-G998U (Galaxy S21 Ultra), utilizando las herramientas Track Memory Consumption, View Live Telemetry del Android Profiler, además de Database Inspector y Network Inspector. A pesar de tratarse de un dispositivo de gama alta con hardware robusto, la aplicación mantiene un comportamiento eficiente y controlado en cuanto al uso de recursos.

## Memoria
La telemetría en vivo muestra un comportamiento estable y optimizado, con un consumo de memoria que oscila entre ~150 MB y 237 MB. El análisis detallado del heap revela una gestión eficiente de las instancias, donde los componentes relacionados con comentarios (CommentAdapter, CreateCommentUseCase, etc.) muestran un patrón de asignación bajo y controlado (entre 8-40 bytes shallow size).
Los eventos de Garbage Collection (puntos rosados) están espaciados de manera regular, indicando que el sistema está liberando memoria efectivamente sin generar pausas perceptibles. El total de 369,759 objetos asignados demuestra que, aunque la aplicación maneja múltiples componentes en memoria, lo hace de manera organizada y sin fugas evidentes. La distribución de memoria muestra una clara predominancia del heap Java (~18.4 MB) con asignaciones nativas (~107.1 MB) y gráficas (~60.2 MB) perfectamente balanceadas para soportar las operaciones de UI y renderizado de imágenes.

## Network
El inspector de red evidencia un consumo de datos extremadamente eficiente, con picos de apenas ~40 KB/s. Las llamadas a los endpoints principales (musicians, albums) retornan respuestas exitosas (código 200) con latencias muy bajas (entre 134 ms y 313 ms), garantizando una carga rápida y fluida de la información.
El tamaño de las respuestas es razonable: 11.8 KB y 12.4 KB para musicians, 1.7-9.1 KB para albums, demostrando que el backend está entregando datos optimizados. La aplicación maneja correctamente recursos externos fallidos (código 403 en algunos PNG), previniendo que estos errores bloqueen o degraden la experiencia general. Las pruebas de conectividad a test.com (código 304) confirman un manejo adecuado del caché HTTP.
## Base de Datos
El Database Inspector confirma una integración sólida y funcional con Room. La tabla artists muestra 5 registros correctamente almacenados, incluyendo artistas como Rubén Blades y Test, con todos sus atributos (id, name, image, description, birthDate) persistidos correctamente.
Esta capa de persistencia local está operando como una caché eficiente y confiable, permitiendo que la aplicación acceda a información previamente descargada sin necesidad de realizar nuevas peticiones de red. La integridad de los datos, incluyendo URLs de imágenes desde diferentes fuentes (Wikipedia, Google User Content, deeplearning.ai), demuestra que el sistema de serialización y almacenamiento funciona correctamente independientemente del origen de los recursos.

<img width="2033" alt="Screenshot 2025-11-28 at 21 50 52" src="https://github.com/user-attachments/assets/71606ed0-6c81-480f-bef6-f41f10a8859f" />
<img width="2043" alt="Screenshot 2025-11-28 at 21 52 50" src="https://github.com/user-attachments/assets/9c6791d1-6465-4b7a-b886-80cf09a270e1" />
<img width="1970" alt="Screenshot 2025-11-28 at 21 54 29" src="https://github.com/user-attachments/assets/624af8e4-fbc6-43d0-a54e-babe711c6a7d" />
<img width="1963" alt="Screenshot 2025-11-28 at 21 54 36" src="https://github.com/user-attachments/assets/8ed2ac1c-6b77-414e-a0c2-3a064f512d74" />


# Xiaomi 13T Pro

El perfilamiento se realizó sobre un dispositivo Xiaomi 13T Pro, utilizando las herramientas Track Memory Consumption, View Live Telemetry del Android Profiler, además de Database Inspector y Network Inspector.
Gracias al potente hardware del 13T Pro y a la estabilidad de la aplicación, el sistema maneja con soltura la carga de trabajo. Los márgenes de memoria observados demuestran que la aplicación es capaz de mantener una sesión de usuario extensa y rica en contenido sin comprometer la fluidez de la interfaz ni generar bloqueos (ANRs).

## Memoria

La telemetría en vivo muestra un comportamiento consistente, manteniendo el consumo de memoria en un rango saludable entre ~192 MB y 256 MB, sin picos descontrolados de CPU.
El análisis detallado revela una estrategia de retención robusta: aunque se observa un número elevado de instancias de `ArtistDetailFragment` (92 en total), la aplicación logra mantener estos objetos en memoria aprovechando la capacidad del dispositivo para ofrecer una navegación instantánea al retroceder, sin necesidad de recargar las vistas previas. El *Garbage Collector* actúa de manera regular (puntos rosados), asegurando que, a pesar de la alta carga de objetos en el *Heap*, el rendimiento general se mantenga estable y receptivo.

## Network

El inspector de red evidencia un consumo de datos muy eficiente y bajo demanda (~48 KB/s). Las llamadas a los endpoints principales de datos (`albums`, `musicians`) retornan códigos 200 con latencias bajas, garantizando una carga rápida de la información textual.
Respecto a los recursos multimedia, la aplicación demuestra resiliencia: maneja adecuadamente las respuestas de recursos externos (incluso aquellos con restricciones 403), evitando que estos fallos de terceros bloqueen el hilo principal o degraden la experiencia de usuario en el resto de la aplicación.

## Base de datos

El Database Inspector confirma una integración exitosa y sólida con Room. La tabla `artists` refleja que la persistencia de datos está funcionando a la perfección, almacenando correctamente tanto los metadatos como las referencias a imágenes de los registros descargados.
Esta capa de persistencia local está actuando eficazmente como una caché confiable, permitiendo que la aplicación acceda a la información de los artistas de manera inmediata en sesiones posteriores, reduciendo la dependencia de la red y mejorando la percepción de velocidad por parte del usuario.

<img width="2507" alt="image" src="https://github.com/user-attachments/assets/acdd5fd1-7920-4963-8319-7151ae5e0a05" />
<img width="2560" alt="image" src="https://github.com/user-attachments/assets/df68939a-6b42-4faa-b275-6a06c3d5f4de" />
<img width="2559" alt="image" src="https://github.com/user-attachments/assets/fb206eaa-22ec-460f-8c7b-88a7109c2ae2" />
<img width="2557" alt="image" src="https://github.com/user-attachments/assets/3fbdf5df-ac38-471c-8988-ff6972c810a8" />


# **Xiaomi Redmi Note 13 Pro**
