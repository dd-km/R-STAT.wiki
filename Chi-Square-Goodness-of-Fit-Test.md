**Cilj**

-   Jednodimenzionalno grupiranje kvalitativnih varijabli.

-   Utvrditi je li razlika između opaženih i očekivanih frekvencija dobivenih uniformnom raspodjelom statistički značajna.

**Uvjeti**

-   Podaci su dobiveni na nominalnoj ili ordinalnoj mjernoj ljestvici s dva ili više modaliteta.

-   Podaci su dobiveni na slučajno odabranim i relativno velikim uzorcima entiteta (n\>30).

------------------------------------------------------------------------

Odabirom opcije **Grouping Categorical Data** glavnog izbornika te opcije **Chi-square Goodness of Fit** za odabranu varijablu (**Select Variable**) prikazuje se kartica **Frequency Tables** s rezultatima jednodimenzionalnog grupiranja te rezultati $\chi^2$ - testa (hi kvadrat) za utvrđivanje statističke značajnosti razlika između opaženih i očekivanih frekvencija dobivenih uniformnom raspodjelom.

U kartici **Frequency Tables** nalazi se tablica koja za svaki modalitet kvalitativne varijable prikazuje:

**Observed Frequency** -- opažene frekvencije

**Observed Percent** -- relativne postotne opažene frekvencije

$$fo_g =  \frac{fo_g} {n} \cdot 100$$

gdje je

-   $fo_g$ relativna frekvencija modalitet $g$ ($g = 1,…,k$) izražena u %

-   $fo_g$ opažena frekvencija modaliteta $g$

-   $n$ ukupan broj entiteta

-   $k$ broj modalitet.

**Expected Frequency** -- očekivane frekvencije prema uniformnoj raspodjeli

$$fe_g = \frac{n}{k}$$

gdje je

-   $fe_g$ očekivana frekvencija modaliteta $g$

-   $n$ ukupan broj entiteta

-   $k$ broj modaliteta.

**Expected Percent** -- relativne očekivane frekvencije prema uniformnoj raspodjeli izražene u postotku

$$fe_g = \frac{fe_g}{n} \cdot 100$$

gdje je

-   $fe_g$ očekivana frekvencija modaliteta $g$ ($g = 1,…,k$) izražena u postotku

-   $n$ ukupan broj entiteta

-   $k$ broj modaliteta.

te rezultati $\chi^2$ -- testa sukladnosti (eng. Chi-square Goodness of Fit):

**Chi-squere --** $\chi^2$ (hi kvadrat) vrijednost

$$\chi^2 = \frac {\sum(f_0 - f_e)^2} {f_o}$$

gdje je

-   $\chi^2$ hi kvadrat vrijednost

-   $fo$ opažene frekvencije

-   $fe$ očekivane frekvencije.

$df$ -- broj stupnjeva slobode ($df = k - 1$, gdje je $k$ -- broj kategorija, odnosno oblika mjerenog obilježja).

$p$ -- pogreška s kojom tvrdimo da je razlika između opaženih i očekivanih frekvencija statistički značajna.

U karticama **Bar Chart** i **Pie Chart** nalaze se grafikoni koji mogu biti vertikalne i horizontalne orijentacije.

**Bar Chart** je grafikon stupaca u kojem se na osi $x$ nalaze se oblici obilježja (modaliteti), a na osi $y$ frekvencije (**vertical**) ili obrnuto (**horizontal**).

**Pie Chart** je strukturni krug koji prikazuje udjele svakog modaliteta u ukupnoj frekvenciji.
