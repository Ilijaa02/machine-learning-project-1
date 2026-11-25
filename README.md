# Predviđanje prosečne mesečne neto plate u gradu na osnovu cena proizvoda i usluga

Projekat 1 iz predmeta Mašinsko učenje. Problem regresije: na osnovu prosečnih cena 53 proizvoda i usluge (restorani, namirnice, prevoz, komunalije, sport, vrtić i škola, odeća, stanovanje) i kamatne stope za stambeni kredit procenjuje se prosečna mesečna neto plata u gradu (USD).

## Skup podataka

- **Global Cost of Living** (Kaggle): https://www.kaggle.com/datasets/mvieira101/global-cost-of-living
- Izvor podataka: [Numbeo](https://www.numbeo.com/cost-of-living/)
- Fajl: `data/cost-of-living.csv` – 4874 grada, 58 kolona (`city`, `country`, `x1`–`x55`, `data_quality`)
- Ciljna promenljiva: `x54` – prosečna mesečna neto plata posle poreza (USD)

## Struktura repozitorijuma

```
├── Projekat1.ipynb      glavna sveska
├── data/
│   └── cost-of-living.csv
├── requirements.txt
└── README.md
```

## Pokretanje

Potreban je Python 3.10.

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # Linux / macOS
pip install -r requirements.txt
jupyter notebook Projekat1.ipynb
```

Sveska se pokreće redom (*Kernel → Restart & Run All*). Seme slučajnosti je fiksno (`RANDOM_STATE = 42`), pa ponovno pokretanje daje iste rezultate.
