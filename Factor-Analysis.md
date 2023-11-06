**Cilj**

-   Veći broj manifestnih varijabli kondenzirati na manji broj latentnih dimenzija.

**Uvjeti**

-   Varijable čine podaci dobiveni s pomoću intervalne ili omjerne mjerne ljestvice (npr. tjelesna visina, tjelesna težina, skok u dalj s mjesta, taping rukom i sl.).

-   Podaci su dobiveni na slučajno odabranim i relativno velikim uzorcima entiteta (5 od 10 puta više entiteta od broja varijabli).

-   Podaci u varijablama ne bi trebali imati značajne *outliere*, odnosno ekstremno visoke ili niske rezultate.

-   Varijable su u linearnom odnosu.

-   Varijable imaju normalnu ili Gaussovu distribuciju.

    ------------------------------------------------------------------------

Odabirom opcije **Multivariate Methods** glavnog izbornika te opcije **Factor Analysis** za odabrane varijable (**Select Variables**) prikazuje se rezultati komponentnog modela faktorske analize koju je predložio američki ekonomist i statističar Harold Hotelling.

Određivanje broja značajnih glavnih moguće je putem **GK** i **PB** kriterija te **Scree Plot**, a za dobivanje jednostavne strukture faktora koriste se ortogonalne (**varimax** i **quatimax**) i neortogonalne (**oblimin** i **promax**) rotacije.

U kartici Eigenvalue prikazuje se tablica sa sljedećim rezultatima:

-   **Eigenvalue** -- svojstvene vrijednosti, odnosno varijance glavnih komponenata

-   **Cum. Eign**. -- kumulativne svojstvene vrijednosti

-   **Percentage** -- relativne postotne svojstvene vrijednosti

-   **Cum. Per**. -- kumulativne relativne postotne svojstvene vrijednosti.

Ispod tablice prikazuje se:

-   **Sum of Squares Multiple Correlation (SSMC)** -- suma kvadrata multiplih korelacija svake manifestne varijable u odnosu na preostale

-   **Number of Common Principal Components** -- broj značajnih glavnih komponenata koji se dobije primjenom:

-   **GK-Criterion (Guttman-Kaiser)** -- Guttman-Kaiserovog kriterija prema kojem su značajne sve glavne komponente čija je varijanca, odnosno svojstvena vrijednost veća ili jednaka 1

-   **PB-Criterion (Štalec-Momirović)** -- PB -- kriterija prema kojem je broj značajnih glavnih  komponenata jednak broju svojstvenih vrijednosti poredanih po veličini, čiji zbroj ne prelazi SSMC (sumu kvadrata multiplih korelacija)

-   **Scree Plot** --  Na scree plotu se subjektivnom procjenom odredi točka nakon koje se svojstvene vrijednosti smanjuju u skladu s blagim linearnim trendom. Značajnima se smatraju sve prethodne glavne komponente.

U kartici:

**Pattern** nalazi se matrica sklopa, odnosno paralelnih projekcija manifestnih varijabli na faktore te Hoffmanov index kompleksiteta (**Complexity**) za svaku manifestnu varijablu[^2]. Indeks se kreće u intervalu od 1 do $k*$, gdje je $k$ broj faktora. Što je indeks bliži 1, to je kompleksitet varijable manji, a što je bliži broju faktora ($k$) to je veći. Ako je vrijednost indeksa jednaka 1, varijabla objašnjava samo 1 faktor. Ako je jednak $k$ onda u jednakoj mjeri objašnjava svaki od $k$ faktora

[^2]: Hofmann, R. J. (1978). Complexity and simplicity as objective indices descriptive of factor solutions. Multivariate Behavioral Research, 13(2), 247--250

$$Complexity = \frac{(\sum_{i=1}^n a_j^2)^2}{\sum_{i=1}^n a_j^4}$$ gdje je $k$ broj faktora, a $a_j$ faktorsko opterećenje faktora $j$.

**Structure** nalazi se matrica strukture, odnosno ortogonalnih projekcija (korelacija) manifestnih varijabli na faktore te komunaliteti, odnosno dio varijance manifestne varijable koji je moguće objasniti sa značajnim glavnim komponentama (**Communality**).

**Correlation** nalazi se matrica korelacija između faktora.

**Graph** nalazi se grafikon strukture manifestnih varijabli (**Factor Loadings (Variables)**), grafikon strukture faktora (**Graph Factor Loadings (Factors)**).

**Scores** nalazi se tablica s rezultatima entiteta u faktorima.
