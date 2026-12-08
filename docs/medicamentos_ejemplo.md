# Medicamentos de ejemplo (prueba del modelo de datos)

Diez presentaciones reales que sirven para poner a prueba el diseño de la base **antes** de crear las tablas. No son todavía datos para cargar.

## Criterio de selección

1. **Qué principios activos.** Se partió de los más dispensados en Argentina según IQVIA (informe publicado por TN y citado por [TodoJujuy, 2021](https://www.todojujuy.com/salud/cuales-son-los-medicamentos-mas-recetados-argentina-n210723)): levotiroxina, aspirina, enalapril, alprazolam, clonazepam, bisoprolol, losartán, paracetamol y metformina. Para analgésicos de venta libre, ibuprofeno ([iProfesional, 2023](https://www.iprofesional.com/salud/379062-remedios-los-10-que-mas-toman-los-argentinos-y-para-que-sirven), con datos del Observatorio de COFA).
2. **De dónde salen los datos de cada presentación.** De los listados mensuales oficiales de ANMAT *"Autorizaciones VNM"* (Vademécum Nacional de Medicamentos) de 2023, consultados el 08/12/2026.
3. **Casos que ponen a prueba el diseño.** Se sumó amoxicilina (sola y combinada), porque aporta una combinación y una suspensión.

**Limitación:** esos listados solo incluyen las autorizaciones de cada mes, no el vademécum completo. En los meses revisados (enero a junio de 2023) no aparecen presentaciones aptas de aspirina, alprazolam, clonazepam, bisoprolol, metformina sola ni ibuprofeno.

## Presentaciones

Los datos se copiaron tal como figuran en la fuente.

| # | Nombre comercial | Principio(s) activo(s) | Concentración | Forma farmacéutica | Contenido del envase | Laboratorio titular | N.º certificado | Condición de venta | Fuente |
|---|---|---|---|---|---|---|---|---|---|
| 1 | LEVOTIROXINA GSK | LEVOTIROXINA SODICA | 100 MCG | COMPRIMIDO | 50 UNIDADES | GSK BIOPHARMA ARGENTINA S.A. | 22058 | no figura | [VNM mayo 2023](https://www.anmat.gob.ar/Medicamentos/Autorizaciones_VNM_MAYO_2023.pdf) |
| 2 | RENITEC | ENALAPRIL MALEATO | 20 mg | COMPRIMIDO | ENVASE POR 30 COMPRIMIDOS | ORGANON ARGENTINA S.R.L. (la fuente dice "AGENTINA") | 38284 | no figura | [VNM febrero 2023](https://www.anmat.gob.ar/Medicamentos/Autorizaciones_VNM_FEBRERO_2023.pdf) |
| 3 | COZAAREX | LOSARTAN POTASICO | 100 MG | COMPRIMIDO | ENVASE POR 30 COMPRIMIDOS | ORGANON ARGENTINA S.R.L. | 44568 | no figura | [VNM abril 2023](https://www.anmat.gob.ar/Medicamentos/Autorizaciones_VNM_ABRIL_2023.pdf) |
| 4 | ENROMIC | LOSARTAN POTASICO | 50 MG | COMPRIMIDO RECUBIERTO | 60 UNIDADES | MICROSULES ARGENTINA S.A. | 46914 | no figura | [VNM junio 2023](https://www.anmat.gob.ar/Medicamentos/Autorizaciones_VNM_JUNIO_2023.pdf) |
| 5 | PRISONIL A 50 MG-5 MG | LOSARTAN POTASICO + AMLODIPINO | 50 MG + 5 MG | COMPRIMIDO RECUBIERTO | 30 UNIDADES | LABORATORIO AUSTRAL S.A. | 59437 | no figura | [VNM marzo 2023](https://www.anmat.gob.ar/Medicamentos/Autorizaciones_VNM_MARZO_2023.pdf) |
| 6 | PRISONIL A 50 MG-5 MG | LOSARTAN POTASICO + AMLODIPINO | 50 MG + 5 MG | COMPRIMIDO RECUBIERTO | 60 UNIDADES | LABORATORIO AUSTRAL S.A. | 59437 | no figura | [VNM marzo 2023](https://www.anmat.gob.ar/Medicamentos/Autorizaciones_VNM_MARZO_2023.pdf) |
| 7 | PARACETAMOL ISA 1G | PARACETAMOL | 1000 MG | COMPRIMIDO | 24 UNIDADES | INSTITUTO SEROTERAPICO ARGENTINO SAIC | 56322 | no figura | [VNM febrero 2023](https://www.anmat.gob.ar/Medicamentos/Autorizaciones_VNM_FEBRERO_2023.pdf) |
| 8 | AMOXIDAL | AMOXICILINA (COMO TRIHIDRATO) | 500 MG | COMPRIMIDO RECUBIERTO | BLISTER POR 16 UNIDADES | ROEMMERS S.A.I.C.F. | 34347 | no figura | [VNM mayo 2023](https://www.anmat.gob.ar/Medicamentos/Autorizaciones_VNM_MAYO_2023.pdf) |
| 9 | CLAMOXOL DUO | AMOXICILINA + ACIDO CLAVULANICO | 875 MG / 125 MG | COMPRIMIDO RECUBIERTO | 10 UNIDADES | LABORATORIO LEPETIT S.A. | 49124 | no figura | [VNM mayo 2023](https://www.anmat.gob.ar/Medicamentos/Autorizaciones_VNM_MAYO_2023.pdf) |
| 10 | AMOXOL | AMOXICILINA (COMO TRIHIDRATO) | 500 MG/5 ML | POLVO PARA PREPARAR SUSPENSION ORAL | ENVASE POR 90 ML | LABORATORIO LEPETIT S.A. | 35321 | no figura | [VNM abril 2023](https://www.anmat.gob.ar/Medicamentos/Autorizaciones_VNM_ABRIL_2023.pdf) |

**Pendiente de verificar en el buscador del VNM ([anmat.gob.ar/vnm](https://www.anmat.gob.ar/vnm)):**

- La condición de venta de cada presentación. Los listados mensuales no la incluyen.
- Que cada presentación siga vigente.
- La vía de administración (oral en todos los casos, según la forma farmacéutica, pero sin confirmar).

## Casos que ponen a prueba el diseño

| Caso | Dónde aparece | Pregunta de diseño |
|---|---|---|
| Mismo principio activo, distintos laboratorios | Filas 3 y 4 (losartán: Organon y Microsules) | Confirma que la marca y el principio activo son entidades distintas. |
| Misma marca, dos presentaciones | Filas 5 y 6 (Prisonil A x30 y x60) | Confirma que `medicamento` = presentación (dos filas). |
| Combinación de principios activos | Filas 5, 6 y 9 | Confirma la relación N:M y que la concentración va en la tabla intermedia. |
| Concentración por volumen | Fila 10 (500 MG/5 ML) | ¿La concentración es texto libre o se guarda como valor + unidad + volumen de referencia? |
| Contenido en ml y no en unidades | Fila 10 (90 ML) | El contenido del envase necesita cantidad **y** unidad. |
| La sal junto al principio activo | Filas 1, 2, 3, 8 ("SODICA", "MALEATO", "POTASICO", "COMO TRIHIDRATO") | ¿El principio activo es "losartán" o "losartán potásico"? Afecta la búsqueda y las interacciones. |
| Un certificado para varias presentaciones | Filas 5 y 6 (mismo certificado 59437) | El certificado de ANMAT corresponde al producto, no a la presentación. ¿Lo guardamos? ¿Dónde? |
| Variantes de forma farmacéutica | "COMPRIMIDO" y "COMPRIMIDO RECUBIERTO" | ¿Lista cerrada de formas (tabla propia) o texto libre? |
| Errores en la fuente oficial | Fila 2 ("AGENTINA") | Al cargar datos se corrigen errores evidentes y se documenta la corrección. |

## Otros hallazgos en los listados (no incluidos en la tabla)

- **"UHE" (uso hospitalario exclusivo):** algunas presentaciones de paracetamol e ibuprofeno de 340 unidades llevan esta marca. No se venden en una farmacia comercial. ¿Se excluyen del catálogo o se marca la condición?
- **Antigripal con cuatro componentes en sobres** (VIVITAFORTE ANTIGRIPAL, junio 2023): paracetamol, fenilefrina y otros dos componentes. En la tabla de la fuente no queda claro qué concentración corresponde a cada componente, así que no se cargó.
- **Metformina combinada con dapagliflozina, en comprimidos de liberación prolongada** (NEDAL MET XR, mayo 2023): la forma farmacéutica incluye el tipo de liberación.
