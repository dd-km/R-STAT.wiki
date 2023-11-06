**Cilj**

-   Utvrditi razlike između dvije ili više grupa entiteta opisanih s dvije ili više varijabli.

**Uvjeti**

-   Nezavisnu varijablu čine podaci prikupljeni na nominalnoj ili ordinalnoj mjernoj ljestvici  s dva ili više modaliteta (npr. muškarci-žene, bek-krilo-centar i sl.).

-   Zavisnu varijablu čine podaci prikupljeni na intervalnoj ili omjernoj mjernoj skali (npr. tjelesna visina, tjelesna težina, skok u dalj s mjesta, taping rukom i sl.).

-   Podaci su dobiveni na slučajno odabranim i relativno velikim uzorcima entiteta podjednake veličine (3 od 5 puta više entiteta u svakoj grupi od broja varijabli).

-   Podaci u varijablama ne bi trebali imati značajne *outliere*, odnosno ekstremno visoke ili niske rezultate.

-   Varijable su u linearnom odnosu.

-   Varijable imaju normalnu ili Gaussovu distribuciju.

------------------------------------------------------------------------

Odabirom opcije **Multivariate Methods** glavnog izbornika te opcije **Discriminant Analysis**  za odabrane varijable (**Select Dependent Variables** i **Select Grouping Variable**) prikazuju se rezultati diskriminacijske analize.

U kartici **DF** nalazi se tablica sa sljedećim rezultatima:

-   **Eigenvalue** -- svojstvene vrijednosti, odnosno varijance diskriminacijskih funkcija

-   **Canonical R** -- koeficijenti kanoničke korelacije (diskriminacije), odnosno korelacija diskriminacijskih funkcija s nezavisnom (selektorskom) varijablom

-   **Wilks' Lambda** -- Wilksove lambde kreću se u intervalu od 0 do 1, a što im je vrijednost manja to je veća vjerojatnost da je razlika između analiziranih grupa statistički značajna

-   **aprox. F** -- aproksimativne F-vrijednosti na temelju kojih se utvrđuje statistička značajnost diskriminacijskih funkcija

-   **df1** i **df2** -- broj stupnjeva slobode 

-   **p-level** -- pogreške kojima tvrdimo da pojedina diskriminacijska funkcija statistički značajno razlikuje analizirane grupe.

U kartici:

**Structure** nalaze se korelacije zavisnih varijabli i diskriminacijskih funkcija.

**Centroids** nalaze se aritmetičke sredine analiziranih grupa u diskriminacijskim funkcijama.

**Clasifications** nalaze se tablice koje pokazuju broj i postotak ispravno i neispravno

**Graph** nalazi se grafikon strukture diskriminacijskih funkcija, odnosno korelacija manifestnih varijabli s diskriminacijskim funkcijama.

**Scores** nalazi rezultati entiteta u diskriminacijskim funkcijama.
