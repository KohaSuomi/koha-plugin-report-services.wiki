# Raportterin rajapinnan konfigurointi

Raportterin konfigurointiin vaaditaan käyttäjältä plugins-osion alta löytyvä _configure_-käyttäjäoikeus. Raportteri-liitännäisen konfigurointi tehdään Kohan työkalut-> liitännäiset-näkymästä klikkaamallaa Raportteri-pluginin Toiminnot-nappia ja valitsemalla "Määrittely".

Raportterin asetuksiin muokataan YAML-muodossa API-käyttäjän asiakas-ID/borrowernumber ja Kohan raporttien ID-numerot, joita käyttäjä saa ajaa raportterin rajapinnan kautta (huomaa, että ennen - -merkkiä on kaksi välilyöntiä, muista myös lisätä ensimmäiselle riville ---):

![image](https://github.com/KohaSuomi/koha-plugin-report-services/assets/18394834/2e736ca5-09c7-4dbc-94e4-ec87c6a7ec9a)

Esimerkissä asiakas-ID 38715, joka siis on API-käyttäjätunnus, jolle on luotu ja lähetetty API-avaimet rajapintaan pääsyä varten, saa ajaa raportit raportti-id:llä 1, 52 ja 53.

# Lainadatan koostaminen skriptillä
 
Raportterilla on mahdollista koostaa lainadataa suoraan tietokannasta. Tämä tehdään ajamalla skripti `collect_report_data.pl`:

`perl collect_report_data.pl /var/spool/koha/reportservice/ -p /etc/koha/report-service-config.yaml --json -v --confirm`

Ajo koostaa JSON-muotoisen datapaketin, joka sisältää kaikki kannasta löytyvät aktiiviset niteet sekä niihin liittyvän sen hetkisen lainadatan. Datapaketti paketoidaan zip-tiedostoon, joka muodostetaan skriptiin parametroituun tiedostopolkuun ja lähetetään automaattisesti `report-service-config.yaml` tiedostoon määritettyyn osoitteeseen. LÄhetystapana käytetään SFTP:tä.