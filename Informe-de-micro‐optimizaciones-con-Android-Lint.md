# Informe de micro-optimizaciones con Android Lint

## Resumen
Se ejecutó Android Lint e inspecciones de Android Studio sobre el proyecto. A partir de los hallazgos se aplicaron micro-optimizaciones enfocadas en reducir tamaño, eliminar código muerto y prevenir costos en tiempo de ejecución, sin modificar la funcionalidad.

## Alcance y metodología
- Perfil de inspección: 'Project Default' con Lint para 'debug' y 'release'.
- Categorías revisadas: Usability, Correctness, Security, Performance, Accessibility y recursos.
- Acciones: limpieza de dependencias y recursos no usados, simplificaciones en Kotlin y configuración de build para reducción de tamaño.

## Cambios aplicados
- Eliminación de recursos no usados
- Se depuraron entradas en 'res' marcadas por Lint como no referenciadas:
- Drawables, strings y layouts huérfanos.
- Colores y estilos no referenciados.
- Esto disminuye el grafo de recursos y evita cargas y aapt packaging innecesarios.

## Limpieza de dependencias
Se retiraron dependencias que no aparecían en el grafo de referencias de compilación ni en ejecución. Beneficios:
- Menor tiempo de sincronización y compilación.
- Menos métodos y clases en el dex final.
- Menos riesgos de conflictos de versiones transitivas.

## Kotlin: símbolos y construcciones redundantes
- Se removieron imports y declaraciones redundantes.
- Se prefirieron 'val' sobre 'var' donde aplica y se simplificaron inicializaciones triviales, reduciendo asignaciones y bytecode innecesario.
- Reducción de tamaño en 'release'
- Activación de encogimiento de código y recursos con R8 y 'shrinkResources' para eliminar referencias no usadas en el binario final.

## Resultados observados en la imagen de inspecciones
- **No se reportan problemas de la categoría Performance.**

Los elementos visibles corresponden a:
- Kotlin → Unused symbol: clase no utilizada en test pero necesaria debido a la implementación de DI.
- Markdown → Listas mal numeradas en 'README.md'.
- Proofreading → Sugerencias de ortografía.

Cualquier alerta que pueda aparecer en vistas agregadas del IDE corresponde a falsos positivos en este contexto, ya que el análisis de Lint para Performance no arrojó incidencias reales.

<img width="1100" height="405" alt="Screenshot 2025-11-10 at 18 59 51" src="https://github.com/user-attachments/assets/6ac80840-ea83-44fa-9075-c3fdadf59972" />
