# Analiza regulilor de asociere în date FAO/WHO GIFT folosind FP-Growth

Acest repository conține un notebook Python (Google Colab) utilizat pentru descoperirea regulilor de asociere în date privind consumul alimentar individual, folosind algoritmul FP-Growth.

Analiza este realizată pe seturi de date furnizate de platforma FAO/WHO Global Individual Food Consumption Data Tool (GIFT) și are ca scop identificarea tiparelor de consum alimentar la nivel zilnic.

## Conținut
- `tema3.ipynb` – notebook Jupyter/Google Colab care include:
  - citirea și curățarea setului de date
  - construirea tranzacțiilor (participant × zi de consum)
  - extragerea itemseturilor frecvente cu FP-Growth
  - generarea și filtrarea regulilor de asociere
  - afișarea rezultatelor sub formă de tabele

## Metodologie
- O tranzacție reprezintă totalitatea alimentelor consumate de un participant într-o zi.
- Itemseturile frecvente sunt identificate folosind algoritmul FP-Growth.
- Regulile de asociere sunt generate pe baza indicatorilor support, confidence și lift.
- Regulile sunt filtrate pentru a obține rezultate ușor de interpretat (antecedent de dimensiune redusă, lift > 1).

## Parametri utilizați
Valorile parametrilor sunt ajustate în funcție de dimensiunea setului de date:
- `min_support`: 0.03 – 0.10
- `min_confidence`: 0.6 – 0.7
- `max_len` (dimensiune maximă itemset): 2

## Seturi de date
Seturile de date utilizate provin din platforma FAO/WHO GIFT și nu sunt incluse în repository.

Acces:
https://www.fao.org/gift-individual-food-consumption/en

## Rulare
Notebook-ul este conceput pentru a fi rulat în Google Colab și utilizează biblioteci standard Python:
- pandas
- numpy
- mlxtend
