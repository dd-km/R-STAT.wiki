**Cilj**

-   Uz pogrešku *p* utvrditi razlikuju li se statistički značajno aritmetičke sredine dvaju mjerenja u jednoj kvantitativnoj varijabli.

**Uvjeti**

-   Nezavisnu varijablu čine upareni (zavisni) podaci (redoslijed entiteta prvog i drugog mjerenja mora biti isti).

-   Zavisnu varijablu čine podaci prikupljeni na intervalnoj ili omjernoj mjernoj skali.

-   Podaci su prikupljeni na slučajno odabranim i relativno velikim uzorcima entiteta (n\>30).

-   Podaci u varijabli razlika prvog i drugog mjerenja u zavisnoj varijabli imaju normalnu ili Gaussovu distribuciju. Ukoliko ova pretpostavka nije ispunjena, onda se umjesto t-testa za zavisne uzorke može koristiti neparametrijski Wilcoxonov test ekvivalentnih parova (**Wilcoxon Matched Pairs Test**) koji ne zahtijeva normalnost distribucije podataka u zavisnoj varijabli.

-   Podaci u zavisnoj varijabli ne bi trebali imati značajne *outliere*, odnosno ekstremno visoke ili niske rezultate.

------------------------------------------------------------------------

Odabirom opcije **Univariate Methods** glavnog izbornika te opcije **Dependent Samples T-Test** za odabrane varijable (**Select Dependent Variables** i **Select Grouping Variable**) prikazuju se rezultati t -- testa za zavisne uzorke.

U kartici **T-Test (more var.)** prikazuje se tablica sa sljedećim rezultatima:

-   **DIFF** -- razlika aritmetičkih sredina prvog i drugog mjerenja

-   **SED** -- standardna pogreška razlika aritmetičkih sredina prvog i drugog mjerenja

-   **T** -- Studentova t-vrijednost koja pokazuje koliko je puta razlika između aritmetičkih sredina veća od standardne pogreške razlika.

-   **DF** -- broj stupnjeva slobode (*n* -- 1, gdje je *n* broj entiteta)

-   **P** -- pogreška kojom tvrdimo da je razlika između aritmetičkih sredina prvog i drugog mjerenja statistički značajna.

-   **CI-95%** -- donja granica intervala u kojem se s vjerojatnošću 95 % nalazi razlika aritmetičkih sredina populacije prvog i drugog mjerenja

-   **CI+95%** -- gornja granica intervala u kojem se s vjerojatnošću 95 % nalazi razlika aritmetičkih sredina populacije prvog i drugog mjerenja

-   **Cohen's d** -- Cohenova mjera veličine učinka (effect size).

U kartici **Descriptive Parameters** prikazuje se tablica  u kojoj je:

-   **MEAN** -- aritmetička sredina

-   **SD** -- standardna devijacija

-   **SEM** -- standardna pogreška aritmetičke sredine

-   **-CI95%** -- donja granica intervala u kojem se s vjerojatnošću 95% nalazi aritmetička sredina populacije

-   **+CI95%** -- gornja granica intervala u kojem se s vjerojatnošću 95% nalazi aritmetička sredina populacije.

te rezultati **Shapiro-Wilkovog test** kojim se utvrđuje da li se varijabla razlika prvog i drugom mjerenja statistički značajno razlikuje od normalne ili Gaussove distribucije:

-   **W** -- vrijednost Shapiro-Wilkovog testa

-   **p** -- pogreška s kojom tvrdimo da se varijabla razlika prvog i drugog mjerenja statistički značajno razlikuje od normalne ili Gaussove.

Osim toga, aplikacija omogućava grafičko prikazivanje podataka putem (**Box and Whiskers plot** i **Density plot**) za prvo i drugo mjerenje.

U kartici **T-Test (one var.)** prikazuju se sljedeći rezultati za svaku odabranu zavisnu varijablu:

-   **Mean difference** -- razlika između aritmetičkih sredina prvog i drugog mjerenja

-   **St. error difference** -- standardna pogreška razlika prvog i drugom mjerenja

-   **Correlations** -- korelacija između prvog i drugog mjerenja

-   **Student's t** --Studentova t- vrijednost koja pokazuje koliko je puta razlika između aritmetičkih sredina veća od standardne pogreške razlika

-   **df** -- broj stupnjeva slobode (*n* -- 1, gdje je *n* broj entiteta)

-   **p** -- pogreška s kojom tvrdimo da je razlika između aritmetičkih sredina prvog i drugog mjerenja statistički značajna

-   **Cohen's d** -- Cohenova mjera veličine učinka (effect size)

-   **Wilcoxon W** -- W vrijednost Wilcoxonovog test ekvivalentnih parova

-   **Wilcoxon p** -- pogreška kojom tvrdimo da je razlika između prvog i drugog mjerenja statistički značajna.

-   **Mean Plot with 95 % Confidence Interval** -- grafički prikaz vrijednosti aritmetičkih sredina te donje i gornje granice intervala u kome se nalaze aritmetičke sredine populacija prvog i drugog mjerenja uz pogrešku do 5%.
