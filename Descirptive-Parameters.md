**Cilj**

-   Opis kvantitativnih varijabli s pomoću deskriptivnih pokazatelja (mjere centralne tendencije, mjere disperzije i mjere oblika distribucije.

**Uvjeti**

-   Podaci su dobiveni na intervalnoj ili omjernoj mjernoj ljestvici

------------------------------------------------------------------------

Odabirom opcije **Basics Statistics** glavnog izbornika te opcije **Descriptive** **Parameters** za odabrane varijable (**Select Variables**) prikazuje se tablica deskriptivnih pokazatelja:

**MEAN** -- aritmetička sredina izračunava se omjer zbroja svih vrijednosti neke varijable i ukupnog broja entiteta

$$\bar{x} = \frac{ \sum_{i=1}^n x_i}{n}$$

gdje je $i = 1,…,n$, a $n$ predstavlja broj entiteta.

**MEDIAN** -- vrijednost koja se nalazi na sredini uređenog niza podataka (uzlazno ili silazno sortiranog), odnosno vrijednost koja uređeni niz podataka dijeli na dva jednakobrojna dijela. Ako je broj podataka neparan, onda medijan predstavlja vrijednost središnjeg člana tj. entiteta (xr)

$$μ_ e = x_r$$

gdje je $r = \frac{(n+1)}{2}$

Ako je broj podataka paran, onda je medijan jednak aritmetičkoj sredini vrijednosti dvaju središnjih članova uređenog niza.

$$μ_e = \frac{x_{r1} + x_{r2}} {2}$$

gdje je $r_1 = \frac{n} {2}$ , a $r_2 = \frac{n} {2}+1$

**RANGE** -- totalni raspon ($R_{tot}$) je najjednostavnija mjera varijabilnosti, a utvrđuje se kao razlika između maksimalne ($x_{max}$) i minimalne ($x_{min}$) vrijednosti.

$$R_{tot} = x_{max} - x_{min}$$

**SD** -- standardna devijacija korijen iz prosječnog kvadratnog odstupanja rezultata entiteta od aritmetičke sredine.

$$s = \sqrt{\frac{\sum_{i=1}^n(x_i-\bar{x})^2}{n-1}}$$

**CV** -- koeficijent varijabilnosti izračuna se omjer standardne devijacije ($s$) i aritmetičke sredine ($\bar{x}$) pomnožen sa 100.

$$V = \frac{s} {\bar{x}} \cdot 100$$

**MIN** -- minimalna vrijednost

**MAX** -- maksimalna vrijednost

**SKEW** -- skewness koeficijent asimetrije (tip 1) izračunava se kao omjer trećeg momenta oko sredine ($m_3$) i standardne devijacije podignute na treću potenciju ($s^3$)

$$a_3 = \frac{m_3} {s^3}$$

gdje je $a_3 = \sqrt{\frac{\sum_{i=1}^n(x_i-\bar{x})^3}{n}}$ treći moment oko sredine.

Mnogi statistički programi izračunavaju korigirani koeficijent asimetrije (tip 2) s obzirom na veličinu uzorka (koeficijent korekcije se približava 1 kako raste veličina uzorka) formulom

$$a_3 = \frac{m_3} {s^3} \cdot \frac{\sqrt{n\cdot(n-1)}} {(n-2)}$$

Ako je $a_3$ biti veći od nule distribucija je pozitivno asimetričnu distribuciju, a ako je $a_3$ manji od nule, onda se radi o negativnoj asimetriji distribucije.

**KURT** -- kurtosis stupanj spljoštenosti ili izduženosti distribucije (tip 1) izračunava se preko četvrtog momenta oko sredine ($m_4$) i standardne devijacije podignute na četvrtu potenciju ($s_4$).

$$a_4 = \frac{m_4}{s^4} - 3$$

gdje je $a_4 = \sqrt{\frac{\sum_{i=1}^n(x_i-\bar{x})^4}{n}}$ četvrti moment oko sredine.

Korigirani koeficijent $a_4$ (tip 2) računa se formulom

$$a_4 = \{ \frac{n-1} {(n-2) \cdot (n-3)} \cdot [(n+1) \cdot a_4 + 6] \} -3$$

Ako je koeficijent spljoštenosti:

-   $a_4$ = 0 - distribucija je mezokurtična - normalna

-   $a_4$ \> 0 - distribucija je leptokurtična - izdužena

-   $a_4$ \< 0 - distribucija je platikurtična - spljoštena.

Odabirom kartice **Box and Whiskers plot** prikazuju se odgovarajući grafikoni za odabranu varijablu **Select Variable**.

Kutijasti dijagram (engl. *Box-whisker plot*) prikazuje odnose pet statističkih pokazatelja temeljem kojeg je moguće uočiti stupanj disperzije i asimetrije distribucije te *outliere* (vrijednosti koje ekstremno odstupaju od ostalih).

Kutijasti dijagram sastoji od pravokutnika čije stranice prikazuje vrijednosti prvog ($Q_1$) i trećeg kvartila ($Q_3$) unutar kojih se nalazi 50% svih rezultata. Crta unutar pravokutnika označava median ($M_e$), dok se donja ($W_1$) i gornja ($W_2$) granica (engl. *whisker*) najčešće odredi na sljedeći način:

$W_1 = Min$ ako je $Min > Q_1 - 1,5 \cdot IQR$, inače je $W_1 = Q_1 - 1,5 \cdot IQR$

$W_2 = Max$ ako je $Max < Q_3 + 1,5 \cdot IQR$, inače je $W_2 = Q_3 + 1,5 \cdot IQR$