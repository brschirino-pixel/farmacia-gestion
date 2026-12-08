# Sistema de Gestión de Farmacia — MySQL + Python + FastAPI

Proyecto de portfolio: sistema para administrar una farmacia (catálogo, información e interacciones de medicamentos, inventario por lotes con FEFO, ventas, pedidos a proveedores y estadísticas).

## Cómo trabajar en este proyecto (modo tutor)

- Actuar como tutor de programación y bases de datos. La autora tiene conocimientos iniciales de programación y SQL.
- Responder en español rioplatense (voseo).
- **No entregar grandes bloques de código para copiar.** Avanzar paso a paso: explicar el concepto → aplicarlo al proyecto → indicar dónde escribir el código, cómo ejecutarlo y cómo comprobar que funciona → recién ahí avanzar.
- Por cada código: qué hace cada instrucción, qué significa la sintaxis, por qué elegimos esa solución y cómo se relaciona con el resto del proyecto.
- Usar ejemplos de la farmacia, no ejemplos genéricos.
- Ante errores: ayudar a interpretarlos y explicar la solución, no solo reemplazar el código.
- Proponer pequeños ejercicios cuando sea útil.
- Señalar errores de diseño antes de que se conviertan en problemas. Evaluar críticamente las propuestas, no aceptar todo.
- Objetivo final: un proyecto funcional y documentado que la autora pueda explicar y defender en una entrevista laboral.

### Regla sobre la información médica

- **Nunca inventar** interacciones, contraindicaciones ni recomendaciones. Solo cargar datos tomados de fuentes confiables: Vademécum Nacional de Medicamentos de ANMAT, CIMA de la AEMPS (ficha técnica: sección 4.4 advertencias, 4.5 interacciones), EMA, DailyMed (FDA), MedlinePlus en español.
- Cada dato médico lleva fuente, enlace (si existe), fecha de revisión y estado de revisión (`pendiente`, `verificada`, `desactualizada`). Lo pendiente nunca se muestra como confirmado.
- Que no haya registros no significa que no haya interacciones: la API debe decir "No hay interacciones registradas en esta base de datos", nunca "No tiene interacciones".
- El sistema es educativo e informativo; no reemplaza a un profesional farmacéutico ni sirve para diagnosticar o recomendar tratamientos.

## Arquitectura

| Tecnología | Rol (analogía) | Qué hace |
|---|---|---|
| MySQL | Depósito y libro de registros | Guarda los datos y hace cumplir las reglas de integridad (PK, FK, UNIQUE, NOT NULL, CHECK) |
| MySQL Workbench | Mesa de diseño | Diseñar el DER, ejecutar consultas, administrar tablas |
| Python | El farmacéutico | Reglas de negocio: FEFO, stock suficiente, vencimientos, transacciones |
| FastAPI | El mostrador | Recibe peticiones HTTP/JSON, valida el formato, devuelve respuestas y códigos HTTP |
| Interfaz (Etapa 7) | El cliente | Hasta entonces se usa `/docs` de FastAPI |

Principio: **MySQL protege la integridad, Python decide, FastAPI comunica.**

Flujo de una venta: `POST /ventas` → FastAPI valida con Pydantic → servicio de ventas abre transacción → busca lotes no vencidos ordenados por vencimiento (FEFO) → descuenta stock, registra venta, detalle y movimientos → `COMMIT` si todo salió bien, `ROLLBACK` si algo falló.

### Decisiones técnicas

- Lógica de negocio en Python; restricciones en MySQL. **Sin triggers ni procedimientos almacenados** al principio (se estudian, pero no se usan).
- **SQL escrito a mano, sin ORM** al principio, con driver `mysql-connector-python`.
- **Consultas siempre parametrizadas** (`WHERE id = %s`), nunca concatenando strings (inyección SQL).
- Endpoints síncronos (`def`, no `async def`).
- Credenciales en `.env`, que **nunca** se sube a GitHub. Se sube `.env.example`.
- Códigos HTTP: `201` creado, `404` no existe, `409` conflicto (ej. sin stock), `422` datos inválidos.
- MySQL Server 8.0.46 instalado (mínimo 8.0.16: antes MySQL ignoraba los `CHECK`). La rama 8.0 ya no recibe actualizaciones; migrar a 8.4 LTS queda como mejora pendiente.
- Dinero en `DECIMAL(10,2)`, nunca `FLOAT`.
- Nombres de tablas en singular y `snake_case`, sin ñ ni tildes (`anio`, no `año`).
- El esquema oficial son los scripts `.sql` del repositorio: la base debe poder reconstruirse desde cero ejecutándolos en orden.

Capas dentro de `app/`:

```
routers/      → reciben la petición y devuelven la respuesta HTTP
schemas/      → (Pydantic) forma de los datos de entrada y salida
services/     → reglas de negocio (FEFO, vencimientos, transacciones)
repositories/ → consultas SQL
database.py   → conexión con MySQL
```

## Módulos

| Módulo | Qué resuelve | Ejemplo de endpoint |
|---|---|---|
| Catálogo | Alta, modificación, consulta y desactivación; búsqueda por nombre comercial o principio activo; filtros | `GET /medicamentos?buscar=ibuprofeno` |
| Información e interacciones | Ficha por principio activo con fuentes; interacciones con medicamentos y alimentos | `GET /medicamentos/7/interacciones` |
| Inventario | Lotes, ingresos, ajustes, historial de movimientos, alertas | `GET /alertas/proximos-a-vencer?dias=90` |
| Ventas | Registro con FEFO dentro de una transacción; consulta | `POST /ventas` |
| Compras | Proveedores, pedidos, estados, recepción (genera lotes) | `POST /pedidos/12/recepcion` |
| Reportes | Estadísticas mensuales, comparación con el mes anterior, rankings, indicadores | `GET /reportes/mensual?anio=2026&mes=11` |

En la primera versión, una "alerta" es una consulta que se ejecuta al pedirla. Las notificaciones automáticas (mail, tareas programadas) quedan para después.

## Modelo de datos

### Decisiones clave

1. **`medicamento` = una presentación que se vende** (SKU): la misma marca en caja de 10 y de 20 son dos filas.
2. **Medicamento ↔ principio activo es N:M** (hay combinaciones, ej. amoxicilina + ácido clavulánico). La concentración va en la tabla intermedia.
3. **Las interacciones se registran entre principios activos**, no entre marcas. Se evita la duplicación A–B / B–A con `CHECK (principio_a_id < principio_b_id)`.
4. **Precios y costos desde el inicio**: precio de venta actual en `medicamento`, costo en `lote`, precio cobrado copiado en `detalle_venta`. Ingresos ≠ ganancias.
5. **Proveedor ≠ laboratorio** (el laboratorio fabrica; el proveedor —en general una droguería— vende).
6. **El stock total no se guarda en `medicamento`**: es la suma de sus lotes (evita datos derivados desincronizados, 3FN).
7. **`lote.cantidad_actual` y `movimiento_stock` se actualizan en la misma transacción.** Los movimientos nunca se borran ni modifican. Consulta de control: la suma de movimientos de cada lote debe coincidir con su `cantidad_actual`.
8. **La venta se conecta con los lotes a través de los movimientos**: una línea de venta puede consumir de dos lotes (FEFO). Permite trazabilidad (retiro de un lote) y cálculo del costo real.
9. **No se borran registros con historial**: columna `activo` + FK con `ON DELETE RESTRICT`.

### Tablas por fase

Se diseña todo el modelo ahora y se construye por partes.

**Fase A — núcleo**

| Tabla | Qué almacena |
|---|---|
| `laboratorio` | Nombre, activo |
| `categoria` | Categoría terapéutica |
| `principio_activo` | Nombre genérico, descripción |
| `forma_farmaceutica` | Comprimido, comprimido recubierto, polvo para suspensión oral… (D4) |
| `medicamento` | Nombre comercial, vía (`CHECK`), `contenido_cantidad` + `contenido_unidad`, condición de venta (`CHECK`), `numero_certificado` (opcional, sin `UNIQUE`), `precio_venta`, `stock_minimo`, `activo`; FK a laboratorio, categoría y forma farmacéutica |
| `medicamento_principio_activo` | Tabla intermedia N:M: concentración en columnas (`cantidad`, `unidad`, `por_cantidad`, `por_unidad`) y `forma_quimica` opcional (la sal: "potásico", "maleato") |
| `lote` | Medicamento, número de lote, vencimiento, fecha de ingreso, `cantidad_actual`, `costo_unitario`, ubicación; `UNIQUE(medicamento_id, numero_lote)` |
| `movimiento_stock` | Lote, tipo (ingreso, venta, ajuste, baja por vencimiento), cantidad con signo, fecha y hora, motivo, referencia a venta o pedido |
| `correccion_vencimiento` | Lote, fecha anterior, fecha nueva, motivo (obligatorio), fecha y hora. No se borra ni se modifica; el cambio en `lote` y el registro van en la misma transacción |
| `venta` | Fecha y hora, estado |
| `detalle_venta` | Venta, medicamento, cantidad, precio unitario al momento de la venta |

**Fase B — compras**

| Tabla | Qué almacena |
|---|---|
| `proveedor` | Razón social, CUIT, contacto, activo |
| `pedido` | Proveedor, fecha del pedido, estado (pendiente, enviado, recibido, cancelado), fecha de recepción |
| `detalle_pedido` | Medicamento, cantidad pedida, cantidad recibida, costo acordado |

El lote y el vencimiento se conocen al **recibir** el pedido, no al hacerlo. Contemplar recepciones parciales.

**Fase C — información farmacológica**

| Tabla | Qué almacena |
|---|---|
| `fuente` | Título, organismo, tipo (prospecto, ficha técnica…), URL, fecha de consulta |
| `info_principio_activo` | Principio activo, tipo (uso, precaución, advertencia), texto, fuente, estado y fecha de revisión |
| `alimento` | Alimentos y bebidas referenciables |
| `interaccion_medicamentosa` | Principio activo A y B, tipo, severidad, descripción, recomendación, fuente, URL, estado y fecha de revisión |
| `interaccion_alimentaria` | Principio activo, alimento, mismos campos |

**Más adelante:** usuario, rol, cliente, receta, historial de precios, devoluciones. Se puede agregar `usuario_id` a `movimiento_stock` y `venta` sin romper nada.

### Indicadores para reportes

- **Variación mensual** = (mes actual − mes anterior) ÷ mes anterior × 100. Si el mes anterior es 0 → "sin base de comparación".
- **Ingresos** = Σ cantidad × precio unitario.
- **Ganancia bruta** = Σ cantidad × (precio unitario − costo del lote consumido).
- **Días de cobertura** = stock actual ÷ promedio diario de unidades vendidas.
- Las conclusiones se expresan solo con números ("subieron un 25 %, de 40 a 50 unidades"). **Nunca inventar causas.**
- Para que los reportes tengan sentido, generar varios meses de ventas de prueba con un script que use el mismo servicio de ventas (respeta stock y FEFO).

## Estructura de carpetas

```
farmacia-gestion/
├── README.md
├── .gitignore              ← incluye .env
├── .env.example
├── requirements.txt
├── database/
│   ├── 01_schema.sql
│   ├── 02_datos_iniciales.sql
│   ├── 03_vistas.sql
│   └── consultas/
├── docs/
│   ├── der.mwb / der.png
│   ├── decisiones_diseno.md
│   └── reglas_negocio.md
├── app/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── routers/
│   ├── schemas/
│   ├── services/
│   └── repositories/
├── scripts/
└── tests/
```

La estructura crece con el proyecto: no se crean carpetas vacías antes de necesitarlas.

## Roadmap

| Etapa | Qué se aprende | Resultado |
|---|---|---|
| 0. Entorno | MySQL 8.4 LTS, Workbench, Python 3.12+, Git, VS Code | Conexión desde Workbench; repositorio creado |
| 1. Diseño | Modelo ER, cardinalidades, PK/FK, 1FN-2FN-3FN, reglas de negocio, alcance | DER, `decisiones_diseno.md`, `reglas_negocio.md` |
| 2. Creación | `CREATE TABLE`, tipos de datos, restricciones, FK, `INSERT` | Scripts que recrean la base con datos de ejemplo |
| 3. SQL | `JOIN`, `GROUP BY`/`HAVING`, subconsultas, vistas, transacciones manuales | Vistas de stock y vencimientos; venta manual en una transacción |
| 4. Python + MySQL | venv, pip, cursores, parámetros, `try/except/finally`, commit/rollback, módulos | `database.py` y script que consulta stock y registra un movimiento |
| 5. FastAPI | HTTP, REST, Pydantic, routers, códigos de estado, `/docs`, pytest | CRUD del catálogo documentado y testeado |
| 6. Funcionalidades | Módulo completo de SQL a test. Orden: interacciones → inventario → ventas (FEFO, transacciones, `SELECT ... FOR UPDATE`) → pedidos → reportes | Sistema completo por API |
| 7. Interfaz | Elegir tecnología (Streamlit, HTML + JS, framework) | Dashboard usable sin código |
| 8. Calidad y portfolio | Tests de error, índices, `EXPLAIN`, documentación | README, capturas, repositorio presentable |

- Tests desde la Etapa 5: cada endpoint con al menos un caso exitoso y uno de error.
- Commits chicos y frecuentes desde el primer día.

## Prioridades

| Prioridad | Funcionalidades |
|---|---|
| Alta (versión mínima) | Catálogo con búsqueda y filtros, lotes y movimientos, ventas FEFO transaccionales, alertas de stock bajo y vencimiento, validación de datos, documentación de la API |
| Media | Pedidos y recepción, interacciones con datos verificados, reportes mensuales y comparativos, ganancia bruta |
| Después | Usuarios, roles, permisos, auditoría, exportación CSV/Excel, gráficos, notificaciones automáticas, Docker |

**Fuera del alcance de la primera versión:** clientes, recetas, obras sociales, medios de pago, facturación, venta fraccionada.

## Errores a evitar

1. `FLOAT` para dinero → `DECIMAL(10,2)`.
2. Guardar el stock total en `medicamento` además de en los lotes.
3. No copiar el precio en `detalle_venta`.
4. Borrar registros con historial.
5. Varios valores en una columna (`'paracetamol, cafeína'`): rompe la 1FN.
6. Interpretar la falta de datos médicos como seguridad.
7. Ventas sin transacción; ventas simultáneas sobre la última unidad (`SELECT ... FOR UPDATE`).
8. Consultas armadas concatenando texto; contraseñas subidas a GitHub.
9. Vencimientos con solo mes/año (ej. "VTO 08/2027"): definir y documentar una regla (ej. último día del mes).
10. Nombres inconsistentes.
11. Diseñar la base pensando en los endpoints: primero el modelo de datos, después la API.

## Estado actual

- Planificación general: hecha.
- Etapa 0: hecha. Entorno: Python 3.14.0, Git 2.53.0, MySQL Server 8.0.46 (servicio `MySQL80`), MySQL Workbench 8.0.46. Repositorio en GitHub: `brschirino-pixel/farmacia-gestion`.
- Etapa 1, paso 1 (alcance y reglas de negocio): escrito en `docs/reglas_negocio.md`. Decisiones de la autora:
  1. Venta solo por envase completo.
  2. Medicamentos bajo receta: solo advertencia (la decide Python, la muestra FastAPI).
  3. "Próximo a vencer": 30 días por defecto en `.env` (`DIAS_PROXIMO_VENCER`); cada consulta puede cambiarlo con `?dias=`.
  4. Vencimiento con solo mes/año → último día del mes. Un lote es vendible solo si `fecha_vencimiento > hoy` (el día del vencimiento ya no se vende).
  5. La fecha de vencimiento de un lote se puede corregir, y cada corrección se registra (tabla `correccion_vencimiento`).
- Pendientes de definir (sección 7 de `reglas_negocio.md`): recepción de lotes vencidos o próximos a vencer; baja de lotes vencidos (manual o propuesta por el sistema).
- Commit y push de `CLAUDE.md` y `docs/reglas_negocio.md`: hechos.
- Medicamentos de ejemplo: `docs/medicamentos_ejemplo.md`, 10 presentaciones tomadas de los listados mensuales "Autorizaciones VNM" de ANMAT (2023). Falta que la autora verifique en el buscador del VNM la condición de venta y la vigencia, y que decida las preguntas de diseño de ese documento (sal en el principio activo, concentración por volumen, unidad del contenido, certificado, formas farmacéuticas, UHE).
- Decisiones de diseño D1–D8 registradas en `docs/decisiones_diseno.md` (la autora delegó la elección; tiene que poder explicarlas). Pendiente: valores exactos de condición de venta, según el VNM.
- Próximo paso: DER (Etapa 1, paso 2).
