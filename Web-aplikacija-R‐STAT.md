R-STAT je web aplikacije za statističko-grafičku analizu podataka koja se besplatno može koristiti na sljedećoj web adresi: https://dd-qm.shinyapps.io/RSTAT/.

R-STAT je kreiran korištenjem integriranog razvojnog okruženja RStudio (engl. Integrated Development Environment, IDE) za programski jezik R koje se može preuzeti na web-stranici: https://www.rstudio.com/products/rstudio/download/#download.

Za rad u RStudiju potrebno je prethodno instalirati R. R je programski jezik i softversko okruženje za statističko-grafičku analizu podataka koje se može besplatno koristiti i distribuirati te pripada grupi softverskih alata otvorenog kôda (engl. open-source). R sadrži veliki broj statističkih i grafičkih alata kao što su osnovne statističke metode, multivarijatne metode te specijalizirane pakete za genetiku, psihologiju, ekonometriju,  itd. 

Danas se R koristi u gotovo svim granama znanosti i industrije. Više o sustavu R može se pronaći na poveznici https://www.r-project.org/.  
Za instalaciju R-a potrebno je na web-stranici http://cran.r-project.org/bin/ odabrati odgovarajuću verziju (Windows, Mac, Linux) te je instalirati na osobno računalo.

R se može nadograđivati paketima (engl. packages) koji predstavljaju skup funkcija za jednostavnije izvršavanje određenih zadatka, što je u velikoj mjeri pridonijelo njegovoj popularizaciji. Osnovni paketi (base, stats, datasets, graphics, grDevices, methods i utils) dolaze sa sustavom R i sadrže osnovne funkcije za aritmetiku, statistiku, grafiku, ulaz i izlaz podataka itd. Ovaj skup paketa ne mijenja se između dviju verzija sustava R i ne mogu se pronaći izdvojeni na nekom repozitoriju paketa. Postoje paketi koji su također dio instalacije sustava R, a koji se mogu mijenjati (nadograđivati). Paketi se preuzimaju pomoću naredbe `install.packages()`, a učitavaju se pomoću naredbe `library()`.

`install.packages("shiny")`

`library(shiny)`

Glavni repozitorij ili spremište paketa nalazi se na web-stranici CRAN - The Comprehensive R Archive Network na kojoj postoji više od 15 000 paketa, a cijeli popis može se pronaći na poveznici: https://cran.r-project.org/web/packages/available_packages_by_name.html

Postoji i pregledniji način pronalaska odgovarajućih paketa, na primjer, na sljedećim poveznicama grupirani su po temi: https://cran.r-project.org/web/views/

Kôd R-STAT aplikacije možete preuzeti na poveznici: https://github.com/dd-km/R-STAT

Klikom na gumb Code odaberemo opciju Downloac ZIP. Nakon preuzimanja arhiviranu datoteku R-STAT-main.zip treba „raspakirati“ i datoteke Install Packages.R i R-STAT.R kopirati u neku prethodno kreiranu mapu. 

Prije korištenja aplikacije R-STAT.R potrebno je instalirati pakete koji se nalaze u datoteci Install Packages.R. Nakon što se datoteka učita i prikaže u oknu Source potrebno je pokrenuti sve naredbe unutar datoteke istovremenim pritiskom tipki [Ctrl]+[Alt]+[R]. Instalacija paketa potrajat će nekoliko minuta. Nakon instalacije potrebnih paketa aplikacija R-STAT.R spremna je za korištenje. Klikom na opciju Open File padajućeg izbornika File otvorimo mapu u kojoj se nalazi datoteka R-STAT.R te je odaberemo i kliknemo na gumb Open. Nakon što se datoteka učita i prikaže u oknu Source potrebno je kliknuti na gumb Run App. Klikom na maleni trokutić s vrhom okrenutim prema dolje koji se nalazi pored gumba Run App prikaže se izbornik u kojem možete odabrati web preglednik za prikazivanje rezultata. Opcija Run in Window omogućava korištenje aplikacije u web pregledniku RStudia. Run in Viewer Pane omogućava korištenje aplikacije u oknu File kartice Viewer, dok opcija Run External pokreće aplikaciju u nekom vanjskom u web pregledniku (Google Chrome, Firefox, Microsoft Edge i sl.).

