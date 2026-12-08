# Reglas de negocio

Este documento define cómo funciona la farmacia que modela el sistema. El modelo de datos y la API se diseñan a partir de estas reglas, no al revés.

Cada regla lleva su **por qué**: la razón de la decisión.

## 1. Alcance de la primera versión

**El sistema hace:**

- Catálogo de medicamentos: alta, modificación, consulta, desactivación y búsqueda por nombre comercial o principio activo.
- Inventario por lotes, con historial de movimientos.
- Ventas que descuentan stock según el vencimiento de los lotes (FEFO).
- Alertas de stock bajo y de lotes próximos a vencer.
- Pedidos a proveedores y su recepción.
- Información farmacológica e interacciones, siempre con fuente.
- Reportes mensuales.

**El sistema no hace (por ahora):**

- Clientes, recetas, obras sociales, medios de pago ni facturación.
- Venta fraccionada.
- Usuarios y permisos.
- Productos de uso hospitalario exclusivo (UHE), porque no se venden en una farmacia comercial.

**Por qué:** un alcance chico permite terminar un sistema que funcione de punta a punta. Lo que queda afuera se puede agregar después sin romper lo que ya existe.

## 2. Ventas

### 2.1 Solo se vende por envase completo

La cantidad vendida es siempre un número entero de envases, mayor que cero. No se venden blísteres ni comprimidos sueltos.

**Por qué:** vender fraccionado obliga a manejar el stock en dos unidades (envases y unidades sueltas) y a convertir entre ellas. Esa complejidad queda fuera de la primera versión.

### 2.2 Medicamentos bajo receta: solo advertencia

Si un medicamento es de venta bajo receta, el sistema permite venderlo pero muestra una advertencia. No se registran recetas, médicos ni pacientes.

**Por qué:** registrar recetas implica guardar datos personales y sumar varias tablas. La advertencia recuerda la obligación sin agrandar el alcance. El control de la receta queda a cargo del farmacéutico.

### 2.3 Se descuenta primero el lote que vence antes (FEFO)

FEFO significa *First Expired, First Out*: lo primero que vence es lo primero que sale. Si una venta necesita más unidades de las que tiene el lote más próximo a vencer, se completa con el siguiente lote. Una misma línea de venta puede consumir de varios lotes.

**Por qué:** reduce las pérdidas por vencimiento. Además, cada venta queda vinculada a los lotes de los que salió, y eso permite rastrear a quién se vendió un lote si hay que retirarlo.

### 2.4 Una venta se registra completa o no se registra

Descontar el stock, registrar la venta, su detalle y los movimientos de stock ocurre en una sola transacción. Si algún paso falla (por ejemplo, no hay stock suficiente), no se guarda nada.

**Por qué:** evita ventas registradas sin descuento de stock, o stock descontado sin venta.

### 2.5 El precio se copia al momento de vender

Cada línea de la venta guarda el precio cobrado en ese momento.

**Por qué:** los precios cambian. Si la venta solo apuntara al precio actual del medicamento, las ventas viejas mostrarían importes que nunca se cobraron.

## 3. Vencimientos

### 3.1 Vencimientos con solo mes y año

Cuando el envase indica solo mes y año (por ejemplo, `VTO 08/2027`), por defecto se toma el **último día de ese mes** (`31/08/2027`).

Si el envase indica la fecha completa, se carga esa fecha.

**Por qué:** la convención habitual es que `VTO 08/2027` significa *válido hasta el final de agosto*. Tomar el primer día descartaría lotes en buen estado casi un mes antes de tiempo.

### 3.2 La fecha de vencimiento de un lote se puede corregir

La farmacia puede corregir la fecha de vencimiento de un lote, por ejemplo si se cargó mal o si decide aplicar un criterio más conservador.

Cada corrección queda registrada con la fecha anterior, la fecha nueva, el motivo (obligatorio) y la fecha y hora del cambio. Las correcciones no se borran ni se modifican.

**Por qué:** el valor por defecto (último día del mes) es una regla general, pero cada farmacia puede necesitar ajustarla. Y como la fecha de vencimiento decide si un lote se puede vender, cualquier cambio tiene que poder explicarse después, igual que los movimientos de stock.

### 3.3 Un lote se puede vender solo si su vencimiento todavía no llegó

Un lote es vendible solo si `fecha_vencimiento > fecha de hoy`. **El mismo día del vencimiento ya no se vende.**

Ejemplo: un lote con vencimiento `31/08/2027` se puede vender hasta el `30/08/2027` inclusive.

**Por qué:** en salud, el error más grave es vender un medicamento vencido. Ante la duda, el sistema no vende.

### 3.4 Lotes próximos a vencer

Un lote está **próximo a vencer** si vence dentro de los próximos *N* días.

- El valor por defecto de *N* es **30 días** y se define en la configuración del sistema (archivo `.env`).
- Cada consulta puede usar otro valor (por ejemplo, `?dias=60`).

**Por qué:** si la farmacia cambia su criterio (por ejemplo, a 45 días), se modifica la configuración sin tocar el código. La consulta permite mirar otros horizontes sin cambiar el estándar.

## 4. Stock

### 4.1 El stock de un medicamento es la suma de sus lotes

No se guarda un "stock total" en el medicamento: se calcula sumando la cantidad actual de sus lotes.

**Por qué:** si el mismo dato se guarda en dos lugares, tarde o temprano dejan de coincidir.

### 4.2 Todo cambio de stock deja un movimiento

Cada ingreso, venta, ajuste o baja por vencimiento genera un movimiento de stock, en la misma transacción que modifica la cantidad del lote. Los movimientos no se borran ni se modifican.

**Por qué:** el historial de movimientos permite explicar cada unidad que entró o salió. La suma de los movimientos de un lote debe coincidir siempre con su cantidad actual.

## 5. Registros con historial

Los medicamentos, laboratorios, proveedores y demás registros que ya tienen historial (ventas, lotes, pedidos) **no se borran: se desactivan**.

**Por qué:** borrarlos dejaría ventas y movimientos apuntando a datos que ya no existen.

## 6. Información médica

- Solo se cargan datos tomados de fuentes confiables (ANMAT, AEMPS/CIMA, EMA, DailyMed, MedlinePlus).
- Cada dato lleva fuente, fecha de revisión y estado (`pendiente`, `verificada`, `desactualizada`). Lo pendiente nunca se muestra como confirmado.
- Si no hay registros, el sistema dice *"No hay interacciones registradas en esta base de datos"*, nunca *"No tiene interacciones"*.

**Por qué:** que falten datos no significa que un medicamento sea seguro. El sistema es educativo e informativo, y no reemplaza a un profesional farmacéutico.

## 7. Pendientes de definir

- ¿Se puede recibir de un proveedor un lote ya vencido o próximo a vencer?
- ¿Qué pasa con los lotes vencidos: se dan de baja a mano o el sistema propone la baja?
