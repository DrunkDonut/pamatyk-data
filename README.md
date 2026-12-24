# Pamatyk

[English below](#english)

Pamatyk – kuriama nemokama programėlė, kuri Lietuvos Respublikos Seimo atvirus duomenis pateiks paprastai ir suprantamai. Tai nepriklausomas projektas, nesusijęs su Seimu ar jo kanceliarija.

Šioje saugykloje bus skelbiami programėlės naudojami duomenys. Kol kas jų čia nėra.

## Apie automatines užklausas (PamatykBot)

Jei šią nuorodą radote savo serverio žurnale, užklausas siuntė mūsų programa `PamatykBot`.

- **Dabar** ji tikrina, ar `apps.lrs.lt` atvirų duomenų paslauga priima automatines užklausas: 8 užklausos kas 5 sekundes, 3 kartus per dieną, apie savaitę. Jei viskas veiks, bus vienas 300 užklausų bandymas, siunčiant po vieną kas 2 sekundes. Bandymas baigsis ne vėliau kaip 2027 m. sausio 5 d.
- Ji laikosi `robots.txt` taisyklių. Šiuo metu `apps.lrs.lt` šio failo nepateikia (403), todėl pagal [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html#section-2.3.1.3) laikome, kad apribojimų nėra. Ji siunčia po vieną užklausą ir sustoja, jei duomenų paslauga ją atmeta.
- Jei užklausos trukdo arba turite klausimų, [parašykite čia](https://github.com/DrunkDonut/pamatyk-data/issues). Paprašius jas sustabdysime.

## Duomenų šaltinis

Lietuvos Respublikos Seimo kanceliarija, [www.lrs.lt](https://www.lrs.lt), licencija [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.lt).

---

## English

Pamatyk is a free app in development that will present the open data of the Seimas, the parliament of Lithuania, in a clear and simple way. It is an independent project and is not affiliated with the Seimas or its Office.

This repository will hold the data the app uses. There is none here yet.

### About our automated requests (PamatykBot)

If you found this link in your server logs, the requests came from our program, `PamatykBot`.

- **At present** it tests whether the open data service at `apps.lrs.lt` accepts automated requests: 8 requests, 5 seconds apart, 3 times a day for about a week. If that works, there will be one test of 300 requests, sent one at a time, 2 seconds apart. The test ends no later than 5 January 2027.
- It follows `robots.txt`. At present `apps.lrs.lt` does not provide that file (403), so under [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html#section-2.3.1.3) we take it that there are no restrictions. It sends one request at a time and stops if the data service refuses it.
- If the requests cause problems or you have questions, [open an issue](https://github.com/DrunkDonut/pamatyk-data/issues). We will stop them if asked.

### Data source

Office of the Seimas of the Republic of Lithuania, [www.lrs.lt](https://www.lrs.lt), licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
