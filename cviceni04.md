# Úkoly z hodiny

Řešení úloh je k nahlédnutí ve složce [cviceni04](https://github.com/malja/cvut-python/tree/master/cviceni04).

## Úkol 1 - Opakování funkce a for cykly

Napište program, který porovná dvě funkce `a(x,y,z)` a `b(x,y,z)` se třemi logickými proměnnými a zjistí, zda výrazy jsou ekvivalentní, případně vypíše, pro jaké kombinace vstupů se výstupy liší.

Porovnejte následující funkce:

    def a(x,y,z):
        return (x and y) or (not y and z)
 
    def b(x,y,z):
        return x or z

## Úkol 2 - Najdi a změň

Napište funkci `my_find(a,b)`, která v řetezci **a** hledá řetězec **b** (nepoužívejte vestavěnou funkci `find`). Pokud řetězec najde, vrátí index jeho prvního výskytu zleva. Pokud řetězec nenajde, vrátí -1.

Napište funkci `my_replace(a,b,c)`, která v řetězci a nahradí všechny výskyty řetězce **b** řetězcem **c**.
Ve funkcích používejte pouze funkce `len(s) - délka řetězce`, `s[i]` znak na pozici `i`, `s[i:j]` podřetezec od **i** do **j**, resp `s[:j]`, `s[i:]`, podřetězec od počátku do **j**, resp. od **i** do konce.

## Úkol 3 - Záměna slova

Napište program, který čte standardní vstup a v načteném řetězci zamění slovo _Ahoj_ za slovo _Cau_.

Můžete využít vestavěné funkce `find`, `replace`, nebo Vaše funkce z předchozí úlohy.

Pokud se ve vstupním řetězci objeví slovo **Konec** program skončí, ale i v tomto řádku nejdříve zamění **Ahoj** za **Cau**

## Úkol 4 - Funkce nalezení maxima

Napište funkci, která vrací největší hodnotu v poli a zároveň vrací index tohoto prvku. Pro pole nulové délky vrací index -1.

**Pozor**: je třeba předpokládat, že v poli mohou být jakékoliv hodnoty (kladné, nuly, záporné)!

## Úkol 5 - Výpočet směrodatné odchylky

Pro výpočet směrodatné odchylky, potřebujete znát střední hodnotu, kterou spočtete jako aritmetický průměr hodnot v poli. Napište funkci `getMean`, která vypočte střední hodnotu zadaného pole.

Napište funkci `getDeviation`, která vypočte směrodatnou odchylku, ve funkci použijte volání funkce `getMean`.

Směrodatná odchylka je: σ^2 = 1/n * sum(i=1)^n (x_i − E(x) ), kde E(x) je střední hodnota vypočtená funkcí `getMean`.

## Úkol 6 - Hezký výpis polynomu

Napište funkci printPoly,která vypíše polynom, přičemž mocniny bude tisknout znakem '^'.

Pokud je nějaký koeficient nulový, příslušný člen se nevypíše

Příklad: `printPoly( [ 1, 1, 0, -2] )` vytiskne `1 + x - 2*x^3`

## Úkol 7 - Výpočet hodnoty polynomu

Napište funkci `polyValue`, která pro zadaný polynom a hodnotu **x** vypočte jeho hodnotu v zadaném bodě **x**

Tedy `polyValue([1,0,2], 4)` má hodnotu `33`, protože `1+2*x^2=1+2*16=33`

# Domácí příprava

Implementujte následující úlohy:

* `swap(a,b)`, která navzájem vymění tyto dva prvky
* Napište funkci, která vypisuje 1,-1,1,-1 …
* Napište funkci, která vypisuje výsledek operace `(−1)^k` pro `k=0,…,100`. Zamyslete se nad rychlostem výpočtu, navrhněte alternativní postupy
* Napište funkci `min(a,b)`, která vrací minimum ze těchto dvou prvků
* Napište funkci `max(a,b)`
* Napište funkci `area(radius)`, která vypočítá obsah kruhu o zadaném poloměru
* Napište funkci `d2r(angle)`, která převede stupně na radiány “degrees to radians = d2r”
* Napište funkci `r2d(angle)`, která převede radiány na stupně
* Napište funkci `normalize(angle)`, která převede zadaný úhel (v radiánech) do intervalu `<0,2π)`
* Napište funkci pro výpis pole:
  * s využitím cyklu for
  * s využitím cyklu while

# Domácí práce

## Lehká varianta

Napište program **inarray.py**, který načte soubor [array.txt](https://github.com/malja/cvut-python/blob/master/cviceni04/data/array.txt) v aktuálním adresáři.

Soubor array.txt obsahuje uspořádané pole čísel (a může být i velmi veliké), proto pro vyhledávání v poli využijte algoritmus půlení intervalu, obdobně jako při hledání třetí odmocniny a logaritmu. Čísla jsou seřazena vzestupně a pokud porovnáte vstup s prostředním prvkem pole, zjistíte, zda se hledané číslo nachází v první půli, nebo v druhé půlce pole. Dále postupujete pro čtvrtinu pole, osminu pole, až Vám zbyde pozice, kde by hledané číslo mělo být.

Dále program čte ze standardního vstupu čísla a pro každé načtené číslo odpoví **Yes** nebo **No** podle toho zda **array.txt** dané číslo obsahuje nebo ne a na stejnou řádku vytiskne počet porovnání, které potřeboval ke zjištění odpovědi.

* Pokud na standardním vstupu je řetězec **End**, program skončí a nic netiskne.
* Pokud na standardním vstupu není číslo ani řetězec **End**, tak vytiskne **No 0** (neporovnával čísla v poli).

## Těžší varianta

Napište program **algebrogram.py**, který řeší jednořádkový algebrogram.

Algebrogram používá pouze sčítání a pouze na levé straně rovnice.

Úkolem je najít takovou záměnu písmen za cifry tak, aby žádná dvě písmena neměla stejnou hodnotu a žádné číslo nezačínalo 
0.

Algebrogram bude zadán na jednom řádku standardního vstupu, např: `send+more=money` a výstupem Vašeho programu bude řešení tohoto algebrogramu ve formátu dosazených cifer: `9567+1085=10652`

Algebrogram bude zadan bez mezer (tedy 'a+b=c', nikoliv 'a + b = c').

Sčítance se vyskytují pouze na levé straně rovnice a jejich počet není omezen. Pokud má algebrogram více řešení, vytiskněte všechny (netiskněte ale vícekrát stejné řešení).

**POZOR**: Program je výpočetně náročnější, otestujte si nejdříve Váš program na počítači a pouze důkladně otestovaný program nahrávejte do odevzdávacího systému