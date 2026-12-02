# SALPH_HANDOFF_20261201.md — intake del pack de fuentes SalPhaseIon (2026-12-01)

**Fecha de intake: 2026-12-02. Procedencia: pack de handoff `GSMG_SalPhaseIon_Source_Pack_20261201`
(elaborado por la instancia de investigación compañera; 53 archivos, 52 verificados contra su
`SHA256_MANIFEST.json` — el archivo 53 es el propio manifest). Estado: SIN CAMBIO de ninguna
clasificación; el pack aporta insumos canónicos verificados y guía de trabajo, no soluciones.**

## 1. Qué se integró y qué no

**Integrado en `datos/` (11 archivos, cada uno verificado contra el manifest del pack y anclado
en `scripts/verifica_hashes.py`):**

| Archivo | Contenido | Longitud |
|---|---|---|
| `BIFID_PLAINTEXT_570.txt` | plaintext Bifid de FAED (clave DBIFHCEGA; cuadro DBIFHCEGAKLMNOPQRSTUVWXYZ; periodo 570; J omitido) | 570 |
| `ARCHITECT_MONOLOGUE_1539.txt` | monólogo del Arquitecto (fuente de los tokens) | 1.539 |
| `M104_matrixsumlist.txt` | bloque numérico → ASCII `matrixsumlist` | 104 |
| `M63_lastwordsbeforearchichoice.txt` | bloque numérico → ASCII `lastwordsbeforearchichoice` | 63 |
| `M29_thispassword.txt` | bloque numérico → ASCII `thispassword` | 29 |
| `M40_enter_bits.txt` | bloque binario → ASCII `enter` | 40 |
| `VIC_numeric_149_digits.txt` | entrada numérica exacta del VIC | 149 |
| `VIC_reported_plaintext_91.txt` | plaintext de 91 letras reportado históricamente | 91 |
| `aes_SalPhaseIon_inner.b64` | contenedor Base64 original (63 + z + 64; la `z` es parte del Base64) | 128 chars |
| `aes_Phase32_terminal.b64` | contenedor Base64 del terminal 3.2.2 | 128 chars |
| `aes_Cosmic_Duality.b64` | contenedor Base64 de Cosmic Duality | 1.792 chars |

Los tres contenedores decodifican a 96/96/1.344 B con sales `3ab585348552415d`,
`b45a5e3d827593ca` y `2d3f6fe06dc950e6` — consistentes con la auditoría L §2.

**No integrado** (queda en el corpus local de origen, referenciado por el manifest del pack):
experimentos/recuperaciones de resultados (rabbit geometry, 479, matrix19/57, z-four, reverse),
poster 14×14 (ya representado en el corpus), informes de sesiones previas (ya en `sesiones/`).
El pack NO contiene claves ni material privado; sin conflicto con `SECURITY.md`.

## 2. Hechos canónicos (del HANDOFF_CANONICAL_INPUTS.txt del pack, verificados)

- DBBI (91) sha256 `71fe4625…c5ca`; M104 (104) sha256 `29b59b58…26a5`; FAED (570) sha256
  `066191b4…f3c2` — ya presentes como `DBBI_91.txt` / `FAED_570.txt`.
- Plaintext Bifid (570): sha256 del contenido de 570 chars `0c5d984f…7745e`; **Z única en la
  posición 98 (1-based)**; B = plaintext[::2], C = plaintext[1::2] son canales derivados de la
  fuente — NO prueba de que dividir sea la siguiente operación intencional.
- Monólogo (1.539): `text[479:489] = privatekey` (0-based); `text[1089:1114] =
  reinsertingtheprimebasics`; otro `privatekey` en el offset 1238. Hechos posicionales, no regla
  de extracción probada.
- VIC: 149 dígitos exactos + plaintext de 91 letras reportado + etiqueta de alfabeto/keyword
  `FUBCDORA.LETHINGKYMVPS.JQZXW` + filas de escape 1 y 4; el script compañero registra
  `THEMATRIXHASYOU`. **El tablero checkerboard/decodificador completo NO fue recuperado**: no
  constituye una reproducción VIC completa.
- Contenedor SalPhaseIon: el Base64 original de 128 chars es `63 chars + z + 64 chars`;
  **la `z` es parte del flujo Base64 y no debe eliminarse**; 96 B decodificados;
  sha256 `9e2831e1…a258`.

## 3. Estado de los candidatos a contraseña (sin cambios de clasificación)

- **Candidato histórico de 69 chars** `matrixsumlistenterlastwordsbeforearchichoicethispasswordmatrixsumlist`
  (composición: 5 bloques M104+M40+M63+M29+M104): sigue siendo SOLO un candidato histórico; el
  ensayo MD5/Base64-editada produjo un único byte de relleno `01` y 79 B binarios — no es un
  descifrado autenticado (ver `reports/AES_FALSE_POSITIVES_AND_CONFLICTS.md` del pack y la regla
  «el padding no valida por sí solo»).
- **XOR de siete tokens** `a795de11…0735` (matrixsumlist, enter, lastwordsbeforearchichoice,
  thispassword, matrixsumlist, yourlastcommand, secondanswer): aritméticamente reproducible,
  PERO no confirmado por el creador; el mantenedor del repositorio upstream (13-11-2026) negó la
  existencia de un plaintext canónico cósmico y confirmó que los tres blobs AES siguen sin
  descifrar; `cosmic_A.bin` / Issue #123 quedan excluidos como artefacto comunitario ajeno.

## 4. Guía operativa adoptada del pack (NEXT_STEPS.md, coherente con nuestras reglas)

1. Re-ejecutar el manifest y las aserciones antes de todo análisis; nunca editar DBBI/FAED ni
   los Base64 originales.
2. Auditar de forma independiente el parse 83/84 celdas de DBBI (desacuerdo en la posición 73);
   mantener ambos parses; NO insertar `e` en el original.
3. Investigar `matrixsumlist` como OPERADOR (sumas de filas/columnas, indexación de color/primo,
   dirección de recorrido, regla de anulación) con definiciones pre-registradas antes de comparar
   contra DBBI/FAED.
4. Comparar 7×12 y 6×14 solo donde una pista de fuente fije las dimensiones (`HILLFEXMGSGQ` es
   dependiente de la geometría y no es una clave Hill confirmada).
5. Sin enumeración AES amplia hasta que el operador matriz/DBBI produzca un candidato predicho
   de forma independiente.
6. H5 (segunda lectura EBCDIC, codepages CP273/CP037/CP500/CP1026/CP1141) sigue formulada y
   pendiente — probabilidad baja.

## 5. Diff contra el corpus local (ejecutado 2026-12-02)

**Insumos canónicos: 13/13 coinciden byte a byte** entre el pack y `datos/` (DBBI, FAED,
plaintext Bifid 570, monólogo 1539, M104/M63/M29/M40, VIC 149/91, tres contenedores AES
Base64) — cero deriva entre la línea kimi y la nuestra. Nota de convención: los hashes del
HANDOFF del pack son del **contenido sin el salto de línea final** (p. ej. Bifid 570 =
`0c5d984f…`); los anclajes de este repo en `verifica_hashes.py` son del **archivo completo**
(Bifid 570 = `e597cb12…`). Ambas convenciones se documentan para evitar falsos desacuerdos.

**Materiales genuinamente nuevos (no integrados en el repo, disponibles en el corpus local
de origen):** `experiments/` (8 ledgers del 2026-11-24: geometría rabbit, 479, matrix19/57,
reverse, z-four, igualdad de pares + script de auditoría de coordenadas), `poster/`
(matriz 14×14 CSV + espiral 196 bits/símbolos, reproducible del notebook público),
`reports/AES_FALSE_POSITIVES_AND_CONFLICTS.md`, y los informes maestros guardados.

**Conflictos evaluados — ninguno cambia una clasificación:**

- Pack: «69-char candidate NOT authenticated (single 01 pad under disputed edited-Base64/
  EVP-MD5 path)». Nosotros: cadena 1 VERIFICADA como descifrado vía cruce WIF
  (GalloClaudio64 2026-01-01, 2⁻²⁵⁶) + encadenamiento. No es conflicto: kimi no disponía
  del cruce WIF; el pad-01 citado es el mismo que nuestra regla maneja (el padding no
  valida solo; el cruce sí).
- Pack: «Maintainer (13-11-2026): no canonical plaintext; three remaining AES blobs not
  decrypted». Nosotros: cadenas 1–3 reproducidas con contraseñas publicadas (2025-12 →
  2026-01) y checkpoint de Cuevabit del **2025-08-09** (sha256 `4f7a1e4e…`, 15 meses antes
  de la afirmación del mantenedor) — evidencia primaria independiente que contradice «not
  decrypted» para Cosmic Duality. Se registra como conflicto con fuente secundaria; la
  clasificación A/B de la auditoría L §2 se mantiene.
- Pack: `cosmic_A.bin` / Issue #123 «made up, unrelated» — nunca fue insumo nuestro;
  coincidencia de criterios, excluido.
- Pack: VIC sin tablero completo — coherente con nuestro estado (tablero estradal derivado
  por alineación 149↔91; H1 negativa). Sin conflicto.

**Diferencias de inventario declaradas por el pack:** `H_OPERACIONES_TODAS_SESION_H.csv` y
`H_PRUEBAS_NEGATIVAS_SESION_H.csv` «no se encontraron» en su inventario: en NUESTRO corpus
local ambos archivos existen (`download/`), con el ledger propio de la sesión H en N67–N75
(base de la errata E4/E5). Ninguna acción requerida; se deja constancia para evitar doble
registro.
