**Cilj**

-   Dvodimenzionalno grupirati kvalitativne varijable.

-   Utvrditi postoji li veza između dvije kvalitativne varijable.

**Uvjeti**

-   Podaci su dobiveni na nominalnoj ili ordinalnoj mjernoj ljestvici s dva ili više modaliteta.

-   Podaci su dobiveni na slučajno odabranim i relativno velikim uzorcima entiteta (n\>30).

------------------------------------------------------------------------

Odabirom opcije **Grouping Categorical Data** glavnog izbornika te opcije **Chi-Square Test of Independence** za odabrane varijable (**Select Variable 1** i **Select Variable 2**) prikazuju se tablice u kartici **Contingency Tables** s rezultatima dvodimenzionalnog grupiranja za odabrane varijable te rezultati $\chi^2$ - testa za utvrđivanje veze između njih.

$\chi^2$- test neovisnosti (engl. **Chi-Square Test of Independence)** isto kao i $\chi^2$ - test sukladnosti (**Chi-square Goodness of Fit Test**) utvrđuje razlikuju li se statistički značajno opažene (**Observed Frequency**) i očekivane frekvencije (**Expected Frequency**) koje se kod $\chi^2$ - test neovisnosti računaju prema formuli

$$fe = \frac {\sum retka  \cdot \sum stupca}{n}$$

gdje je

-   $fe$ očekivana frekvencija polja u kontigencijskoj tablici

-   $\sum retka$ predstavlja zbroj svih frekvencija u redu

-   $\sum stupca$ predstavlja zbroj svih frekvencija u stupcu

-   $n$ ukupan broj entiteta.

Chi-squere -- $\chi^2$ (hi kvadrat) vrijednost testa neovisnosti računa se prema formuli

$$\chi^2 = \sum_{i=1}^r  \sum_{j=1}^c \frac{(fo_{ij} - fe_{ij})^2} {fe_{ij}} $$

gdje je

-   $\chi^2$ hi kvadrat vrijednost

-   $fo_{ij}$ opažene frekvencije polja $ij$

-   $fe_{ij}$ očekivane frekvencije polja $ij$

-   $r$ broj redova u kontingencijskoj tablici

-   $c$ broj stupaca u kontingencijskoj tablici.

$df$ -- broj stupnjeva slobode ($df=(r-1) \cdot (c-1)$, gdje je $r$ -- broj redova, a $c$ -- broj stupaca)

$p$ -- pogreška s kojom tvrdimo da je razlika između opaženih i očekivanih frekvencija statistički značajna.

U karticama **Stacket Bar Chart (f)** i **Stacket Bar Chart (%)** nalaze se grafikoni koji mogu biti vertikalne (**vertical**) i horizontalne (**horizontal**) orijentacije (**Orientation**).

**Bar Stacket Chart (f)** -- grafikon s razdijeljenim stupcima prikazuje frekvencije dviju kvalitativnih varijabli, gdje se prva varijabla prikazuje na osi x, a druga varijabla razdjeljuje se prema modalitetima prve varijable.

**Bar Stacket Chart (%)** -- grafikon s razdjeljenim stupacima prikazuje relativne frekvencije dviju kvalitativnih varijabli, gdje se prva varijabla prikazuje na osi x, a druga varijabla razdjeljuje se prema modalitetima prve varijable.
