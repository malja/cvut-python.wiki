# Úkoly z hodiny
Řešení úloh je k nahlédnutí ve složce [cviceni05](https://github.com/malja/cvut-python/tree/master/cviceni05)

## Úkol 1 - Násobení polynomů

Napište funkci `polyMulti`, která násobí dva polynomy (polynomy mohou mít různé stupně)
Příklad volání: `polyMulti( [1, 1], [-2, 1] )` vrátí `[-2, -1, 1]` neboť `(x+1)(x−2)=x^2−x−2`

## Úkol 2 - Inverzní permutace

Pokud pole o délce `N`, obsahuje všechna čísla od `0..N-1` právě jednou, pak toto pole kóduje permutaci tak, že první prvek se zobrazí na místo, kde se v poli nachází 0, druhý prvek na místo, kde se v poli nachází 1,…

Pole `[0, 1, 2, 3]`, kóduje identickou tzv. **jednotkovou** permutaci o čtyřech prvcích, pole `[3, 2, 1, 0]` kóduje otočení prvků v poli.

Napište program, který načtěte z jednoho řádku standardního vstupu vektor reprezentující permutaci a najde a vytiskne inverzní permutaci, tj. permutaci, která převede zadanou permutaci na jednotkovou.

Inverzní permutace k permutaci `[2, 0, 1]`, je permutace `[1, 2, 0]`, neboť první permutace zobrazí `0→2` a druhá permutace `2→0`, obdobně `1→0`, druhá permutace `0→1`; první `2→1` a druhá `1→2`.

## Úkol 3 - Výpis matice

Napište funkci `printMatrix`, která vypíše matici zadanou 2D polem. Prvky budou odděleny mezerou a každý řádek bude vypsán na nový řádek. Kromě prvků matice nebude vypsán žádný jiný znak.

## Úkol 4 - Násobení vektoru a matice

Napište funkci `multiVecMat(v,m)`, která vypočte součin vektoru `v` a matice `m`. Pokud nesouhlasí rozměry matice a vektoru, pak funkce vrací `None`.

Otestujte Váš program na těchto datech:

    m=[[0,0,1],[0,1,0],[1,0,0]]
    v=[2, 4, 6]

## Úkol 5 - Prohození řádků matice

Napište program, který načte matici a následně permutaci, která definuje prohození řádků zadané matice. Na výstup program vytiskne matici s řádky prohozenými podle zadané permutace.

# Domácí příprava

Implementujte následující úlohy:

* Najděte v matici (2D poli) všechny záporné hodnoty, vraťte seznam jejich indexů
* Implementujte násobení dvou matic

# Domácí úlohy

## Lehká varianta

Napište program `saddle.py`, který načte soubor `matrix.txt` ve stejném adresáři jako je Váš skript a zjistí, zda se v této matici vyskytuje sedlový bod (oba typy, tj. min-max i max-min). Soubor `matrix.txt` obsahuje matici reálných (float) hodnot `m x n`.

Sedlový bod můžete najít v podstatě dvěma způsoby: buď pro každý prvek matice otestujete, zda není sedlovým bodem (pomalé pro matici 1000×1000 provedete 1.000.000.000 porovnání) nebo si vytvoříte pole minim pro řádky a pak pro maximum ve sloupci zjistíte, zda se stejná hodnota vyskytuje jako minimum v nějakém řádku a pokud ano, pak průsečík tohoto sloupce a řádku je sedlový bod.
Program vytiskne na standardní výstup všechny sedlové body, pro každý sedlový bod na jeden řádek jeho pozici v matici - číslo řádku matice a číslo sloupce matice (počítáno od 0 - první řádek či sloupec), oddělené jednou mezerou.

**Vstup:**

    1  1  2  5  6  1
    5  6  8  5  6  7
    10 12 10 12 11 11
    8 10  5  6  8  9
    6  5 10 12 15 19

**Výstup:** (pořadí řádků nerozhoduje)

    2 0
    2 2
    0 4

## Těžká varianta

Napište program `tttwinner.py`, který načte soubor zadaný na příkazové řádce (`argv[1]`) a zkontroluje, kdo vyhrál partii piškvorek.

Soubor (viz. příklad `ticktacktoe.txt`) obsahuje dvourozměrné pole, ve kterém jsou hodnoty 0 - nepoužité pole, 1 - křížek, 2 - kolečko. Program vyhodnotí, zda pole obsahuje v řadě či úhlopříčce alespoň pět stejných hodnot různých od 0.

* Pokud v poli není alespoň pět sousedních hodnot 1 ani 2, program vytiskne 0
* Pokud je v poli alespoň pět sousedních 1 ale není alespoň pět sousedních 2, pak vytiskne 1
* Pokud je v poli alespoň pět sousedních 2 ale není alespoň pět sousedních 1, pak vytiskne 2
* Pokud je v poli alespoň pět sousedních 1 i 2, nebo pole obsahuje i jiné hodnoty než 0,1,2, pak vytiskne ERROR