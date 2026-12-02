# CHANGELOG — investigación GSMG.io 5 BTC

Formato: entradas más recientes arriba. «Sesión» = jornada de investigación con
entregables verificados; los negativos también se registran (disciplina del proyecto).

## 2026-12-02

- **Errata E5 de la auditoría L:** `H3_INFORME.md` §6 citaba la negativa de H3 como
  «N64», ID que pertenece a la sesión F (misma clase de colisión que E4). La negativa
  de H3 (extracción prima del plaintext de fase 3.2 en cuadrícula 14×173, 16 variantes,
  0 coincidencias exactas/parciales contra payload60/dbbi/faed) queda registrada como
  **N80** en el libro mayor (52 filas, N17–N80). `AUDITORIA_L_ERRATA.md` actualizado
  (E1–E5, con evidencia reproducible); la nota de consolidación de
  `AUDITORIA_CRITICA.md` enumera ahora las cinco erratas — el cuerpo del documento se
  preserva sin reescribir, conforme a la política declarada.
- **Intake del pack de fuentes SalPhaseIon (2026-12-01):** 52/52 archivos verificados
  contra el manifest SHA256 del pack; 11 insumos canónicos integrados en `datos/`
  (plaintext Bifid 570, monólogo del Arquitecto 1539, bloques M104/M63/M29/M40,
  VIC 149 dígitos + 91 letras, tres contenedores AES en Base64); diff contra el corpus
  local: **13/13 insumos canónicos coinciden byte a byte** (cero deriva entre líneas de
  investigación); guía operativa, inventario de materiales nuevos (experiments/poster/
  reports del 2026-11-24) y evaluación de conflictos documentados en
  `docs/SALPH_HANDOFF_20261201.md` (candidato de 69 chars y XOR de siete tokens siguen
  SIN autenticar; z es parte del Base64; VIC sin tablero recuperado; conflicto del
  mantenedor 13-11-2026 vs checkpoint Cuevabit 2025-08-09 evaluado — clasificaciones
  sin cambios). El puzzle sigue SIN RESOLVER.
- **CI:** workflow de verificación añadido (`.github/workflows/ci.yml`: hashes
  anclados + consistencia del libro mayor, sin escaneos cripto);
  `scripts/verifica_hashes.py` extendido a los 13 artefactos de `datos/` (2 hex + 11
  nuevos). README actualizado (rango del libro mayor N17–N80, H3 = 16 variantes).
- Nota de proceso: el commit e719b42 citaba el libro mayor y este CHANGELOG sin
  incluirlos; se subsana en este commit (los archivos llegan aquí). Nota de nombre: el
  nombre canónico del repositorio es `gsmg.io-puzzle`; la entrada del 2026-11-23 lo
  citaba con errata tipográfica («gsgm»). GitHub redirige ambas formas.

## 2026-11-23

- **Repositorio** inicial de consolidación (`cinclancr/gsgm.io-puzzle`): estructura,
  meta-documentos, docs maestros, datos textuales, scripts y resultados.
- **Sesión L (auditoría crítica):** auditoría de la primera apertura AES (cadena 1→4
  reproducida byte a byte desde 7 sobres primarios con documentación completa);
  verificación de inconsistencias de la sesión K; censo de 81 sobres;
  `AUDITORIA_CRITICA.md`, `AUDITORIA_DEMOS_L.json`, `MANIFEST_SOBRES.csv`,
  `CADENA_1_4_REPRODUCCION.json`, `FASE32_PLAINTEXT_2422B.bin`.
  - Hipótesis: H1 (payload60/tablero estradal) NEGATIVA; H2 (mapeo documental del
    acertijo) VERIFICADA (documental); H4 (operando 29 B / «+-») NEGATIVA;
    H3 y H5 formuladas.
- **Errata de la auditoría L:** tres correcciones con evidencia
  (`docs/AUDITORIA_L_ERRATA.md`, `resultados/L_ERRATA_EVIDENCIA.json`,
  `resultados/k_sweep_v3_resumen.json`): distribución del barrido v3 (6.383 =
  6.362+20+1, no «6.129»), alcance del barrido (9 sobres, urlblob solo = 695) y
  longitud de la preimagen 10d6a2c5 (109, no «100»).
- **H3 ejecutada:** 2.422 B sobre cuadrícula de 14 columnas con extracción prima,
  16 variantes contra payload60/dbbi/faed — ver `docs/H3_INFORME.md`,
  `scripts/fase32_h3.py`, `resultados/H3_RESULTADOS.json`.
- **Sesiones I, J, K (2026-11-23):** barridos y verificaciones intermedias
  (anstoo, preimagen 10d6a2c5, censo k1, aperturas comunitarias, refutaciones,
  WAVE OP_RETURN, cierre del frente urlblob). Informes en `sesiones/`.

## 2026-11-22

- **Sesiones B–H (SalPhaseIon):** estructura, baterías, tablero estradal, payload60,
  Vigenère/Beaufort, PBKDF2, claves combinadas, barridos AES; informes en `sesiones/`.
- Continuación y plan de ejecución (`sesiones/SESION_20261122_CONTINUACION.md`).

## 2026-11-21

- **Hallazgos H1–H31** (`docs/HALLAZGOS_NUEVOS.md`): auditoría forense del PNG
  original, espiral reproducida, figura central de 37 bloques, mecanismo Bifid,
  sondeos vivos (L/CDX/OP_RETURN), refutaciones.
- **Experimentos E1–E21:** menú de cifrados, matrixsumlist-2, puerta no textual,
  auditoría color→token, transformación canónica, lastwords, selector, direcciones.
- Manifest AES 7.194, ledger de negativas N01–N35, conciliación de candidatos.

## Anteriores (corpus consolidado)

- Intake forense del corpus upstream (raw/manifests, provenance por artefacto:
  web viva, archive.org, GitHub, Telegram), experimentos 003–072, recuperación de
  historia de posts, cadena 1→4 (reproducción), SalPhaseIon (bifid/final),
  GSMG-CLEAN (datos derivados). Índice: `indice/CORPUS_INDICE.md`.
