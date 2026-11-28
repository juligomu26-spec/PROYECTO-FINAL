# PROYECTO-FINAL

## 5. Reporte del día
num_desayunos = sum(p["personas"] for p in pedidos)
insumos_dia = insumos_de_pedidos(pedidos)
costo_dia = costo_de_insumos(insumos_dia) + num_desayunos * OTROS_COSTOS
ingreso_dia = num_desayunos * PRECIO_DESAYUNO
ganancia_dia = ingreso_dia - costo_dia

print("=== REPORTE DEL DÍA ===")
print("Desayunos a servir:", num_desayunos)
print("\nInsumos necesarios:")
for insumo, cantidad in insumos_dia.items():
    print(f"  {insumo}: {cantidad}")

print(f"\nCosto por desayuno: {pesos(costo_dia / num_desayunos)}")
print(f"Ingreso: {pesos(ingreso_dia)} | Costo: {pesos(costo_dia)} | Ganancia: {pesos(ganancia_dia)}")
print(f"Margen: {ganancia_dia / ingreso_dia * 100:.1f} %")
faltan = revisar_inventario(insumos_dia, inventario)
if faltan:
    print("\n⚠ ALERTA: el inventario NO alcanza:")
    for insumo, falta in faltan.items():
        print(f"  Faltan {falta} de {insumo}")
else:
    print("\n✔ El inventario alcanza para todos los pedidos.") 

## 6. Escenarios de ocupación
personas_por_habitacion = num_desayunos / len(pedidos)    # promedio del día

def escenario(ocupacion):
    """Calcula todo para una ocupación (0 a 1)."""
    desayunos = round(HABITACIONES * ocupacion * personas_por_habitacion)
    factor = desayunos / num_desayunos
    insumos = {}
    for insumo, cantidad in insumos_dia.items():
        insumos[insumo] = math.ceil(cantidad * factor)
    costo = costo_de_insumos(insumos) + desayunos * OTROS_COSTOS
    ingreso = desayunos * PRECIO_DESAYUNO
    return {
        "desayunos": desayunos,
        "insumos": insumos,
        "costo": costo,
        "ingreso": ingreso,
        "ganancia": ingreso - costo,
        "faltantes": revisar_inventario(insumos, inventario),
    }

escenarios = {"Baja (30 %)": 0.3, "Media (60 %)": 0.6, "Llena (100 %)": 1.0}
resultados = {nombre: escenario(ocupacion) for nombre, ocupacion in escenarios.items()}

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
