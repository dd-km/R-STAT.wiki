
# Home

**R-STAT** je web aplikacije za statističko-grafičku analizu podataka koja se besplatno može koristiti na web adresi:

<https://dd-qm.shinyapps.io/RSTAT/>

**R-STAT** je kreiran korištenjem besplatnog programskog okruženja za statističko-grafičku analizu **R**, paketa **Shiny** i **bs4Dash** za kreiranje interaktivnih web aplikacija. Postavljena na samouslužnom web-hosting servisu **shinyapps.io** za Shiny aplikacije koju održava **RStudio**.

Podaci za statističko-grafičku analizu trebaju biti pripremljeni na sljedeći način:

-   prvi stupac tablice s podacima sadrži jedinstvene oznake entiteta , odnosno entiteti ne smiju imati istu oznaku

-   ostali stupci tablice s podacima sadrže podatke entiteta u varijablama

-   oznake (kodovi) modaliteta kvalitativnih varijabli ne smiju biti brojevi

Datoteke s podacima mogu biti kreirane u:

-   Comma Separated Values (.csv) ,

-   Microsoft Excel Worksheet (.xlsx),

-   LibreOffice Open Document Spreadsheet (.ods) i

-   SPSS Statistics Data Document (.sav) formatu.

# Choose Data File

Odabirom opcije **Choose Data File** te klikom na gumb **Browse...** biramo mapu i datoteku u kojoj se nalaze podaci. Nakon odabira datoteke s podacima te klikom na gumb **Import data**, u prozoru **Select Entities** prikazuju se varijable na temelju kojih je moguće izvršiti selekciju entiteta.

Selekcija entiteta za kvantitativne varijable viši se s pomoću klizača kojima se određuje raspon podataka u kojem se selekcionirani entiteti nalaze, dok se za kvalitativne varijable vrši odabirom određenog modaliteta. U prozoru **Update & select variables** moguće je odabrati varijable te promijeniti njihov naziv (**Name**) i tip (**New class**).

Ispod gumba **Apply changes** nalazi se sekcija **Edit Data** koja omogućava ispravljanje podataka (**Update**) i brisanje svih podataka određenog retka (**Delete**) te dodavanje novog retka (**Add row**). Klikom na gumb **Excel** ili **CSV** vrši se preuzimanje datoteke u **.xlsx** ili **.csv** formatu.

> **VAŽNO!**
>
> Bez obzira jesu li se, ili nisu, vršile bilo kakve promjene na odabranoj datoteci potrebno je kliknuti gumb **Apply changes** kako bi datoteka postala aktivna.

# View Data

Odabirom opcije **View Data** prikazuje se trenutno aktivna datoteka podataka.

# Data Transformation

------------------------------------------------------------------------

**Cilj**

-   Transformirati podatke dobivene mjerenjem u Z, T i L- vrijednosti.

-   Kondenzirati transformiranje podatke aritmetičkom sredinom.

-   Grafički prikazati profile entiteta u transformiranim podacima.

**Uvjeti**

-   Podaci su dobiveni na intervalnoj ili omjernoj mjernoj ljestvici.

------------------------------------------------------------------------

Nakon učitavanja datoteke podataka odabirom opcije **Data Transformation** glavnog izbornika za odabrane normalno skalirane (**Normally Scaled**) ili obrnuto skalirane varijable (**Inversely Scaled**) prikazuju se tablice s podacima transformiranih u:

Z -- vrijednosti (kartica **Z -- value**)

$$z = \frac{(x_i-\bar{x})}{s}$$

gdje je

-   $z_i$ standardizirani rezultat entiteta *i*

-   $x_i$ originalna vrijednost ispitanika *i*

-   $\bar{x}$ aritmetička sredina

-   s standardna devijacija.

T -- vrijednosti (kartica **T -- value**)

$$T_i = 50 + 10 \cdot z_i$$

gdje je

-   $T_i$ transformirani rezultat entiteta *i* na skali čija je aritmetička sredina 50, a standardna devijacija 10

-   $z_i$ standardizirani rezultat entiteta *i*

L -- vrijednosti (kartica **L -- value**)

$$L_i = 3 + 0,83 \cdot z_i$$

gdje je

-   $L_i$ transformirani rezultat entiteta *i* na skali čija je aritmetička sredina 3, a standardna devijacija 0,83 (skala školskih ocjena)

-   $z_i$ standardizirani rezultat entiteta *i*.

Kondenzirani rezultati svakog ispitanika u odabranim varijablama izračunati su aritmetičkom sredinom (**MEAN_Z**, **MEAN_T**, **MEAN_L**).

Pored toga, za određenog entiteta (**Select Entity**) prikazuju se grafikoni profila (kartice **Z-profile**, **T-profile** i **L-profile**) u odabranim varijablama.

# Grouping Categorical Data

## Chi-square Goodness of Fit

------------------------------------------------------------------------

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

## Chi Square Test of Independence

------------------------------------------------------------------------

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

# Grouping Continuous Data

------------------------------------------------------------------------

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

# Basics Statistics

## Descriptive Parameters

------------------------------------------------------------------------

**Cilj**

-   Opis kvantitativnih varijabli s pomoću deskriptivnih pokazatelja (mjere centralne tendencije, mjere disperzije i mjere oblika distribucije.

**Uvjeti**

-   Podaci su dobiveni na intervalnoj ili omjernoj mjernoj ljestvici

------------------------------------------------------------------------

Odabirom opcije **Basics Statistics** glavnog izbornika te opcije **Descriptive** **Parameters** za odabrane varijable (**Select Variables**) prikazuje se tablica deskriptivnih pokazatelja:

**MEAN** -- aritmetička sredina izračunava se omjer zbroja svih vrijednosti neke varijable i ukupnog broja entiteta

$$\bar{x} = \frac{ \sum_{i=1}^n x_i}{n}$$

gdje je $i = 1,…,n$, a $n$ predstavlja broj entiteta.

**MEDIAN** -- vrijednost koja se nalazi na sredini uređenog niza podataka (uzlazno ili silazno sortiranog), odnosno vrijednost koja uređeni niz podataka dijeli na dva jednakobrojna dijela. Ako je broj podataka neparan, onda medijan predstavlja vrijednost središnjeg člana tj. entiteta (xr)

$$μ_ e = x_r$$

gdje je $r = \frac{(n+1)}{2}$

Ako je broj podataka paran, onda je medijan jednak aritmetičkoj sredini vrijednosti dvaju središnjih članova uređenog niza.

$$μ_e = \frac{x_{r1} + x_{r2}} {2}$$

gdje je $r_1 = \frac{n} {2}$ , a $r_2 = \frac{n} {2}+1$

**RANGE** -- totalni raspon ($R_{tot}$) je najjednostavnija mjera varijabilnosti, a utvrđuje se kao razlika između maksimalne ($x_{max}$) i minimalne ($x_{min}$) vrijednosti.

$$R_{tot} = x_{max} - x_{min}$$

**SD** -- standardna devijacija korijen iz prosječnog kvadratnog odstupanja rezultata entiteta od aritmetičke sredine.

$$s = \sqrt{\frac{\sum_{i=1}^n(x_i-\bar{x})^2}{n-1}}$$

**CV** -- koeficijent varijabilnosti izračuna se omjer standardne devijacije ($s$) i aritmetičke sredine ($\bar{x}$) pomnožen sa 100.

$$V = \frac{s} {\bar{x}} \cdot 100$$

**MIN** -- minimalna vrijednost

**MAX** -- maksimalna vrijednost

**SKEW** -- skewness koeficijent asimetrije (tip 1) izračunava se kao omjer trećeg momenta oko sredine ($m_3$) i standardne devijacije podignute na treću potenciju ($s^3$)

$$a_3 = \frac{m_3} {s^3}$$

gdje je $a_3 = \sqrt{\frac{\sum_{i=1}^n(x_i-\bar{x})^3}{n}}$ treći moment oko sredine.

Mnogi statistički programi izračunavaju korigirani koeficijent asimetrije (tip 2) s obzirom na veličinu uzorka (koeficijent korekcije se približava 1 kako raste veličina uzorka) formulom

$$a_3 = \frac{m_3} {s^3} \cdot \frac{\sqrt{n\cdot(n-1)}} {(n-2)}$$

Ako je $a_3$ biti veći od nule distribucija je pozitivno asimetričnu distribuciju, a ako je $a_3$ manji od nule, onda se radi o negativnoj asimetriji distribucije.

**KURT** -- kurtosis stupanj spljoštenosti ili izduženosti distribucije (tip 1) izračunava se preko četvrtog momenta oko sredine ($m_4$) i standardne devijacije podignute na četvrtu potenciju ($s_4$).

$$a_4 = \frac{m_4}{s^4} - 3$$

gdje je $a_4 = \sqrt{\frac{\sum_{i=1}^n(x_i-\bar{x})^4}{n}}$ četvrti moment oko sredine.

Korigirani koeficijent $a_4$ (tip 2) računa se formulom

$$a_4 = \{ \frac{n-1} {(n-2) \cdot (n-3)} \cdot [(n+1) \cdot a_4 + 6] \} -3$$

Ako je koeficijent spljoštenosti:

-   $a_4$ = 0 - distribucija je mezokurtična - normalna

-   $a_4$ \> 0 - distribucija je leptokurtična - izdužena

-   $a_4$ \< 0 - distribucija je platikurtična - spljoštena.

Odabirom kartice **Box and Whiskers plot** prikazuju se odgovarajući grafikoni za odabranu varijablu **Select Variable**.

Kutijasti dijagram (engl. *Box-whisker plot*) prikazuje odnose pet statističkih pokazatelja temeljem kojeg je moguće uočiti stupanj disperzije i asimetrije distribucije te *outliere* (vrijednosti koje ekstremno odstupaju od ostalih).

Kutijasti dijagram sastoji od pravokutnika čije stranice prikazuje vrijednosti prvog ($Q_1$) i trećeg kvartila ($Q_3$) unutar kojih se nalazi 50% svih rezultata. Crta unutar pravokutnika označava median ($M_e$), dok se donja ($W_1$) i gornja ($W_2$) granica (engl. *whisker*) najčešće odredi na sljedeći način:

$W_1 = Min$ ako je $Min > Q_1 - 1,5 \cdot IQR$, inače je $W_1 = Q_1 - 1,5 \cdot IQR$

$W_2 = Max$ ako je $Max < Q_3 + 1,5 \cdot IQR$, inače je $W_2 = Q_3 + 1,5 \cdot IQR$

## Testing for Normality

------------------------------------------------------------------------

**Cilj**

-   Utvrditi odstupa li statistički značajno empirijska distribucija neke kvantitativne varijable od normalne ili Gaussove distribucije.

**Uvjeti**

-   Podaci su dobiveni na intervalnoj ili omjernoj mjernoj ljestvici

------------------------------------------------------------------------

Odabirom opcije **Basics Statistics** glavnog izbornika te opcije **Testing for Normality** za odabranu varijablu (**Select Variable**) dobije se mogućnost testiranja statističke značajnosti odstupanja empirijske distribucije od normalne ili Gaussove distribucije statističkim postupcima kao što su:

-   Kolmogorov-Smirnov

-   Lilliefors,

-   Anderson-Darling

-   Shapiro-Francia i

-   Shapiro-Wilksov test.

Osnovni problem svih testova nomaliteta distribucije jest u zavisnosti njihovih rezultata od veličine uzorka (što su uzorci veći, to je veća i vjerojatnost da razlika bude statistički značajna). Ako se u istraživanjima koriste veliki uzroci, to može rezultirati statistički značajnim testovima normalnosti distribucija i u slučajevima kada grafički prikazi empirijskih distribucija izgledaju gotovo identično teoretskoj normalnoj distribuciji. Nasuprot tome, na malim uzorcima testovima normaliteta distribucije nedostaje statističke snage kako bi se utvrdilo da su evidentno velika odstupanja neke empirijske distribucije statistički značajna. Test za kojeg se smatra da ima najveću statističku snagu od svih testova za provjeru hipoteze o normalnosti neke empirijske distribucije je Shapiro-Wilkov test.

Vrijednosti parametra W Shapiro-Wilkovog testa kreću se u intervalu od 0 do 1, pri čemu niže vrijednosti pokazuju veća, a više vrijednosti manja odstupanja od normalne distribucije. Shapiro-Wilkov test modificirao je Royston (1992) i proširio mogućnost korištenja za uzorke veće od 50 entiteta. Razali i Wah (2011) uspoređivali su snagu Shapiro-Wilkovog, Kolmogorov-Smirnovog, Lillieforsovog i Anderson-Darlingovog testa pomoću Monte Carlo metode na deset tisuća uzoraka različitih veličina koji su generirani iz populacija čije distribucije nisu normalne. Rezultati su pokazali da je Shapiro-Wilkov test najsnažaniji, dok je Kolmogorov-Smirnov test najmanje snažan. Međutim, snaga svih testova i dalje je niska za male uzroke (n \< 30). Slične rezultate dobili su Mendesa i Pala (2003) te Keskin (2006). Autori su predložili da se u praksi kombiniraju grafički prikazi (Histogram, Box & Whiskers Plot i QQ Plot), pokazatelji oblika distribucije (skewnes i kurtosis) te statističkim testovima kako bi se što pouzdanije utvrdila razina i vrsta odstupanja neke empirijske od normalne distribucije.

Odabirom kartice **Histogram**, **Box and Whiskers plot** ili **QQ plot** prikazuju se odgovarajući grafikoni za odabranu varijablu (**Select Variable**).

**Histogram** je površinski grafički prikaz distribucije frekvencija. Crta se tako da osnovicu pravokutnika određuje interval razreda, a visinu frekvencija pojedinog razreda.

**Box and whisker plot** je kutijasti dijagram koji prikazuje odnose pet statističkih pokazatelja temeljeg kojeg je moguće uočiti stupanj disperzije i asimetrije distribucije te *outlier*e (vrijednosti koje ekstremno odstupaju od ostalih).

**QQ plot** je jedan od najboljih načina za usporedbu empirijske distribucije s normalnom ili Gaussovom distribucijom. Ovaj grafikon prikazuje teoretske kvantile u odnosu na stvarne kvantile promatrane varijable. Što su sve točke bliže liniji (teoretska distribucija), to empirijska distribucija manje odstupa od normalne distribucije.

## CI for Population Mean

------------------------------------------------------------------------

**Cilj**

-   Na temelju slučajno odabranog uzorka entiteta uz pogrešku p procjeniti interval u kojem se nalazi aritmetička sredina populacije.

**Uvjeti**

-   Podaci su dobiveni na intervalnoj ili omjernoj mjernoj ljestvici.

------------------------------------------------------------------------

U okviru opcije **Basics Statistics** glavnog izbornika odabirom opcije **CI for Population Mean** za odabranu varijablu (**Select Variable**) aplikacija računa aritmetičku sredinu (**Sample Mean**) i standardnu devijaciju (**Sample Standard Deviation**) uzorka te zavisno o veličini uzorka računa standardnu pogrešku aritmetičke sredine (**Standard Error od Mean**) na temelju koje računa interval u kojem se nalazi aritmetička sredina populacije (**Population Mean**), zavisno o pogrešci statističkog zaključka (**p-value**).

Pored toga, u kartici **Standard Error and Sample Size** nalazi se grafikon koji pokazuje odnos standardne pogreške aritmetičke sredine (**Standard Error od Mean**) i veličine uzorka (**Sample Size**) s obzirom na standardnu devijaciju odabrane varijable (**Select Variable**).

## Correlations Analysis

------------------------------------------------------------------------

**Cilj**

-   Utvrditi povezanost između varijabli

**Uvjeti**

-   Podaci su dobiveni na ordinalnoj, intervalnoj ili omjernoj mjernoj ljestvici

-   Podaci su dobiveni na slučajno odabranim i relativno velikim uzorcima entiteta (n\>30).

------------------------------------------------------------------------

Odabirom opcije **Basics Statistics** glavnog izbornika te opcije **Correlations Analysis** za odabrane varijable (**Select Variables**) prikazuje se tablica korelacija.

Aplikacija omogućava izračunavanje Pearsonovog (**Pearson**), Spearmanovog (**Spearman**) i Kendallovog (**Kendall**) koeficijenta korelacije (kartica **Correlations**), utvrđivanje njihove statističke značajnosti (kartica Level of **Significance**) te grafičko prikazivanje korelativnih odnosa putem korelacijskog dijagrama (kartica **Scatter Plot**).

Za utvrđivanje povezanosti između dviju varijabli najčešće se koristi Pearsonov koeficijent korelacija. Da bismo koristili Pearsonov koeficijent korelacije, podaci ne bi trebali imati značajne *outliere*, odnosno ekstremno visoke ili niske rezultate te bi trebale biti u linearnom odnosu i imati normalnu ili Gaussovu distribuciju.

Ako su varijable mjerene na ordinalnoj, intervalnoj ili omjernoj mjernoj ljestvici, koje nisu normalno distribuirane te se ne nalaze u linearnom, već monotonom odnosu, tada se za utvrđivanje povezanosti između dviju varijabli koristi Spearmanov koeficijent rang korelacije.

# Univariate Methods

## Independent Samples T-Test

------------------------------------------------------------------------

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

## Dependent Samples T-Test

------------------------------------------------------------------------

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

## One Way ANOVA

**Cilj**

-   Uz pogrešku *p* utvrditi razlikuju li se statistički značajno aritmetičke sredine dviju ili više grupa entiteta u jednoj kvantitativnoj varijabli.

**Uvjeti**

-   Nezavisnu varijablu čine podaci prikupljeni na nominalnoj ili ordinalnoj mjernoj ljestvici s dva ili više modaliteta.

-   Zavisnu varijablu čine podaci prikupljeni na intervalnoj ili omjernoj mjernoj skali.

-   Podaci su prikupljeni na slučajno odabranim i relativno velikim uzorcima entiteta (n\>30).

-   Podaci u zavisnoj varijabli imaju normalnu ili Gaussovu distribuciju. Ukoliko ova pretpostavka nije ispunjena onda se umjesto **One Way ANOVA** može koristiti neparametrijski **Kruskal-Wallis test** koji ne zahtijeva normalnost distribucije podataka u zavisnoj varijabli.

-   Podaci u zavisnoj varijabli dviju grupa entiteta imaju homogene varijance (ukoliko ova pretpostavka nije ispunjena, onda se računa korigirana **Welchova F-vrijednost**).

-   Podaci u zavisnoj varijabli ne bi trebali imati značajne *outliere*, odnosno ekstremno visoke ili niske rezultate.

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

# Multivariate Methods

## Regression Analysis

------------------------------------------------------------------------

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

## Factor Analysis

------------------------------------------------------------------------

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

## Canonical Analysis

------------------------------------------------------------------------

**Cilj**

-   Utvrditi relacije između dva skupa varijabli.

**Uvjeti**

-   Varijable čine podaci dobiveni s pomoću intervalne ili omjerne mjerne ljestvice (npr. tjelesna visina, tjelesna težina, skok u dalj s mjesta, taping rukom i sl.).

-   Podaci su dobiveni na slučajno odabranim i relativno velikim uzorcima entiteta (5 od 10 puta više entiteta od broja varijabli).

-   Podaci u varijablama ne bi trebali imati značajne *outliere*, odnosno ekstremno visoke ili niske rezultate.

-   Varijable su u linearnom odnosu.

-   Varijable imaju normalnu ili Gaussovu distribuciju.

------------------------------------------------------------------------

Odabirom opcije **Multivariate Methods** glavnog izbornika te opcije **Canonical Analysis** za odabrane varijable (**Select Variables 1. Set** i **Select Variables 2. Set**) prikazuje se rezultati kanoničke analize.

U kartici **Canonical Factor** prikazuju se:

-   **Rc** -- koeficijenti kanoničkih korelacija

-   **Chi-sq.** -- vrijednosti Bartlettovog $\chi^2$ - testa za testiranje statističke značajnosti kanoničkih korelacija

-   **df** -- stupnjevi slobode

-   **p** -- pogreške s kojima tvrdimo da su koeficijenti kanoničke korelacije statistički značajni.

U kartici:

**Structure** nalaze se korelacija manifestnih varijabli prvog skupa s kanoničkim faktorima prvog skupa (**Factor Structure 1. Set**) i korelacija manifestnih varijabli drugog skupa s kanoničkim faktorima drugog skupa (**Factor Structure 2. Set**).

**Graph** nalaze se grafikoni strukture kanoničkih faktora prvog (**Graf Factor Structure 1. Set**) i drugog prvog (**Graf Factor Structure 2. Set**) skupa.

**Scores 1. Set** i **Scores  2. Set** nalaze se tablice s rezultatima entiteta u kanoničkim faktorima prvog i drugog skupa.

## Discriminant Analysis

------------------------------------------------------------------------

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

# Reliability Analysis

------------------------------------------------------------------------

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

# Probability Calculator

## Normal Distribution

Odabir opcije **Probability Calculator** glavnog izbornika te opcije **Normal Distribution**  omogućava računanje postotka boljih (**Better than x**) i lošijih (**Worse than x**) entiteta od određenog rezultata (**X value**) u populaciji entiteta čije obilježje (varijabla) ima normalnu ili Gaussovu distribuciju s određenom aritmetičkom sredinom (**Mean**) i standardnom devijacijom (**Standard Deviation**).

## T -- Distribution

Odabir opcije **Probability Calculator** glavnog izbornika te opcije **T--Distribution** omogućava računanje odgovarajuće t-vrijednosti (**Two tailed t-value**  i **Upper tailed t-value**) za zadanu p-vrijednost (**p-value**) i broj stupnjeva slobode (**df**).

## F -- Distribution

Odabir opcije **Probability Calculator** glavnog izbornika te opcije **F--Distribution** omogućava računanje odgovarajuće F-vrijednosti (**F-value**) za zadanu p-vrijednost (**p-value**) i broj stupnjeva slobode (**df1** i **df2**).

## Chi Squere -- Distribution

Odabir opcije **Probability Calculator** glavnog izbornika te opcije **Chi Squere- Distribution** omogućava računanje odgovarajuće $\chi^2$-vrijednosti (**Chi Square-value**) za zadanu p-vrijednost (**p-value**) i broj stupnjeva slobode (**df**).
