# Williams Entry Radar — Señales Semanales

Este archivo es generado automáticamente cada viernes 18:00 MX por `src/scheduler.ts`.
Cada entrada documenta las señales activas en esa semana.

---

## Metodología — definiciones de señal

El repo contiene **tres definiciones distintas de S1**, por diseño:

| Módulo              | Usado por                                                           | Condición S1                                                                                      | Comportamiento                                                     |
| ------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `src/scanner.ts`    | **Producción** (scheduler, scan-from-db, radar)                     | `ao<0 && ac<0 && ac > prev.ac && !ranging`                                                        | Etiqueta **cada semana** que AC sube en territorio negativo        |
| `src/signals.ts`    | Backtests (`backtest-phase2/3`, `backtest-w20`, `backtest-biotech`) | `ao<0 && ac<0 && acColor==="green" && prev.acColor==="red"` + AC cerca del fondo (lookback 8 wks) | Dispara **solo** en el primer verde tras rojo (gatillo de entrada) |
| `src/signals-s2.ts` | `backtest-s2.ts`                                                    | AC cruza cero + AO recuperando desde fondo reciente                                               | Confirmación estricta (más rara, mayor hit rate)                   |

**Consecuencia operativa:** las métricas históricas (HR%, avgRet, maxDD, aoLag) en `universe.ts` se calculan con la definición **estricta** (`signals.ts` o `signals-s2.ts`). El scanner de producción reporta **toda la ventana de observación**, no solo el gatillo. Por eso tickers como TMUS/BKNG/HSY/LMT/RTX aparecen como "Still S1, Holding" semana tras semana — están dentro de la ventana, no re-disparando entrada.

**No mezclar:** si en el futuro alguien quisiera medir performance "en vivo" tratando cada semana etiquetada como S1 en el scanner como una entrada nueva, los números divergirían del backtest porque estaría contando semanas de continuación. La asimetría es intencional (anclada en tag `pre-jarvis-universe-2026-04-25`).

**Umbrales relacionados** (definidos en `src/scanner.ts`):

- `NEAR_LOWS_PCT = 30` — el campo `nearLows` marca tickers en el bottom 30% del rango de 104 semanas. Este es el umbral citado como "structural lows" en el Journal.
- `RANGING_THRESHOLD = 0.15` — un ticker se considera lateralizando si `(max12 − min12) / avg12 < 15%`. Filtra señales en mercados sin convicción.
- Pre-Radar (Journal) usa un umbral **distinto** de `pricePercentile ≤ 15` aplicado solo a tickers con `signalLevel === "none"`.

---

## 2026-W17

**Run:** 2026-04-24 (manual — sesión de construcción Fase 3)
**Escaneados:** 79 | **S2:** 0 | **S1:** 17

### NIVEL 2 — ATENCIÓN (S2)

Sin señales S2 activas esta semana.

### NIVEL 1 — OBSERVACIÓN (S1)

| Ticker | Sector | T   | HR%   | Wks | Señal      |
| ------ | ------ | --- | ----- | --- | ---------- |
| PG     | XLP    | 1   | 65.4% | 1   | 2026-04-17 |
| CLX    | XLP    | 2   | —     | 1   | 2026-04-17 |
| GIS    | XLP    | 2   | —     | 1   | 2026-04-17 |
| SYY    | XLP    | 2   | —     | 1   | 2026-04-17 |
| KMB    | XLP    | 2   | —     | 1   | 2026-04-17 |
| MDLZ   | XLP    | 2   | —     | 1   | 2026-04-17 |
| NEE    | XLU    | 1   | 77.1% | 3   | 2026-04-03 |
| ED     | XLU    | 1   | 76.4% | 2   | 2026-04-10 |
| WEC    | XLU    | 1   | 80.4% | 4   | 2026-03-27 |
| DUK    | XLU    | 1   | 79.2% | 4   | 2026-03-27 |
| AEE    | XLU    | 1   | 78.0% | 4   | 2026-03-27 |
| XEL    | XLU    | 2   | —     | 3   | 2026-04-03 |
| LNT    | XLU    | 2   | —     | 2   | 2026-04-10 |
| EIX    | XLU    | 2   | —     | 2   | 2026-04-10 |
| NOC    | XLI    | 2   | —     | 1   | 2026-04-17 |
| RTX    | XLI    | 2   | —     | 1   | 2026-04-17 |
| UPS    | XLI    | 2   | —     | 1   | 2026-04-17 |

**Nota:** PG es el ticker de mayor calidad activo (Tier 1, señal nueva esta semana).
XLP en corrección amplia — múltiples S1 simultáneos son señal de sector, no de tickers individuales.

---

## 2026-W18

**Run:** 2026-05-02T00:06:02.732Z
**Escaneados:** 254 | **S2:** 0 | **S2D:** 7 | **S1:** 23

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)

| Ticker | Sector | T   | HR%   | AO      | AC    | Price% | Señal      |
| ------ | ------ | --- | ----- | ------- | ----- | ------ | ---------- |
| PG     | XLP    | 1   | 65.4% | -3.573  | 1.067 | 23%    | 2026-05-01 |
| CTAS   | XLI    | 2   | —%    | -13.069 | 0.743 | 6%     | 2026-05-01 |
| HD     | XLY    | 2   | —%    | -32.712 | 3.298 | 13%    | 2026-05-01 |
| LEN    | XLY    | 2   | —%    | -22.537 | 1.340 | 3%     | 2026-05-01 |
| CVS    | XLV    | 2   | —%    | -0.888  | 1.437 | 99%    | 2026-05-01 |
| F      | XLY    | 2   | —%    | -0.730  | 0.131 | 60%    | 2026-05-01 |
| EXR    | XLRE   | 2   | —%    | -0.358  | 1.827 | 37%    | 2026-05-01 |

### NIVEL 1 — OBSERVACIÓN (S1)

| Ticker | Sector | T   | HR% | Price% | Señal      |
| ------ | ------ | --- | --- | ------ | ---------- |
| CLX    | XLP    | 2   | —%  | 0%     | 2026-05-01 |
| GIS    | XLP    | 2   | —%  | 0%     | 2026-05-01 |
| HRL    | XLP    | 2   | —%  | 6%     | 2026-05-01 |
| MDT    | XLV    | 2   | —%  | 22%    | 2026-05-01 |
| ABT    | XLV    | 2   | —%  | 0%     | 2026-05-01 |
| SYK    | XLV    | 2   | —%  | 0%     | 2026-05-01 |
| MOS    | XLB    | 2   | —%  | 3%     | 2026-05-01 |
| NKE    | XLY    | 2   | —%  | 4%     | 2026-05-01 |
| CRM    | XLK    | 2   | —%  | 10%    | 2026-05-01 |
| OMC    | XLC    | 2   | —%  | 30%    | 2026-05-01 |
| GE     | XLI    | 2   | —%  | 70%    | 2026-05-01 |
| HSY    | XLP    | 2   | —%  | 42%    | 2026-05-01 |
| PM     | XLP    | 2   | —%  | 79%    | 2026-05-01 |
| SYY    | XLP    | 2   | —%  | 32%    | 2026-05-01 |
| LLY    | XLV    | 2   | —%  | 75%    | 2026-05-01 |
| BDX    | XLV    | 2   | —%  | 34%    | 2026-05-01 |
| ECL    | XLB    | 2   | —%  | 41%    | 2026-05-01 |
| TSLA   | XLY    | 2   | —%  | 71%    | 2026-05-01 |
| MCD    | XLY    | 2   | —%  | 46%    | 2026-05-01 |
| TMUS   | XLC    | 2   | —%  | 35%    | 2026-05-01 |
| TKO    | XLC    | 2   | —%  | 70%    | 2026-05-01 |
| VRTX   | IBB    | 2   | —%  | 38%    | 2026-05-01 |
| IONS   | IBB    | 2   | —%  | 81%    | 2026-05-01 |

---

## 2026-W19

**Run:** 2026-05-09T00:06:02.047Z
**Escaneados:** 254 | **S2:** 0 | **S2D:** 4 | **S1:** 15

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)

| Ticker | Sector | T   | HR% | AO      | AC    | Price% | Señal      |
| ------ | ------ | --- | --- | ------- | ----- | ------ | ---------- |
| GIS    | XLP    | 2   | —%  | -8.832  | 0.087 | 0%     | 2026-05-08 |
| CRM    | XLK    | 2   | —%  | -42.414 | 0.760 | 9%     | 2026-05-08 |
| PM     | XLP    | 2   | —%  | -0.028  | 1.690 | 84%    | 2026-05-08 |
| TSLA   | XLY    | 2   | —%  | -38.082 | 3.837 | 83%    | 2026-05-08 |

### NIVEL 1 — OBSERVACIÓN (S1)

| Ticker | Sector | T   | HR% | Price% | Señal      |
| ------ | ------ | --- | --- | ------ | ---------- |
| HRL    | XLP    | 2   | —%  | 0%     | 2026-05-08 |
| SYY    | XLP    | 2   | —%  | 25%    | 2026-05-08 |
| BSX    | XLV    | 2   | —%  | 0%     | 2026-05-08 |
| NKE    | XLY    | 2   | —%  | 3%     | 2026-05-08 |
| GE     | XLI    | 2   | —%  | 76%    | 2026-05-08 |
| HSY    | XLP    | 2   | —%  | 46%    | 2026-05-08 |
| LLY    | XLV    | 2   | —%  | 71%    | 2026-05-08 |
| BDX    | XLV    | 2   | —%  | 35%    | 2026-05-08 |
| ECL    | XLB    | 2   | —%  | 34%    | 2026-05-08 |
| BKNG   | XLY    | 2   | —%  | 36%    | 2026-05-08 |
| PLTR   | XLK    | 2   | —%  | 65%    | 2026-05-08 |
| TMUS   | XLC    | 2   | —%  | 32%    | 2026-05-08 |
| TKO    | XLC    | 2   | —%  | 70%    | 2026-05-08 |
| VRTX   | IBB    | 2   | —%  | 42%    | 2026-05-08 |
| IONS   | IBB    | 2   | —%  | 82%    | 2026-05-08 |

---

## 2026-W20

**Run:** 2026-05-16T00:06:11.819Z
**Escaneados:** 254 | **S2:** 1 | **S2D:** 2 | **S1:** 9

### S2 PURA — ATENCIÓN (entrada limpia)

| Ticker | Sector | T   | HR% | AO     | AC    | Price% | Señal      |
| ------ | ------ | --- | --- | ------ | ----- | ------ | ---------- |
| SYY    | XLP    | 2   | —%  | -3.810 | 0.119 | 26%    | 2026-05-15 |

**Reddit (Xpoz):**

- 🔥 `SYY` HIGH (25 posts) — "AI Booms &amp; Big Oil Surges: AMD targets $330 while EVs &a…"
- 🔥 `NKE` HIGH (25 posts) — "Are we sure this isn’t a crazy buying opportunity for $NKE?"
- 🔥 `LLY` HIGH (25 posts) — "That 12% Spike Wasn’t Random - People Just Weren’t Paying At…"

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)

| Ticker | Sector | T   | HR% | AO      | AC    | Price% | Señal      |
| ------ | ------ | --- | --- | ------- | ----- | ------ | ---------- |
| NKE    | XLY    | 2   | —%  | -15.436 | 0.173 | 0%     | 2026-05-15 |
| LLY    | XLV    | 2   | —%  | -29.749 | 0.119 | 84%    | 2026-05-15 |

### NIVEL 1 — OBSERVACIÓN (S1)

| Ticker | Sector | T   | HR%   | Price% | Señal      |
| ------ | ------ | --- | ----- | ------ | ---------- |
| HRL    | XLP    | 2   | —%    | 0%     | 2026-05-15 |
| BKNG   | XLY    | 2   | —%    | 24%    | 2026-05-15 |
| TMUS   | XLC    | 2   | —%    | 23%    | 2026-05-15 |
| LMT    | XLI    | 1   | 66.7% | 41%    | 2026-05-15 |
| RTX    | XLI    | 2   | —%    | 66%    | 2026-05-15 |
| HSY    | XLP    | 2   | —%    | 48%    | 2026-05-15 |
| PLTR   | XLK    | 2   | —%    | 63%    | 2026-05-15 |
| TKO    | XLC    | 2   | —%    | 73%    | 2026-05-15 |
| VRTX   | IBB    | 2   | —%    | 47%    | 2026-05-15 |

---

## 2026-W21

**Run:** 2026-05-23T00:05:57.433Z
**Escaneados:** 254 | **S2:** 0 | **S2D:** 1 | **S1:** 12

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)

| Ticker | Sector | T   | HR% | AO      | AC    | Price% | Señal      |
| ------ | ------ | --- | --- | ------- | ----- | ------ | ---------- |
| PLTR   | XLK    | 2   | —%  | -21.846 | 0.157 | 64%    | 2026-05-22 |

### NIVEL 1 — OBSERVACIÓN (S1)

| Ticker | Sector | T   | HR%   | Price% | Señal      |
| ------ | ------ | --- | ----- | ------ | ---------- |
| CLX    | XLP    | 2   | —%    | 11%    | 2026-05-22 |
| ABT    | XLV    | 2   | —%    | 6%     | 2026-05-22 |
| BSX    | XLV    | 2   | —%    | 9%     | 2026-05-22 |
| MOS    | XLB    | 2   | —%    | 7%     | 2026-05-22 |
| TMUS   | XLC    | 2   | —%    | 22%    | 2026-05-22 |
| LMT    | XLI    | 1   | 66.7% | 47%    | 2026-05-22 |
| NOC    | XLI    | 2   | —%    | 42%    | 2026-05-22 |
| RTX    | XLI    | 2   | —%    | 72%    | 2026-05-22 |
| HSY    | XLP    | 2   | —%    | 57%    | 2026-05-22 |
| BKNG   | XLY    | 2   | —%    | 31%    | 2026-05-22 |
| IBM    | XLK    | 2   | —%    | 65%    | 2026-05-22 |
| T      | XLC    | 2   | —%    | 72%    | 2026-05-22 |

---
## 2026-W22

**Run:** 2026-05-30T00:06:23.055Z
**Escaneados:** 254 | **S2:** 0 | **S2D:** 4 | **S1:** 12

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| TMUS | XLC | 2 | —% | -13.119 | 0.304 | 19% | 2026-05-29 |
| HRL | XLP | 2 | —% | -1.878 | 0.141 | 32% | 2026-05-29 |
| BKNG | XLY | 2 | —% | -3591.744 | 145.156 | 38% | 2026-05-29 |
| IBM | XLK | 2 | —% | -35.517 | 4.465 | 95% | 2026-05-29 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| CLX | XLP | 2 | —% | 4% | 2026-05-29 |
| MDT | XLV | 2 | —% | 1% | 2026-05-29 |
| ABT | XLV | 2 | —% | 3% | 2026-05-29 |
| SYK | XLV | 2 | —% | 17% | 2026-05-29 |
| MOS | XLB | 2 | —% | 16% | 2026-05-29 |
| LMT | XLI | 1 | 66.7% | 46% | 2026-05-29 |
| NOC | XLI | 2 | —% | 44% | 2026-05-29 |
| RTX | XLI | 2 | —% | 74% | 2026-05-29 |
| HSY | XLP | 2 | —% | 56% | 2026-05-29 |
| T | XLC | 2 | —% | 69% | 2026-05-29 |
| INSM | IBB | 2 | —% | 33% | 2026-05-29 |
| NTRA | IBB | 2 | —% | 85% | 2026-05-29 |

---

## 2026-W23

**Run:** 2026-06-06T03:52:15.769Z
**Escaneados:** 388 | **S2:** 0 | **S2D:** 5 | **S1:** 29

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| MOS | XLB | 2 | —% | -3.218 | 0.089 | 5% | 2026-06-05 |
| RXRX | XBI | 2 | —% | -0.802 | 0.063 | 5% | 2026-06-05 |
| AGIO | XBI | 2 | —% | -2.501 | 0.383 | 10% | 2026-06-05 |
| HSY | XLP | 2 | —% | -6.116 | 0.169 | 46% | 2026-06-05 |
| NTRA | IBB | 2 | —% | -5.954 | 0.399 | 80% | 2026-06-05 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| XYL | XLI | 2 | —% | 15% | 2026-06-05 |
| IR | XLI | 2 | —% | 8% | 2026-06-05 |
| CLX | XLP | 2 | —% | 10% | 2026-06-05 |
| CAG | XLP | 2 | —% | 0% | 2026-06-05 |
| MDT | XLV | 2 | —% | 27% | 2026-06-05 |
| ABT | XLV | 2 | —% | 13% | 2026-06-05 |
| SYK | XLV | 2 | —% | 18% | 2026-06-05 |
| COO | XLV | 2 | —% | 15% | 2026-06-05 |
| RPM | XLB | 2 | —% | 29% | 2026-06-05 |
| HD | XLY | 2 | —% | 13% | 2026-06-05 |
| NCLH | XLY | 2 | —% | 25% | 2026-06-05 |
| CHTR | XLC | 2 | —% | 0% | 2026-06-05 |
| INSM | IBB | 2 | —% | 21% | 2026-06-05 |
| PCVX | XBI | 2 | —% | 20% | 2026-06-05 |
| VKTX | XBI | 2 | —% | 11% | 2026-06-05 |
| LMT | XLI | 1 | 66.7% | 45% | 2026-06-05 |
| NRG | XLU | 2 | —% | 55% | 2026-06-05 |
| EMR | XLI | 2 | —% | 72% | 2026-06-05 |
| NOC | XLI | 2 | —% | 38% | 2026-06-05 |
| PH | XLI | 2 | —% | 74% | 2026-06-05 |
| RTX | XLI | 2 | —% | 75% | 2026-06-05 |
| UPS | XLI | 2 | —% | 60% | 2026-06-05 |
| MTD | XLV | 2 | —% | 31% | 2026-06-05 |
| MLM | XLB | 2 | —% | 51% | 2026-06-05 |
| CCL | XLY | 2 | —% | 67% | 2026-06-05 |
| LVS | XLY | 2 | —% | 53% | 2026-06-05 |
| EXPE | XLY | 2 | —% | 63% | 2026-06-05 |
| APH | XLK | 2 | —% | 84% | 2026-06-05 |
| SMMT | XBI | 2 | —% | 30% | 2026-06-05 |

---

## 2026-W24

**Run:** 2026-06-13T00:10:09.802Z
**Escaneados:** 388 | **S2:** 0 | **S2D:** 8 | **S1:** 37

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| CLX | XLP | 2 | —% | -11.821 | 1.837 | 13% | 2026-06-12 |
| MDT | XLV | 2 | —% | -13.994 | 0.033 | 22% | 2026-06-12 |
| ABT | XLV | 2 | —% | -23.246 | 1.539 | 8% | 2026-06-12 |
| SYK | XLV | 2 | —% | -41.241 | 1.439 | 23% | 2026-06-12 |
| COO | XLV | 2 | —% | -11.259 | 0.484 | 16% | 2026-06-12 |
| RTX | XLI | 2 | —% | -9.800 | 0.803 | 77% | 2026-06-12 |
| CCL | XLY | 2 | —% | -1.520 | 0.221 | 77% | 2026-06-12 |
| NCLH | XLY | 2 | —% | -2.978 | 0.244 | 30% | 2026-06-12 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| XYL | XLI | 2 | —% | 15% | 2026-06-12 |
| IR | XLI | 2 | —% | 13% | 2026-06-12 |
| CAG | XLP | 2 | —% | 5% | 2026-06-12 |
| STZ | XLP | 2 | —% | 18% | 2026-06-12 |
| BSX | XLV | 2 | —% | 0% | 2026-06-12 |
| ZTS | XLV | 2 | —% | 5% | 2026-06-12 |
| ISRG | XLV | 2 | —% | 0% | 2026-06-12 |
| MTD | XLV | 2 | —% | 26% | 2026-06-12 |
| FMC | XLB | 2 | —% | 0% | 2026-06-12 |
| HD | XLY | 2 | —% | 28% | 2026-06-12 |
| LOW | XLY | 2 | —% | 19% | 2026-06-12 |
| CMG | XLY | 2 | —% | 8% | 2026-06-12 |
| CMCSA | XLC | 2 | —% | 10% | 2026-06-12 |
| CHTR | XLC | 2 | —% | 5% | 2026-06-12 |
| REGN | IBB | 2 | —% | 18% | 2026-06-12 |
| INSM | IBB | 2 | —% | 23% | 2026-06-12 |
| XNCR | IBB | 2 | —% | 28% | 2026-06-12 |
| SMMT | XBI | 2 | —% | 27% | 2026-06-12 |
| PCVX | XBI | 2 | —% | 20% | 2026-06-12 |
| VKTX | XBI | 2 | —% | 12% | 2026-06-12 |
| LMT | XLI | 1 | 66.7% | 51% | 2026-06-12 |
| NRG | XLU | 2 | —% | 52% | 2026-06-12 |
| SR | XLU | 2 | —% | 64% | 2026-06-12 |
| NOC | XLI | 2 | —% | 40% | 2026-06-12 |
| PH | XLI | 2 | —% | 78% | 2026-06-12 |
| HUBB | XLI | 2 | —% | 69% | 2026-06-12 |
| KR | XLP | 2 | —% | 62% | 2026-06-12 |
| BAC | XLF | 2 | —% | 100% | 2026-06-12 |
| TFC | XLF | 2 | —% | 86% | 2026-06-12 |
| MLM | XLB | 2 | —% | 52% | 2026-06-12 |
| BALL | XLB | 2 | —% | 52% | 2026-06-12 |
| DHI | XLY | 2 | —% | 50% | 2026-06-12 |
| LVS | XLY | 2 | —% | 54% | 2026-06-12 |
| EXPE | XLY | 2 | —% | 61% | 2026-06-12 |
| APH | XLK | 2 | —% | 100% | 2026-06-12 |
| CBRE | XLRE | 2 | —% | 55% | 2026-06-12 |
| BBIO | IBB | 2 | —% | 79% | 2026-06-12 |

---

## 2026-W25

**Run:** 2026-06-20T00:10:22.036Z
**Escaneados:** 388 | **S2:** 0 | **S2D:** 9 | **S1:** 31

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| XYL | XLI | 2 | —% | -19.428 | 0.042 | 18% | 2026-06-18 |
| CAG | XLP | 2 | —% | -3.007 | 0.018 | 1% | 2026-06-18 |
| FMC | XLB | 2 | —% | -2.084 | 0.159 | 0% | 2026-06-18 |
| RARE | IBB | 2 | —% | -2.227 | 0.022 | 20% | 2026-06-18 |
| LMT | XLI | 1 | 66.7% | -25.540 | 1.649 | 40% | 2026-06-18 |
| FE | XLU | 2 | —% | -1.205 | 0.202 | 71% | 2026-06-18 |
| HD | XLY | 2 | —% | -31.947 | 5.775 | 33% | 2026-06-18 |
| DHI | XLY | 2 | —% | -1.420 | 1.974 | 55% | 2026-06-18 |
| DASH | XLC | 2 | —% | -29.853 | 3.252 | 41% | 2026-06-18 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| IR | XLI | 2 | —% | 24% | 2026-06-18 |
| STZ | XLP | 2 | —% | 12% | 2026-06-18 |
| BSX | XLV | 2 | —% | 0% | 2026-06-18 |
| ZTS | XLV | 2 | —% | 4% | 2026-06-18 |
| ISRG | XLV | 2 | —% | 0% | 2026-06-18 |
| MTD | XLV | 2 | —% | 29% | 2026-06-18 |
| LOW | XLY | 2 | —% | 20% | 2026-06-18 |
| AZO | XLY | 2 | —% | 17% | 2026-06-18 |
| CMG | XLY | 2 | —% | 9% | 2026-06-18 |
| CMCSA | XLC | 2 | —% | 0% | 2026-06-18 |
| CHTR | XLC | 2 | —% | 0% | 2026-06-18 |
| ZG | XLC | 2 | —% | 1% | 2026-06-18 |
| REGN | IBB | 2 | —% | 17% | 2026-06-18 |
| INSM | IBB | 2 | —% | 22% | 2026-06-18 |
| SMMT | XBI | 2 | —% | 26% | 2026-06-18 |
| PCVX | XBI | 2 | —% | 25% | 2026-06-18 |
| VKTX | XBI | 2 | —% | 15% | 2026-06-18 |
| SRPT | XBI | 2 | —% | 4% | 2026-06-18 |
| NRG | XLU | 2 | —% | 61% | 2026-06-18 |
| SR | XLU | 2 | —% | 57% | 2026-06-18 |
| NOC | XLI | 2 | —% | 31% | 2026-06-18 |
| PH | XLI | 2 | —% | 87% | 2026-06-18 |
| HUBB | XLI | 2 | —% | 88% | 2026-06-18 |
| NEM | XLB | 2 | —% | 72% | 2026-06-18 |
| MLM | XLB | 2 | —% | 66% | 2026-06-18 |
| BALL | XLB | 2 | —% | 55% | 2026-06-18 |
| LVS | XLY | 2 | —% | 48% | 2026-06-18 |
| EXPE | XLY | 2 | —% | 70% | 2026-06-18 |
| META | XLC | 2 | —% | 36% | 2026-06-18 |
| CBRE | XLRE | 2 | —% | 53% | 2026-06-18 |
| BBIO | IBB | 2 | —% | 78% | 2026-06-18 |

---

## 2026-W26

**Run:** 2026-06-27T00:11:05.332Z
**Escaneados:** 388 | **S2:** 1 | **S2D:** 11 | **S1:** 17

### S2 PURA — ATENCIÓN (entrada limpia)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| CMG | XLY | 2 | —% | -3.104 | 0.012 | 11% | 2026-06-26 |

**Reddit (Xpoz):**
- 🔥 `CMG` HIGH (25 posts) — "������ Top Gainers &amp; Losers to Watch | Feb 04 (Wed)"
- 🔥 `ZTS` HIGH (25 posts) — "ZOETIS (ZTS)"
- 🔥 `VKTX` HIGH (25 posts) — "These are the Gappers Watchlist for 1/14������"
- 🔥 `NRG` HIGH (25 posts) — "VCT 2026 — Masters Santiago / Playoffs — Day 4 / Live Discus…"
- 🔥 `PH` HIGH (25 posts) — "Cleaning rates"
- 🔥 `IR` HIGH (25 posts) — "KIBERNETINIO SAUGUMO RADAR - 2026-06-21"
- 🔥 `MTD` HIGH (25 posts) — "Final declarations are replacing self-assessment in 2026 - h…"
- 🔥 `MLM` HIGH (25 posts) — "[Seeking] Operations Manager / Program Manager / Program Coo…"
- 🔥 `EXPE` HIGH (25 posts) — "Understanding the Structural Tightness of This Float"
- 🔥 `CBRE` HIGH (25 posts) — "These 13 stocks could surge on upbeat results this earnings …"
- 🔥 `XNCR` HIGH (25 posts) — "EverHint – Momentum Swing — Breakout Standard for Apr 08, 20…"
- 🔥 `ACAD` HIGH (25 posts) — "Unraveling the lek paradox - why sexual selection does not d…"

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| ZTS | XLV | 2 | —% | -33.729 | 1.107 | 2% | 2026-06-26 |
| VKTX | XBI | 2 | —% | -2.145 | 0.680 | 28% | 2026-06-26 |
| NRG | XLU | 2 | —% | -19.658 | 1.110 | 73% | 2026-06-26 |
| PH | XLI | 2 | —% | -12.551 | 14.138 | 90% | 2026-06-26 |
| IR | XLI | 2 | —% | -7.324 | 1.439 | 34% | 2026-06-26 |
| MTD | XLV | 2 | —% | -152.592 | 30.974 | 54% | 2026-06-26 |
| MLM | XLB | 2 | —% | -31.152 | 12.177 | 69% | 2026-06-26 |
| EXPE | XLY | 2 | —% | -14.179 | 4.591 | 82% | 2026-06-26 |
| CBRE | XLRE | 2 | —% | -16.693 | 0.123 | 59% | 2026-06-26 |
| XNCR | IBB | 2 | —% | -0.914 | 0.492 | 43% | 2026-06-26 |
| ACAD | XBI | 2 | —% | -1.500 | 0.343 | 83% | 2026-06-26 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| STZ | XLP | 2 | —% | 17% | 2026-06-26 |
| ISRG | XLV | 2 | —% | 0% | 2026-06-26 |
| LOW | XLY | 2 | —% | 21% | 2026-06-26 |
| AZO | XLY | 2 | —% | 21% | 2026-06-26 |
| CMCSA | XLC | 2 | —% | 5% | 2026-06-26 |
| CHTR | XLC | 2 | —% | 2% | 2026-06-26 |
| ZG | XLC | 2 | —% | 0% | 2026-06-26 |
| REGN | IBB | 2 | —% | 21% | 2026-06-26 |
| INSM | IBB | 2 | —% | 27% | 2026-06-26 |
| SMMT | XBI | 2 | —% | 27% | 2026-06-26 |
| SRPT | XBI | 2 | —% | 4% | 2026-06-26 |
| SR | XLU | 2 | —% | 67% | 2026-06-26 |
| BALL | XLB | 2 | —% | 75% | 2026-06-26 |
| LVS | XLY | 2 | —% | 44% | 2026-06-26 |
| ONC | IBB | 2 | —% | 61% | 2026-06-26 |
| BBIO | IBB | 2 | —% | 85% | 2026-06-26 |
| PCVX | XBI | 2 | —% | 31% | 2026-06-26 |

---

## 2026-W27

**Run:** 2026-07-04T00:10:21.272Z
**Escaneados:** 388 | **S2:** 0 | **S2D:** 5 | **S1:** 16

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| LOW | XLY | 2 | —% | -25.128 | 1.890 | 24% | 2026-07-02 |
| CHTR | XLC | 2 | —% | -55.927 | 2.687 | 4% | 2026-07-02 |
| INSM | IBB | 2 | —% | -49.084 | 1.467 | 33% | 2026-07-02 |
| BBIO | IBB | 2 | —% | -2.727 | 0.671 | 98% | 2026-07-02 |
| PCVX | XBI | 2 | —% | -1.022 | 0.618 | 33% | 2026-07-02 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| STZ | XLP | 2 | —% | 9% | 2026-07-02 |
| BSX | XLV | 2 | —% | 1% | 2026-07-02 |
| ISRG | XLV | 2 | —% | 11% | 2026-07-02 |
| AZO | XLY | 2 | —% | 17% | 2026-07-02 |
| CMCSA | XLC | 2 | —% | 12% | 2026-07-02 |
| ZG | XLC | 2 | —% | 4% | 2026-07-02 |
| REGN | IBB | 2 | —% | 24% | 2026-07-02 |
| SMMT | XBI | 2 | —% | 29% | 2026-07-02 |
| SRPT | XBI | 2 | —% | 5% | 2026-07-02 |
| SR | XLU | 2 | —% | 62% | 2026-07-02 |
| TSN | XLP | 2 | —% | 50% | 2026-07-02 |
| WMT | XLP | 2 | —% | 68% | 2026-07-02 |
| RRC | XLE | 2 | —% | 51% | 2026-07-02 |
| AR | XLE | 2 | —% | 50% | 2026-07-02 |
| ONC | IBB | 2 | —% | 68% | 2026-07-02 |
| PRAX | XBI | 2 | —% | 90% | 2026-07-02 |

---

## 2026-W28

**Run:** 2026-07-11T00:10:47.931Z
**Escaneados:** 388 | **S2:** 0 | **S2D:** 7 | **S1:** 19

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| BSX | XLV | 2 | —% | -26.464 | 0.465 | 1% | 2026-07-10 |
| ISRG | XLV | 2 | —% | -73.892 | 4.222 | 1% | 2026-07-10 |
| AZO | XLY | 2 | —% | -374.341 | 13.067 | 10% | 2026-07-10 |
| ZG | XLC | 2 | —% | -17.427 | 0.372 | 2% | 2026-07-10 |
| REGN | IBB | 2 | —% | -96.286 | 3.066 | 25% | 2026-07-10 |
| SRPT | XBI | 2 | —% | -2.104 | 0.537 | 5% | 2026-07-10 |
| ONC | IBB | 2 | —% | -31.494 | 2.143 | 68% | 2026-07-10 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| ICE | XLF | 2 | —% | 19% | 2026-07-10 |
| CMCSA | XLC | 2 | —% | 10% | 2026-07-10 |
| SMMT | XBI | 2 | —% | 28% | 2026-07-10 |
| SR | XLU | 2 | —% | 64% | 2026-07-10 |
| FDX | XLI | 2 | —% | 70% | 2026-07-10 |
| TSN | XLP | 2 | —% | 44% | 2026-07-10 |
| WMT | XLP | 2 | —% | 71% | 2026-07-10 |
| KR | XLP | 2 | —% | 42% | 2026-07-10 |
| RRC | XLE | 2 | —% | 39% | 2026-07-10 |
| AR | XLE | 2 | —% | 39% | 2026-07-10 |
| CME | XLF | 2 | —% | 45% | 2026-07-10 |
| NEM | XLB | 2 | —% | 63% | 2026-07-10 |
| DOW | XLB | 2 | —% | 31% | 2026-07-10 |
| LYB | XLB | 2 | —% | 34% | 2026-07-10 |
| ALB | XLB | 2 | —% | 49% | 2026-07-10 |
| META | XLC | 2 | —% | 65% | 2026-07-10 |
| T | XLC | 2 | —% | 34% | 2026-07-10 |
| SBAC | XLRE | 2 | —% | 33% | 2026-07-10 |
| PRAX | XBI | 2 | —% | 92% | 2026-07-10 |

---

## 2026-W29

**Run:** 2026-07-18T01:24:57.045Z
**Escaneados:** 388 | **S2:** 0 | **S2D:** 4 | **S1:** 29

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| NOW | XLK | 2 | —% | -14.661 | 1.089 | 20% | 2026-07-17 |
| CMCSA | XLC | 2 | —% | -3.879 | 0.020 | 7% | 2026-07-17 |
| SMMT | XBI | 2 | —% | -2.207 | 0.093 | 23% | 2026-07-17 |
| META | XLC | 2 | —% | -25.706 | 10.724 | 60% | 2026-07-17 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| ICE | XLF | 2 | —% | 22% | 2026-07-17 |
| DOW | XLB | 2 | —% | 28% | 2026-07-17 |
| LYB | XLB | 2 | —% | 27% | 2026-07-17 |
| FMC | XLB | 2 | —% | 0% | 2026-07-17 |
| OLN | XLB | 2 | —% | 9% | 2026-07-17 |
| MSFT | XLK | 2 | —% | 20% | 2026-07-17 |
| CRM | XLK | 2 | —% | 9% | 2026-07-17 |
| SNPS | XLK | 2 | —% | 22% | 2026-07-17 |
| NFLX | XLC | 2 | —% | 18% | 2026-07-17 |
| T | XLC | 2 | —% | 24% | 2026-07-17 |
| SNAP | XLC | 2 | —% | 8% | 2026-07-17 |
| SBAC | XLRE | 2 | —% | 25% | 2026-07-17 |
| SR | XLU | 2 | —% | 62% | 2026-07-17 |
| FDX | XLI | 2 | —% | 52% | 2026-07-17 |
| TSN | XLP | 2 | —% | 38% | 2026-07-17 |
| WMT | XLP | 2 | —% | 71% | 2026-07-17 |
| KR | XLP | 2 | —% | 31% | 2026-07-17 |
| BKR | XLE | 2 | —% | 68% | 2026-07-17 |
| COP | XLE | 2 | —% | 57% | 2026-07-17 |
| HAL | XLE | 2 | —% | 70% | 2026-07-17 |
| SLB | XLE | 2 | —% | 61% | 2026-07-17 |
| DVN | XLE | 2 | —% | 65% | 2026-07-17 |
| RRC | XLE | 2 | —% | 41% | 2026-07-17 |
| AR | XLE | 2 | —% | 45% | 2026-07-17 |
| CME | XLF | 2 | —% | 38% | 2026-07-17 |
| NEM | XLB | 2 | —% | 60% | 2026-07-17 |
| ALB | XLB | 2 | —% | 48% | 2026-07-17 |
| PLTR | XLK | 2 | —% | 60% | 2026-07-17 |
| FOXA | XLC | 2 | —% | 50% | 2026-07-17 |

---

## 2026-W30

**Run:** 2026-07-25T01:24:51.736Z
**Escaneados:** 388 | **S2:** 0 | **S2D:** 4 | **S1:** 26

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| CRM | XLK | 2 | —% | -35.222 | 1.555 | 10% | 2026-07-24 |
| TSN | XLP | 2 | —% | -3.388 | 0.033 | 39% | 2026-07-24 |
| PLTR | XLK | 2 | —% | -21.377 | 0.258 | 63% | 2026-07-24 |
| SPOT | XLC | 2 | —% | -28.953 | 4.981 | 38% | 2026-07-24 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| KR | XLP | 2 | —% | 27% | 2026-07-24 |
| ICE | XLF | 2 | —% | 28% | 2026-07-24 |
| DOW | XLB | 2 | —% | 28% | 2026-07-24 |
| FMC | XLB | 2 | —% | 1% | 2026-07-24 |
| OLN | XLB | 2 | —% | 13% | 2026-07-24 |
| HUN | XLB | 2 | —% | 24% | 2026-07-24 |
| MSFT | XLK | 2 | —% | 27% | 2026-07-24 |
| NFLX | XLC | 2 | —% | 9% | 2026-07-24 |
| T | XLC | 2 | —% | 25% | 2026-07-24 |
| SNAP | XLC | 2 | —% | 7% | 2026-07-24 |
| AMT | XLRE | 2 | —% | 1% | 2026-07-24 |
| CCI | XLRE | 2 | —% | 4% | 2026-07-24 |
| SBAC | XLRE | 2 | —% | 19% | 2026-07-24 |
| FDX | XLI | 2 | —% | 48% | 2026-07-24 |
| WMT | XLP | 2 | —% | 67% | 2026-07-24 |
| BKR | XLE | 2 | —% | 61% | 2026-07-24 |
| COP | XLE | 2 | —% | 63% | 2026-07-24 |
| HAL | XLE | 2 | —% | 70% | 2026-07-24 |
| SLB | XLE | 2 | —% | 57% | 2026-07-24 |
| DVN | XLE | 2 | —% | 65% | 2026-07-24 |
| RRC | XLE | 2 | —% | 44% | 2026-07-24 |
| MUR | XLE | 2 | —% | 75% | 2026-07-24 |
| CME | XLF | 2 | —% | 38% | 2026-07-24 |
| LYB | XLB | 2 | —% | 32% | 2026-07-24 |
| LVS | XLY | 2 | —% | 38% | 2026-07-24 |
| FOXA | XLC | 2 | —% | 55% | 2026-07-24 |

---

## 2026-W31

**Run:** 2026-08-01T01:25:41.467Z
**Escaneados:** 388 | **S2:** 0 | **S2D:** 9 | **S1:** 22

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| FMC | XLB | 2 | —% | -2.577 | 0.008 | 0% | 2026-07-31 |
| MSFT | XLK | 2 | —% | -29.591 | 7.232 | 19% | 2026-07-31 |
| TSN | XLP | 2 | —% | -2.869 | 0.663 | 55% | 2026-07-31 |
| COP | XLE | 2 | —% | -0.795 | 0.227 | 63% | 2026-07-31 |
| RRC | XLE | 2 | —% | -1.733 | 0.109 | 50% | 2026-07-31 |
| CME | XLF | 2 | —% | -36.857 | 1.420 | 43% | 2026-07-31 |
| PLTR | XLK | 2 | —% | -18.787 | 2.977 | 60% | 2026-07-31 |
| T | XLC | 2 | —% | -2.918 | 0.260 | 50% | 2026-07-31 |
| FOXA | XLC | 2 | —% | -7.402 | 0.561 | 49% | 2026-07-31 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| KR | XLP | 2 | —% | 25% | 2026-07-31 |
| DOW | XLB | 2 | —% | 23% | 2026-07-31 |
| LYB | XLB | 2 | —% | 28% | 2026-07-31 |
| OLN | XLB | 2 | —% | 12% | 2026-07-31 |
| HUN | XLB | 2 | —% | 22% | 2026-07-31 |
| ORCL | XLK | 2 | —% | 3% | 2026-07-31 |
| SNPS | XLK | 2 | —% | 6% | 2026-07-31 |
| NFLX | XLC | 2 | —% | 10% | 2026-07-31 |
| SNAP | XLC | 2 | —% | 7% | 2026-07-31 |
| AMT | XLRE | 2 | —% | 1% | 2026-07-31 |
| CCI | XLRE | 2 | —% | 0% | 2026-07-31 |
| SBAC | XLRE | 2 | —% | 7% | 2026-07-31 |
| FDX | XLI | 2 | —% | 51% | 2026-07-31 |
| WMT | XLP | 2 | —% | 63% | 2026-07-31 |
| BKR | XLE | 2 | —% | 76% | 2026-07-31 |
| HAL | XLE | 2 | —% | 57% | 2026-07-31 |
| SLB | XLE | 2 | —% | 78% | 2026-07-31 |
| DVN | XLE | 2 | —% | 63% | 2026-07-31 |
| NEM | XLB | 2 | —% | 60% | 2026-07-31 |
| ALB | XLB | 2 | —% | 42% | 2026-07-31 |
| CC | XLB | 2 | —% | 39% | 2026-07-31 |
| GM | XLY | 2 | —% | 100% | 2026-07-31 |

---

## 2026-W32

**Run:** 2026-08-08T01:24:49.664Z
**Escaneados:** 388 | **S2:** 0 | **S2D:** 3 | **S1:** 20

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| KR | XLP | 2 | —% | -6.397 | 0.348 | 27% | 2026-08-07 |
| DVN | XLE | 2 | —% | -0.130 | 0.219 | 69% | 2026-08-07 |
| LYB | XLB | 2 | —% | -2.003 | 0.430 | 32% | 2026-08-07 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| DOW | XLB | 2 | —% | 27% | 2026-08-07 |
| OLN | XLB | 2 | —% | 1% | 2026-08-07 |
| HUN | XLB | 2 | —% | 12% | 2026-08-07 |
| ORCL | XLK | 2 | —% | 14% | 2026-08-07 |
| QCOM | XLK | 2 | —% | 20% | 2026-08-07 |
| SNPS | XLK | 2 | —% | 8% | 2026-08-07 |
| NFLX | XLC | 2 | —% | 10% | 2026-08-07 |
| AMT | XLRE | 2 | —% | 10% | 2026-08-07 |
| CCI | XLRE | 2 | —% | 4% | 2026-08-07 |
| SBAC | XLRE | 2 | —% | 16% | 2026-08-07 |
| FDX | XLI | 2 | —% | 50% | 2026-08-07 |
| BKR | XLE | 2 | —% | 77% | 2026-08-07 |
| HAL | XLE | 2 | —% | 55% | 2026-08-07 |
| SLB | XLE | 2 | —% | 69% | 2026-08-07 |
| FCX | XLB | 2 | —% | 84% | 2026-08-07 |
| NEM | XLB | 2 | —% | 62% | 2026-08-07 |
| ALB | XLB | 2 | —% | 44% | 2026-08-07 |
| CC | XLB | 2 | —% | 40% | 2026-08-07 |
| CCL | XLY | 2 | —% | 72% | 2026-08-07 |
| TKO | XLC | 2 | —% | 63% | 2026-08-07 |

---

## 2026-W33

**Run:** 2026-08-15T01:24:55.017Z
**Escaneados:** 388 | **S2:** 0 | **S2D:** 4 | **S1:** 20

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| AMT | XLRE | 2 | —% | -7.847 | 0.725 | 4% | 2026-08-14 |
| UBER | XLI | 2 | —% | -3.047 | 0.258 | 47% | 2026-08-14 |
| SLB | XLE | 2 | —% | -0.560 | 0.854 | 84% | 2026-08-14 |
| NEM | XLB | 2 | —% | -9.250 | 2.763 | 86% | 2026-08-14 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| ISRG | XLV | 2 | —% | 22% | 2026-08-14 |
| DOW | XLB | 2 | —% | 29% | 2026-08-14 |
| OLN | XLB | 2 | —% | 2% | 2026-08-14 |
| HUN | XLB | 2 | —% | 14% | 2026-08-14 |
| CC | XLB | 2 | —% | 25% | 2026-08-14 |
| ORCL | XLK | 2 | —% | 19% | 2026-08-14 |
| QCOM | XLK | 2 | —% | 28% | 2026-08-14 |
| SNPS | XLK | 2 | —% | 16% | 2026-08-14 |
| CCI | XLRE | 2 | —% | 0% | 2026-08-14 |
| SBAC | XLRE | 2 | —% | 17% | 2026-08-14 |
| ARCT | IBB | 2 | —% | 8% | 2026-08-14 |
| FDX | XLI | 2 | —% | 58% | 2026-08-14 |
| HAL | XLE | 2 | —% | 63% | 2026-08-14 |
| ALB | XLB | 2 | —% | 52% | 2026-08-14 |
| DHI | XLY | 2 | —% | 37% | 2026-08-14 |
| CCL | XLY | 2 | —% | 66% | 2026-08-14 |
| TKO | XLC | 2 | —% | 68% | 2026-08-14 |
| IONS | IBB | 2 | —% | 50% | 2026-08-14 |
| CRSP | XBI | 2 | —% | 52% | 2026-08-14 |
| ALLO | XBI | 2 | —% | 52% | 2026-08-14 |

---

## 2026-W34

**Run:** 2026-08-22T01:24:59.110Z
**Escaneados:** 387 | **S2:** 0 | **S2D:** 6 | **S1:** 21

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| ISRG | XLV | 2 | —% | -81.797 | 3.945 | 20% | 2026-08-21 |
| ORCL | XLK | 2 | —% | -28.151 | 4.523 | 16% | 2026-08-21 |
| ARCT | IBB | 2 | —% | -0.630 | 0.153 | 14% | 2026-08-21 |
| ALB | XLB | 2 | —% | -37.620 | 0.395 | 54% | 2026-08-21 |
| CCL | XLY | 2 | —% | -0.368 | 0.439 | 66% | 2026-08-21 |
| TKO | XLC | 2 | —% | -8.893 | 1.027 | 74% | 2026-08-21 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| NCLH | XLY | 2 | —% | 21% | 2026-08-21 |
| IBM | XLK | 2 | —% | 26% | 2026-08-21 |
| QCOM | XLK | 2 | —% | 28% | 2026-08-21 |
| SNPS | XLK | 2 | —% | 16% | 2026-08-21 |
| CCI | XLRE | 2 | —% | 0% | 2026-08-21 |
| SBAC | XLRE | 2 | —% | 19% | 2026-08-21 |
| ARE | XLRE | 2 | —% | 7% | 2026-08-21 |
| ALNY | IBB | 2 | —% | 7% | 2026-08-21 |
| NTLA | IBB | 2 | —% | 29% | 2026-08-21 |
| RXRX | XBI | 2 | —% | 2% | 2026-08-21 |
| SRPT | XBI | 2 | —% | 5% | 2026-08-21 |
| HAL | XLE | 2 | —% | 68% | 2026-08-21 |
| MLM | XLB | 2 | —% | 34% | 2026-08-21 |
| CC | XLB | 2 | —% | 32% | 2026-08-21 |
| TSLA | XLY | 2 | —% | 48% | 2026-08-21 |
| DHI | XLY | 2 | —% | 39% | 2026-08-21 |
| MCHP | XLK | 2 | —% | 69% | 2026-08-21 |
| IONS | IBB | 2 | —% | 53% | 2026-08-21 |
| BEAM | XBI | 2 | —% | 61% | 2026-08-21 |
| CRSP | XBI | 2 | —% | 54% | 2026-08-21 |
| ALLO | XBI | 2 | —% | 51% | 2026-08-21 |

---

## 2026-W35

**Run:** 2026-08-29T01:25:02.545Z
**Escaneados:** 387 | **S2:** 0 | **S2D:** 6 | **S1:** 17

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| SNPS | XLK | 2 | —% | -46.165 | 2.104 | 9% | 2026-08-28 |
| SBAC | XLRE | 2 | —% | -11.564 | 0.378 | 22% | 2026-08-28 |
| RXRX | XBI | 2 | —% | -0.309 | 0.063 | 4% | 2026-08-28 |
| SRPT | XBI | 2 | —% | -1.480 | 0.344 | 5% | 2026-08-28 |
| IONS | IBB | 2 | —% | -15.737 | 0.432 | 59% | 2026-08-28 |
| ALLO | XBI | 2 | —% | -0.113 | 0.023 | 49% | 2026-08-28 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| CARR | XLI | 2 | —% | 26% | 2026-08-28 |
| FMC | XLB | 2 | —% | 2% | 2026-08-28 |
| CC | XLB | 2 | —% | 30% | 2026-08-28 |
| IBM | XLK | 2 | —% | 28% | 2026-08-28 |
| QCOM | XLK | 2 | —% | 26% | 2026-08-28 |
| RBLX | XLC | 2 | —% | 3% | 2026-08-28 |
| CCI | XLRE | 2 | —% | 3% | 2026-08-28 |
| ALNY | IBB | 2 | —% | 11% | 2026-08-28 |
| HAL | XLE | 2 | —% | 68% | 2026-08-28 |
| MLM | XLB | 2 | —% | 32% | 2026-08-28 |
| TSLA | XLY | 2 | —% | 51% | 2026-08-28 |
| DHI | XLY | 2 | —% | 40% | 2026-08-28 |
| MCHP | XLK | 2 | —% | 60% | 2026-08-28 |
| GLW | XLK | 2 | —% | 59% | 2026-08-28 |
| NTLA | IBB | 2 | —% | 31% | 2026-08-28 |
| BEAM | XBI | 2 | —% | 67% | 2026-08-28 |
| PTCT | XBI | 2 | —% | 73% | 2026-08-28 |

---

## 2026-W36

**Run:** 2026-09-05T01:25:02.641Z
**Escaneados:** 387 | **S2:** 0 | **S2D:** 5 | **S1:** 17

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| IBM | XLK | 2 | —% | -20.845 | 5.044 | 28% | 2026-09-04 |
| SMMT | XBI | 2 | —% | -2.530 | 0.053 | 3% | 2026-09-04 |
| TSLA | XLY | 2 | —% | -45.855 | 8.901 | 57% | 2026-09-04 |
| NTLA | IBB | 2 | —% | -1.123 | 0.161 | 32% | 2026-09-04 |
| BEAM | XBI | 2 | —% | -0.937 | 0.423 | 72% | 2026-09-04 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| CARR | XLI | 2 | —% | 20% | 2026-09-04 |
| MLM | XLB | 2 | —% | 25% | 2026-09-04 |
| OLN | XLB | 2 | —% | 1% | 2026-09-04 |
| META | XLC | 2 | —% | 25% | 2026-09-04 |
| TTD | XLC | 2 | —% | 0% | 2026-09-04 |
| RBLX | XLC | 2 | —% | 6% | 2026-09-04 |
| PARA | XLC | 2 | —% | 0% | 2026-09-04 |
| ALNY | IBB | 2 | —% | 13% | 2026-09-04 |
| NI | XLU | 2 | —% | 46% | 2026-09-04 |
| VRT | XLI | 2 | —% | 64% | 2026-09-04 |
| CC | XLB | 2 | —% | 31% | 2026-09-04 |
| DHI | XLY | 2 | —% | 35% | 2026-09-04 |
| QCOM | XLK | 2 | —% | 35% | 2026-09-04 |
| MCHP | XLK | 2 | —% | 59% | 2026-09-04 |
| ON | XLK | 2 | —% | 46% | 2026-09-04 |
| GLW | XLK | 2 | —% | 60% | 2026-09-04 |
| PTCT | XBI | 2 | —% | 68% | 2026-09-04 |

---

## 2026-W37

**Run:** 2026-09-12T05:03:40.084Z
**Escaneados:** 366 | **S2:** 0 | **S2D:** 4 | **S1:** 18

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| RBLX | XLC | 2 | —% | -12.526 | 1.753 | 10% | 2026-09-11 |
| ALNY | IBB | 2 | —% | -56.919 | 10.303 | 16% | 2026-09-11 |
| QCOM | XLK | 2 | —% | -1.657 | 3.337 | 44% | 2026-09-11 |
| META | XLC | 2 | —% | -25.318 | 6.032 | 52% | 2026-09-11 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| CARR | XLI | 2 | —% | 17% | 2026-09-11 |
| MLM | XLB | 2 | —% | 22% | 2026-09-11 |
| OLN | XLB | 2 | —% | 0% | 2026-09-11 |
| HUN | XLB | 2 | —% | 9% | 2026-09-11 |
| CC | XLB | 2 | —% | 28% | 2026-09-11 |
| TTD | XLC | 2 | —% | 1% | 2026-09-11 |
| UDR | XLRE | 2 | —% | 13% | 2026-09-11 |
| CNP | XLU | 2 | —% | 65% | 2026-09-11 |
| NI | XLU | 2 | —% | 49% | 2026-09-11 |
| NRG | XLU | 2 | —% | 31% | 2026-09-11 |
| UPS | XLI | 2 | —% | 32% | 2026-09-11 |
| VRT | XLI | 2 | —% | 63% | 2026-09-11 |
| LIN | XLB | 2 | —% | 45% | 2026-09-11 |
| YUM | XLY | 2 | —% | 39% | 2026-09-11 |
| MCHP | XLK | 2 | —% | 60% | 2026-09-11 |
| ON | XLK | 2 | —% | 48% | 2026-09-11 |
| GLW | XLK | 2 | —% | 70% | 2026-09-11 |
| PTCT | XBI | 2 | —% | 61% | 2026-09-11 |

---

## 2026-W38

**Run:** 2026-09-19T01:20:28.349Z
**Escaneados:** 366 | **S2:** 0 | **S2D:** 1 | **S1:** 12

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| TTD | XLC | 2 | —% | -7.005 | 0.674 | 1% | 2026-09-18 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| NRG | XLU | 2 | —% | 21% | 2026-09-18 |
| UPS | XLI | 2 | —% | 30% | 2026-09-18 |
| OLN | XLB | 2 | —% | 0% | 2026-09-18 |
| HUN | XLB | 2 | —% | 6% | 2026-09-18 |
| CC | XLB | 2 | —% | 24% | 2026-09-18 |
| CNP | XLU | 2 | —% | 59% | 2026-09-18 |
| LNT | XLU | 2 | —% | 42% | 2026-09-18 |
| NI | XLU | 2 | —% | 44% | 2026-09-18 |
| CAT | XLI | 2 | —% | 73% | 2026-09-18 |
| LIN | XLB | 2 | —% | 41% | 2026-09-18 |
| ON | XLK | 2 | —% | 41% | 2026-09-18 |
| NNN | XLRE | 2 | —% | 31% | 2026-09-18 |

---

## 2026-W39

**Run:** 2026-09-26T01:20:16.384Z
**Escaneados:** 366 | **S2:** 0 | **S2D:** 0 | **S1:** 24

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| UPS | XLI | 2 | —% | 20% | 2026-09-25 |
| CARR | XLI | 2 | —% | 14% | 2026-09-25 |
| XYL | XLI | 2 | —% | 0% | 2026-09-25 |
| IR | XLI | 2 | —% | 19% | 2026-09-25 |
| MLM | XLB | 2 | —% | 10% | 2026-09-25 |
| OLN | XLB | 2 | —% | 0% | 2026-09-25 |
| HUN | XLB | 2 | —% | 5% | 2026-09-25 |
| CC | XLB | 2 | —% | 25% | 2026-09-25 |
| NKE | XLY | 2 | —% | 1% | 2026-09-25 |
| NCLH | XLY | 2 | —% | 3% | 2026-09-25 |
| HON | XLI | 1 | 75.0% | 49% | 2026-09-25 |
| CNP | XLU | 2 | —% | 50% | 2026-09-25 |
| NI | XLU | 2 | —% | 36% | 2026-09-25 |
| CAT | XLI | 2 | —% | 75% | 2026-09-25 |
| GEV | XLI | 2 | —% | 78% | 2026-09-25 |
| IDXX | XLV | 2 | —% | 35% | 2026-09-25 |
| TJX | XLY | 2 | —% | 32% | 2026-09-25 |
| AVGO | XLK | 2 | —% | 69% | 2026-09-25 |
| KLAC | XLK | 2 | —% | 65% | 2026-09-25 |
| CDNS | XLK | 2 | —% | 60% | 2026-09-25 |
| MCHP | XLK | 2 | —% | 67% | 2026-09-25 |
| ON | XLK | 2 | —% | 49% | 2026-09-25 |
| MPWR | XLK | 2 | —% | 77% | 2026-09-25 |
| IRM | XLRE | 2 | —% | 62% | 2026-09-25 |

---

## 2026-W40

**Run:** 2026-10-03T01:20:06.553Z
**Escaneados:** 366 | **S2:** 0 | **S2D:** 0 | **S1:** 34

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| SO | XLU | 1 | 85.0% | 14% | 2026-10-02 |
| CARR | XLI | 2 | —% | 9% | 2026-10-02 |
| XYL | XLI | 2 | —% | 0% | 2026-10-02 |
| IR | XLI | 2 | —% | 18% | 2026-10-02 |
| HRL | XLP | 2 | —% | 4% | 2026-10-02 |
| SHW | XLB | 2 | —% | 20% | 2026-10-02 |
| RPM | XLB | 2 | —% | 13% | 2026-10-02 |
| OLN | XLB | 2 | —% | 0% | 2026-10-02 |
| HUN | XLB | 2 | —% | 3% | 2026-10-02 |
| NCLH | XLY | 2 | —% | 7% | 2026-10-02 |
| HON | XLI | 1 | 75.0% | 51% | 2026-10-02 |
| LMT | XLI | 1 | 66.7% | 34% | 2026-10-02 |
| CNP | XLU | 2 | —% | 56% | 2026-10-02 |
| NI | XLU | 2 | —% | 36% | 2026-10-02 |
| PNW | XLU | 2 | —% | 51% | 2026-10-02 |
| BA | XLI | 2 | —% | 49% | 2026-10-02 |
| GE | XLI | 2 | —% | 68% | 2026-10-02 |
| RTX | XLI | 2 | —% | 64% | 2026-10-02 |
| GEV | XLI | 2 | —% | 82% | 2026-10-02 |
| VRT | XLI | 2 | —% | 62% | 2026-10-02 |
| IDXX | XLV | 2 | —% | 35% | 2026-10-02 |
| DVA | XLV | 2 | —% | 55% | 2026-10-02 |
| TJX | XLY | 2 | —% | 36% | 2026-10-02 |
| CCL | XLY | 2 | —% | 53% | 2026-10-02 |
| RCL | XLY | 2 | —% | 54% | 2026-10-02 |
| AVGO | XLK | 2 | —% | 70% | 2026-10-02 |
| KLAC | XLK | 2 | —% | 74% | 2026-10-02 |
| CDNS | XLK | 2 | —% | 77% | 2026-10-02 |
| MCHP | XLK | 2 | —% | 71% | 2026-10-02 |
| ON | XLK | 2 | —% | 58% | 2026-10-02 |
| MPWR | XLK | 2 | —% | 83% | 2026-10-02 |
| GLW | XLK | 2 | —% | 69% | 2026-10-02 |
| IRM | XLRE | 2 | —% | 66% | 2026-10-02 |
| KIM | XLRE | 2 | —% | 43% | 2026-10-02 |

---

## 2026-W41

**Run:** 2026-10-10T01:20:30.579Z
**Escaneados:** 366 | **S2:** 0 | **S2D:** 6 | **S1:** 66

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| CCL | XLY | 2 | —% | -3.127 | 0.001 | 56% | 2026-10-09 |
| KLAC | XLK | 2 | —% | -1.724 | 0.361 | 68% | 2026-10-09 |
| CDNS | XLK | 2 | —% | -17.424 | 1.541 | 78% | 2026-10-09 |
| MCHP | XLK | 2 | —% | -5.067 | 0.940 | 62% | 2026-10-09 |
| ON | XLK | 2 | —% | -9.983 | 0.368 | 50% | 2026-10-09 |
| MPWR | XLK | 2 | —% | -47.942 | 15.283 | 79% | 2026-10-09 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| SO | XLU | 1 | 85.0% | 29% | 2026-10-09 |
| EIX | XLU | 2 | —% | 18% | 2026-10-09 |
| NRG | XLU | 2 | —% | 25% | 2026-10-09 |
| PCG | XLU | 2 | —% | 9% | 2026-10-09 |
| NOC | XLI | 2 | —% | 13% | 2026-10-09 |
| CARR | XLI | 2 | —% | 11% | 2026-10-09 |
| XYL | XLI | 2 | —% | 2% | 2026-10-09 |
| IR | XLI | 2 | —% | 26% | 2026-10-09 |
| CLX | XLP | 2 | —% | 4% | 2026-10-09 |
| HRL | XLP | 2 | —% | 0% | 2026-10-09 |
| HSY | XLP | 2 | —% | 16% | 2026-10-09 |
| KMB | XLP | 2 | —% | 6% | 2026-10-09 |
| TAP | XLP | 2 | —% | 5% | 2026-10-09 |
| STZ | XLP | 2 | —% | 8% | 2026-10-09 |
| SYK | XLV | 2 | —% | 4% | 2026-10-09 |
| COO | XLV | 2 | —% | 1% | 2026-10-09 |
| SHW | XLB | 2 | —% | 20% | 2026-10-09 |
| VMC | XLB | 2 | —% | 22% | 2026-10-09 |
| MLM | XLB | 2 | —% | 8% | 2026-10-09 |
| EMN | XLB | 2 | —% | 9% | 2026-10-09 |
| RPM | XLB | 2 | —% | 10% | 2026-10-09 |
| OLN | XLB | 2 | —% | 0% | 2026-10-09 |
| HUN | XLB | 2 | —% | 0% | 2026-10-09 |
| CC | XLB | 2 | —% | 20% | 2026-10-09 |
| AMCR | XLB | 2 | —% | 26% | 2026-10-09 |
| HD | XLY | 2 | —% | 5% | 2026-10-09 |
| MCD | XLY | 2 | —% | 3% | 2026-10-09 |
| LOW | XLY | 2 | —% | 5% | 2026-10-09 |
| NCLH | XLY | 2 | —% | 10% | 2026-10-09 |
| WYNN | XLY | 2 | —% | 9% | 2026-10-09 |
| PINS | XLC | 2 | —% | 24% | 2026-10-09 |
| UDR | XLRE | 2 | —% | 7% | 2026-10-09 |
| CPT | XLRE | 2 | —% | 5% | 2026-10-09 |
| RARE | IBB | 2 | —% | 3% | 2026-10-09 |
| SRE | XLU | 1 | 79.5% | 46% | 2026-10-09 |
| NEE | XLU | 1 | 77.1% | 37% | 2026-10-09 |
| HON | XLI | 1 | 75.0% | 42% | 2026-10-09 |
| ETR | XLU | 1 | 74.4% | 72% | 2026-10-09 |
| LMT | XLI | 1 | 66.7% | 35% | 2026-10-09 |
| CNP | XLU | 2 | —% | 61% | 2026-10-09 |
| D | XLU | 2 | —% | 49% | 2026-10-09 |
| EXC | XLU | 2 | —% | 38% | 2026-10-09 |
| LNT | XLU | 2 | —% | 43% | 2026-10-09 |
| NI | XLU | 2 | —% | 43% | 2026-10-09 |
| XEL | XLU | 2 | —% | 52% | 2026-10-09 |
| BA | XLI | 2 | —% | 47% | 2026-10-09 |
| FDX | XLI | 2 | —% | 41% | 2026-10-09 |
| GE | XLI | 2 | —% | 67% | 2026-10-09 |
| RTX | XLI | 2 | —% | 66% | 2026-10-09 |
| GEV | XLI | 2 | —% | 84% | 2026-10-09 |
| VRT | XLI | 2 | —% | 59% | 2026-10-09 |
| RF | XLF | 2 | —% | 63% | 2026-10-09 |
| IDXX | XLV | 2 | —% | 35% | 2026-10-09 |
| DVA | XLV | 2 | —% | 55% | 2026-10-09 |
| SON | XLB | 2 | —% | 42% | 2026-10-09 |
| TJX | XLY | 2 | —% | 47% | 2026-10-09 |
| PHM | XLY | 2 | —% | 32% | 2026-10-09 |
| RCL | XLY | 2 | —% | 56% | 2026-10-09 |
| H | XLY | 2 | —% | 58% | 2026-10-09 |
| AVGO | XLK | 2 | —% | 72% | 2026-10-09 |
| GLW | XLK | 2 | —% | 65% | 2026-10-09 |
| TTWO | XLC | 2 | —% | 55% | 2026-10-09 |
| IRM | XLRE | 2 | —% | 68% | 2026-10-09 |
| KIM | XLRE | 2 | —% | 42% | 2026-10-09 |
| BBIO | IBB | 2 | —% | 67% | 2026-10-09 |
| ERAS | XBI | 2 | —% | 73% | 2026-10-09 |

---

## 2026-W42

**Run:** 2026-10-17T01:20:51.912Z
**Escaneados:** 365 | **S2:** 0 | **S2D:** 9 | **S1:** 69

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| IR | XLI | 2 | —% | -3.796 | 1.402 | 23% | 2026-10-16 |
| BSX | XLV | 2 | —% | -9.683 | 0.497 | 3% | 2026-10-16 |
| NKE | XLY | 2 | —% | -8.550 | 0.257 | 7% | 2026-10-16 |
| NCLH | XLY | 2 | —% | -3.521 | 0.079 | 7% | 2026-10-16 |
| HON | XLI | 1 | 75.0% | -15.638 | 1.228 | 47% | 2026-10-16 |
| IDXX | XLV | 2 | —% | -38.365 | 3.809 | 47% | 2026-10-16 |
| TJX | XLY | 2 | —% | -17.990 | 2.558 | 62% | 2026-10-16 |
| RCL | XLY | 2 | —% | -19.590 | 2.463 | 54% | 2026-10-16 |
| CCI | XLRE | 2 | —% | -8.901 | 0.174 | 35% | 2026-10-16 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| EIX | XLU | 2 | —% | 19% | 2026-10-16 |
| NRG | XLU | 2 | —% | 21% | 2026-10-16 |
| PCG | XLU | 2 | —% | 8% | 2026-10-16 |
| NOC | XLI | 2 | —% | 26% | 2026-10-16 |
| CARR | XLI | 2 | —% | 9% | 2026-10-16 |
| XYL | XLI | 2 | —% | 5% | 2026-10-16 |
| CLX | XLP | 2 | —% | 8% | 2026-10-16 |
| GIS | XLP | 2 | —% | 3% | 2026-10-16 |
| HRL | XLP | 2 | —% | 9% | 2026-10-16 |
| HSY | XLP | 2 | —% | 25% | 2026-10-16 |
| KMB | XLP | 2 | —% | 22% | 2026-10-16 |
| CAG | XLP | 2 | —% | 9% | 2026-10-16 |
| CPB | XLP | 2 | —% | 2% | 2026-10-16 |
| TAP | XLP | 2 | —% | 13% | 2026-10-16 |
| STZ | XLP | 2 | —% | 14% | 2026-10-16 |
| SYK | XLV | 2 | —% | 17% | 2026-10-16 |
| COO | XLV | 2 | —% | 7% | 2026-10-16 |
| EMN | XLB | 2 | —% | 9% | 2026-10-16 |
| ALB | XLB | 2 | —% | 28% | 2026-10-16 |
| RPM | XLB | 2 | —% | 14% | 2026-10-16 |
| HD | XLY | 2 | —% | 18% | 2026-10-16 |
| MCD | XLY | 2 | —% | 10% | 2026-10-16 |
| LOW | XLY | 2 | —% | 16% | 2026-10-16 |
| BKNG | XLY | 2 | —% | 12% | 2026-10-16 |
| WYNN | XLY | 2 | —% | 9% | 2026-10-16 |
| LVS | XLY | 2 | —% | 16% | 2026-10-16 |
| CMCSA | XLC | 2 | —% | 5% | 2026-10-16 |
| CHTR | XLC | 2 | —% | 2% | 2026-10-16 |
| NFLX | XLC | 2 | —% | 5% | 2026-10-16 |
| PINS | XLC | 2 | —% | 26% | 2026-10-16 |
| ZG | XLC | 2 | —% | 7% | 2026-10-16 |
| O | XLRE | 2 | —% | 29% | 2026-10-16 |
| VICI | XLRE | 2 | —% | 9% | 2026-10-16 |
| WY | XLRE | 2 | —% | 8% | 2026-10-16 |
| MAA | XLRE | 2 | —% | 3% | 2026-10-16 |
| CPT | XLRE | 2 | —% | 9% | 2026-10-16 |
| IONS | IBB | 2 | —% | 27% | 2026-10-16 |
| RARE | IBB | 2 | —% | 1% | 2026-10-16 |
| ALLO | XBI | 2 | —% | 13% | 2026-10-16 |
| LMT | XLI | 1 | 66.7% | 52% | 2026-10-16 |
| BA | XLI | 2 | —% | 46% | 2026-10-16 |
| FDX | XLI | 2 | —% | 42% | 2026-10-16 |
| GE | XLI | 2 | —% | 70% | 2026-10-16 |
| RTX | XLI | 2 | —% | 73% | 2026-10-16 |
| GEV | XLI | 2 | —% | 74% | 2026-10-16 |
| BKR | XLE | 2 | —% | 60% | 2026-10-16 |
| MCO | XLF | 2 | —% | 61% | 2026-10-16 |
| RF | XLF | 2 | —% | 66% | 2026-10-16 |
| CVS | XLV | 2 | —% | 76% | 2026-10-16 |
| DVA | XLV | 2 | —% | 61% | 2026-10-16 |
| VMC | XLB | 2 | —% | 34% | 2026-10-16 |
| LYB | XLB | 2 | —% | 47% | 2026-10-16 |
| SON | XLB | 2 | —% | 51% | 2026-10-16 |
| AMCR | XLB | 2 | —% | 39% | 2026-10-16 |
| SBUX | XLY | 2 | —% | 51% | 2026-10-16 |
| PHM | XLY | 2 | —% | 40% | 2026-10-16 |
| H | XLY | 2 | —% | 66% | 2026-10-16 |
| AVGO | XLK | 2 | —% | 61% | 2026-10-16 |
| TTWO | XLC | 2 | —% | 44% | 2026-10-16 |
| OMC | XLC | 2 | —% | 32% | 2026-10-16 |
| CBRE | XLRE | 2 | —% | 31% | 2026-10-16 |
| IRM | XLRE | 2 | —% | 64% | 2026-10-16 |
| SBAC | XLRE | 2 | —% | 34% | 2026-10-16 |
| NNN | XLRE | 2 | —% | 31% | 2026-10-16 |
| BBIO | IBB | 2 | —% | 69% | 2026-10-16 |
| ERAS | XBI | 2 | —% | 60% | 2026-10-16 |
| BEAM | XBI | 2 | —% | 42% | 2026-10-16 |
| RCUS | XBI | 2 | —% | 63% | 2026-10-16 |
| PTCT | XBI | 2 | —% | 43% | 2026-10-16 |

---

## 2026-W43

**Run:** 2026-10-24T01:21:34.818Z
**Escaneados:** 365 | **S2:** 0 | **S2D:** 16 | **S1:** 74

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| OTIS | XLI | 2 | —% | -5.959 | 1.074 | 28% | 2026-10-23 |
| HSY | XLP | 2 | —% | -19.904 | 0.310 | 23% | 2026-10-23 |
| TAP | XLP | 2 | —% | -3.363 | 0.321 | 20% | 2026-10-23 |
| STZ | XLP | 2 | —% | -17.618 | 2.094 | 20% | 2026-10-23 |
| SYK | XLV | 2 | —% | -33.434 | 2.991 | 27% | 2026-10-23 |
| HD | XLY | 2 | —% | -28.433 | 0.486 | 25% | 2026-10-23 |
| LOW | XLY | 2 | —% | -27.847 | 1.917 | 17% | 2026-10-23 |
| PINS | XLC | 2 | —% | -0.126 | 0.447 | 28% | 2026-10-23 |
| LMT | XLI | 1 | 66.7% | -27.550 | 7.324 | 73% | 2026-10-23 |
| NOC | XLI | 2 | —% | -69.425 | 3.801 | 35% | 2026-10-23 |
| KMB | XLP | 2 | —% | -2.451 | 0.378 | 31% | 2026-10-23 |
| RRC | XLE | 2 | —% | -0.326 | 0.031 | 88% | 2026-10-23 |
| VMC | XLB | 2 | —% | -26.691 | 2.255 | 38% | 2026-10-23 |
| DOW | XLB | 2 | —% | -4.169 | 0.021 | 42% | 2026-10-23 |
| H | XLY | 2 | —% | -7.103 | 1.616 | 69% | 2026-10-23 |
| AMT | XLRE | 2 | —% | -0.789 | 2.290 | 40% | 2026-10-23 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| EIX | XLU | 2 | —% | 23% | 2026-10-23 |
| NRG | XLU | 2 | —% | 9% | 2026-10-23 |
| PCG | XLU | 2 | —% | 3% | 2026-10-23 |
| UBER | XLI | 2 | —% | 18% | 2026-10-23 |
| CARR | XLI | 2 | —% | 14% | 2026-10-23 |
| XYL | XLI | 2 | —% | 14% | 2026-10-23 |
| CLX | XLP | 2 | —% | 7% | 2026-10-23 |
| GIS | XLP | 2 | —% | 7% | 2026-10-23 |
| HRL | XLP | 2 | —% | 14% | 2026-10-23 |
| CAG | XLP | 2 | —% | 12% | 2026-10-23 |
| CPB | XLP | 2 | —% | 6% | 2026-10-23 |
| COO | XLV | 2 | —% | 14% | 2026-10-23 |
| EMN | XLB | 2 | —% | 14% | 2026-10-23 |
| ALB | XLB | 2 | —% | 27% | 2026-10-23 |
| RPM | XLB | 2 | —% | 12% | 2026-10-23 |
| OLN | XLB | 2 | —% | 3% | 2026-10-23 |
| HUN | XLB | 2 | —% | 5% | 2026-10-23 |
| CC | XLB | 2 | —% | 15% | 2026-10-23 |
| MCD | XLY | 2 | —% | 15% | 2026-10-23 |
| BKNG | XLY | 2 | —% | 2% | 2026-10-23 |
| F | XLY | 2 | —% | 29% | 2026-10-23 |
| WYNN | XLY | 2 | —% | 4% | 2026-10-23 |
| MGM | XLY | 2 | —% | 5% | 2026-10-23 |
| LVS | XLY | 2 | —% | 10% | 2026-10-23 |
| CMCSA | XLC | 2 | —% | 9% | 2026-10-23 |
| CHTR | XLC | 2 | —% | 2% | 2026-10-23 |
| NFLX | XLC | 2 | —% | 0% | 2026-10-23 |
| TMUS | XLC | 2 | —% | 0% | 2026-10-23 |
| ZG | XLC | 2 | —% | 11% | 2026-10-23 |
| CBRE | XLRE | 2 | —% | 13% | 2026-10-23 |
| VICI | XLRE | 2 | —% | 10% | 2026-10-23 |
| WY | XLRE | 2 | —% | 7% | 2026-10-23 |
| MAA | XLRE | 2 | —% | 9% | 2026-10-23 |
| CPT | XLRE | 2 | —% | 20% | 2026-10-23 |
| IONS | IBB | 2 | —% | 27% | 2026-10-23 |
| RARE | IBB | 2 | —% | 4% | 2026-10-23 |
| ALLO | XBI | 2 | —% | 10% | 2026-10-23 |
| BA | XLI | 2 | —% | 45% | 2026-10-23 |
| FDX | XLI | 2 | —% | 45% | 2026-10-23 |
| GE | XLI | 2 | —% | 57% | 2026-10-23 |
| RTX | XLI | 2 | —% | 70% | 2026-10-23 |
| VRT | XLI | 2 | —% | 43% | 2026-10-23 |
| BKR | XLE | 2 | —% | 61% | 2026-10-23 |
| HAL | XLE | 2 | —% | 69% | 2026-10-23 |
| SLB | XLE | 2 | —% | 83% | 2026-10-23 |
| AR | XLE | 2 | —% | 75% | 2026-10-23 |
| GS | XLF | 2 | —% | 65% | 2026-10-23 |
| PNC | XLF | 2 | —% | 69% | 2026-10-23 |
| SPGI | XLF | 2 | —% | 38% | 2026-10-23 |
| RF | XLF | 2 | —% | 74% | 2026-10-23 |
| LYB | XLB | 2 | —% | 54% | 2026-10-23 |
| SON | XLB | 2 | —% | 53% | 2026-10-23 |
| SBUX | XLY | 2 | —% | 60% | 2026-10-23 |
| PHM | XLY | 2 | —% | 56% | 2026-10-23 |
| TTWO | XLC | 2 | —% | 41% | 2026-10-23 |
| OMC | XLC | 2 | —% | 38% | 2026-10-23 |
| DLR | XLRE | 2 | —% | 53% | 2026-10-23 |
| IRM | XLRE | 2 | —% | 59% | 2026-10-23 |
| SBAC | XLRE | 2 | —% | 31% | 2026-10-23 |
| BXP | XLRE | 2 | —% | 34% | 2026-10-23 |
| NNN | XLRE | 2 | —% | 32% | 2026-10-23 |
| NBIX | IBB | 2 | —% | 60% | 2026-10-23 |
| BBIO | IBB | 2 | —% | 72% | 2026-10-23 |
| IMVT | IBB | 2 | —% | 47% | 2026-10-23 |
| EDIT | IBB | 2 | —% | 47% | 2026-10-23 |
| ARWR | XBI | 2 | —% | 62% | 2026-10-23 |
| ERAS | XBI | 2 | —% | 65% | 2026-10-23 |
| ALKS | XBI | 2 | —% | 60% | 2026-10-23 |
| BEAM | XBI | 2 | —% | 45% | 2026-10-23 |
| PRAX | XBI | 2 | —% | 64% | 2026-10-23 |
| SRRK | XBI | 2 | —% | 48% | 2026-10-23 |
| ACAD | XBI | 2 | —% | 35% | 2026-10-23 |
| RCUS | XBI | 2 | —% | 48% | 2026-10-23 |
| PTCT | XBI | 2 | —% | 46% | 2026-10-23 |

---

## 2026-W44

**Run:** 2026-10-31T01:23:01.455Z
**Escaneados:** 365 | **S2:** 0 | **S2D:** 23 | **S1:** 54

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| EIX | XLU | 2 | —% | -12.508 | 1.375 | 27% | 2026-10-30 |
| NRG | XLU | 2 | —% | -31.233 | 0.666 | 13% | 2026-10-30 |
| PCG | XLU | 2 | —% | -3.297 | 0.167 | 9% | 2026-10-30 |
| CARR | XLI | 2 | —% | -6.707 | 0.070 | 4% | 2026-10-30 |
| CLX | XLP | 2 | —% | -11.155 | 1.709 | 9% | 2026-10-30 |
| HRL | XLP | 2 | —% | -2.254 | 0.183 | 15% | 2026-10-30 |
| CPB | XLP | 2 | —% | -1.547 | 0.137 | 8% | 2026-10-30 |
| COO | XLV | 2 | —% | -8.790 | 1.835 | 11% | 2026-10-30 |
| RPM | XLB | 2 | —% | -4.716 | 0.492 | 20% | 2026-10-30 |
| OLN | XLB | 2 | —% | -6.233 | 0.047 | 9% | 2026-10-30 |
| HUN | XLB | 2 | —% | -2.994 | 0.031 | 12% | 2026-10-30 |
| MCD | XLY | 2 | —% | -33.902 | 3.839 | 24% | 2026-10-30 |
| ZG | XLC | 2 | —% | -5.373 | 0.824 | 7% | 2026-10-30 |
| VICI | XLRE | 2 | —% | -3.233 | 0.040 | 16% | 2026-10-30 |
| RARE | IBB | 2 | —% | -7.589 | 0.608 | 5% | 2026-10-30 |
| FDX | XLI | 2 | —% | -40.007 | 3.263 | 52% | 2026-10-30 |
| UPS | XLI | 2 | —% | -5.363 | 1.340 | 48% | 2026-10-30 |
| SPGI | XLF | 2 | —% | -2.512 | 9.145 | 47% | 2026-10-30 |
| LYB | XLB | 2 | —% | -3.578 | 0.462 | 61% | 2026-10-30 |
| SBUX | XLY | 2 | —% | -3.668 | 0.366 | 67% | 2026-10-30 |
| OMC | XLC | 2 | —% | -0.039 | 0.715 | 34% | 2026-10-30 |
| SBAC | XLRE | 2 | —% | -13.455 | 2.042 | 34% | 2026-10-30 |
| BEAM | XBI | 2 | —% | -2.987 | 0.232 | 61% | 2026-10-30 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| UBER | XLI | 2 | —% | 14% | 2026-10-30 |
| GIS | XLP | 2 | —% | 7% | 2026-10-30 |
| CAG | XLP | 2 | —% | 10% | 2026-10-30 |
| EMN | XLB | 2 | —% | 18% | 2026-10-30 |
| ALB | XLB | 2 | —% | 25% | 2026-10-30 |
| CC | XLB | 2 | —% | 19% | 2026-10-30 |
| BKNG | XLY | 2 | —% | 0% | 2026-10-30 |
| WYNN | XLY | 2 | —% | 8% | 2026-10-30 |
| MGM | XLY | 2 | —% | 14% | 2026-10-30 |
| LVS | XLY | 2 | —% | 14% | 2026-10-30 |
| CMG | XLY | 2 | —% | 12% | 2026-10-30 |
| ORCL | XLK | 2 | —% | 8% | 2026-10-30 |
| CMCSA | XLC | 2 | —% | 11% | 2026-10-30 |
| CHTR | XLC | 2 | —% | 3% | 2026-10-30 |
| TTWO | XLC | 2 | —% | 15% | 2026-10-30 |
| NFLX | XLC | 2 | —% | 0% | 2026-10-30 |
| TMUS | XLC | 2 | —% | 8% | 2026-10-30 |
| CBRE | XLRE | 2 | —% | 23% | 2026-10-30 |
| WY | XLRE | 2 | —% | 14% | 2026-10-30 |
| IONS | IBB | 2 | —% | 28% | 2026-10-30 |
| ALLO | XBI | 2 | —% | 7% | 2026-10-30 |
| SRPT | XBI | 2 | —% | 6% | 2026-10-30 |
| GE | XLI | 2 | —% | 64% | 2026-10-30 |
| RTX | XLI | 2 | —% | 78% | 2026-10-30 |
| VRT | XLI | 2 | —% | 56% | 2026-10-30 |
| BKR | XLE | 2 | —% | 59% | 2026-10-30 |
| HAL | XLE | 2 | —% | 75% | 2026-10-30 |
| SLB | XLE | 2 | —% | 85% | 2026-10-30 |
| BAC | XLF | 2 | —% | 52% | 2026-10-30 |
| GS | XLF | 2 | —% | 68% | 2026-10-30 |
| MS | XLF | 2 | —% | 68% | 2026-10-30 |
| PNC | XLF | 2 | —% | 72% | 2026-10-30 |
| SCHW | XLF | 2 | —% | 44% | 2026-10-30 |
| RF | XLF | 2 | —% | 75% | 2026-10-30 |
| CF | XLB | 2 | —% | 80% | 2026-10-30 |
| SON | XLB | 2 | —% | 52% | 2026-10-30 |
| F | XLY | 2 | —% | 37% | 2026-10-30 |
| VZ | XLC | 2 | —% | 51% | 2026-10-30 |
| TKO | XLC | 2 | —% | 59% | 2026-10-30 |
| DLR | XLRE | 2 | —% | 65% | 2026-10-30 |
| IRM | XLRE | 2 | —% | 71% | 2026-10-30 |
| BXP | XLRE | 2 | —% | 36% | 2026-10-30 |
| INSM | IBB | 2 | —% | 33% | 2026-10-30 |
| BBIO | IBB | 2 | —% | 82% | 2026-10-30 |
| IMVT | IBB | 2 | —% | 50% | 2026-10-30 |
| EDIT | IBB | 2 | —% | 57% | 2026-10-30 |
| NTLA | IBB | 2 | —% | 31% | 2026-10-30 |
| ARWR | XBI | 2 | —% | 64% | 2026-10-30 |
| ERAS | XBI | 2 | —% | 65% | 2026-10-30 |
| ALKS | XBI | 2 | —% | 66% | 2026-10-30 |
| PRAX | XBI | 2 | —% | 74% | 2026-10-30 |
| SRRK | XBI | 2 | —% | 56% | 2026-10-30 |
| ACAD | XBI | 2 | —% | 40% | 2026-10-30 |
| PTCT | XBI | 2 | —% | 44% | 2026-10-30 |

---

## 2026-W45

**Run:** 2026-11-07T01:25:56.950Z
**Escaneados:** 365 | **S2:** 0 | **S2D:** 12 | **S1:** 43

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| GIS | XLP | 2 | —% | -2.098 | 0.436 | 10% | 2026-11-06 |
| CAG | XLP | 2 | —% | -0.258 | 0.308 | 15% | 2026-11-06 |
| EMN | XLB | 2 | —% | -5.598 | 0.279 | 13% | 2026-11-06 |
| LVS | XLY | 2 | —% | -9.681 | 0.274 | 24% | 2026-11-06 |
| CMCSA | XLC | 2 | —% | -2.768 | 0.597 | 16% | 2026-11-06 |
| CHTR | XLC | 2 | —% | -41.180 | 2.435 | 5% | 2026-11-06 |
| WY | XLRE | 2 | —% | -3.450 | 0.146 | 18% | 2026-11-06 |
| IONS | IBB | 2 | —% | -19.445 | 0.448 | 21% | 2026-11-06 |
| HAL | XLE | 2 | —% | -2.510 | 0.388 | 55% | 2026-11-06 |
| SON | XLB | 2 | —% | -3.167 | 0.462 | 54% | 2026-11-06 |
| NBIX | IBB | 2 | —% | -6.609 | 0.243 | 86% | 2026-11-06 |
| BBIO | IBB | 2 | —% | -3.805 | 1.298 | 81% | 2026-11-06 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| UBER | XLI | 2 | —% | 22% | 2026-11-06 |
| XYL | XLI | 2 | —% | 9% | 2026-11-06 |
| MOS | XLB | 2 | —% | 23% | 2026-11-06 |
| FMC | XLB | 2 | —% | 1% | 2026-11-06 |
| CC | XLB | 2 | —% | 15% | 2026-11-06 |
| BKNG | XLY | 2 | —% | 16% | 2026-11-06 |
| WYNN | XLY | 2 | —% | 22% | 2026-11-06 |
| MGM | XLY | 2 | —% | 25% | 2026-11-06 |
| CMG | XLY | 2 | —% | 18% | 2026-11-06 |
| NFLX | XLC | 2 | —% | 2% | 2026-11-06 |
| T | XLC | 2 | —% | 12% | 2026-11-06 |
| TMUS | XLC | 2 | —% | 12% | 2026-11-06 |
| ARE | XLRE | 2 | —% | 7% | 2026-11-06 |
| NTLA | IBB | 2 | —% | 25% | 2026-11-06 |
| VKTX | XBI | 2 | —% | 15% | 2026-11-06 |
| ALLO | XBI | 2 | —% | 0% | 2026-11-06 |
| SRPT | XBI | 2 | —% | 5% | 2026-11-06 |
| BA | XLI | 2 | —% | 32% | 2026-11-06 |
| GE | XLI | 2 | —% | 74% | 2026-11-06 |
| SLB | XLE | 2 | —% | 71% | 2026-11-06 |
| AM | XLE | 2 | —% | 49% | 2026-11-06 |
| BAC | XLF | 2 | —% | 50% | 2026-11-06 |
| GS | XLF | 2 | —% | 63% | 2026-11-06 |
| MS | XLF | 2 | —% | 66% | 2026-11-06 |
| SCHW | XLF | 2 | —% | 52% | 2026-11-06 |
| C | XLF | 2 | —% | 72% | 2026-11-06 |
| ALB | XLB | 2 | —% | 31% | 2026-11-06 |
| CF | XLB | 2 | —% | 74% | 2026-11-06 |
| F | XLY | 2 | —% | 39% | 2026-11-06 |
| TTWO | XLC | 2 | —% | 44% | 2026-11-06 |
| VZ | XLC | 2 | —% | 58% | 2026-11-06 |
| CBRE | XLRE | 2 | —% | 35% | 2026-11-06 |
| BXP | XLRE | 2 | —% | 44% | 2026-11-06 |
| ARGX | IBB | 2 | —% | 77% | 2026-11-06 |
| INSM | IBB | 2 | —% | 35% | 2026-11-06 |
| IMVT | IBB | 2 | —% | 54% | 2026-11-06 |
| EDIT | IBB | 2 | —% | 53% | 2026-11-06 |
| ARWR | XBI | 2 | —% | 62% | 2026-11-06 |
| ERAS | XBI | 2 | —% | 65% | 2026-11-06 |
| PRAX | XBI | 2 | —% | 72% | 2026-11-06 |
| SRRK | XBI | 2 | —% | 65% | 2026-11-06 |
| ACAD | XBI | 2 | —% | 45% | 2026-11-06 |
| PTCT | XBI | 2 | —% | 56% | 2026-11-06 |

---

## 2026-W46

**Run:** 2026-11-14T01:23:28.644Z
**Escaneados:** 365 | **S2:** 0 | **S2D:** 13 | **S1:** 34

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| WYNN | XLY | 2 | —% | -17.150 | 1.832 | 25% | 2026-11-13 |
| CMG | XLY | 2 | —% | -1.639 | 0.418 | 20% | 2026-11-13 |
| TMUS | XLC | 2 | —% | -22.809 | 1.949 | 19% | 2026-11-13 |
| GE | XLI | 2 | —% | -11.829 | 2.835 | 78% | 2026-11-13 |
| SLB | XLE | 2 | —% | -1.320 | 0.131 | 77% | 2026-11-13 |
| CF | XLB | 2 | —% | -1.733 | 0.517 | 82% | 2026-11-13 |
| TTWO | XLC | 2 | —% | -14.538 | 0.803 | 59% | 2026-11-13 |
| VZ | XLC | 2 | —% | -2.001 | 0.108 | 63% | 2026-11-13 |
| CBRE | XLRE | 2 | —% | -6.324 | 0.667 | 31% | 2026-11-13 |
| BXP | XLRE | 2 | —% | -0.753 | 0.381 | 40% | 2026-11-13 |
| INSM | IBB | 2 | —% | -12.784 | 1.400 | 39% | 2026-11-13 |
| PRAX | XBI | 2 | —% | -40.596 | 1.632 | 86% | 2026-11-13 |
| PTCT | XBI | 2 | —% | -7.523 | 0.071 | 48% | 2026-11-13 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| UBER | XLI | 2 | —% | 25% | 2026-11-13 |
| ALB | XLB | 2 | —% | 27% | 2026-11-13 |
| MOS | XLB | 2 | —% | 21% | 2026-11-13 |
| FMC | XLB | 2 | —% | 0% | 2026-11-13 |
| CC | XLB | 2 | —% | 18% | 2026-11-13 |
| BKNG | XLY | 2 | —% | 14% | 2026-11-13 |
| MGM | XLY | 2 | —% | 30% | 2026-11-13 |
| ORCL | XLK | 2 | —% | 5% | 2026-11-13 |
| NFLX | XLC | 2 | —% | 0% | 2026-11-13 |
| T | XLC | 2 | —% | 18% | 2026-11-13 |
| ARE | XLRE | 2 | —% | 5% | 2026-11-13 |
| SMMT | XBI | 2 | —% | 7% | 2026-11-13 |
| ACAD | XBI | 2 | —% | 28% | 2026-11-13 |
| VKTX | XBI | 2 | —% | 23% | 2026-11-13 |
| ALLO | XBI | 2 | —% | 0% | 2026-11-13 |
| SRPT | XBI | 2 | —% | 3% | 2026-11-13 |
| AGIO | XBI | 2 | —% | 19% | 2026-11-13 |
| BA | XLI | 2 | —% | 30% | 2026-11-13 |
| AM | XLE | 2 | —% | 67% | 2026-11-13 |
| BAC | XLF | 2 | —% | 55% | 2026-11-13 |
| GS | XLF | 2 | —% | 71% | 2026-11-13 |
| MS | XLF | 2 | —% | 74% | 2026-11-13 |
| SCHW | XLF | 2 | —% | 55% | 2026-11-13 |
| C | XLF | 2 | —% | 78% | 2026-11-13 |
| F | XLY | 2 | —% | 33% | 2026-11-13 |
| QCOM | XLK | 2 | —% | 37% | 2026-11-13 |
| IMVT | IBB | 2 | —% | 66% | 2026-11-13 |
| EDIT | IBB | 2 | —% | 39% | 2026-11-13 |
| TVTX | XBI | 2 | —% | 70% | 2026-11-13 |
| ARWR | XBI | 2 | —% | 48% | 2026-11-13 |
| ERAS | XBI | 2 | —% | 71% | 2026-11-13 |
| MDGL | XBI | 2 | —% | 48% | 2026-11-13 |
| SRRK | XBI | 2 | —% | 53% | 2026-11-13 |
| RCUS | XBI | 2 | —% | 44% | 2026-11-13 |

---

## 2026-W47

**Run:** 2026-11-21T01:21:32.611Z
**Escaneados:** 364 | **S2:** 1 | **S2D:** 6 | **S1:** 18

### S2 PURA — ATENCIÓN (entrada limpia)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| ERAS | XBI | 2 | —% | -1.054 | 0.032 | 61% | 2026-11-20 |

**Reddit (Xpoz):**
- 🔥 `ERAS` HIGH (25 posts) — "[Online][Mage: The Awakening 2e][Werewolf: The Forsaken][PAI…"
- 🔥 `ALB` HIGH (25 posts) — "Ciupitura strat antiaderent Tefal Optigrill XL dupa 3-4 util…"
- 🔥 `MOS` HIGH (25 posts) — "My opinion on scene"
- 🔥 `CC` HIGH (25 posts) — "Just Wow!! 1/1 CC"
- 🔥 `MGM` HIGH (25 posts) — "A24's 'ELDEN RING' has become the biggest movie to ever go o…"
- 🔥 `IMVT` HIGH (25 posts) — "Breakout Ultra Tight – Top 6 Signals for Jul 07, 2026"
- 🔥 `SRRK` HIGH (25 posts) — "Analyst Ratings — September 24, 2026 — After Hours — Last 12…"

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| ALB | XLB | 2 | —% | -45.885 | 0.093 | 18% | 2026-11-20 |
| MOS | XLB | 2 | —% | -2.625 | 0.536 | 4% | 2026-11-20 |
| CC | XLB | 2 | —% | -5.211 | 0.034 | 4% | 2026-11-20 |
| MGM | XLY | 2 | —% | -8.746 | 0.935 | 25% | 2026-11-20 |
| IMVT | IBB | 2 | —% | -3.019 | 0.079 | 58% | 2026-11-20 |
| SRRK | XBI | 2 | —% | -4.298 | 0.855 | 69% | 2026-11-20 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| FMC | XLB | 2 | —% | 0% | 2026-11-20 |
| INTC | XLK | 2 | —% | 28% | 2026-11-20 |
| QCOM | XLK | 2 | —% | 19% | 2026-11-20 |
| T | XLC | 2 | —% | 19% | 2026-11-20 |
| ARE | XLRE | 2 | —% | 0% | 2026-11-20 |
| ACAD | XBI | 2 | —% | 17% | 2026-11-20 |
| VKTX | XBI | 2 | —% | 8% | 2026-11-20 |
| VRT | XLI | 2 | —% | 34% | 2026-11-20 |
| AM | XLE | 2 | —% | 58% | 2026-11-20 |
| BAC | XLF | 2 | —% | 42% | 2026-11-20 |
| MS | XLF | 2 | —% | 53% | 2026-11-20 |
| SCHW | XLF | 2 | —% | 49% | 2026-11-20 |
| NTRS | XLF | 2 | —% | 72% | 2026-11-20 |
| AVGO | XLK | 2 | —% | 53% | 2026-11-20 |
| MPWR | XLK | 2 | —% | 58% | 2026-11-20 |
| STX | XLK | 2 | —% | 39% | 2026-11-20 |
| TVTX | XBI | 2 | —% | 63% | 2026-11-20 |
| MDGL | XBI | 2 | —% | 34% | 2026-11-20 |

---

## 2026-W48

**Run:** 2026-11-28T01:20:14.952Z
**Escaneados:** 364 | **S2:** 0 | **S2D:** 2 | **S1:** 31

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| T | XLC | 2 | —% | -1.973 | 0.070 | 29% | 2026-11-27 |
| VKTX | XBI | 2 | —% | -4.681 | 0.495 | 32% | 2026-11-27 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| FMC | XLB | 2 | —% | 1% | 2026-11-27 |
| NFLX | XLC | 2 | —% | 6% | 2026-11-27 |
| ARE | XLRE | 2 | —% | 5% | 2026-11-27 |
| ARCT | IBB | 2 | —% | 18% | 2026-11-27 |
| CRSP | XBI | 2 | —% | 24% | 2026-11-27 |
| CAT | XLI | 2 | —% | 39% | 2026-11-27 |
| ETN | XLI | 2 | —% | 39% | 2026-11-27 |
| GEV | XLI | 2 | —% | 53% | 2026-11-27 |
| VRT | XLI | 2 | —% | 38% | 2026-11-27 |
| PWR | XLI | 2 | —% | 64% | 2026-11-27 |
| HUBB | XLI | 2 | —% | 50% | 2026-11-27 |
| BAC | XLF | 2 | —% | 49% | 2026-11-27 |
| SCHW | XLF | 2 | —% | 58% | 2026-11-27 |
| C | XLF | 2 | —% | 68% | 2026-11-27 |
| F | XLY | 2 | —% | 38% | 2026-11-27 |
| MU | XLK | 2 | —% | 54% | 2026-11-27 |
| LRCX | XLK | 2 | —% | 40% | 2026-11-27 |
| AMAT | XLK | 2 | —% | 39% | 2026-11-27 |
| INTC | XLK | 2 | —% | 33% | 2026-11-27 |
| KLAC | XLK | 2 | —% | 41% | 2026-11-27 |
| APH | XLK | 2 | —% | 79% | 2026-11-27 |
| QCOM | XLK | 2 | —% | 42% | 2026-11-27 |
| FTNT | XLK | 2 | —% | 54% | 2026-11-27 |
| MPWR | XLK | 2 | —% | 68% | 2026-11-27 |
| GLW | XLK | 2 | —% | 36% | 2026-11-27 |
| STX | XLK | 2 | —% | 44% | 2026-11-27 |
| META | XLC | 2 | —% | 45% | 2026-11-27 |
| FR | XLRE | 2 | —% | 42% | 2026-11-27 |
| TVTX | XBI | 2 | —% | 78% | 2026-11-27 |
| MDGL | XBI | 2 | —% | 49% | 2026-11-27 |
| RCUS | XBI | 2 | —% | 45% | 2026-11-27 |

---

## 2026-W49

**Run:** 2026-12-05T01:21:49.553Z
**Escaneados:** 364 | **S2:** 0 | **S2D:** 5 | **S1:** 48

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| FMC | XLB | 2 | —% | -5.541 | 0.108 | 0% | 2026-12-04 |
| ARE | XLRE | 2 | —% | -5.188 | 0.109 | 0% | 2026-12-04 |
| SCHW | XLF | 2 | —% | -4.748 | 0.404 | 48% | 2026-12-04 |
| MPWR | XLK | 2 | —% | -91.853 | 15.807 | 75% | 2026-12-04 |
| SMMT | XBI | 2 | —% | -0.832 | 0.249 | 100% | 2026-12-04 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| BA | XLI | 2 | —% | 28% | 2026-12-04 |
| XYL | XLI | 2 | —% | 14% | 2026-12-04 |
| QCOM | XLK | 2 | —% | 28% | 2026-12-04 |
| NFLX | XLC | 2 | —% | 2% | 2026-12-04 |
| PINS | XLC | 2 | —% | 22% | 2026-12-04 |
| SNAP | XLC | 2 | —% | 17% | 2026-12-04 |
| DASH | XLC | 2 | —% | 20% | 2026-12-04 |
| ALNY | IBB | 2 | —% | 10% | 2026-12-04 |
| ARCT | IBB | 2 | —% | 23% | 2026-12-04 |
| ALLO | XBI | 2 | —% | 2% | 2026-12-04 |
| CAT | XLI | 2 | —% | 42% | 2026-12-04 |
| ETN | XLI | 2 | —% | 47% | 2026-12-04 |
| GEV | XLI | 2 | —% | 59% | 2026-12-04 |
| VRT | XLI | 2 | —% | 42% | 2026-12-04 |
| PWR | XLI | 2 | —% | 78% | 2026-12-04 |
| HUBB | XLI | 2 | —% | 54% | 2026-12-04 |
| ADM | XLP | 2 | —% | 52% | 2026-12-04 |
| BKR | XLE | 2 | —% | 40% | 2026-12-04 |
| BAC | XLF | 2 | —% | 41% | 2026-12-04 |
| C | XLF | 2 | —% | 69% | 2026-12-04 |
| FCX | XLB | 2 | —% | 52% | 2026-12-04 |
| NEM | XLB | 2 | —% | 82% | 2026-12-04 |
| NVDA | XLK | 2 | —% | 32% | 2026-12-04 |
| AVGO | XLK | 2 | —% | 57% | 2026-12-04 |
| MU | XLK | 2 | —% | 62% | 2026-12-04 |
| AMD | XLK | 2 | —% | 67% | 2026-12-04 |
| CSCO | XLK | 2 | —% | 82% | 2026-12-04 |
| LRCX | XLK | 2 | —% | 42% | 2026-12-04 |
| AMAT | XLK | 2 | —% | 39% | 2026-12-04 |
| INTC | XLK | 2 | —% | 34% | 2026-12-04 |
| KLAC | XLK | 2 | —% | 44% | 2026-12-04 |
| APH | XLK | 2 | —% | 86% | 2026-12-04 |
| FTNT | XLK | 2 | —% | 86% | 2026-12-04 |
| MCHP | XLK | 2 | —% | 41% | 2026-12-04 |
| ON | XLK | 2 | —% | 37% | 2026-12-04 |
| GLW | XLK | 2 | —% | 41% | 2026-12-04 |
| STX | XLK | 2 | —% | 47% | 2026-12-04 |
| META | XLC | 2 | —% | 44% | 2026-12-04 |
| GOOGL | XLC | 2 | —% | 55% | 2026-12-04 |
| GOOG | XLC | 2 | —% | 54% | 2026-12-04 |
| FR | XLRE | 2 | —% | 46% | 2026-12-04 |
| TVTX | XBI | 2 | —% | 82% | 2026-12-04 |
| ARWR | XBI | 2 | —% | 54% | 2026-12-04 |
| MDGL | XBI | 2 | —% | 56% | 2026-12-04 |
| BEAM | XBI | 2 | —% | 64% | 2026-12-04 |
| CRSP | XBI | 2 | —% | 34% | 2026-12-04 |
| RCUS | XBI | 2 | —% | 54% | 2026-12-04 |
| AGIO | XBI | 2 | —% | 45% | 2026-12-04 |

---

## 2026-W50

**Run:** 2026-12-12T01:22:50.649Z
**Escaneados:** 363 | **S2:** 0 | **S2D:** 8 | **S1:** 53

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| XYL | XLI | 2 | —% | -12.700 | 0.383 | 6% | 2026-12-11 |
| NFLX | XLC | 2 | —% | -14.240 | 0.094 | 7% | 2026-12-11 |
| PWR | XLI | 2 | —% | -55.131 | 4.937 | 67% | 2026-12-11 |
| HUBB | XLI | 2 | —% | -43.008 | 0.465 | 48% | 2026-12-11 |
| AVGO | XLK | 2 | —% | -47.216 | 0.344 | 68% | 2026-12-11 |
| TVTX | XBI | 2 | —% | -1.515 | 0.190 | 79% | 2026-12-11 |
| MDGL | XBI | 2 | —% | -66.884 | 6.265 | 62% | 2026-12-11 |
| BEAM | XBI | 2 | —% | -3.021 | 0.105 | 65% | 2026-12-11 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| OTTR | XLU | 2 | —% | 0% | 2026-12-11 |
| BA | XLI | 2 | —% | 20% | 2026-12-11 |
| NVDA | XLK | 2 | —% | 24% | 2026-12-11 |
| ORCL | XLK | 2 | —% | 0% | 2026-12-11 |
| QCOM | XLK | 2 | —% | 23% | 2026-12-11 |
| NOW | XLK | 2 | —% | 0% | 2026-12-11 |
| SNPS | XLK | 2 | —% | 25% | 2026-12-11 |
| PINS | XLC | 2 | —% | 21% | 2026-12-11 |
| SNAP | XLC | 2 | —% | 17% | 2026-12-11 |
| DASH | XLC | 2 | —% | 21% | 2026-12-11 |
| ALNY | IBB | 2 | —% | 8% | 2026-12-11 |
| IONS | IBB | 2 | —% | 3% | 2026-12-11 |
| ARCT | IBB | 2 | —% | 20% | 2026-12-11 |
| NTLA | IBB | 2 | —% | 18% | 2026-12-11 |
| CRSP | XBI | 2 | —% | 26% | 2026-12-11 |
| RXRX | XBI | 2 | —% | 4% | 2026-12-11 |
| ALLO | XBI | 2 | —% | 1% | 2026-12-11 |
| CAT | XLI | 2 | —% | 34% | 2026-12-11 |
| ETN | XLI | 2 | —% | 36% | 2026-12-11 |
| GEV | XLI | 2 | —% | 47% | 2026-12-11 |
| VRT | XLI | 2 | —% | 36% | 2026-12-11 |
| ADM | XLP | 2 | —% | 43% | 2026-12-11 |
| BKR | XLE | 2 | —% | 33% | 2026-12-11 |
| FANG | XLE | 2 | —% | 53% | 2026-12-11 |
| DVN | XLE | 2 | —% | 53% | 2026-12-11 |
| SM | XLE | 2 | —% | 36% | 2026-12-11 |
| C | XLF | 2 | —% | 58% | 2026-12-11 |
| CVS | XLV | 2 | —% | 56% | 2026-12-11 |
| FCX | XLB | 2 | —% | 46% | 2026-12-11 |
| NEM | XLB | 2 | —% | 75% | 2026-12-11 |
| STLD | XLB | 2 | —% | 57% | 2026-12-11 |
| MU | XLK | 2 | —% | 65% | 2026-12-11 |
| AMD | XLK | 2 | —% | 61% | 2026-12-11 |
| CSCO | XLK | 2 | —% | 94% | 2026-12-11 |
| LRCX | XLK | 2 | —% | 37% | 2026-12-11 |
| AMAT | XLK | 2 | —% | 37% | 2026-12-11 |
| INTC | XLK | 2 | —% | 31% | 2026-12-11 |
| KLAC | XLK | 2 | —% | 42% | 2026-12-11 |
| APH | XLK | 2 | —% | 78% | 2026-12-11 |
| FTNT | XLK | 2 | —% | 82% | 2026-12-11 |
| CDNS | XLK | 2 | —% | 44% | 2026-12-11 |
| MCHP | XLK | 2 | —% | 37% | 2026-12-11 |
| ON | XLK | 2 | —% | 34% | 2026-12-11 |
| GLW | XLK | 2 | —% | 35% | 2026-12-11 |
| STX | XLK | 2 | —% | 44% | 2026-12-11 |
| META | XLC | 2 | —% | 66% | 2026-12-11 |
| GOOGL | XLC | 2 | —% | 48% | 2026-12-11 |
| GOOG | XLC | 2 | —% | 47% | 2026-12-11 |
| NWSA | XLC | 2 | —% | 43% | 2026-12-11 |
| RVMD | IBB | 2 | —% | 83% | 2026-12-11 |
| ARWR | XBI | 2 | —% | 47% | 2026-12-11 |
| RCUS | XBI | 2 | —% | 44% | 2026-12-11 |
| AGIO | XBI | 2 | —% | 49% | 2026-12-11 |

---

## 2026-W51

**Run:** 2026-12-19T01:21:27.050Z
**Escaneados:** 363 | **S2:** 1 | **S2D:** 3 | **S1:** 56

### S2 PURA — ATENCIÓN (entrada limpia)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| AGIO | XBI | 2 | —% | -1.196 | 0.038 | 29% | 2026-12-18 |

**Reddit (Xpoz):**
- 🔥 `AGIO` HIGH (25 posts) — "FDA decision calendar, Oct 17 to Nov 30 2026: 18 PDUFA dates…"
- 🔥 `PINS` HIGH (25 posts) — "Defective power supply and denied warranty claim."
- 🔥 `ALNY` HIGH (25 posts) — "Bobby Breakdown 7/29/2026"
- 🔥 `CSCO` HIGH (25 posts) — "day 1 of turning $100 into $10,000 with 0 options experience"

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| PINS | XLC | 2 | —% | -1.387 | 0.011 | 18% | 2026-12-18 |
| ALNY | IBB | 2 | —% | -77.634 | 6.747 | 8% | 2026-12-18 |
| CSCO | XLK | 2 | —% | -4.196 | 3.338 | 100% | 2026-12-18 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| OTTR | XLU | 2 | —% | 0% | 2026-12-18 |
| BA | XLI | 2 | —% | 17% | 2026-12-18 |
| MUR | XLE | 2 | —% | 30% | 2026-12-18 |
| ORCL | XLK | 2 | —% | 11% | 2026-12-18 |
| CRM | XLK | 2 | —% | 3% | 2026-12-18 |
| NOW | XLK | 2 | —% | 3% | 2026-12-18 |
| SNAP | XLC | 2 | —% | 19% | 2026-12-18 |
| DASH | XLC | 2 | —% | 20% | 2026-12-18 |
| ZG | XLC | 2 | —% | 0% | 2026-12-18 |
| IONS | IBB | 2 | —% | 1% | 2026-12-18 |
| ARCT | IBB | 2 | —% | 15% | 2026-12-18 |
| EDIT | IBB | 2 | —% | 26% | 2026-12-18 |
| NTLA | IBB | 2 | —% | 16% | 2026-12-18 |
| FATE | IBB | 2 | —% | 11% | 2026-12-18 |
| CRSP | XBI | 2 | —% | 21% | 2026-12-18 |
| RXRX | XBI | 2 | —% | 10% | 2026-12-18 |
| ACAD | XBI | 2 | —% | 26% | 2026-12-18 |
| ALLO | XBI | 2 | —% | 7% | 2026-12-18 |
| SRPT | XBI | 2 | —% | 2% | 2026-12-18 |
| CAT | XLI | 2 | —% | 40% | 2026-12-18 |
| ETN | XLI | 2 | —% | 43% | 2026-12-18 |
| GEV | XLI | 2 | —% | 62% | 2026-12-18 |
| VRT | XLI | 2 | —% | 42% | 2026-12-18 |
| PM | XLP | 2 | —% | 70% | 2026-12-18 |
| ADM | XLP | 2 | —% | 42% | 2026-12-18 |
| BKR | XLE | 2 | —% | 35% | 2026-12-18 |
| FANG | XLE | 2 | —% | 52% | 2026-12-18 |
| OXY | XLE | 2 | —% | 45% | 2026-12-18 |
| DVN | XLE | 2 | —% | 53% | 2026-12-18 |
| SM | XLE | 2 | —% | 43% | 2026-12-18 |
| OVV | XLE | 2 | —% | 57% | 2026-12-18 |
| PR | XLE | 2 | —% | 58% | 2026-12-18 |
| FCX | XLB | 2 | —% | 46% | 2026-12-18 |
| STLD | XLB | 2 | —% | 60% | 2026-12-18 |
| EXPE | XLY | 2 | —% | 49% | 2026-12-18 |
| NVDA | XLK | 2 | —% | 34% | 2026-12-18 |
| MU | XLK | 2 | —% | 69% | 2026-12-18 |
| AMD | XLK | 2 | —% | 78% | 2026-12-18 |
| LRCX | XLK | 2 | —% | 42% | 2026-12-18 |
| AMAT | XLK | 2 | —% | 40% | 2026-12-18 |
| INTC | XLK | 2 | —% | 35% | 2026-12-18 |
| KLAC | XLK | 2 | —% | 47% | 2026-12-18 |
| ADI | XLK | 2 | —% | 75% | 2026-12-18 |
| CDNS | XLK | 2 | —% | 59% | 2026-12-18 |
| SNPS | XLK | 2 | —% | 44% | 2026-12-18 |
| MCHP | XLK | 2 | —% | 45% | 2026-12-18 |
| ON | XLK | 2 | —% | 43% | 2026-12-18 |
| GLW | XLK | 2 | —% | 40% | 2026-12-18 |
| STX | XLK | 2 | —% | 54% | 2026-12-18 |
| GOOGL | XLC | 2 | —% | 54% | 2026-12-18 |
| GOOG | XLC | 2 | —% | 52% | 2026-12-18 |
| NWSA | XLC | 2 | —% | 39% | 2026-12-18 |
| SBAC | XLRE | 2 | —% | 36% | 2026-12-18 |
| RVMD | IBB | 2 | —% | 81% | 2026-12-18 |
| ARWR | XBI | 2 | —% | 44% | 2026-12-18 |
| RCUS | XBI | 2 | —% | 38% | 2026-12-18 |

---

## 2026-W52

**Run:** 2026-12-26T01:26:04.108Z
**Escaneados:** 363 | **S2:** 0 | **S2D:** 19 | **S1:** 55

### S2 DEGRADADA — POTENCIAL (movimiento adelantado)
| Ticker | Sector | T | HR% | AO | AC | Price% | Señal |
|--------|--------|---|-----|-----|-----|--------|-------|
| CC | XLB | 2 | —% | -4.990 | 0.169 | 5% | 2026-12-25 |
| ORCL | XLK | 2 | —% | -37.994 | 0.171 | 11% | 2026-12-25 |
| SNPS | XLK | 2 | —% | -8.648 | 1.227 | 21% | 2026-12-25 |
| DASH | XLC | 2 | —% | -12.319 | 0.522 | 25% | 2026-12-25 |
| ZG | XLC | 2 | —% | -3.757 | 0.211 | 1% | 2026-12-25 |
| IONS | IBB | 2 | —% | -25.131 | 0.748 | 1% | 2026-12-25 |
| ALLO | XBI | 2 | —% | -0.895 | 0.029 | 6% | 2026-12-25 |
| CAT | XLI | 2 | —% | -228.450 | 8.187 | 42% | 2026-12-25 |
| GEV | XLI | 2 | —% | -179.311 | 8.988 | 62% | 2026-12-25 |
| VRT | XLI | 2 | —% | -76.428 | 2.347 | 40% | 2026-12-25 |
| BKR | XLE | 2 | —% | -10.044 | 0.374 | 40% | 2026-12-25 |
| KLAC | XLK | 2 | —% | -43.275 | 0.893 | 40% | 2026-12-25 |
| MCHP | XLK | 2 | —% | -16.960 | 1.004 | 49% | 2026-12-25 |
| ON | XLK | 2 | —% | -18.912 | 0.992 | 40% | 2026-12-25 |
| GLW | XLK | 2 | —% | -46.864 | 1.406 | 37% | 2026-12-25 |
| STX | XLK | 2 | —% | -222.161 | 13.430 | 53% | 2026-12-25 |
| GOOGL | XLC | 2 | —% | -56.943 | 1.367 | 58% | 2026-12-25 |
| GOOG | XLC | 2 | —% | -57.546 | 1.107 | 57% | 2026-12-25 |
| RCUS | XBI | 2 | —% | -6.738 | 0.137 | 36% | 2026-12-25 |

### NIVEL 1 — OBSERVACIÓN (S1)
| Ticker | Sector | T | HR% | Price% | Señal |
|--------|--------|---|-----|--------|-------|
| OTTR | XLU | 2 | —% | 5% | 2026-12-25 |
| BA | XLI | 2 | —% | 22% | 2026-12-25 |
| AR | XLE | 2 | —% | 24% | 2026-12-25 |
| COF | XLF | 2 | —% | 22% | 2026-12-25 |
| CI | XLV | 2 | —% | 22% | 2026-12-25 |
| EMN | XLB | 2 | —% | 3% | 2026-12-25 |
| CRM | XLK | 2 | —% | 3% | 2026-12-25 |
| NOW | XLK | 2 | —% | 3% | 2026-12-25 |
| ARCT | IBB | 2 | —% | 13% | 2026-12-25 |
| EDIT | IBB | 2 | —% | 21% | 2026-12-25 |
| NTLA | IBB | 2 | —% | 15% | 2026-12-25 |
| FATE | IBB | 2 | —% | 8% | 2026-12-25 |
| CRSP | XBI | 2 | —% | 19% | 2026-12-25 |
| RXRX | XBI | 2 | —% | 6% | 2026-12-25 |
| ACAD | XBI | 2 | —% | 28% | 2026-12-25 |
| SRPT | XBI | 2 | —% | 2% | 2026-12-25 |
| ETN | XLI | 2 | —% | 43% | 2026-12-25 |
| PM | XLP | 2 | —% | 73% | 2026-12-25 |
| ADM | XLP | 2 | —% | 43% | 2026-12-25 |
| FANG | XLE | 2 | —% | 58% | 2026-12-25 |
| HAL | XLE | 2 | —% | 52% | 2026-12-25 |
| OXY | XLE | 2 | —% | 54% | 2026-12-25 |
| SLB | XLE | 2 | —% | 59% | 2026-12-25 |
| XOM | XLE | 2 | —% | 68% | 2026-12-25 |
| DVN | XLE | 2 | —% | 64% | 2026-12-25 |
| SM | XLE | 2 | —% | 47% | 2026-12-25 |
| OVV | XLE | 2 | —% | 64% | 2026-12-25 |
| MUR | XLE | 2 | —% | 36% | 2026-12-25 |
| PR | XLE | 2 | —% | 65% | 2026-12-25 |
| BAC | XLF | 2 | —% | 43% | 2026-12-25 |
| MS | XLF | 2 | —% | 56% | 2026-12-25 |
| C | XLF | 2 | —% | 64% | 2026-12-25 |
| UNH | XLV | 2 | —% | 31% | 2026-12-25 |
| CVS | XLV | 2 | —% | 56% | 2026-12-25 |
| ELV | XLV | 2 | —% | 68% | 2026-12-25 |
| DXCM | XLV | 2 | —% | 71% | 2026-12-25 |
| DVA | XLV | 2 | —% | 45% | 2026-12-25 |
| FCX | XLB | 2 | —% | 46% | 2026-12-25 |
| NEM | XLB | 2 | —% | 76% | 2026-12-25 |
| STLD | XLB | 2 | —% | 65% | 2026-12-25 |
| ROST | XLY | 2 | —% | 53% | 2026-12-25 |
| EXPE | XLY | 2 | —% | 49% | 2026-12-25 |
| NVDA | XLK | 2 | —% | 34% | 2026-12-25 |
| MU | XLK | 2 | —% | 65% | 2026-12-25 |
| AMD | XLK | 2 | —% | 72% | 2026-12-25 |
| LRCX | XLK | 2 | —% | 36% | 2026-12-25 |
| AMAT | XLK | 2 | —% | 34% | 2026-12-25 |
| INTC | XLK | 2 | —% | 33% | 2026-12-25 |
| ADI | XLK | 2 | —% | 72% | 2026-12-25 |
| APH | XLK | 2 | —% | 85% | 2026-12-25 |
| QCOM | XLK | 2 | —% | 31% | 2026-12-25 |
| CDNS | XLK | 2 | —% | 30% | 2026-12-25 |
| NWSA | XLC | 2 | —% | 52% | 2026-12-25 |
| RVMD | IBB | 2 | —% | 86% | 2026-12-25 |
| ARWR | XBI | 2 | —% | 44% | 2026-12-25 |

---

