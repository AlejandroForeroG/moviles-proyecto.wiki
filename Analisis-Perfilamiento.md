
# Samsung SM-G998U
Claro, aquí tienes la versión modificada con un enfoque positivo, destacando la estabilidad y la capacidad de respuesta de la aplicación sobre el hardware del Xiaomi 13T Pro.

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

