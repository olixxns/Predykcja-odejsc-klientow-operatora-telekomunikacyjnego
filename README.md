# Predykcja odejść klientów operatora telekomunikacyjnego (Telco Customer Churn)

Projekt do pracy dyplomowej — analiza i predykcja odejść klientów na podstawie zbioru *Telco Customer Churn* (7043 wiersze, 21 kolumn; dane pokazowe IBM).

## Zakres dotychczasowych prac
- Czyszczenie `TotalCharges` i podział `train_test_split` (`stratify=y`) przed transformacjami (bez wycieku danych).
- Potok `Pipeline` + `ColumnTransformer` (imputacja, skalowanie, One-Hot Encoding).
- Porównanie Regresji Logistycznej i `GradientBoostingClassifier` (`ROC-AUC`, `Precision`, `Recall`) oraz 5-krotna walidacja krzyżowa (`StratifiedKFold`).
- Analiza progu decyzyjnego pod zysk netto (ROI), ważność cech, krzywe ROC oraz macierz pomyłek.

## Struktura
- `notebooks/modeling_churn.ipynb` — notebook z potokiem, modelami i ewaluacją.
