**Cilj**

-   Grupirati kvantitativne varijable u optimalan broj razreda i grafički prikazati distribuciju frekvencija.

**Uvjeti**

-   Podaci su dobiveni na intervalnoj ili omjernoj mjernoj ljestvici.

-   Podaci su dobiveni na slučajno odabranim i relativno velikim uzorcima entiteta (n\>30).

------------------------------------------------------------------------

Za korištenje opcije **Grouping Continuous Data** datoteka s podacima mora imati najmanje jednu kvantitativnu varijablu.

Odabirom opcije **Grouping Continuous Data** glavnog izbornika prikazuje se tablica u kartici **Frequency Distribution** u kojoj se nalaze:

**Bins** -- donja i gornja granica razreda pri čemu vrijednosti jednake donjoj granici ne pripadaju tom razredu, već prethodnom

**Frequency** -- apsolutne frekvencije

**Percent** -- relativne postotne frekvencije

$$f_g = \frac {f_g} {n} \cdot 100$$

gdje je

-   $f_g$ relativna postotna frekvencija razreda $g$ ($g=1,…,k$)

-   $f_g$ frekvencija razreda g

-   $n$ ukupan broj entiteta

-   $k$ broj razreda.

**Cumulative** -- kumulativne frekvencije pokazuju koliko je entiteta (apsolutno ili relativno) kojima je vrijednost jednaka ili manja od gornje granice razreda čija je frekvencija ušla u kumulativni niz.

**Cumulative Percent** -- relativne postotne kumulativne frekvencije.

Za uspješno grupiranje potrebno je odrediti optimalan broj i interval razreda. Broj razreda prije svega ovisi o broju entiteta i najčešće se kreće između pet i petnaest. Za procjenu optimalnog broja razreda moguće je koristiti Sturgesovo pravilo

$$k = 1 + 3,3 \cdot log(n)$$

gdje je:

-   $k$ -- optimalan broj razreda

-   $n$ -- broj entiteta.

Klizačem (**Number of Bins**) se određuje broj razreda.

U karici **Histogram** nalazi se histogram apsolutnih frekvencija, a u kartici **Frequency Polygons** poligon relativnih postotnih kumulativnih frekvencija.

**Histogram frekvencija** je površinski grafički prikaz distribucije frekvencija. Crta se tako da osnovicu pravokutnika određuje interval razreda, a visinu frekvencija pojedinog razreda.

**Poligon frekvencija** je linijski grafički prikaz koji nastaje spajanjem točaka čije su koordinate određene gornjom granicom razreda i frekvencijom tog razreda.
