# Implementacija spletne strani

Pri programiranju spletne strani smo uporabili programski jezik PHP in z njim tudi okvir Laravel, saj nam veliko pomaga pri spletnem programiranju. Uporabljamo tehnologije kot so  RESTful API, JWT žetone, spletne vtiče, itd... Pri tem dobivamo in shranjujemo podatke v podatkovno bazo MongoDB, ki je dostopna preko brezplačne storitve Atlas MongoDB. Cilj naše spletne strani je bilo ustvariti dirkališče po Mariboru za morebitne tujce, podjetnike, turiste in tudi za ljubitelje moto-športa. V sklopu tega smo implementirali mapo Maribora, ki jo dobimo od zunanjega API-ja preko storitve OpenStreetView, ki nam poleg hitrega in natančnega prikazovanje podatkov, nudi tudi napredno plastenje podatkov. Pri tem centriramo prikaz na Maribor, kjer nato iz baze preberemo GeoJSON podatke, s katerimi narišemo ceste in stavbe. Na vsako cesto lahko kliknemo, ki se nam nato označi z drugo barvo in tako naredimo »dirko«. Uporabnik lahko ima shranjenih več dirk na enkrat, ki jih lahko dinamično premika v zakulisje strežnika.

# Vreme

Ob mapi prikazujemo vreme za 3 dni v prihodnost. To nam nudi vpogled v realnem času za morebitne spremembe našega označenega dirkališča. Podatke o vremenu dobimo od zunanjega API-ja, ki jih nato prikazujemo na naši strani. Sprejete podatke obdelamo in preobrazimo v sličice ob našem dirkališču.

![](https://imgur.com/iLgGpCF.png)

# Bralec in pretvornik podatkov za vnos v bazo

Naredili smo program, v programskem jeziku Node.js, ki prebere podatke v obliki .shp in .dbf ter jih nato pretvori v GeoJSON obliko s pomočjo orodja QGIS, ki nam zelo olajša pretvorbo. Pridobljene podatke nato s pomočjo lastnega programskega jezika zberemo v ustrezno strukturo, ki nam omogoča lažjo interpretacijo in nadaljnjo obravnavo podatkov. Podatki so pridobljeni iz različnih virov z javno dostopnih vladnih e-geodetskih RESTful API-jev, shranimo pa si jih v bazo, zaradi lažjega dostopa do njih Baza je dokumentna, kar nam omogoča hitrejši dostop do podatkov in posledično hitrejši dostavljen čas podatkov. Ob morebitni uporabi kakšne SQL podatkovne baze, bi se dostopni čas verjetno podaljšal in celotna aplikacija bi se upočasnila.

# Gramatični jezik

V programskem jeziku Kotlin smo naredili svoj gramatični jezik, v BNF jeziku nato pa še leksikalni in analitični analizator na osnovi BNF notacije. Formalno deklaracijo smo naredili kar z orodjem ANTLR, ki nam je izrisal jezik. Deklaracija pa seveda ni bila sprva pravilna in smo morali zato večkrat popravljati, dokler nismo prišli do ustrezne rešitve. S tem lahko podatke preverimo, če so pravilni in primerni za naš program. Te podatke lahko tudi generiramo v obliki GeoJSON, ki omogoča hitro vstavljanje podatkov v bazo. Jezik je sestavljen iz enot, števil, nizov, točk, blokov, spremenljivk in seznamov. Vse te komponente nas mogoče spominjajo na klasično JSON notacijo in je posledično tudi zelo enostavno preslikava iz našega jezika v GEO JSON notacijo, ki jo kasneje potrebujemo.

![](https://imgur.com/tbuHKKB.png)

# Doseg večjega občinstva

Želimo, da bi lahko našo aplikacijo uporabljajo čim večje število zainteresiranih ljudi. To smo dosegli z gostovanjem naše spletne strani na storitvi Heroku, ki omogoča 24/7 dostop do strani. Končne uporabnike aplikacije predstavljajo turisti, ljubitelji motošportov, prav tako pa tudi podjetja, ki bi postala morebitni sponzorji dirk.
