# REPRODUCIBILITY — GSMG.io 5 BTC

## Entorno de verificación

- Python 3.10+ (verificado en 3.12); sin dependencias externas para los scripts de
  este repositorio salvo indicación expresa (hashlib/json/csv/csv estándar).
- `openssl` (solo para reproducciones externas de los eslabones AES; los textos de
  las contraseñas ya están publicados upstream por terceros).
- CI (`.github/workflows/ci.yml`) re-ejecuta los scripts embebidos en cada push/PR
  (añadida 2026-12-02: verificación de hashes anclados + consistencia del libro mayor
  de negativas; sin escaneos cripto).

## Artefactos ancla (SHA-256)

| Artefacto | Bytes | SHA-256 | Forma en este repo |
|---|---|---|---|
| Fase 3.2 plaintext | 2.422 | `b82afeb86f9e50848220f9b64b744b821400308aea273a1c949b9d2d0e408a34` | `datos/fase32_plaintext_2422b.hex` |
| Cadena 4 plaintext | 1.151 | `e4269ed5fbb202a81e5e1aa6b5190fdd1ea126b2c8547ea7cdbdf45387ea135b` | `datos/chain4_plaintext_1151b.hex` |
| Barrido v3 (resultados) | — | `8c5b4f73a014cf5f282555f8c2f796279088d377d3c65bf09526aae02e1681a1` | resumen: `resultados/k_sweep_v3_resumen.json` (archivo completo en corpus local, no hospedado) |
| png del puzzle | 29.931 | `38125bbdf1ea58b9b30b075bc6bf71e4089d04bba37098317e47097e2f2a1830` | corpus local (no hospedado) |

### Insumos canónicos del pack SalPhaseIon (2026-12-01, añadidos 2026-12-02)

Hash SHA-256 de los **bytes exactos** de cada archivo (verificados contra el
manifest del pack; contexto en `docs/SALPH_HANDOFF_20261201.md`):

| Archivo | SHA-256 |
|---|---|
| `datos/BIFID_PLAINTEXT_570.txt` | `e597cb129ee89a39aac281df350c31f47c827783e710e7407740969ce021c377` |
| `datos/ARCHITECT_MONOLOGUE_1539.txt` | `b08a3151c88cdeb3b2e730a9d9445e1a349498d89bc94ba1d0837f9e04cc3bcd` |
| `datos/M104_matrixsumlist.txt` | `c1186ca5ee8806be6eb67269157e264003780ad7026c536c63debbe6520b3a28` |
| `datos/M63_lastwordsbeforearchichoice.txt` | `38e6485b78890bcaa1b016a82263b8082fa00aa581ac390bacc74eaeed793e6b` |
| `datos/M29_thispassword.txt` | `49dcff099d26d1198428e3c6f0b1dd470a2165809b30441d6a6789dabe3228c7` |
| `datos/M40_enter_bits.txt` | `b3ed2205789906fc111b0bdcd8b87d7c2624be5b73c9fe6a4559e6184ef33ef9` |
| `datos/VIC_numeric_149_digits.txt` | `3725ee365db3caad044df38922f0d7f0cfb427680f1f9f9a086abf72758f6eab` |
| `datos/VIC_reported_plaintext_91.txt` | `0f8fd053a2c767c1cfc3332ab5443b5e176199d38311a0885caefa761678b2d1` |
| `datos/aes_SalPhaseIon_inner.b64` | `21f198a9324514f3f06468931cbbc1db6fbec98a64a72567f83bafd2367b52be` |
| `datos/aes_Phase32_terminal.b64` | `a31de4756889a4778ed76c19a4a5007e55dbfc6c65f2f4e865761b115e9a36cb` |
| `datos/aes_Cosmic_Duality.b64` | `08cb582371bb035a033de9949b745c1e0071b4b234ae6e47b8ddc9f30a7de31c` |

Todos los anteriores los comprueba `scripts/verifica_hashes.py`, que además valida
la consistencia estructural del libro mayor `negativos/PRUEBAS_NEGATIVAS.csv`
(52 filas, N17–N80, sin duplicados, N76–N80 presentes — erratas E4/E5).

## Scripts ejecutables en este repositorio

```bash
# 1. Verificación de hashes de los datos embebidos
python3 scripts/verifica_hashes.py

# 2. Evidencia de la errata de la auditoría L (§3.2/§3.3 de AUDITORIA_CRITICA.md)
python3 scripts/l_errata_evidence.py

# 3. Hipótesis H3: 2.422 B sobre cuadrícula 14 con extracción prima
python3 scripts/fase32_h3.py
```

Salida esperada: `OK` por verificación, y JSON de resultados en `resultados/`.

## Corpus local completo (no hospedado)

El corpus de trabajo (intake crudo, experimentos 003–072, todos los scripts de
sesión y JSON de resultados) permanece en la máquina de investigación y está
indexado con anclajes de hash en `indice/CORPUS_INDICE.md`. Los materiales binarios
de terceros no se rehospedan en este repositorio (licencias upstream, ver
`SOURCES.md`); los datos necesarios para reproducir las conclusiones embebidas
están en forma textual bajo `datos/`.

## Reglas

- Cada afirmación de estado («VERIFICADA», «NEGATIVA», «NO AUTENTICADO») se apoya
  en un artefacto citado (JSON/CSV/MD) o en un script ejecutable.
- Un resultado negativo también se registra (ledger `negativos/`).
- Ningún script de este repositorio ejecuta fuerza bruta sobre ECDLP/SHA-256/HASH160.
