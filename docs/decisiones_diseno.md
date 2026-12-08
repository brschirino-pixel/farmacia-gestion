# Decisiones de diseño

Registro de **por qué** el modelo de datos es como es. Cada decisión indica el problema, las opciones que se evaluaron, la elegida y su justificación.

Las decisiones de esta primera tanda surgieron de probar el modelo con presentaciones reales (ver [medicamentos_ejemplo.md](medicamentos_ejemplo.md)).

---

## D1. El principio activo se guarda sin la sal

**Problema:** ANMAT registra "LOSARTAN POTASICO", "ENALAPRIL MALEATO", "AMOXICILINA (COMO TRIHIDRATO)". ¿Qué se guarda en `principio_activo`?

**Opciones:**

- **A.** `principio_activo` = "losartán". La sal ("potásico") se guarda en la tabla intermedia, como dato de cada presentación.
- **B.** `principio_activo` = "losartán potásico".

**Elegida: A.**

**Por qué:**

- El efecto y las interacciones dependen del losartán, no de la sal. Con la opción B, un mismo fármaco con dos sales distintas ocuparía dos filas, y cada interacción tendría que cargarse dos veces. Si se olvida una, el sistema mostraría "No hay interacciones registradas" para un medicamento que sí las tiene.
- Al buscar "losartan" aparecen todas las presentaciones que lo contienen, sin importar la sal.

**Consecuencia en el modelo:** `medicamento_principio_activo` tiene la columna `forma_quimica` (opcional): "potásico", "maleato", "trihidrato".

**Búsqueda sin tildes ni mayúsculas:** se usa la collation por defecto de MySQL 8, `utf8mb4_0900_ai_ci` (*accent insensitive, case insensitive*). Así, `losartan` encuentra `Losartán` sin código adicional.

---

## D2. La concentración se guarda en columnas separadas, no como texto

**Problema:** las concentraciones tienen formatos distintos: "100 MG", "100 MCG", "500 MG/5 ML", "57 MG/5 ML".

**Opciones:**

- **A.** Un texto libre: `'500 mg/5 ml'`.
- **B.** Varias columnas: cantidad, unidad y, si corresponde, la cantidad y unidad de referencia.

**Elegida: B.**

| Ejemplo | `cantidad` | `unidad` | `por_cantidad` | `por_unidad` |
|---|---|---|---|---|
| 100 MCG (comprimido) | 100 | mcg | NULL | NULL |
| 500 MG/5 ML (suspensión) | 500 | mg | 5 | ml |

**Por qué:**

- Con texto libre conviven "500mg", "500 MG" y "500 mg." para el mismo dato, y no se puede ordenar ni comparar.
- La unidad sale de una lista cerrada (`mg`, `mcg`, `g`, `UI`, `ml`), que MySQL controla con un `CHECK`.
- `cantidad` es `DECIMAL`, porque hay concentraciones con decimales.

---

## D3. El contenido del envase se guarda como cantidad + unidad

**Problema:** "50 UNIDADES", "BLISTER POR 16 UNIDADES", "ENVASE POR 90 ML".

**Elegida:** `contenido_cantidad` (`DECIMAL`) + `contenido_unidad` (lista cerrada: `unidad`, `ml`, `g`).

| Fuente | `contenido_cantidad` | `contenido_unidad` |
|---|---|---|
| BLISTER POR 16 UNIDADES | 16 | unidad |
| ENVASE POR 90 ML | 90 | ml |

**Por qué:** "16 unidades" y "90 ml" no se pueden comparar si se guardan como un solo número. El tipo de unidad (comprimido, cápsula, sobre) ya lo indica la forma farmacéutica, así que no se repite.

---

## D4. La forma farmacéutica tiene su propia tabla; la vía de administración es una lista con `CHECK`

**Problema:** ANMAT usa muchas formas ("COMPRIMIDO", "COMPRIMIDO RECUBIERTO", "POLVO PARA PREPARAR SUSPENSION ORAL", "COMPRIMIDO RECUBIERTO DE LIBERACION PROLONGADA"…). Las vías son pocas (oral, tópica, inyectable…).

**Elegida:**

- **Forma farmacéutica → tabla `forma_farmaceutica`**, con FK desde `medicamento`.
- **Vía de administración → columna con `CHECK`** sobre una lista fija.

**Por qué la diferencia:**

- Las formas son muchas y la lista crece. Una tabla permite agregar formas sin modificar el esquema, y la FK impide escribir la misma forma de dos maneras distintas.
- Las vías son pocas y casi no cambian. Una tabla aparte sería más estructura de la necesaria.

El tipo de liberación ("liberación prolongada") se considera parte de la forma farmacéutica, como lo registra ANMAT.

---

## D5. El número de certificado de ANMAT se guarda en `medicamento`, sin `UNIQUE`

**Problema:** un certificado ANMAT corresponde a un **producto**, que puede tener varias presentaciones (Prisonil A x30 y x60 comparten el certificado 59437).

**Opciones:**

- **A.** Crear una tabla `producto` (certificado, nombre comercial, laboratorio) y que cada presentación apunte a ella.
- **B.** Guardar `numero_certificado` en `medicamento`, opcional y sin `UNIQUE`.

**Elegida: B, para la primera versión.**

**Por qué:**

- Mantiene la decisión "1 fila de `medicamento` = 1 presentación" y evita una tabla más mientras se aprende.
- **Costo aceptado:** el nombre comercial, el laboratorio y el certificado se repiten entre presentaciones del mismo producto. Esto es una dependencia transitiva (certificado → laboratorio), que la 3FN pide evitar.
- **Mejora futura:** si el catálogo crece, se separa la tabla `producto` (opción A).

---

## D6. La condición de venta es una lista cerrada

**Elegida:** columna con `CHECK` sobre una lista fija de condiciones.

**Por qué:** la regla 2.2 (advertencia por receta) depende de este valor. Si se escribe a mano ("Bajo receta", "receta", "V.B.R."), la regla falla.

**Pendiente:** definir los valores exactos de la lista **a partir de lo que figura en el VNM** al verificar los medicamentos de ejemplo. No se inventan categorías.

---

## D7. Los productos de uso hospitalario exclusivo (UHE) quedan fuera del catálogo

**Por qué:** no se venden en una farmacia comercial. Agregarlos obligaría a sumar una condición que la venta tendría que bloquear, sin ningún beneficio para la primera versión.

---

## D8. Los errores evidentes de la fuente se corrigen al cargar

**Ejemplo:** ANMAT escribe "ORGANON AGENTINA S.R.L.". Se carga "ORGANON ARGENTINA S.R.L.".

**Por qué:** un nombre mal escrito genera duplicados ("Organon Agentina" y "Organon Argentina" como dos laboratorios). Cada corrección se anota en `medicamentos_ejemplo.md` para que se pueda rastrear.
