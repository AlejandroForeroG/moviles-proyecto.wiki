


Resultados
Aquí tienes el reporte técnico basado en los logs de ejecución del *Monkey Test* y el comportamiento visual observado en el video, manteniendo la estructura solicitada.

# Xiaomi 13T Pro

Se ejecutó una prueba de estrés automatizada (UI Monkey) sobre el dispositivo Xiaomi 13T Pro, inyectando una secuencia de 1000 eventos pseudoaleatorios con un *throttle* (retraso) de 200ms entre acciones. La semilla de generación fue `1764435948860`.
El objetivo fue validar la robustez de la aplicación `com.proyecto.uniandes.vynils` frente a interacciones caóticas y rápidas. El resultado general es positivo: la herramienta reporta "Monkey finished", lo que significa que la aplicación sobrevivió a la totalidad de la prueba sin sufrir cierres forzados (Crash/FC) ni bloqueos de la interfaz (ANR).

## Robustez de Ejecución

El log final indica `Events injected: 1000`, confirmando que el ciclo de prueba concluyó exitosamente. Durante los ~53 segundos de ejecución, la aplicación gestionó una mezcla intensiva de eventos táctiles (`ACTION_DOWN`, `ACTION_UP`) y movimientos de *trackball* simulados.
A pesar de la aleatoriedad de los inputs —que incluyeron escritura de texto sin sentido (como se ve en el video con "zrn eoab b") y navegación errática entre la lista de artistas, detalles y diálogos de usuario—, la actividad principal `UserActivity` se mantuvo en primer plano o se restauró correctamente tras los cambios de contexto, demostrando un manejo sólido del ciclo de vida de los fragmentos y actividades.

## Gestión de Excepciones de Entrada

Durante la inyección de eventos se registraron fallos específicos marcados como `Injection Failed` debido a `java.io.FileNotFoundException: /dev/input/event0: open failed: EACCES`.
Esto ocurre cuando el *Monkey* intenta simular eventos de hardware privilegiados (en este caso, un "Flip" de teclado físico o cierre de tapa) que el sistema operativo HyperOS/MIUI bloquea por seguridad en `/dev/input`. Es importante destacar que **la aplicación fue resiliente a estos errores del sistema**: aunque la inyección del evento falló, la aplicación no colapsó ni interrumpió su funcionamiento, simplemente ignoró la instrucción inválida y continuó procesando el siguiente evento táctil válido.

## Navegación y Respuesta

El análisis conjunto del video y los logs muestra que la aplicación mantiene la integridad de la navegación incluso bajo estrés. Se observaron múltiples intentos de inicio de la actividad (`Allowing start of Intent...`), lo que sugiere que el "mono" intentó salir y volver a entrar a la app repetidamente.
La interfaz respondió adecuadamente redibujando las vistas (listas e imágenes de artistas) sin generar artefactos visuales ni pantallas negras, y los diálogos modales (como el de "Cambiar tipo de usuario") aparecieron y se cerraron sin bloquear el hilo principal, confirmando una buena implementación de la arquitectura de UI bajo condiciones adversas.


***

# [video](https://drive.google.com/file/d/15t6uqnP2NxUjnwY6kSt7HsirnifDeNKP/view?usp=sharing)

***


`davidrodriguez@Davids-MacBook-Pro vynlis % adb shell monkey -p com.proyecto.uniandes.vynils --throttle 200 -v 1000`
  `bash arg: -p`
  `bash arg: com.proyecto.uniandes.vynils`
  `bash arg: --throttle`
  `bash arg: 200`
  `bash arg: -v`
  `bash arg: 1000`
`args: [-p, com.proyecto.uniandes.vynils, --throttle, 200, -v, 1000]`
 `arg: "-p"`
 `arg: "com.proyecto.uniandes.vynils"`
 `arg: "--throttle"`
 `arg: "200"`
 `arg: "-v"`
 `arg: "1000"`
`data="com.proyecto.uniandes.vynils"`
`arg="--throttle" mCurArgData="null" mNextArg=3 argwas="--throttle" nextarg="200"`
`data="200"`
`:Monkey: seed=1764435948860 count=1000`
`:AllowPackage: com.proyecto.uniandes.vynils`
`:IncludeCategory: android.intent.category.LAUNCHER`
`:IncludeCategory: android.intent.category.MONKEY`
`// Event percentages:`
`//   0: 15.0%`
`//   1: 10.0%`
`//   2: 2.0%`
`//   3: 15.0%`
`//   4: -0.0%`
`//   5: -0.0%`
`//   6: 25.0%`
`//   7: 15.0%`
`//   8: 2.0%`
`//   9: 2.0%`
`//   10: 1.0%`
`//   11: 13.0%`
`:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.proyecto.uniandes.vynils/.ui.user.UserActivity;end`
    `// Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.proyecto.uniandes.vynils/.ui.user.UserActivity } in package com.proyecto.uniandes.vynils`
`:Sending Touch (ACTION_DOWN): 0:(305.0,782.0)`
`:Sending Touch (ACTION_UP): 0:(264.55957,808.1367)`
`:Sending Touch (ACTION_DOWN): 0:(317.0,278.0)`
`:Sending Touch (ACTION_UP): 0:(314.73242,258.44238)`
`:Sending Touch (ACTION_DOWN): 0:(952.0,1038.0)`
`:Sending Touch (ACTION_UP): 0:(953.3262,1048.752)`
`:Sending Trackball (ACTION_MOVE): 0:(-5.0,-5.0)`
`:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.proyecto.uniandes.vynils/.ui.user.UserActivity;end`
    `// Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.proyecto.uniandes.vynils/.ui.user.UserActivity } in package com.proyecto.uniandes.vynils`
`:Sending Touch (ACTION_DOWN): 0:(1099.0,2412.0)`
`:Sending Touch (ACTION_UP): 0:(1014.9092,2475.2822)`
`:Sending Touch (ACTION_DOWN): 0:(1098.0,245.0)`
`:Sending Touch (ACTION_UP): 0:(1087.1416,255.70215)`
`:Sending Touch (ACTION_DOWN): 0:(705.0,1061.0)`
`:Sending Touch (ACTION_UP): 0:(644.7666,1085.0566)`
`:Sending Touch (ACTION_DOWN): 0:(1194.0,2274.0)`
`:Sending Touch (ACTION_UP): 0:(1213.9629,2272.705)`
`:Sending Touch (ACTION_DOWN): 0:(573.0,1966.0)`
`:Sending Touch (ACTION_UP): 0:(559.66016,1966.6777)`
`:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.proyecto.uniandes.vynils/.ui.user.UserActivity;end`
    `// Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.proyecto.uniandes.vynils/.ui.user.UserActivity } in package com.proyecto.uniandes.vynils`
`:Sending Trackball (ACTION_MOVE): 0:(-5.0,3.0)`
`:Sending Trackball (ACTION_UP): 0:(0.0,0.0)`
`:Sending Trackball (ACTION_MOVE): 0:(-4.0,1.0)`
`:Sending Touch (ACTION_DOWN): 0:(780.0,1870.0)`
`:Sending Touch (ACTION_UP): 0:(785.2031,1870.5986)`
`:Sending Touch (ACTION_DOWN): 0:(231.0,2252.0)`
    `//[calendar_time:2025-11-28 21:01:13.286  system_uptime:500078955]`
    `// Sending event #100`
`:Sending Touch (ACTION_UP): 0:(239.61719,2250.8936)`
`:Sending Trackball (ACTION_MOVE): 0:(-5.0,1.0)`
`:Sending Trackball (ACTION_MOVE): 0:(1.0,4.0)`
`:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.proyecto.uniandes.vynils/.ui.user.UserActivity;end`
    `// Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.proyecto.uniandes.vynils/.ui.user.UserActivity } in package com.proyecto.uniandes.vynils`
`:Sending Trackball (ACTION_MOVE): 0:(-1.0,-2.0)`
`:Sending Touch (ACTION_DOWN): 0:(1037.0,815.0)`
`:Sending Touch (ACTION_UP): 0:(1084.9668,749.88086)`
`:Sending Touch (ACTION_DOWN): 0:(860.0,862.0)`
`:Sending Touch (ACTION_UP): 0:(859.44434,865.69336)`
`:Sending Touch (ACTION_DOWN): 0:(995.0,814.0)`
`:Sending Touch (ACTION_UP): 0:(932.7637,856.64844)`
`:Sending Trackball (ACTION_MOVE): 0:(0.0,2.0)`
`:Sending Trackball (ACTION_UP): 0:(0.0,0.0)`
`:Sending Touch (ACTION_DOWN): 0:(416.0,371.0)`
`:Sending Touch (ACTION_UP): 0:(377.4209,302.9619)`
`:Sending Touch (ACTION_DOWN): 0:(529.0,372.0)`
`:Sending Touch (ACTION_UP): 0:(562.37695,295.56348)`
`:Sending Touch (ACTION_DOWN): 0:(1087.0,2035.0)`
`:Sending Touch (ACTION_UP): 0:(1080.8242,2045.2363)`
    `//[calendar_time:2025-11-28 21:01:17.474  system_uptime:500083106]`
    `// Sending event #200`
    `//[calendar_time:2025-11-28 21:01:17.676  system_uptime:500083307]`
    `// Sending event #200`
`:Sending Trackball (ACTION_MOVE): 0:(-1.0,0.0)`
`:Sending Touch (ACTION_DOWN): 0:(411.0,529.0)`
`:Sending Touch (ACTION_UP): 0:(407.3994,521.1367)`
`:Sending Touch (ACTION_DOWN): 0:(751.0,1426.0)`
`:Sending Touch (ACTION_UP): 0:(752.5215,1408.001)`
`:Sending Touch (ACTION_DOWN): 0:(1163.0,904.0)`
`:Sending Touch (ACTION_UP): 0:(1184.2646,889.9326)`
`:Sending Touch (ACTION_DOWN): 0:(568.0,2111.0)`
`:Sending Touch (ACTION_UP): 0:(536.0928,2131.5908)`
`:Sending Trackball (ACTION_MOVE): 0:(4.0,0.0)`
`:Sending Touch (ACTION_DOWN): 0:(1203.0,1120.0)`
`:Sending Touch (ACTION_UP): 0:(1197.5762,1122.0781)`
`:Sending Trackball (ACTION_MOVE): 0:(0.0,-3.0)`
`:Sending Touch (ACTION_DOWN): 0:(434.0,838.0)`
`:Sending Touch (ACTION_UP): 0:(473.76855,909.58105)`
    `//[calendar_time:2025-11-28 21:01:23.788  system_uptime:500089420]`
    `// Sending event #300`
    `//[calendar_time:2025-11-28 21:01:23.989  system_uptime:500089621]`
    `// Sending event #300`
`:Sending Trackball (ACTION_MOVE): 0:(1.0,1.0)`
`:Sending Trackball (ACTION_MOVE): 0:(0.0,-2.0)`
`:Sending Touch (ACTION_DOWN): 0:(669.0,2636.0)`
`:Sending Touch (ACTION_UP): 0:(677.2754,2650.3633)`
`:Sending Trackball (ACTION_MOVE): 0:(-2.0,2.0)`
`:Sending Trackball (ACTION_MOVE): 0:(-4.0,-2.0)`
`:Sending Trackball (ACTION_MOVE): 0:(-5.0,-3.0)`
`:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.proyecto.uniandes.vynils/.ui.user.UserActivity;end`
    `// Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.proyecto.uniandes.vynils/.ui.user.UserActivity } in package com.proyecto.uniandes.vynils`
`:Sending Trackball (ACTION_MOVE): 0:(-4.0,-4.0)`
`:Sending Touch (ACTION_DOWN): 0:(14.0,739.0)`
`:Sending Touch (ACTION_UP): 0:(14.53125,737.35645)`
`:Sending Touch (ACTION_DOWN): 0:(170.0,782.0)`
    `//[calendar_time:2025-11-28 21:01:28.478  system_uptime:500094110]`
    `// Sending event #400`
`:Sending Touch (ACTION_UP): 0:(196.59668,727.24316)`
`:Sending Trackball (ACTION_MOVE): 0:(2.0,-3.0)`
`:Sending Trackball (ACTION_MOVE): 0:(0.0,0.0)`
`:Sending Touch (ACTION_DOWN): 0:(666.0,152.0)`
`:Sending Touch (ACTION_UP): 0:(660.9961,151.5293)`
`:Sending Touch (ACTION_DOWN): 0:(1207.0,1653.0)`
`:Sending Touch (ACTION_UP): 0:(1200.3574,1656.3174)`
`:Sending Touch (ACTION_DOWN): 0:(73.0,1147.0)`
`:Sending Touch (ACTION_UP): 0:(69.49902,1142.2119)`
`:Sending Trackball (ACTION_MOVE): 0:(-1.0,-4.0)`
`:Sending Touch (ACTION_DOWN): 0:(893.0,1304.0)`
`:Sending Touch (ACTION_UP): 0:(873.1963,1305.4844)`
`:Sending Trackball (ACTION_MOVE): 0:(3.0,3.0)`
`:Sending Flip keyboardOpen=false`
`Got IOException performing flipjava.io.FileNotFoundException: /dev/input/event0: open failed: EACCES (Permission denied)`
    `// Injection Failed`
`:Sending Touch (ACTION_DOWN): 0:(572.0,1033.0)`
`:Sending Touch (ACTION_UP): 0:(573.63086,1037.4297)`
    `//[calendar_time:2025-11-28 21:01:34.466  system_uptime:500100098]`
    `// Sending event #500`
    `//[calendar_time:2025-11-28 21:01:34.667  system_uptime:500100300]`
    `// Sending event #500`
`:Sending Touch (ACTION_DOWN): 0:(330.0,2147.0)`
`:Sending Touch (ACTION_UP): 0:(328.03418,2160.9688)`
`:Sending Touch (ACTION_DOWN): 0:(473.0,2470.0)`
`:Sending Touch (ACTION_UP): 0:(478.3916,2469.874)`
`:Sending Touch (ACTION_DOWN): 0:(247.0,966.0)`
`:Sending Touch (ACTION_UP): 0:(387.91113,954.7344)`
`:Sending Touch (ACTION_DOWN): 0:(775.0,2707.0)`
`:Sending Touch (ACTION_UP): 0:(763.27637,2679.9707)`
`:Sending Flip keyboardOpen=true`
`Got IOException performing flipjava.io.FileNotFoundException: /dev/input/event0: open failed: EACCES (Permission denied)`
    `// Injection Failed`
`:Sending Touch (ACTION_DOWN): 0:(444.0,1224.0)`
`:Sending Touch (ACTION_UP): 0:(454.5254,1200.5107)`
`:Sending Touch (ACTION_DOWN): 0:(592.0,1691.0)`
`:Sending Touch (ACTION_UP): 0:(538.5596,1686.3076)`
`:Sending Trackball (ACTION_MOVE): 0:(0.0,-5.0)`
`:Sending Touch (ACTION_DOWN): 0:(11.0,2250.0)`
`:Sending Touch (ACTION_UP): 0:(11.383789,2251.8018)`
`:Sending Touch (ACTION_DOWN): 0:(736.0,930.0)`
`:Sending Touch (ACTION_UP): 0:(702.1553,952.1797)`
`:Sending Trackball (ACTION_MOVE): 0:(4.0,-2.0)`
`:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.proyecto.uniandes.vynils/.ui.user.UserActivity;end`
    `// Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.proyecto.uniandes.vynils/.ui.user.UserActivity } in package com.proyecto.uniandes.vynils`
`:Sending Trackball (ACTION_MOVE): 0:(3.0,-5.0)`
    `//[calendar_time:2025-11-28 21:01:40.715  system_uptime:500106347]`
    `// Sending event #600`
`:Sending Trackball (ACTION_MOVE): 0:(-5.0,4.0)`
`:Sending Touch (ACTION_DOWN): 0:(209.0,2517.0)`
`:Sending Touch (ACTION_UP): 0:(209.62598,2517.456)`
`:Sending Touch (ACTION_DOWN): 0:(229.0,337.0)`
`:Sending Touch (ACTION_UP): 0:(220.35059,284.40625)`
`:Sending Touch (ACTION_DOWN): 0:(985.0,1125.0)`
`:Sending Touch (ACTION_UP): 0:(994.93555,1112.2822)`
`:Sending Trackball (ACTION_MOVE): 0:(1.0,-4.0)`
`:Sending Touch (ACTION_DOWN): 0:(253.0,852.0)`
`:Sending Touch (ACTION_UP): 0:(250.56445,854.208)`
`:Sending Touch (ACTION_DOWN): 0:(343.0,1396.0)`
`:Sending Touch (ACTION_UP): 0:(349.92578,1389.2451)`
`:Sending Trackball (ACTION_MOVE): 0:(0.0,0.0)`
`:Sending Touch (ACTION_DOWN): 0:(368.0,1050.0)`
`:Sending Touch (ACTION_UP): 0:(349.5586,1050.8438)`
`:Sending Trackball (ACTION_MOVE): 0:(4.0,0.0)`
`:Sending Touch (ACTION_DOWN): 0:(793.0,1260.0)`
    `//[calendar_time:2025-11-28 21:01:45.836  system_uptime:500111468]`
    `// Sending event #700`
`:Sending Touch (ACTION_UP): 0:(792.79395,1261.1133)`
`:Sending Touch (ACTION_DOWN): 0:(857.0,2167.0)`
`:Sending Touch (ACTION_UP): 0:(849.81055,2133.456)`
`:Sending Trackball (ACTION_MOVE): 0:(-2.0,-1.0)`
    `// Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.HOME] cmp=com.miui.home/.launcher.Launcher } in package com.miui.home`
`:Sending Touch (ACTION_DOWN): 0:(466.0,1792.0)`
`:Sending Touch (ACTION_UP): 0:(465.00684,1791.5889)`
`:Sending Trackball (ACTION_MOVE): 0:(-2.0,2.0)`
`:Sending Touch (ACTION_DOWN): 0:(30.0,1112.0)`
`:Sending Touch (ACTION_UP): 0:(10.635742,1102.7051)`
`:Sending Trackball (ACTION_MOVE): 0:(3.0,-5.0)`
`:Switch: #Intent;action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;launchFlags=0x10200000;component=com.proyecto.uniandes.vynils/.ui.user.UserActivity;end`
    `// Allowing start of Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.proyecto.uniandes.vynils/.ui.user.UserActivity } in package com.proyecto.uniandes.vynils`
`:Sending Trackball (ACTION_MOVE): 0:(-3.0,3.0)`
`:Sending Trackball (ACTION_MOVE): 0:(-4.0,-3.0)`
`:Sending Trackball (ACTION_MOVE): 0:(-2.0,-4.0)`
    `//[calendar_time:2025-11-28 21:01:50.284  system_uptime:500115915]`
    `// Sending event #800`
`:Sending Touch (ACTION_DOWN): 0:(87.0,2670.0)`
`:Sending Touch (ACTION_UP): 0:(100.2041,2666.1191)`
`:Sending Touch (ACTION_DOWN): 0:(1000.0,1720.0)`
`:Sending Touch (ACTION_UP): 0:(1004.3008,1724.1992)`
`:Sending Trackball (ACTION_MOVE): 0:(-3.0,-1.0)`
`:Sending Touch (ACTION_DOWN): 0:(668.0,2438.0)`
`:Sending Touch (ACTION_UP): 0:(664.8906,2452.1064)`
`:Sending Touch (ACTION_DOWN): 0:(778.0,1511.0)`
`:Sending Touch (ACTION_UP): 0:(781.23926,1499.0469)`
`:Sending Trackball (ACTION_MOVE): 0:(-5.0,-5.0)`
`:Sending Touch (ACTION_DOWN): 0:(620.0,1156.0)`
`:Sending Touch (ACTION_UP): 0:(594.3584,1134.4639)`
`:Sending Touch (ACTION_DOWN): 0:(1037.0,299.0)`
`:Sending Touch (ACTION_UP): 0:(1031.9678,293.6787)`
`:Sending Touch (ACTION_DOWN): 0:(193.0,244.0)`
`:Sending Touch (ACTION_UP): 0:(273.2744,189.92969)`
`:Sending Trackball (ACTION_MOVE): 0:(-1.0,2.0)`
`:Sending Touch (ACTION_DOWN): 0:(673.0,2356.0)`
`:Sending Touch (ACTION_UP): 0:(685.4336,2356.708)`
`:Sending Trackball (ACTION_MOVE): 0:(2.0,4.0)`
`:Sending Trackball (ACTION_MOVE): 0:(3.0,3.0)`
`:Sending Trackball (ACTION_MOVE): 0:(4.0,3.0)`
    `//[calendar_time:2025-11-28 21:01:53.696  system_uptime:500119328]`
    `// Sending event #900`
`:Sending Touch (ACTION_DOWN): 0:(1133.0,334.0)`
`:Sending Touch (ACTION_UP): 0:(1129.8818,333.99023)`
`:Sending Trackball (ACTION_MOVE): 0:(0.0,0.0)`
`:Sending Touch (ACTION_DOWN): 0:(991.0,2194.0)`
`:Sending Touch (ACTION_UP): 0:(990.98926,2194.6338)`
`:Sending Touch (ACTION_DOWN): 0:(425.0,1995.0)`
`:Sending Touch (ACTION_UP): 0:(425.64844,1997.082)`
`:Sending Trackball (ACTION_MOVE): 0:(1.0,2.0)`
`:Sending Touch (ACTION_DOWN): 0:(322.0,432.0)`
`:Sending Touch (ACTION_UP): 0:(321.87988,438.3828)`
`:Sending Touch (ACTION_DOWN): 0:(77.0,2371.0)`
`:Sending Touch (ACTION_UP): 0:(79.94238,2377.0234)`
`:Sending Touch (ACTION_DOWN): 0:(414.0,2013.0)`
`:Sending Touch (ACTION_UP): 0:(418.27832,2023.5176)`
`:Sending Touch (ACTION_DOWN): 0:(1173.0,403.0)`
`:Sending Touch (ACTION_UP): 0:(1178.0498,402.89258)`
`:Sending Touch (ACTION_DOWN): 0:(980.0,2267.0)`
`:Sending Touch (ACTION_UP): 0:(951.3906,2294.8584)`
`:Sending Touch (ACTION_DOWN): 0:(528.0,2460.0)`
`:Sending Touch (ACTION_UP): 0:(524.3291,2462.2354)`
`Events injected: 1000`
`:Sending rotation degree=0, persist=false`
`:Dropped: keys=0 pointers=0 trackballs=0 flips=2 rotations=0`
`## Network stats: elapsed time=53747ms (0ms mobile, 0ms wifi, 53747ms not connected)`
`// Monkey finished`