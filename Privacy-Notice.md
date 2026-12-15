# Privacy Notice

FinSL Recognition System · Version 1.5 · 2026-12-15

*Suomeksi alla.*

This notice describes how the FinSL Recognition System project processes personal data in sign language video, under Articles 13 and 14 of the EU General Data Protection Regulation (GDPR).

## 1. Controller

Timotej Kovacic, maintainer of the FinSL Recognition System project.
Contact: timotej@kovacic.pro

## 2. Project and purpose

The project develops open-source software that recognises Finnish Sign Language (FinSL) signs and fingerspelled letters from an ordinary camera. Personal data is processed to train and evaluate recognition models and to measure their accuracy for people whose signing was not used in training.

## 3. Personal data and its sources

| Data | Source | Who it concerns |
| --- | --- | --- |
| Video of signers; annotations and translations; signer codes; background information given by the signers (age group, gender, region of residence, handedness) | Corpus of Finnish Sign Language (CFinSL), public elicited narratives parts 1 and 2, University of Jyväskylä, distributed by the Language Bank of Finland under CC BY-NC-SA 4.0 | Signers recorded in the corpus |
| Dictionary video of signers | Suomen Signbank (CC BY-NC-SA 4.0); with the rights holder's permission, the Suvi dictionary and the S-pot benchmark of the Finnish Association of the Deaf | Signers shown in the dictionaries |
| Video of people making single signs, with each page's sign name and its handshape and place categories | SignWiki Suomi (finsl.signwiki.org; operated by SHH, Iceland, Finnish site maintained by the Finnish Association of the Deaf), videos hosted on YouTube, licensed under its terms for non-commercial use under a Creative Commons licence | People shown in those videos |
| Video and captions of people signing in Finnish, Finland-Swedish and Swedish Sign Language; only landmarks and captions are kept, and the videos are deleted after the landmarks are computed | Public YouTube videos named in the public video list of YouTube-SL-25 (Tanzer and Zhang 2024) | People shown in those videos |
| Video of people making single signs of American Sign Language, used only on the controller's own computers | ASL Citizen (Desai et al. 2023), Microsoft Research, under the Microsoft Research License Terms for non-commercial research | Signers shown in the dataset |
| Video of people making single signs of Russian Sign Language | Slovo (Kapitanov et al. 2023), SberDevices, under its public licence with attribution | Signers shown in the dataset |
| Body, hand and face landmark coordinates of people making single signs of American Sign Language; landmark files only, no video; used to pretrain the sign model's starting weights | Google Isolated Sign Language Recognition (Kaggle asl-signs), from PopSign ASL v1.0; Georgia Institute of Technology, Rochester Institute of Technology, Google; CC BY 4.0 | Signers recorded in the dataset |
| Video of people talking and gesturing in public lectures, political speeches and one clinical role-play interview, used as examples of people who are not signing | GESRes (Gesture Exploration and Synthesis Resource; Hensel, Cheng and Marsella 2025, Scientific Data, doi:10.1038/s41597-025-06020-6), OSF doi:10.17605/OSF.IO/9ZKFM, CC BY-NC-SA 4.0; only the videos the dataset licenses for reuse; only landmarks are derived, processed on the same computers | Speakers shown in those videos |
| Body, hand and face landmark coordinates computed from that video | Derived by the project | The same signers |
| Live test recordings: landmark points of the body, hands and face of volunteer fluent signers, recorded at a webcam while they make single signs shown to them; used only to test the accuracy of the recognition system, never to train models | Recorded by the project with each signer's consent, given on screen before the recording starts; no video or image is stored; each signer is identified by a code, not a name, and no list linking codes to names is kept | Signers who agree to take part |
| Landmark recordings of letter samples: landmark points of the body, hands and face of volunteers who make the letters of the manual alphabet at a webcam; used to train the letter recognition model | Recorded by the project with each person's consent, given on screen before the recording starts; no video or image is stored; each person is identified by a code, not a name, and no list linking codes to names is kept | People who agree to take part |

The project collects no names or contact details of the people in the corpus or dictionaries, and no information about them beyond what the sources above contain. It does not use the data to identify people, recognise emotions or infer personal characteristics.

## 4. Legal basis

- Data from the public sources in section 3: the controller's legitimate interest in developing and evaluating sign language recognition (GDPR Article 6(1)(f)). The signers in the corpus have given their explicit consent to publication of the data under CC BY-NC-SA 4.0 and to its processing by users in any country; the processing stays within those terms and does not identify anyone.
- Live test recordings and letter samples: the person's consent (Article 6(1)(a)), which can be withdrawn at any time by contacting the controller. The recording is then deleted. Because test signers and people who gave letter samples are identified only by a code, a person who withdraws gives their code. Samples of a person who withdraws are deleted and are not used in models trained after that; a model that was already trained and published is not changed.

Landmarks are not used to identify people and are therefore not processed as biometric data within the meaning of Article 9.

## 5. Recipients and transfers

Video is processed only on the controller's own computers in the European Union. Landmarks and annotations derived from the public sources in section 3 (every row except ASL Citizen, the live test recordings and the letter samples) may also be analysed in a private cloud workspace that a service provider (Anthropic) operates for the controller; they are not shared with anyone else and are not published. Model training may also run on rented GPU servers of Modal Labs, Inc. (modal.com); only landmark coordinates and annotations from those public sources, and model weights, are sent there. Video, ASL Citizen data, live test recordings, letter samples and demo sessions are never sent there. ASL Citizen data, live test recordings and letter samples are processed only on the controller's own computers in the European Union and are not transferred outside the EU or EEA. Published software and trained model files contain no video and no landmarks from the corpus, the dictionaries, the test recordings or the letter samples. The letter recognition model trained on letter samples is published.

## 6. Retention

Data from the public sources in section 3, and landmarks derived from it, are kept while the project uses them under the terms of their licences and are deleted when that use ends or the licence no longer allows it. Live test recordings are kept while the system versions tested on them are maintained, and are deleted when the person withdraws consent or the project ends, whichever comes first. Letter samples are kept until the person withdraws consent or the project ends.

## 7. Your rights

You have the right to request access to, rectification or erasure of your personal data, to restrict or object to its processing, and to withdraw consent where processing is based on consent. Because the project holds no names or contact details of the people in the corpus, it may need information from you to find the data that concerns you (Article 11). Requests go to the contact in section 1.

You have the right to lodge a complaint with the Data Protection Ombudsman of Finland, [tietosuoja.fi](https://tietosuoja.fi/en/home).

## 8. Changes

Changes to this notice are published on this page with a new version number and date.

---

# Tietosuojailmoitus

FinSL Recognition System · Versio 1.5 · 15.12.2026

Tässä ilmoituksessa kerrotaan, miten FinSL Recognition System -hanke käsittelee viittomakielisessä videossa olevia henkilötietoja EU:n yleisen tietosuoja-asetuksen 13 ja 14 artiklan mukaisesti.

## 1. Rekisterinpitäjä

Timotej Kovacic, FinSL Recognition System -hankkeen ylläpitäjä.
Yhteystieto: timotej@kovacic.pro

## 2. Hanke ja käsittelyn tarkoitus

Hanke kehittää avoimen lähdekoodin ohjelmistoa, joka tunnistaa suomalaisen viittomakielen viittomia ja sormitettuja kirjaimia tavallisen kameran kuvasta. Henkilötietoja käsitellään tunnistusmallien kouluttamiseen ja arviointiin sekä niiden tarkkuuden mittaamiseen henkilöillä, joiden viittomista ei ole käytetty koulutuksessa.

## 3. Henkilötiedot ja niiden lähteet

| Tiedot | Lähde | Keitä tiedot koskevat |
| --- | --- | --- |
| Viittojien video; annotaatiot ja käännökset; viittojakoodit; viittojien antamat taustatiedot (ikäryhmä, sukupuoli, asuinalue, kätisyys) | Suomen viittomakielten korpus (CFinSL), julkiset kerronta-aineistot osat 1 ja 2, Jyväskylän yliopisto, Kielipankin jakelema, CC BY-NC-SA 4.0 | Korpukseen tallennetut viittojat |
| Sanakirjojen viittojavideot | Suomen Signbank (CC BY-NC-SA 4.0); oikeudenhaltijan luvalla Kuurojen Liiton Suvi-sanakirja ja S-pot-aineisto | Sanakirjoissa esiintyvät viittojat |
| Video yksittäisiä viittomia viittovista ihmisistä sekä kunkin sivun viittoman nimi ja sen käsimuoto- ja paikkaluokat | SignWiki Suomi (finsl.signwiki.org; ylläpitäjä SHH, Islanti, suomenkielisen sivuston ylläpitäjä Kuurojen Liitto), videot YouTubessa, sen ehtojen mukaisesti ei-kaupalliseen käyttöön Creative Commons -lisenssillä | Videoissa esiintyvät henkilöt |
| Video ja tekstitykset ihmisistä, jotka viittovat suomalaista, suomenruotsalaista tai ruotsalaista viittomakieltä; vain maamerkit ja tekstitykset säilytetään, ja videot poistetaan maamerkkien laskemisen jälkeen | Julkiset YouTube-videot, jotka on nimetty YouTube-SL-25-aineiston julkisessa videoluettelossa (Tanzer ja Zhang 2024) | Videoissa esiintyvät henkilöt |
| Video amerikkalaisen viittomakielen yksittäisiä viittomia viittovista ihmisistä; käsitellään vain rekisterinpitäjän omilla tietokoneilla | ASL Citizen (Desai ym. 2023), Microsoft Research, Microsoft Research License Terms -ehtojen mukaisesti ei-kaupalliseen tutkimukseen | Aineistossa esiintyvät viittojat |
| Video venäläisen viittomakielen yksittäisiä viittomia viittovista ihmisistä | Slovo (Kapitanov ym. 2023), SberDevices, sen julkisen lisenssin mukaisesti nimeä mainiten | Aineistossa esiintyvät viittojat |
| Amerikkalaisen viittomakielen yksittäisiä viittomia viittovien ihmisten kehon, käsien ja kasvojen maamerkkikoordinaatit; vain maamerkkitiedostot, ei videota; käytetään viittomamallin lähtöpainojen esikouluttamiseen | Google Isolated Sign Language Recognition (Kaggle asl-signs), PopSign ASL v1.0 -aineistosta; Georgia Institute of Technology, Rochester Institute of Technology, Google; CC BY 4.0 | Aineistoon tallennetut viittojat |
| Julkisten luentojen, poliittisten puheiden ja yhden kliinisen roolipelihaastattelun video puhuvista ja elehtivistä ihmisistä; käytetään esimerkkeinä ihmisistä, jotka eivät viito | GESRes (Gesture Exploration and Synthesis Resource; Hensel, Cheng ja Marsella 2025, Scientific Data, doi:10.1038/s41597-025-06020-6), OSF doi:10.17605/OSF.IO/9ZKFM, CC BY-NC-SA 4.0; vain videot, joiden uudelleenkäytön aineisto lisensoi; niistä johdetaan vain maamerkit, käsittely samoilla tietokoneilla | Videoissa esiintyvät puhujat |
| Videosta lasketut kehon, käsien ja kasvojen maamerkkikoordinaatit | Hankkeen johtamat tiedot | Samat viittojat |
| Testitallenteet: vapaaehtoisten sujuvasti viittovien henkilöiden kehon, käsien ja kasvojen maamerkkipisteet, jotka tallennetaan verkkokameralla heidän viittoessaan heille näytettyjä yksittäisiä viittomia; käytetään vain tunnistusjärjestelmän tarkkuuden testaamiseen, ei koskaan mallien kouluttamiseen | Hankkeen tallentamat, kunkin viittojan näytöllä ennen tallennuksen alkua antamalla suostumuksella; videota tai kuvaa ei tallenneta; viittoja tunnistetaan koodilla, ei nimellä, eikä koodeja nimiin yhdistävää luetteloa pidetä | Osallistumaan suostuneet viittojat |
| Kirjainnäytteiden maamerkkitallenteet: vapaaehtoisten kehon, käsien ja kasvojen maamerkkipisteet, jotka tallennetaan verkkokameralla heidän viittoessaan sormiaakkosten kirjaimia; käytetään kirjaintunnistusmallin kouluttamiseen | Hankkeen tallentamat, kunkin henkilön näytöllä ennen tallennuksen alkua antamalla suostumuksella; videota tai kuvaa ei tallenneta; henkilö tunnistetaan koodilla, ei nimellä, eikä koodeja nimiin yhdistävää luetteloa pidetä | Osallistumaan suostuneet henkilöt |

Hanke ei kerää korpuksessa tai sanakirjoissa esiintyvien henkilöiden nimiä tai yhteystietoja eikä muita tietoja heistä kuin edellä mainituissa lähteissä olevat. Tietoja ei käytetä henkilöiden tunnistamiseen, tunteiden tunnistamiseen eikä henkilökohtaisten ominaisuuksien päättelyyn.

## 4. Käsittelyn oikeusperuste

- Kohdan 3 julkisista lähteistä saadut tiedot: rekisterinpitäjän oikeutettu etu kehittää ja arvioida viittomakielen tunnistusta (tietosuoja-asetuksen 6 artiklan 1 kohdan f alakohta). Korpuksen viittojat ovat antaneet nimenomaisen suostumuksensa aineiston avoimeen julkaisemiseen CC BY-NC-SA 4.0 -lisenssillä ja sen käsittelyyn missä maassa tahansa; käsittely pysyy näiden ehtojen rajoissa eikä ketään tunnisteta.
- Testitallenteet ja kirjainnäytteet: henkilön suostumus (6 artiklan 1 kohdan a alakohta), jonka voi peruuttaa milloin tahansa ottamalla yhteyttä rekisterinpitäjään. Tallenne poistetaan tällöin. Koska testiviittojat ja kirjainnäytteitä antaneet henkilöt tunnistetaan vain koodilla, suostumuksensa peruuttava henkilö ilmoittaa koodinsa. Suostumuksensa peruuttaneen henkilön näytteet poistetaan, eikä niitä käytetä sen jälkeen koulutettavissa malleissa; jo koulutettuun ja julkaistuun malliin ei tehdä muutoksia.

Maamerkkejä ei käytetä henkilöiden tunnistamiseen, joten niitä ei käsitellä 9 artiklassa tarkoitettuina biometrisinä tietoina.

## 5. Vastaanottajat ja siirrot

Videota käsitellään vain rekisterinpitäjän omilla tietokoneilla Euroopan unionissa. Kohdan 3 julkisista lähteistä (kaikki rivit paitsi ASL Citizen, testitallenteet ja kirjainnäytteet) johdettuja maamerkkejä ja annotaatioita voidaan lisäksi analysoida yksityisessä pilvityötilassa, jota palveluntarjoaja (Anthropic) ylläpitää rekisterinpitäjän lukuun; niitä ei luovuteta muille eikä julkaista. Malleja voidaan lisäksi kouluttaa Modal Labs, Inc:n (modal.com) vuokratuilla GPU-palvelimilla; sinne lähetetään vain näistä julkisista lähteistä johdettuja maamerkkikoordinaatteja ja annotaatioita sekä mallien painoja. Videota, ASL Citizen -aineistoa, testitallenteita, kirjainnäytteitä ja demoistuntoja ei koskaan lähetetä sinne. ASL Citizen -aineistoa, testitallenteita ja kirjainnäytteitä käsitellään vain rekisterinpitäjän omilla tietokoneilla Euroopan unionissa, eikä niitä siirretä EU:n tai ETA:n ulkopuolelle. Julkaistu ohjelmisto ja koulutetut mallitiedostot eivät sisällä korpuksen, sanakirjojen, testitallenteiden tai kirjainnäytteiden videota eikä maamerkkejä. Kirjainnäytteillä koulutettu kirjaintunnistusmalli julkaistaan.

## 6. Säilytysaika

Kohdan 3 julkisista lähteistä saadut tiedot sekä niistä johdetut maamerkit säilytetään niin kauan kuin hanke käyttää niitä lisenssiensä ehtojen mukaisesti, ja ne poistetaan, kun käyttö päättyy tai lisenssi ei sitä enää salli. Testitallenteet säilytetään niin kauan kuin niillä testattuja järjestelmän versioita ylläpidetään, ja ne poistetaan, kun henkilö peruuttaa suostumuksensa tai hanke päättyy, sen mukaan kumpi tapahtuu ensin. Kirjainnäytteet säilytetään, kunnes henkilö peruuttaa suostumuksensa tai hanke päättyy.

## 7. Oikeutesi

Sinulla on oikeus pyytää pääsyä tietoihisi, niiden oikaisemista tai poistamista, rajoittaa niiden käsittelyä tai vastustaa sitä sekä peruuttaa suostumuksesi, kun käsittely perustuu suostumukseen. Koska hankkeella ei ole korpuksessa esiintyvien henkilöiden nimiä tai yhteystietoja, se voi tarvita sinulta tietoja löytääkseen sinua koskevat tiedot (11 artikla). Pyynnöt lähetetään kohdassa 1 mainittuun yhteystietoon.

Sinulla on oikeus tehdä valitus tietosuojavaltuutetulle, [tietosuoja.fi](https://tietosuoja.fi).

## 8. Muutokset

Tähän ilmoitukseen tehdyt muutokset julkaistaan tällä sivulla uudella versionumerolla ja päivämäärällä.
