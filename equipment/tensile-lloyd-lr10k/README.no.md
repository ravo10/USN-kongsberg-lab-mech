# Lloyd LR 10K – Universal strekkmaskin

> **English version:** [README.md](README.md) · **Hurtigkort (A4, til laminering ved maskinen):** [norsk](quick-card-no.pdf) · [engelsk](quick-card-en.pdf)

Lloyd LR 10K (1990-tallet, 10 kN) brukes til strekk-, trykk- og trepunkts bøyeprøving, blant annet i TSM2370 Lab 1 (aksial strekktesting av aluminium med optisk ekstensometer).

Maskinen styres fra en PC med **LR 10K Control Software**, som har eget repository og egen dokumentasjon: [ravo10/lr10k-2027](https://github.com/ravo10/lr10k-2027). Dokumentasjonen der er på engelsk; det viktigste står på norsk under. Siden følger **versjon 2.1.0** (desember 2026).

![Figur 1: Lloyd LR 10K med nummererte deler](images/01-lr10k-front.jpg)

*Figur 1. Lloyd LR 10K med kamera-ekstensometeret. Numrene stemmer med tabellen.*

| Nr. | Del | Funksjon |
| --- | --- | --- |
| 1 | Lastcelle | Måler kraften (opptil 10 kN). |
| 2 | Travers | Går opp og ned og trekker i prøven. |
| 3 | Øvre klemme | Holder toppen av prøven. |
| 4 | Nedre klemme | Holder bunnen av prøven. |
| 5 | Kamera (optisk ekstensometer) | Filmer de to grønne prikkene på prøven, på en 3D-printet holder. |
| 6 | **STOP-knapp** | Maskinens egen nødstopp (rød, på foten, til høyre). Trykk for å stoppe alt. |

> **Merknad på maskinen:** *«Maskin viser ca. 2 % mer 'Load' enn hva som faktisk ytes»* (Tinius Olsen, service 11.3.2022). Husk dette når du sammenligner krefter og fasthet med litteraturverdier.

**Brukes i:** [TSM2370 Lab 1 – Axial tensile testing and strain measurement accuracy](../../labs/tsm2370-materialteknikk/README.md#lab-1--axial-tensile-testing-and-strain-measurement-accuracy)

## Sikkerhet (kortversjon)

- En strekkmaskin kan klemme fingre, og prøver kan ryke voldsomt. **Hold hendene unna klemmene** når traversen kan gå.
- **Kjenn maskinens egen STOP-knapp** (rød, på foten, til høyre, nr. 6 i figur 1) og ha den innen rekkevidde under hver test. *Stop* (F1) i programmet virker bare når PC-en, kabelen og programmet virker.
- **Bruk vernebriller**, særlig ved sprø prøver og kompositter.
- **Avlast før du tar ut prøven:** *Return to zero point* (F5).
- Sperren på 50 N (når traversen kjøres uten test) og lastgrensen virker gjennom programmet. De er en ekstra sikring, ikke en erstatning for maskinens egne grenser eller for å følge med på testen.
- Sjekk resultatene før du bruker dem. Programmet er et studentprosjekt ved USN, ikke laget eller støttet av Lloyd Instruments eller AMETEK.

Hele sikkerhetsavsnittet (engelsk) står i [programvarens README](https://github.com/ravo10/lr10k-2027#safety).

## Slik kjører du en strekktest

Tallene følger *Quick start* i programvarens README og hurtigkortet.

**1. Koble til.** Slå på maskinen, sett i seriekabelen (via USB-serieadapteren) og start programmet. *PC Config.* → velg COM-porten til LR 10K → *Connect PC*. Status vises til høyre i menylinjen.

**2. Still inn testen.** I *Settings*: strekk eller trykk, test- og kjørehastighet, prøvens mål (tykkelse og bredde, eller diameter, og målelengde L0), enheter og lastgrense. Trykk **Apply to LR 10K**. Velg mappe for resultatene: *File* → *Specify Storage Folder*.

**Testhastighet:** standard er **5 mm/min**. Maskinen sender omtrent 10 målinger i sekundet, så et stivt materiale (metall) som trekkes fort, går gjennom den rette, elastiske delen på et øyeblikk, og da blir E-modulen og flytegrensen upålitelige. Vil du ha en pålitelig E-modul, bruk lav hastighet (standardene bruker omtrent 1 mm/min). For bare strekkfastheten (UTS) går det greit fortere.

**3. Spenn fast prøven.** Kjør traversen med *Up*/*Down* (F2/F3, hold F4 for fort) til prøven sitter i begge klemmene **uten last**. Trykk **Set zero point** (F6).

**4. Optisk ekstensometer** (hopp over uten kamera):

- To runde, grønne prikker (Ø5 mm, #00FF00, matt papir) **50 mm fra hverandre** på prøvens senterlinje, satt på med plasseringsmalen (versjon 2) og limt flatt. Begge prikkene skal være innenfor den parallelle delen av prøven, litt unna skuldrene.
- *View* → *Extensometer*, slå på kameraet, trykk **Pick from image** og klikk midt på en prikk. Hvite eller svarte prikker har ingen farge å velge: bruk knappene **White** eller **Black** i stedet (hvite prikker på mørk prøve, svarte på lys).
- Skriv inn **L0** = målt avstand mellom prikkene. *Tracking* skal vise **2 markers**.
- Jevnt lys, ingen refleksjoner, og ikke rør kameraet eller holderen under testen. Mistes prikkene i et halvt sekund, settes testen på pause, og en melding spør: **End test** (prøven har røket) eller **Keep paused** (få begge prikkene sporet igjen, og fortsett med F7).

**5. Kjør testen.** **Start Test** (F7). Er testhastigheten over 5 mm/min, spør programmet først: *Start at 5 mm/min*, *Start at* den valgte hastigheten (greit for strekkfastheten), eller *Cancel*. *Pause* (F9) og fortsett (F7) ved behov, **End Test** (F8) etter brudd. Testen stopper også selv ved lastgrensen.

**6. Sjekk resultatene.** Programmet plasserer UTS, grensene for E-modulen og flytegrensen (Rp0,2) automatisk. Se over dem, og flytt eller legg til punkter med Ctrl+klikk. Beregn materialegenskapene i *Calculator* for å se grafen for sann spenning. Uten ekstensometer blir E-modulen for lav, fordi maskinen og klemmene også strekkes. Står det en advarsel over grafen om at testen gikk for fort for en pålitelig E-modul (færre enn 10 målinger mellom E-modulgrensene), kjør neste test med lavere hastighet.

**7. Lagre.** Ctrl+S lagrer testen (`.lr10k`, kan åpnes igjen) og Excel-boken (`.xlsx`).

**8. Avslutt.** *Return to zero point* (F5), ta ut prøven, og *+ New Test* for neste prøve.

## Hurtigtaster

| Tast | Uten test | Under test | Testen på pause |
| --- | --- | --- | --- |
| F1 | Stopp traversen | | |
| F2 / F3 | Opp / ned | | |
| F4 (hold) | Fort, i retningen til F2/F3 | | |
| F5 | Tilbake til nullpunktet | | |
| F6 | Sett nullpunkt | | |
| F7 | Start test | | Fortsett testen |
| F8 | | Avslutt test | Avslutt test |
| F9 | | Pause | |

Ctrl+S lagrer, Ctrl+O åpner en test, og Ctrl+Z fjerner det siste punktet du satte.

## Feilsøking

| Problem | Prøv dette |
| --- | --- |
| *Start Test* er grå | Hold musepekeren over knappen: verktøytipset sier hva som mangler. |
| Kobler ikke til | Sjekk kabelen og COM-porten. *Disconnect COM* og koble til igjen. |
| «Connection lost» | Adapteren er dratt ut eller driveren startet på nytt. Sett den i igjen og trykk *Reconnect*. |
| Advarsel: testen gikk for fort for en pålitelig E-modul | For få målinger på den rette delen av kurven. Kjør neste prøve med lavere testhastighet (omtrent 1–5 mm/min for metall). Strekkfastheten er fortsatt gyldig. |
| Testen ble satt på pause og spør *End test* / *Keep paused* | Ekstensometeret mistet prikkene. Har prøven røket: *End test*. Ellers: *Keep paused*, få begge prikkene sporet igjen, og fortsett med F7. |
| Ekstensometeret finner bare 1 prikk | *Pick from image* på en prikk igjen med prøven på plass og laboratorielyset på. Jevnere lys, og sjekk at begge prikkene er i bildet. |
| E-modulen er for lav | Normalt uten ekstensometer: maskinen og klemmene strekkes også. Bruk ekstensometeret når du trenger E-modulen. |

## Her finner du mer (engelsk)

| Du vil … | Les |
| --- | --- |
| Få oversikt over programmet og laste det ned | [LR 10K Control Software – README](https://github.com/ravo10/lr10k-2027#readme) |
| Kjøre en test trinn for trinn (oppsett, hurtigtaster, punkter, lagring, problemer) | [Brukerveiledning](https://github.com/ravo10/lr10k-2027/blob/main/docs/index.md) |
| Lage og sette på ekstensometerprikkene | [Markørveiledning](https://github.com/ravo10/lr10k-2027/blob/main/docs/extensometer-markers.md) |
| Sette opp webkamera-ekstensometeret og den 3D-printede holderen | [Foreslått ekstensometeroppsett](https://github.com/ravo10/lr10k-2027/blob/main/docs/extensometer-setup.md) |
| Forstå Excel-rapporten | [Brukerveiledning – Saving](https://github.com/ravo10/lr10k-2027/blob/main/docs/index.md#saving-a-successfully-completed-test--excel) |
| Velge testhastighet, ekstensometer eller ikke, hakkede prøver | I programmet: *Help* › *Test conditions*, og [brukerveiledningen](https://github.com/ravo10/lr10k-2027/blob/main/docs/index.md#after-completing-a-test) |
| Se et eksempel på en hel test (3D-printet PLA-prøve, med bilder, Excel og videoer) | [Markørveiledning – eksempel](https://github.com/ravo10/lr10k-2027/blob/main/docs/extensometer-markers.md#example-an-fdm-3d-printed-pla-specimen) |
| Øve uten maskinen | I programmet: *GUI Settings* › *LR 10K Simulation* › *Activate* |
