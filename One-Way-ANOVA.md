***

**Cilj**

-   Uz pogrešku *p* utvrditi razlikuju li se statistički značajno aritmetičke sredine dviju ili više grupa entiteta u jednoj kvantitativnoj varijabli.

**Uvjeti**

-   Nezavisnu varijablu čine podaci prikupljeni na nominalnoj ili ordinalnoj mjernoj ljestvici s dva ili više modaliteta.

-   Zavisnu varijablu čine podaci prikupljeni na intervalnoj ili omjernoj mjernoj skali.

-   Podaci su prikupljeni na slučajno odabranim i relativno velikim uzorcima entiteta (n\>30).

-   Podaci u zavisnoj varijabli imaju normalnu ili Gaussovu distribuciju. Ukoliko ova pretpostavka nije ispunjena onda se umjesto **One Way ANOVA** može koristiti neparametrijski **Kruskal-Wallis test** koji ne zahtijeva normalnost distribucije podataka u zavisnoj varijabli.

-   Podaci u zavisnoj varijabli dviju grupa entiteta imaju homogene varijance (ukoliko ova pretpostavka nije ispunjena, onda se računa korigirana **Welchova F-vrijednost**).

-   Podaci u zavisnoj varijabli ne bi trebali imati značajne *outliere*, odnosno ekstremno visoke ili niske rezultate.

***

Odabirom opcije **Univariate Methods** glavnog izbornika te opcije **One Way ANOVA** za odabrane varijable (**Select Dependent Variables** i **Select Grouping Variable**) prikazuju se rezultati jednofaktorske analize varijance.

U kartici **ANOVA (more variable)** prikazuju se tablica sa sljedećim rezultatima za svaku odabranu zavisnu varijablu:

-   **Fisher's F** - vrijednost koja pokazuje omjer varijance između i unutar grupa

-   **DF1** i **DF2**  -- broj stupnjava slobode (df~1~ = *k* - 1, df~2~ =  *n* -- *k*, gdje je *n* broj entiteta, *k* -- broj grupa)

-   **Fisher's p** -- pogreška kojom tvrdimo da je razlika između aritmetičkih sredina analiziranih grupa statistički značajna

-   **Levene's F** -- Levenova F-vrijednost na temelju koje se utvrđuje homogenost varijanci, odnosno jesu li varijance analiziranih grupa statistički značajno različite

-   **Leven's p** -- pogreška s kojom tvrdimo da su varijance analiziranih grupa statistički značajno različite. Ako je p \< 0,05, zaključujemo da varijance analiziranih grupa nisu homogene, odnosno da se statistički značajno razlikuju uz pogrešku manju od 5%. U tom slučaju umjesto Fisherove F-vrijednosti, računa se Welchova F-vrijednost.

U kartici **Descriptive Parameters** prikazuje se tablica u kojoj je:

-   **N -- broj entiteta**

-   **MEAN** -- aritmetička sredina

-   **SD** -- standardna devijacija

-   **SEM** -- standardna pogreška aritmetičke sredine

-   **-CI95%** -- donja granica intervala u kojem se s vjerojatnošću 95% nalazi aritmetička sredina populacije

-   **+CI95%** -- gornja granica intervala u kojem se s vjerojatnošću 95% nalazi aritmetička sredina populacije

-   **S-W** -- vrijednost Shapiro-Wilkovog testa za procjenu normaliteta distribucije

-   **P** -- pogreška s kojom tvrdimo da se empirijska distribucija statistički značajno razlikuje od normalne ili Gaussove.

Osim toga, aplikacija omogućava grafičko prikazivanje podataka s pomoću **Box and Whiskers plota** za analizirane grupe.

U kartici **ANOVA (one variable)** prikazuju se sljedeći rezultati za svaku odabranu zavisnu varijablu:

-   **Levene's F** -- Levenova F-vrijednost na temelju koje se utvrđuje homogenost varijanci, odnosno jesu li varijance analiziranih grupa statistički značajno različite

-   **Leven's p** -- pogreška s kojom tvrdimo da su varijance analiziranih grupa statistički značajno različite. Ako je p \< 0,05, zaključujemo da varijance analiziranih grupa nisu homogene, odnosno da se statistički značajno razlikuju uz pogrešku manju od 5%. U tom slučaju umjesto Fisherove F-vrijednosti, računa se Welchova F-vrijednost

-   **Fisher's F** - vrijednost koja pokazuje omjer varijance između i unutar grupa

-   **df~1~** i **df~2~**  -- broj stupnjava slobode (df~1~ = *k* - 1, df~2~ = *n* -- *k*, gdje je *n* broj entiteta, *k* -- broj grupa)

-   **p** -- pogreška kojom tvrdimo da je razlika između aritmetičkih sredina analiziranih grupa statistički značajna

-   **Mean Plot with 95% Confidence Interval** -- grafički prikaz vrijednosti aritmetičkih sredina te donje i gornje granice intervala u kome se nalaze aritmetičke sredine populacija analiziranih grupa uz pogrešku do 5%.

**Post Hoc Test for Multiple Comparisons** -- tablica rezultata post hoc testa za višestruko uspoređivanje[^1]

[^1]: Ako smo utvrdili da analizirane grupe ne pripadaju istoj populaciji (statistički se značajno razlikuju), postavlja se pitanje koje se od njih međusobno statistički značajno razlikuju. Za odgovor na to pitanje morali bismo međusobno uspoređivati sve parove uzoraka. U tu svrhu koristimo testove za višestrukog uspoređivanja ili post-hoc testove (Tukey, Scheffe, Duncan i dr.).