# Predviđanje prodajne cene kuće u okrugu King County na osnovu karakteristika kuće i lokacije

Projekat 1 iz predmeta Mašinsko učenje. Problem regresije: na osnovu karakteristika kuće (stambena površina, površina placa, broj soba i kupatila, ocena kvaliteta gradnje, stanje, pogled, godina izgradnje i renoviranja) i njene lokacije (poštanski broj, geografske koordinate) procenjuje se prodajna cena kuće (USD) u okrugu King County (Sijetl i okolina).

## Skup podataka

- **Seattle House Sales Prices** (Kaggle): https://www.kaggle.com/datasets/sameersmahajan/seattle-house-sales-prices
- Izvor podataka: javne evidencije okruga King County (prodaje nekretnina i podaci procenitelja okruga)
- Fajl: `data/house_sales.csv` – 21613 prodaja kuća (maj 2014 – maj 2015), 21 kolona (`id`, `date`, `price` i 18 karakteristika kuće i lokacije)
- Ciljna promenljiva: `price` – prodajna cena kuće (USD)

## Struktura repozitorijuma

```
├── Projekat1.ipynb      glavna sveska
├── data/
│   └── house_sales.csv
├── requirements.txt
└── README.md
```

## Pokretanje

Potreban je Python 3.10 ili noviji (sveska je testirana na Python 3.13.0).

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # Linux / macOS
pip install -r requirements.txt
jupyter notebook Projekat1.ipynb
```

Sveska se pokreće redom (*Kernel → Restart & Run All*). Seme slučajnosti je fiksno (`RANDOM_STATE = 42`), a test skup se izdvaja po datumu prodaje, pa ponovno pokretanje daje iste rezultate (osim izmerenih vremena obučavanja).

Izvršavanje cele sveske traje oko 5 i po sati na laptopu sa 16 GB RAM-a. Najduže traju podešavanje hiperparametara, ocena stacking ansambla na 25 validacionih podela i permutaciona važnost atributa. Broj paralelnih procesa određuje konstanta `N_JOBS = 4` u odeljku o glavnoj metrici: svaki proces drži svoju kopiju podataka i modela, pa na računaru sa manje memorije treba smanjiti `N_JOBS`, a sa više memorije i procesorskih jezgara može se povećati.
