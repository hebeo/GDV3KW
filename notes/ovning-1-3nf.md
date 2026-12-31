# Övning 1: Normalisering till 3NF

## Rådata (OrderImport)

| OrderID | OrderDatum | KundID | KundNamn | KundStad | Säljare | ArtikelNr | ArtikelNamn | Kategori | Antal | PrisPerStyck |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 101 | 2027-01-10 | K1 | Anna Berg | Uppsala | Erik | A10 | SQL-bok | Litteratur | 1 | 450 |
| 101 | 2027-01-10 | K1 | Anna Berg | Uppsala | Erik | A20 |  Musmatta | Tillbehör | 2 | 99 |
| 102 | 2027-01-12 | K2 | Per Holm | Borlänge | Sara | A10 | SQL-bok | Litteratur | 3 | 450 |
| 103 | 2027-01-12 | K1 | Anna Berg | Uppsala | Erik | A30 | Tangentbord | Tillbehör | 1 | 799 |

## 2NF-tabeller
## OrderID
| OrderID | OrderDatum | KundID | KundNamn | KundStad | Säljare |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 101 | 2027-01-10 | K1 | Anna Berg | Uppsala | Erik |
| 102 | 2027-01-12 | K2 | Per Holm | Borlänge | Sara |
| 103 | 2027-01-12 | K1 | Anna Berg | Uppsala | Erik |

## ArtikelNr
| ArtikelNr | ArtikelNamn | Kategori | Antal | PrisPerStyck |
| :--- | :--- | :--- | :--- | :--- |
| A10 | SQL-bok | Litteratur | 450 |
| A20 |  Musmatta | Tillbehör | 99 |
| A10 | SQL-bok | Litteratur | 450 |
| A30 | Tangentbord | Tillbehör | 799 |

## Både OrderID och ArtikelNr
| OrderID | ArtikelNr | Antal |
| :--- | :--- | :--- |
| 101 | A10 | 1 |
| 101 | A20 | 2 |
| 102 | A10 | 3 |
| 103 | A30 | 1 | 




## Mitt förslag till 3NF-tabeller

| Tabell | Primärnyckel (PK) | Främmande nycklar (FK) | Kolumner |
| :--- | :--- | :--- | :--- |
| ... | ... | ... | ... |

## Order (PK: OrderID | FK: KundID -> Kund)
| OrderID | OrderDatum | KundID | Säljare |
| :--- | :--- | :--- | :--- |
| 101 | 2027-01-10 | K1 | Erik |
| 102 | 2027-01-12 | K2 |Sara |
| 103 | 2027-01-12 | K1 |Erik |

## Kund (PK: KundID)
| KundID | KundNamn | KundStad |
| :--- | :--- | :--- |
| K1 | Anna Berg | Uppsala |
| K2 | Per Holm | Borlänge |

## Artikel (PK: ArtikelNr)
| ArtikelNr | ArtikelNamn | Kategori | PrisPerStyck |
| :--- | :--- | :--- | :--- | 
| A10 | SQL-bok | Litteratur | 450 |
| A20 |  Musmatta | Tillbehör | 99 |
| A30 | Tangentbord | Tillbehör | 799 |

## OrderRad (PK: OrderID, ArtikelNr | FK: OrderID -> Order, ArtikelNr -> Artikel)
| OrderID | ArtikelNr | Antal |
| :--- | :--- | :--- |
| 101 | A10 | 1 |
| 101 | A20 | 2 |
| 102 | A10 | 3 |
| 103 | A30 | 1 | 