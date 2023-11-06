# Data Transformation

------------------------------------------------------------------------

**Cilj**

-   Transformirati podatke dobivene mjerenjem u Z, T i L- vrijednosti.

-   Kondenzirati transformiranje podatke aritmetičkom sredinom.

-   Grafički prikazati profile entiteta u transformiranim podacima.

**Uvjeti**

-   Podaci su dobiveni na intervalnoj ili omjernoj mjernoj ljestvici.

------------------------------------------------------------------------

Nakon učitavanja datoteke podataka odabirom opcije **Data Transformation** glavnog izbornika za odabrane normalno skalirane (**Normally Scaled**) ili obrnuto skalirane varijable (**Inversely Scaled**) prikazuju se tablice s podacima transformiranih u:

Z -- vrijednosti (kartica **Z -- value**)

$$z = \frac{(x_i-\bar{x})}{s}$$

gdje je

-   $z_i$ standardizirani rezultat entiteta *i*

-   $x_i$ originalna vrijednost ispitanika *i*

-   $\bar{x}$ aritmetička sredina

-   s standardna devijacija.

T -- vrijednosti (kartica **T -- value**)

$$T_i = 50 + 10 \cdot z_i$$

gdje je

-   $T_i$ transformirani rezultat entiteta *i* na skali čija je aritmetička sredina 50, a standardna devijacija 10

-   $z_i$ standardizirani rezultat entiteta *i*

L -- vrijednosti (kartica **L -- value**)

$$L_i = 3 + 0,83 \cdot z_i$$

gdje je

-   $L_i$ transformirani rezultat entiteta *i* na skali čija je aritmetička sredina 3, a standardna devijacija 0,83 (skala školskih ocjena)

-   $z_i$ standardizirani rezultat entiteta *i*.

Kondenzirani rezultati svakog ispitanika u odabranim varijablama izračunati su aritmetičkom sredinom (**MEAN_Z**, **MEAN_T**, **MEAN_L**).

Pored toga, za određenog entiteta (**Select Entity**) prikazuju se grafikoni profila (kartice **Z-profile**, **T-profile** i **L-profile**) u odabranim varijablama.
