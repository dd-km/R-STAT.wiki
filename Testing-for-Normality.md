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
