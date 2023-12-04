# Raportterin rajapinnan konfigurointi

Raportterin konfigurointiin vaaditaan käyttäjältä configure plugins-oikeus. Raportteri-liitännäisen konfigurointi tehdään Kohan työkalut-> liitännäiset-näkymästä klikkaamallaa Raportteri-pluginin Toiminnot-nappia ja valitsemalla "Määrittely".

Raportterin asetuksiin muokataan YAML-muodossa API-käyttäjän asiakas-ID/borrowernumber ja Kohan raporttien ID-numerot, joita käyttäjä saa ajaa raportterin rajapinnan kautta:

![image](https://github.com/KohaSuomi/koha-plugin-report-services/assets/18394834/2e736ca5-09c7-4dbc-94e4-ec87c6a7ec9a)

Esimerkissä asiakas-ID 38715, joka siis on API-käyttäjätunnus, jolle on luotu ja lähetetty API-avaimet rajapintaan pääsyä varten, saa ajaa raportit raportti-id:llä 1, 52 ja 53.
