Odabirom opcije **Reliability Analysis** za odabrane varijable (čestice testa) prikazuju se sljedeći rezultati:

-   **Cronbach's alpha** -- Cronbachov koeficijent pouzdanosti

-   **Spearman-Brown alpha** -- Spearman-Brownov koeficijent pouzdanosti

-   **Kaiser-Caffrey alpha** -- Kaiser-Caffreyjev koeficijent pouzdanosti

-   **Average interitem correlation** -- prosječna korelacija između čestica testa

-   **Interklasni koeficijent korelacije (ICC)**

Shrout i Fleiss (1979)[^3]su definirali šest oblika ICC-a, koji se označavaju s dva broja u zagradama. Prvi broj se odnosi na ocjenjivače:

[^3]: Shrout, P. E., & Fleiss, J. L. (1979). Intraclass correlations: uses in assessing rater reliability. *Psychological Bulletin, 86*(2), 420. <https://doi.org/10.1037/0033-2909.86.2.420>

-   1 -- svaki subjekt ocjenjuje drugi ocjenjivač

-   2 -- svaki subjekt ocjenjuje slučajno odabran uzorak od $k$ ocjenjivača

-   3 -- svaki subjekt ocjenjuju svi ocjenjivači (nema generaliziranja na širu populaciju)

dok se drugi broj odnosi na konačnu ocjenu:

-   1 -- jedan ocjenjivač

-   $k$ -- aritmetička sredina $k$ ocjenjivača.

Odabirom odgovarajućih opcija:

-   **model** (oneway ili twoway)

-   **type** (consistency ili agreement)

-   **unit** (single ili average)

računa se odgovarajući ICC.

Ako svaki subjekt ocjenjuje drugi ocjenjivač treba odabrati opciju **oneway** pri čemu opcije **consistency** i **agreement** daju iste rezultate.

Ako svaki subjekt ocjenjuje slučajno odabran uzorak od *k* ocjenjivača treba odabrati opciju **twoway** pri čemu umjesto opcije **consistency** treba odabrati opciju **agreement** ako su razlike u prosječnim ocjenama ocjenjivača bitne.

Ako konačna ocjena predstavlja aritmetičku sredinu dobivenu od više ocjenjivača treba odabrati opciju **average**, a ako ne onda **single**.

Tablica **Item Reliability Statistics** u kojoj se nalaze sljedeći rezultati:

-   **Mean** -- aritmetičke sredine čestica testa

-   **St.dev.** -- standardne devijacije čestica testa

-   **Item-total correlation** -- korelacije čestica s jednostavnom linearnom kombinacijom preostalih

-   **Alpha if deleted** -- Cronbachov koeficijent pouzdanosti izračunat bez pripadajuće čestice.

U prozoru **Condensed Data** nalaze se kondenzirani rezultati entiteta u testu izračunati kao:

-   **X-mean** -- aritmetička sredina originalnih rezultata

-   **Z-mean** -- aritmetička sredina rezultata transformiranih u z-vrijednosti

-   **PC1** -- prva glavna komponenta.

Koeficijenti pouzdanosti koji se utvrđuju metodom interne konzistencije odabiru se s obzirom na način kondenzacije rezultata, odnosno izračunavanje ukupnog rezultata ispitanika na temelju pripadajućih rezultata u česticama testa. Ako se kondenzacija rezultata nekog kompozitnog testa vrši:

-   jednostavnom linearnom kombinacijom originalnih rezultata (zbroj ili aritmetička sredina), onda je mjera pouzdanosti Cronbachova α

-   jednostavnom linearnom kombinacijom standardiziranih rezultata (zbroj ili aritmetička sredina), onda je mjera pouzdanosti Spearman-Brownova α

-   prvom glavnom komponentom, onda je mjera pouzdanosti Kaiser-Caffreyeva α.
