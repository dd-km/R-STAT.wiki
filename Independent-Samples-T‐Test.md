**Cilj**

-   Uz pogrešku p utvrditi razlikuju li se statistički značajno aritmetičke sredine dviju grupa entiteta u jednoj kvantitativnoj varijabli.

**Uvjeti**

-   Nezavisnu varijablu čine podaci prikupljeni na dihotomnoj (s dva modaliteta) nominalnoj ili ordinalnoj mjernoj ljestvici.

-   Zavisnu varijablu čine podaci prikupljeni na intervalnoj ili omjernoj mjernoj skali.

-   Podaci su prikupljeni na slučajno odabranim i relativno velikim uzorcima entiteta (n\>30).

-   Podaci u zavisnoj varijabli imaju normalnu ili Gaussovu distribuciju (ukoliko ova pretpostavka nije ispunjena onda se može koristiti neparametrijski Mann-Whitney U test koji ne zahtjeva normalnost distribucije podataka u zavisnoj varijabli).

-   Podaci u zavisnoj varijabli dviju grupa entiteta imaju homogene varijance (ukoliko ova pretpostavka nije ispunjena, onda se računa korigirana Welchova t-vrijednost).

-   Podaci u zavisnoj varijabli ne bi trebali imati značajne outliere, odnosno ekstremno visoke ili niske rezultate.

------------------------------------------------------------------------

Odabirom opcije **Univariate Methods** glavnog izbornika te opcije **Independent Samples T-Test** za odabrane varijable (**Select Dependent Variables** i **Select Grouping Variable**) prikazuju se rezultati t -- testa za nezavisne uzorke.

U kartici **T-Test (more variables)** prikazuje se tablica u kojoj je:

-   **MEAN1** -- aritmetička sredina prve grupe

-   **MEAN2** -- aritmetička sredina druge grupe

-   **SED** -- standardna pogreška razlika aritmetičkih sredina

-   **T** -- t-vrijednost koja pokazuje koliko je puta razlika između aritmetičkih sredina veća od standardne pogreške razlika.

-   **DF** -- broj stupnjeva slobode (n -- 2, gdje je n broj entiteta prve i druge grupe)

-   **P** -- pogreška kojom tvrdimo da je razlika između aritmetičkih sredina prve i druge grupe statistički značajna.

-   **CI-95%** -- donja granica intervala u kojem se s vjerojatnošću 95% nalazi razlika aritmetičkih sredina populacije prve i druge grupe

-   **CI+95%** -- gornja granica intervala u kojem se s vjerojatnošću 95% nalazi razlika aritmetičkih sredina populacije prve i druge grupe

-   **Levene's F** -- Levenova F vrijednost na temelju koje se utvrđuje homogenost varijanci, odnosno jesu li su varijance analiziranih grupa statistički značajno različite.

-   **Leven's p** -- pogreška s kojom tvrdimo da su varijance analiziranih grupa statistički značajno različite. Ako je p \< 0,05, zaključujemo da varijance analiziranih grupa nisu homogene, odnosno da se statstički značajno razlikuju uz pogrešku manju od 5%. U tom slučaju se umjesto Studentove t-vrijednosti, računa Welchova t-vrijednost.

-   **Cohen's d** -- Cohenova mjera veličine učinka (effect size).

U kartici **Descriptive Parameters** prikazuje se tablica u kojoj je:

-   **MEAN** -- aritmetička sredina.

-   **SD** -- standardna devijacija

-   **SEM** -- standardna pogreška aritmetičke sredine

-   **-CI95%** -- donja granica intervala u kojem se s vjerojatnošću 95% nalazi aritmetička sredina populacije

-   **+CI95%** -- gornja granica intervala u kojem se s vjerojatnošću 95% nalazi aritmetička sredina populacije

-   **S-W** -- vrijednost Shapiro-Wilkovog testa za procjenu normaliteta distribucije

-   **P** -- pogreška s kojom tvrdimo da se empirijska distribucija statistički značajno razlikuje od normalne ili Gaussove.

Osim toga, aplikacija omogućava prikazivanje podataka putem grafikona (**Box and Whiskers plot**) za svaku grupu entiteta.

U kartici **T-Test (one variable)** prikazuju se sljedeći rezultati za svaku odabranu zavisnu varijablu:

-   **Levene's F** -- Levenova F vrijednost na temelju koje se utvrđuje homogenost varijanci, odnosno jesu li su varijance analiziranih grupa statistički značajno različite.

-   **Leven's p** -- pogreška s kojom tvrdimo da su varijance analiziranih grupa statistički značajno različite. Ako je p \< 0,05, zaključujemo da varijance analiziranih grupa nisu homogene, odnosno da se statstički značajno razlikuju uz pogrešku manju od 5%. U tom slučaju se umjesto Studentove t-vrijednosti, računa Welchova t-vrijednost.

-   **Student's t** -- Studentova t-vrijednost koja pokazuje koliko je puta razlika između aritmetičkih sredina veća od standardne pogreške razlika.

-   **df** -- broj stupnjeva slobode (n -- 2, gdje je n broj entiteta prve i druge grupe)

-   **p** -- pogreška kojom tvrdimo da je razlika između aritmetičkih sredina prve i druge grupe statistički značajna.

-   **Cohen's d** -- Cohenova mjera veličine učinka (effect size).

-   **Mann Whitney U** -- U vrijednost Mann Whitney testa.

-   **Mann Whitney p** -- pogreška kojom tvrdimo da je razlika između prve i druge grupe statistički značajna.

-   **Mean Plot with 95% Confidence Interval** -- grafički prikaz vrijednosti aritmetičkih sredina te donje i gornje granice intervala u kome se nalaze aritmetičke sredine populacija analiziranih grupa entiteta uz pogrešku do 5%.
