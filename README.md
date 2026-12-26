# Pamatyk

[English below](#english)

Pamatyk – kuriama nemokama programėlė, kuri Lietuvos Respublikos Seimo atvirus duomenis pateikia paprastai ir suprantamai. Tai nepriklausomas projektas, nesusijęs su Seimu ar jo kanceliarija.

Šioje saugykloje skelbiami programėlės naudojami duomenys.

## Apie automatines užklausas (PamatykBot)

Jei šią nuorodą radote savo serverio žurnale, užklausas siuntė mūsų programa `PamatykBot`.

- Kartą per naktį ji perskaito naujus duomenis iš `apps.lrs.lt`: siunčia po vieną užklausą, ne dažniau kaip kas 2 sekundes.
- Nuo 2026 m. gruodžio 25 d. ji vieną kartą perskaito 2020–2024 m. kadencijos duomenis: iš viso apie 12 000 užklausų, po vieną, ne dažniau kaip kas 2 sekundes. Baigusi daugiau jų neprašys.
- Ji laikosi `robots.txt` taisyklių. Šiuo metu `apps.lrs.lt` šio failo nepateikia (403), todėl pagal [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html#section-2.3.1.3) laikome, kad apribojimų nėra. Ji siunčia po vieną užklausą ir sustoja, jei duomenų paslauga ją atmeta.
- Jei užklausos trukdo arba turite klausimų, [parašykite čia](https://github.com/DrunkDonut/pamatyk-data/issues). Paprašius jas sustabdysime.

## Duomenų šaltinis

Lietuvos Respublikos Seimo kanceliarija, [www.lrs.lt](https://www.lrs.lt), licencija [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.lt).

Priimti teisės aktai (`acts/`): Teisės aktų registras, per [data.gov.lt](https://data.gov.lt), licencija CC BY 4.0. Kol jo atvirų duomenų paslauga neveikia, dauguma įrašų yra iš atviros kopijos [legalize-lt](https://github.com/legalize-dev/legalize-lt), CC BY 4.0. Santraukas parašė dirbtinis intelektas pagal teisės aktų tekstus. Jos nėra oficialios ir gali būti netikslios.

---

## English

Pamatyk is a free app in development that presents the open data of the Seimas, the parliament of Lithuania, in a clear and simple way. It is an independent project and is not affiliated with the Seimas or its Office.

This repository holds the data the app uses.

### About our automated requests (PamatykBot)

If you found this link in your server logs, the requests came from our program, `PamatykBot`.

- Once a night it reads new data from `apps.lrs.lt`, one request at a time, at least 2 seconds apart.
- From 25 December 2026 it reads the data of the term 2020–2024 once: about 12,000 requests in all, one at a time, at least 2 seconds apart. When that is done, it will not ask for them again.
- It follows `robots.txt`. At present `apps.lrs.lt` does not provide that file (403), so under [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html#section-2.3.1.3) we take it that there are no restrictions. It sends one request at a time and stops if the data service refuses it.
- If the requests cause problems or you have questions, [open an issue](https://github.com/DrunkDonut/pamatyk-data/issues). We will stop them if asked.

### Data source

Office of the Seimas of the Republic of Lithuania, [www.lrs.lt](https://www.lrs.lt), licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Adopted acts (`acts/`): Register of Legal Acts, through [data.gov.lt](https://data.gov.lt), licence CC BY 4.0. While its open data service does not answer, most records are from the open copy [legalize-lt](https://github.com/legalize-dev/legalize-lt), CC BY 4.0. The summaries were written by AI from the texts of the acts. They are not official and may be inaccurate.
