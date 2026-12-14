# Privacy Notice

FinSL Recognition System · Version 1.3 · 2026-12-14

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
| Video of people talking and gesturing in public lectures, political speeches and one clinical role-play interview, used as examples of people who are not signing | GESRes (Gesture Exploration and Synthesis Resource; Hensel, Cheng and Marsella 2025, Scientific Data, doi:10.1038/s41597-025-06020-6), OSF doi:10.17605/OSF.IO/9ZKFM, CC BY-NC-SA 4.0; only the videos the dataset licenses for reuse; only landmarks are derived, processed on the same computers | Speakers shown in those videos |
| Body, hand and face landmark coordinates computed from that video | Derived by the project | The same signers |
| Live test recordings: landmark points of the body, hands and face of volunteer fluent signers, recorded at a webcam while they make single signs shown to them; used only to test the accuracy of the recognition system, never to train models | Recorded by the project with each signer's consent, given on screen before the recording starts; no video or image is stored; each signer is identified by a code, not a name, and no list linking codes to names is kept | Signers who agree to take part |
| Landmark recordings of letter samples: landmark points of the body, hands and face of volunteers who make the letters of the manual alphabet at a webcam; used to train the letter recognition model | Recorded by the project with each person's consent, given on screen before the recording starts; no video or image is stored; each person is identified by a code, not a name, and no list linking codes to names is kept | People who agree to take part |

The project collects no names or contact details of the people in the corpus or dictionaries, and no information about them beyond what the sources above contain. It does not use the data to identify people, recognise emotions or infer personal characteristics.

## 4. Legal basis

- Corpus, dictionary and GESRes data: the controller's legitimate interest in developing and evaluating sign language recognition (GDPR Article 6(1)(f)). The signers in the corpus have given their explicit consent to publication of the data under CC BY-NC-SA 4.0 and to its processing by users in any country; the processing stays within those terms and does not identify anyone.
- Live test recordings and letter samples: the person's consent (Article 6(1)(a)), which can be withdrawn at any time by contacting the controller. The recording is then deleted. Because test signers and people who gave letter samples are identified only by a code, a person who withdraws gives their code. Samples of a person who withdraws are deleted and are not used in models trained after that; a model that was already trained and published is not changed.

Landmarks are not used to identify people and are therefore not processed as biometric data within the meaning of Article 9.

## 5. Recipients and transfers

Video and landmarks are processed only on the controller's own computers in the European Union. They are not shared, published or transferred outside the EU or EEA. Published software and trained model files contain no video and no landmarks from the corpus, the dictionaries, the test recordings or the letter samples. The letter recognition model trained on letter samples is published.

## 6. Retention

Corpus, dictionary and GESRes data, and landmarks derived from them, are kept while the project uses them under the terms of their licences and are deleted when that use ends or the licence no longer allows it. Live test recordings are kept while the system versions tested on them are maintained, and are deleted when the person withdraws consent or the project ends, whichever comes first. Letter samples are kept until the person withdraws consent or the project ends.

## 7. Your rights

You have the right to request access to, rectification or erasure of your personal data, to restrict or object to its processing, and to withdraw consent where processing is based on consent. Because the project holds no names or contact details of the people in the corpus, it may need information from you to find the data that concerns you (Article 11). Requests go to the contact in section 1.

You have the right to lodge a complaint with the Data Protection Ombudsman of Finland, [tietosuoja.fi](https://tietosuoja.fi/en/home).

## 8. Changes

Changes to this notice are published on this page with a new version number and date.

---

# Tietosuojailmoitus

FinSL Recognition System · Versio 1.3 · 14.12.2026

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
| Julkisten luentojen, poliittisten puheiden ja yhden kliinisen roolipelihaastattelun video puhuvista ja elehtivistä ihmisistä; käytetään esimerkkeinä ihmisistä, jotka eivät viito | GESRes (Gesture Exploration and Synthesis Resource; Hensel, Cheng ja Marsella 2025, Scientific Data, doi:10.1038/s41597-025-06020-6), OSF doi:10.17605/OSF.IO/9ZKFM, CC BY-NC-SA 4.0; vain videot, joiden uudelleenkäytön aineisto lisensoi; niistä johdetaan vain maamerkit, käsittely samoilla tietokoneilla | Videoissa esiintyvät puhujat |
| Videosta lasketut kehon, käsien ja kasvojen maamerkkikoordinaatit | Hankkeen johtamat tiedot | Samat viittojat |
| Testitallenteet: vapaaehtoisten sujuvasti viittovien henkilöiden kehon, käsien ja kasvojen maamerkkipisteet, jotka tallennetaan verkkokameralla heidän viittoessaan heille näytettyjä yksittäisiä viittomia; käytetään vain tunnistusjärjestelmän tarkkuuden testaamiseen, ei koskaan mallien kouluttamiseen | Hankkeen tallentamat, kunkin viittojan näytöllä ennen tallennuksen alkua antamalla suostumuksella; videota tai kuvaa ei tallenneta; viittoja tunnistetaan koodilla, ei nimellä, eikä koodeja nimiin yhdistävää luetteloa pidetä | Osallistumaan suostuneet viittojat |
| Kirjainnäytteiden maamerkkitallenteet: vapaaehtoisten kehon, käsien ja kasvojen maamerkkipisteet, jotka tallennetaan verkkokameralla heidän viittoessaan sormiaakkosten kirjaimia; käytetään kirjaintunnistusmallin kouluttamiseen | Hankkeen tallentamat, kunkin henkilön näytöllä ennen tallennuksen alkua antamalla suostumuksella; videota tai kuvaa ei tallenneta; henkilö tunnistetaan koodilla, ei nimellä, eikä koodeja nimiin yhdistävää luetteloa pidetä | Osallistumaan suostuneet henkilöt |

Hanke ei kerää korpuksessa tai sanakirjoissa esiintyvien henkilöiden nimiä tai yhteystietoja eikä muita tietoja heistä kuin edellä mainituissa lähteissä olevat. Tietoja ei käytetä henkilöiden tunnistamiseen, tunteiden tunnistamiseen eikä henkilökohtaisten ominaisuuksien päättelyyn.

## 4. Käsittelyn oikeusperuste

- Korpus-, sanakirja- ja GESRes-aineistot: rekisterinpitäjän oikeutettu etu kehittää ja arvioida viittomakielen tunnistusta (tietosuoja-asetuksen 6 artiklan 1 kohdan f alakohta). Korpuksen viittojat ovat antaneet nimenomaisen suostumuksensa aineiston avoimeen julkaisemiseen CC BY-NC-SA 4.0 -lisenssillä ja sen käsittelyyn missä maassa tahansa; käsittely pysyy näiden ehtojen rajoissa eikä ketään tunnisteta.
- Testitallenteet ja kirjainnäytteet: henkilön suostumus (6 artiklan 1 kohdan a alakohta), jonka voi peruuttaa milloin tahansa ottamalla yhteyttä rekisterinpitäjään. Tallenne poistetaan tällöin. Koska testiviittojat ja kirjainnäytteitä antaneet henkilöt tunnistetaan vain koodilla, suostumuksensa peruuttava henkilö ilmoittaa koodinsa. Suostumuksensa peruuttaneen henkilön näytteet poistetaan, eikä niitä käytetä sen jälkeen koulutettavissa malleissa; jo koulutettuun ja julkaistuun malliin ei tehdä muutoksia.

Maamerkkejä ei käytetä henkilöiden tunnistamiseen, joten niitä ei käsitellä 9 artiklassa tarkoitettuina biometrisinä tietoina.

## 5. Vastaanottajat ja siirrot

Videota ja maamerkkejä käsitellään vain rekisterinpitäjän omilla tietokoneilla Euroopan unionissa. Niitä ei luovuteta, julkaista eikä siirretä EU:n tai ETA:n ulkopuolelle. Julkaistu ohjelmisto ja koulutetut mallitiedostot eivät sisällä korpuksen, sanakirjojen, testitallenteiden tai kirjainnäytteiden videota eikä maamerkkejä. Kirjainnäytteillä koulutettu kirjaintunnistusmalli julkaistaan.

## 6. Säilytysaika

Korpus-, sanakirja- ja GESRes-aineistot sekä niistä johdetut maamerkit säilytetään niin kauan kuin hanke käyttää niitä lisenssiensä ehtojen mukaisesti, ja ne poistetaan, kun käyttö päättyy tai lisenssi ei sitä enää salli. Testitallenteet säilytetään niin kauan kuin niillä testattuja järjestelmän versioita ylläpidetään, ja ne poistetaan, kun henkilö peruuttaa suostumuksensa tai hanke päättyy, sen mukaan kumpi tapahtuu ensin. Kirjainnäytteet säilytetään, kunnes henkilö peruuttaa suostumuksensa tai hanke päättyy.

## 7. Oikeutesi

Sinulla on oikeus pyytää pääsyä tietoihisi, niiden oikaisemista tai poistamista, rajoittaa niiden käsittelyä tai vastustaa sitä sekä peruuttaa suostumuksesi, kun käsittely perustuu suostumukseen. Koska hankkeella ei ole korpuksessa esiintyvien henkilöiden nimiä tai yhteystietoja, se voi tarvita sinulta tietoja löytääkseen sinua koskevat tiedot (11 artikla). Pyynnöt lähetetään kohdassa 1 mainittuun yhteystietoon.

Sinulla on oikeus tehdä valitus tietosuojavaltuutetulle, [tietosuoja.fi](https://tietosuoja.fi).

## 8. Muutokset

Tähän ilmoitukseen tehdyt muutokset julkaistaan tällä sivulla uudella versionumerolla ja päivämäärällä.
