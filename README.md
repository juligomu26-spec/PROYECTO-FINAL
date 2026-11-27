# PROYECTO-FINAL
## 7. Resultados y limitaciones

*Qué muestran los resultados:*

- Al pasar de ocupación baja (30 %, 12 desayunos) a ocupación llena (100 %, 40 desayunos), la ganancia diaria sube de 219.210 a 735.780 (un aumento de $516.570), manteniendo un margen cercano al 57 % en los tres escenarios.
- En ocupación baja (30 %) no hay faltantes, pero el inventario empieza a quedarse corto en ocupación media (60 %, falta 1 insumo) y aún más en ocupación llena (100 %, faltan 2 insumos).
- Los primeros insumos a reponer son los huevos (se necesitan 48 en ocupación media y 80 en ocupación llena frente a 40 disponibles hoy, faltando 8 y 40 unidades respectivamente) y las salchichas (se necesitan 40 en ocupación llena frente a 30 disponibles hoy, faltando 10 unidades).

*Limitaciones:*

- Los precios, el inventario y los pedidos son valores de referencia, no datos reales de un hotel.
- Se supone que en todos los escenarios los huéspedes piden en la misma proporción que en el día de ejemplo.
- No se consideran desperdicios, vencimientos ni variaciones de precio de los insumos.
- Todos los huéspedes de una habitación piden lo mismo.

*Cómo adaptarlo a otro hotel:* cambiar `PRECIO_DESAYUNO`, `OTROS_COSTOS`, `HABITACIONES`, `RECETAS`, `COSTOS`, `inventario` y la lista `pedidos` en las secciones 2 y 3, y volver a ejecutar todo.

## 8. Uso de inteligencia artificial

**Herramientas utilizadas:** Claude

**Para qué tareas:** Guía para la estructura del código, optimización del código y detección de errores o inconsistencias.
