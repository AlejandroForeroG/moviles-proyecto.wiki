# Analisis de accesibilidad 

En general se aprecia un buen análisis de accesibilidad utilizando la herramienta AccessibilityScanner, sin embargo en varios casos hay falsos positivos.

## Text scaling (barra de título `Albumes`)
La advertencia dice que el contenedor tiene altura fija y el texto puede crecer con el tamaño de fuente.
En barras de acción nativas (`Toolbar`/`ActionBar`) esto es muy común: internamente usan un alto fijo como `?attr/actionBarSize`.
Si al probar con el tamaño de fuente grande el texto no se corta ni se solapa, el riesgo real es bajo.
Conclusión: es razonable tratarlo como falso positivo práctico si no hay truncamiento visible.

## Contraste de texto (ratio 3.43 con `#848899` sobre `#FCFCFC`)
La regla WCAG exige >= 4.5:1 para texto normal. 3.43:1 no cumple.
Si ese texto es de tamaño normal (no muy grande) y es informativo (no puramente decorativo), no es falso positivo, es un problema real de accesibilidad.
Si fuera texto puramente decorativo o muy grande (>= 18pt bold / 24pt normal), la herramienta podría sobre-marcarlo y ahí sí sería un falso positivo, pero normalmente en descripciones o labels no lo es.

## Alertas sobre layouts nativos / componentes de librería
Herramientas como Layout Inspector o Accessibility Scanner a veces marcan componentes de Material o de la barra de navegación donde tú casi no tienes control directo del layout interno.
Si el comportamiento real (zoom de fuente, cambio de tema, navegación con TalkBack) funciona bien al probar en dispositivo, varias de esas alertas se pueden considerar ruido o falsos positivos de implementación, porque vienen del diseño interno del framework.
Cómo documentar esto en el proyecto.

<img width="373" alt="Screenshot 2025-11-28 at 21 15 47" src="https://github.com/user-attachments/assets/54005dfe-802f-4d67-a0e5-890aa65b5cfb" />
<img width="373" alt="Screenshot_20251128_213327" src="https://github.com/user-attachments/assets/f4550fab-2ff4-4155-8e93-08def6af3ef4" />
<img width="373" alt="Screenshot_20251128_213457" src="https://github.com/user-attachments/assets/73cec6a0-ff7d-4b12-9253-fdb287bc7514" />
<img width="373" alt="Screenshot_20251128_213522" src="https://github.com/user-attachments/assets/f9544c02-6144-4903-981c-6d2902378400" />
<img width="373" alt="Screenshot_20251128_213540" src="https://github.com/user-attachments/assets/0b9aa8ff-5615-475f-a74b-2bfa37ab8511" />
