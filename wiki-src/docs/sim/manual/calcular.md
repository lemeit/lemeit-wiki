# Comprobar, calcular e interpretar

1. Completá las condiciones de alimentación y los parámetros de cada operación.
2. Usá **Herramientas → Diagnóstico del proyecto** para revisar especificaciones y conexiones. Corregí advertencias sobre puertos, datos incompletos o límites de operaciones.
3. En el pie, seleccioná explícitamente el motor **Windows** o **Debian** y comprobá su disponibilidad. Con motor fijado no hay conmutación automática. El modo Automático verifica disponibilidad antes de calcular, sin reenviar una solicitud incierta.
4. Pulsá **▶ Calcular** y verificá la luz de estado. La solicitud llega al gateway y luego al motor DWSIM seleccionado.
5. Consultá el panel de **Balances y corrientes**, el modelo, las temperaturas, presiones, caudales y los residuos de cada equipo.
6. Si el cálculo es válido, seleccioná **Explorar proceso…** para recorrer sus resultados, ecuaciones y balances sin volver a ejecutar DWSIM.

Si un motor no está disponible, todavía podés editar y guardar el proyecto, pero **no inventar resultados**. Un cálculo completado tampoco garantiza por sí solo que se eligió un buen modelo físico.

Ver [Diagnóstico y validación](../diagnostico-validacion.md).

## Interpretación energética del intercambiador

Un intercambiador puede transferir aproximadamente **40 kW entre sus dos circuitos** y, al mismo tiempo, tener un cambio neto de entalpía global cercano a cero. Este último valor **no significa ausencia de intercambio térmico**. Antes de informar una potencia, distinguí calor cedido por el lado caliente, recibido por el frío y residuo global.

La corrección de etiquetas y columnas está integrada desde 0.47.5. Comprobá la versión efectiva en Ayuda → Acerca de y contrastá los lados mediante entalpías y caudales.

---

[← Volver al manual de uso](../manual-de-uso.md)
