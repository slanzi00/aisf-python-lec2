# AISF Corso Python — Lezione 2

Notebook per la lezione del 5 Maggio 2026: calcolo di π con il metodo Monte Carlo.  
Argomenti: NumPy, Matplotlib, SciPy (`curve_fit`, `stats.norm`).

| File | Descrizione |
|---|---|
| `montecarlo_pi.ipynb` | Notebook con gli esercizi (da completare) |
| `montecarlo_pi_sol.ipynb` | Notebook con le soluzioni |

---

## Requisiti

Python 3.10+

---

## Setup

### Con `uv` (consigliato — più veloce)

```bash
# Installa uv se non ce l'hai
curl -LsSf https://astral.sh/uv/install.sh | sh

# Crea il venv e installa le dipendenze
uv venv
uv pip install -r requirements.txt

# Avvia JupyterLab
uv run jupyter lab
```

### Con `pip` + `venv` (standard)

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows
.venv\Scripts\activate

pip install -r requirements.txt
jupyter lab
```

---

## Dipendenze

```
jupyterlab
numpy
matplotlib
scipy
```
