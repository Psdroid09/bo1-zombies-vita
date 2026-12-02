# PSD09 – perfil de rendimiento

Perfil inicial de prueba: límite de 30 FPS en cmdline.txt (antes 60). No modifica resolución, modelos, IA, scripts ni cantidad de zombis. El límite puede reducir variaciones si el dispositivo sostiene 30 FPS, pero no aumenta los FPS mínimos ni garantiza estabilidad. Las preferencias guardadas del menú pueden prevalecer; verificar el límite en Settings > Graphics.

## Instalación y reversión
Usar el VPK original correspondiente a la versión del convertidor. Respaldar ux0:data/bo1zombies/cmdline.txt y settings.txt. Sustituir únicamente cmdline.txt con el de esta rama. Para volver al perfil original, restaurar la copia y el límite de FPS previo en el menú. No redistribuir recursos del juego.

## Comparación
En Kino, usar la misma resolución, HD MODE desactivado en ambas pruebas, mismos ajustes gráficos y frecuencias, y repetir rondas 1, 5 y 10 con límites de 60 y 30 FPS. Registrar FPS y tiempos de cuadro con Settings > Dev, tirones, errores y bo1_vita.log. Si cae por debajo de 30 FPS, el límite no resuelve el cuello de botella. Probar por separado cualquier cambio posterior de IA o scripts; su semántica no está documentada en este repositorio.

Estado: no probado en hardware. El motor nativo no está incluido; no se ha recompilado el VPK.
