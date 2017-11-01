
Raportti

Johdanto
Tarkoituksena oli tutkia lupapiste.fi lähdekoodia ja etsiä ja tutkia testaukseen liittyviä aluieta. Samalla piti perehtyä Lupapiste.fi:n testeihin,dokumenttteihin ja eri työkaluihin mitä on käytetty  testien ajamiseen ja minkälaisessa ympäristössä ja millä eri palvemilla testejä ajettiin. 

Robot Frameework

Robot Framework on geneerinen testausautomaatio ohjelma jota käytetään testien kuten hyväksyntä testien automaattiseen ajamiseen. Se on myös avainsanalähtöinen ja se käyttää taulukkotietojen syntaksia. Robot frameworking kielenä toimii Python kieli joka on monipuolinen ja tulkattava kieli. Sitä pidetään myös helppona oppia sen yksinkertaisen syntaksin ja sen korkean tason tietorakenteiden takia josta syystä se on optimaallinen kieli Robot fraworkille.
Common_Resource_robot folder.
Resource folderiin ollaan luotu muuttujia joita voi käyttää myöhemmin eri testauksen kohissa ja muuttujille voidaan antaa myös arvoja. Esimerkiksi lupapisteen resource kansiossa on muutuja ${BROWSER} joka kertooo mitä selainta käytetään kun testejä ajetaan. Lupapisteen tapauksessa testeissä on käytetty Mozilla firefox selainta. Muuttujia kannattaa tehdä koska se helpottaaa ettei myös avainsanojen luonnissa esimerkisi jos on tarkoitus avata selain niin sinun ei tarvitse kuin kirjoittaa muuttujan nimi eikä joka kerta firefox.
Kansioon on myös määritelty mitä kirjastoja testit käyttävät testaukseen on valittu Custom Selenium2Library joka on Robot frameworki oma testaus kirjasto joka käyttää Selenimum2 ja Web driver kirjastoja. 
Tähän kansioon myös luotu Avainsanoja joita voidaan käytttää kaikissa testeissä joka käyttäää Common_Resource_robot folder kansiota. Muissa tapauksissa avainsanoja voidaan käyttää vain kansiossa mihin ne on luotu. Tässä kansiossa on esimerkiksi luotu avainsanoja Browser ja Open last email. Avainsanoihin voidaan myös luoda argumentteja. Kuten avainsanasa Open last email on argumentiksi laitettu ${reset} = true. Tätä voidaan nyt käyttää avainsanassa esimerkiksi:
Run keyword if ${reset} Go to ${LAST EMAILS URL}?reset=true
Näin voidaan käyttää argumettia joka on luotu avainsanaan ja samalla käytetään muutujaa ${LAST EMAILS URL} joka on luotu resource kansion muuttujiin. Avainsanoja on myös luotu paljon koska se helpottaa test casien tekoa koska voit myhdellä avainsanalla testata kaiken mitä avainsana sisältää. Esimerkiksi 
Jussi logs in

[Arguments] ${showAll}=True

Authority logs in jussi jussi Jussi Viranomainen ${showAll} 
Nyt riittää kun kirjoitat testiisi avainsanan Jussi logs in ja testi ajaa näiden argumenttejen läpi.


Tests folder

Tähän kansioon on luotu 44 kansiota jotka kaikki sisältävät erillaisia testejä. Kansiot on nimetty jotta tietää mitä testejä kansio sisältää. Esimerksi 03_login kansio sisältää testit sisään kirjautumiselle ja ulos kirjautumiselle ja wordpress login testit.
Testi tiedosto
Testi tiedostossa on 3 eri kategoriaa
1-	Settings
2-	Variables
3-	Test cases.

Settings kohissa on esimerkiksi 01_login_and_logout.robot testi tiedostossa on otettu common_resource.robot josta voidaan hakeA resource tiedoston muuttujia ja avainsanoja.
Variables ei muuttujissa on laitettu muutama muuttuja joita tarvitaan ainoastaaan tässä testissä.
Test cases
Tämän tiedon alle laitetaan erillaisia testi tapauksia joita halutaan testata. Esimerkiksi 01_login_and_logout.robot on vain kirjautumiseen ja uloskirjautumiseen liittyviä test casejä. Esimerksi seuravassa testissä tutkitaan lukkiutuuko käyttäjänimi 3 yrityksen jälkeen ja katostaan ilmoitetaanko siitä.
Username is locked after 3 failures

Login fails invalid whatever

Wait Until Element should contain login-message Tunnus tai salasana on väärin

Login fails invalid whatever

Wait Until Element should contain login-message Tunnus on lukittu




Testausympäristö

Lupapiste.fi testaukseen käytettiin Robot Frameworkkia ja Sen Selenium 2 kirjastoa automaattisen selaimen testaukseen.
Käyttöön otto vaati 8 askelta:
1.	 Asenna uusin Google chrome tai Firefox.
2.	Python versio 2.7.x
3.	pip:n asennus
4.	Robot Frameworkin asennus
5.	Seleniumin asennus
6.	Selenium kirjasto 2 asennus.
7.	Robot frameworking Debug kirjaston asennus.
8.	lataamalla Geckodriverin lisätään ne PATH:iin


Kun testejä ajetaan mentiin robot kansion juureen. Testejä ajettiiin serverillä http://localhost:8000/.
Main testit ajettiin komennolla local.sh tai local.bat ja jos yksittäisiä testejä saattin ajettua esimerkiksi jos halutaan ajaa testi 01 niin sen saa ajettua komennolla local-standalone.sh test\00_suite.
Integraatio testejä saadaan ajettua komennolla local-integration.sh tai local-integration.bat. Integraatio testeille ei ole yksittäis testin ajo komentoa.

Clojure

Lupapiste.fi on myös käyttänyt Clojurea joidenkin ominaisuuksien käytössä. Nämä käytössä olevat ominaisuudet näkyvät ajoaikaisesti admin-käyttöliittymässä. Clojure on funktionaallinen Lisp-murre joka painottaa funktionaallista ohjelmointityyliä.
Esimerkki Clojuren käytöstä netissä.
 





Clojure testejä

Clojurea on käytetty esimerkiksi käyttäjän tunnistamiseen lupapalvelu.userin nimiavaruudessa.
Testissä user_test.clj on testattu uuden käyttäjän luomista ja tietojen hakua tietokannasta.
 
Testissä katsotaan onko käyttäjä jo olemassa, mikä on käyttäjän rooli ja saako käyttäjän haettua sähköpostilla.
Samalla käyttäjätunnus ja sähköposti tallennetaan tietokantaan.
 
Tässä testataan saako käyttäjää haettua tietokannasta id:n,sähköpostin tai salasanan avulla.
Jos salasanalla hakee niin tietokannasta tarkistetaan erikseen pitääkö salasana paikkansa.





 
user_api_test.clj testataan voiko että vain admin käyttäjä voi päivittää kaikkien käyttäjien dataa ja vain ei admin käyttäjät voivat päivittää vain omia tietojansa.

Tietokanta
Lupapiste.fi:n palvelun tiedot on tallennettu MongoDB:n tietokantaan.
MongoDB on ilmainen ja avoimen lähdekoodin alustatstariippumaton moniportainen asiakirja-pohjainen tietokantaohjelma. Luokiteltu NoSQL-tietokantaohjelmaksi, MongoDB käyttää JSON: n kaltaisia dokumentteja, joilla on kaavioita. 
Tietokannasta löytyy 21 erillaista kantaa mihin tietoja tallennetaan.
Muutamana esimerkkinä Users kantaan tallennetaan Käyttäjät, poi:hin tallenetaan points of interests, applications kantaan tallennetaan hakemukset ja application-bulletinsiin julkipannut hakemukset.
Muutamia ongelmia tietokannan päivityseen löytyy myös. Taulukkoon pystyy päivittämään vain yhtä alkiota kerrallaan jos kohdetta haetaan $elemMatch haulla.
 db.myCollection.update({arr: {$elemMatch: {key: {$gt: 0}}}}, {$inc: {"arr.$.key": 1}}
Pätkällä saa päivitettyä vain ensinmäisen alkion vaikka ehto täsmäisi useampaa alkiota.
Jos haluaa päivittää useita alkioita on määriteltävä erikseen päivitettävien kohtien indeksit.
Taulukkoon pystyy myös vain kohdistaa kerralla vain push tai pull käskyjä.







