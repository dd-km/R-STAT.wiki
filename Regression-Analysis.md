
**Cilj**

-   Utvrditi funkcionalnu vezu između jedne zavisne (kriterijske) varijable i dvije ili više nezavisnih (prediktorskih) varijabli.

**Uvjeti**

------------------------------------------------------------------------

-   Varijable čine podaci dobiveni s pomoću intervalne ili omjerne mjerne ljestvice (npr. tjelesna visina, tjelesna težina, skok u dalj s mjesta, taping rukom i sl.).

-   Podaci su dobiveni na slučajno odabranim i relativno velikim uzorcima entiteta (n\>30) jer rezultati ne moraju pokazati stabilnost pri ponovljenoj analizi na drugom uzroku iz iste populacije.

-   Podaci u varijablama ne bi trebali imati značajne *outliere*, odnosno ekstremno visoke ili niske rezultate.

-   Varijable su u linearnom odnosu.

-   Varijable imaju normalnu ili Gaussovu distribuciju.

-   Rezidualne vrijednosti međusobno su nezavisne (autokorelacija prvog reda nije statistički značajna) te su nezavisne u odnosu na zavisnu i nezavisne varijable. Ova pretpostavka provjerava se s pomoću Durbin-Watsonovog testa.

-   Varijanca rezidualnih vrijednosti konstantna je za sve vrijednosti u zavisnoj varijabli (homoskedastičnost).

-   Rezidualne vrijednosti imaju normalnu ili Gaussovu distribuciju.

Odabirom opcije **Multivariate Methods** glavnog izbornika te opcije **Regression Analysis** za odabrane nezavisne varijable (**Select Independent Variables**) i zavisnu varijablu (**Select Dependent Variable**) prikazuje se rezultati regresijske analize.

U kartici **Reg. Results** prikazuju se sljedeći pokazatelji za odabranu zavisnu i nezavisne varijable:

-   **RO** -- koeficijent multiple korelacije

-   **RO2** -- koeficijent determinacije multiple korelacije

-   **SEE** -- standardna pogreška prognoze

-   **F-value** -- F-vrijednost kojom se izračunava pri testiranju statističke značajnosti multiple korelacije

-   **p-value** -- pogreška kojom tvrdimo da je multipla korelacija statistički značajna

-   **Autocorrelation** -- autokorelacija prvog reda za n-1 parova rezidualnih vrijednosti

-   **Durbin-Watson** -- vrijednost Durbin-Watsonovog test statističke značajnosti autokorelacije prvog reda

-   **p** -- pogreške s kojima tvrdimo da je autokorelacija prvog reda rezidualnih vrijednosti statistički značajna.

te tablica u kojoj su prikazani sljedeći pokazatelji:

-   **B** -- regresijski koeficijenti

-   **SE(B)** -- standardne pogreške regresijskih koeficijenata

-   **Beta** -- standardizirani regresijski koeficijenti

-   **Part R** -- koeficijenti parcijalne korelacije

-   **R** -- koeficijenti korelacije

-   **P** -- parcijalni koeficijenti determinacije (relativni udio svake prediktorske varijable u objašnjenom varijabilitetu kriterijske varijable)

-   **Tolerance** -- neobjašnjeni dio varijance svake prediktorske varijable u odnosu na ostale (količina nezavisnih informacija)

-   **t** -- t-vrijednosti koje se izračunavaju pri testiranju statističke značajnosti regresijskih koeficijenata

-   **p** -- pogreške s kojima tvrdimo da su regresijski koeficijenti statistički značajni.

Osim toga, prikazuju se i grafikoni parcijalnih koeficijenata determinacije **Graph (P**) i standardiziranih regresijskih koeficijenata, parcijalnih korelacija i korelacija **Graph (Beta, Partial R, R)**.

U kartici **Reg. Scores** prikazuje se tablica s izmjerenim, prognoziranim i rezidualnim vrijednostima zavisne varijable.
