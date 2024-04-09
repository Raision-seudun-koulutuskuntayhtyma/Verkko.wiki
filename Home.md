# TCP/IP-verkon periaate


![A253Verkko drawio](https://github.com/Raision-seudun-koulutuskuntayhtyma/Verkko/assets/24242044/47f85371-afa6-4e30-bff9-c954eba256db)

Kuvassa on kuvattu  koulun verkon ydinpalvelut yhden luokassa olevan koneen kannalta. Kone on Windows 11 -käyttöjärjestelmää käyttävä työasema. Kaaviossa on koneen TCP/IP-asetusten ikkuna ja siihen liittyvät palvelimet, joiden IP-osoitteet on saatu DHCP-palvelimelta.

## DHCP-palvelu
Nykyaikaisissa koti- ja yritysverkoissa työasemat saavat tarvitsemansa asetukset **Dynamic Host Configuration Protocol** -protokollaa (DHCP) käyttävältä palvelimelta. Se antaa työasemille tyypillisesti seuraavat asetukset:

* IP-osoite
* IP-osoiteen verkko- ja koneosaan jakava verkkopeite (maski)
* Lähimmän reittitimen IP-osoite eli ns. oletusyhdyskäytävä (Default Gateway)
* Internet-nimipalvelinten (Domain Name Service, DNS) IP-osoitteet

Aseuksissa voi olla myös runsaasti muita koneen toimintaan vaikuttavia asetuksia, mutta yleensä edellä luetellut asetukset riittävät. Nykyisin on käytössä rinnakkain IPv4 ja IPv6 osoitteet. Palvelin voi jakaa molempia tai useimmin ainoastaan IPv4 osoitteita.

### DHCP-palvelun toiminta
Käynnistyessään työasema lähettää kaikille lähiverkon koneille osoitetun **DHCP Discovery**-viestin. Jos verkosta löytyy DHCP-palvelin, se vastaa viestiin **DHCP offer** -viestillä, jossa se tarjoaa koneelle IP-asetuksia. Viestin saatuaan työasema lähettää **DHCP Request** -viestin, jolla se tilaa tarjotut asetukset. Lopullisesti asetukset ovat käytettävissä, kun DHCP-palvelin vahvistaa ne **DHCP Acknowledgement** -viestillä.

Työasema saa asetukset käyttöönsä vain määräajaksi (lease time) joka vaihtelee tyypillisesti puolesta tunnista useisiin vuorokausiin. Kun puolet määräajasta on kulunut, työasema yrittää uusia saamansa asetukset lähettämällä DHCP Request -viestin. Jos palvein vastaa siihen DHCP Acknowledgement -viestillä asetusten käyttöä voidaan jatkaa. Jos palvelimen astuksia on muutettu, se vastaa **DHCP Not Acknowledged** -viestillä. Silloin vanhojen astusten käyttöä ei voi enää jatkaa ja asetusten haku alkaa alusta. Näin tehdään myös jos palvelimelta ei saada mitään viestiä.

## DNS-palvelu
Jokainen organisaatio vastaa omien palvelimiensa nimipalveluista. Yleisin nimipalvelu on Domain Name Service. Nimipalvelussa käyttäjä tietää palvelimen nimen ja kysyy sitä vastaavaa IP-osoitetta palvelimelta. Jos kysely koskee jonkin toisen organisaation laitetta, kysely välitetään eteenpäin, esim. oman operaattorin nimipalvelimelle (Forwarder DNS), joka taas lähettää sen tarvittaessa eteenpäin.

![DNSPuu](https://github.com/Raision-seudun-koulutuskuntayhtyma/Verkko/assets/24242044/eab55424-af48-4025-a704-952c87c01ca1)
