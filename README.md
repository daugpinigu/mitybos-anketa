# Mitybos anketa

Interaktyvi, užpildoma mitybos anketa klientui - viename HTML faile, be jokių serverių ar prisijungimų.

**Gyva versija:** https://daugpinigu.github.io/mitybos-anketa/

## Ką ji daro

- Visi klausimai paspaudžiami: Taip / Ne / Kartais, pasirinkimai varnelėmis, vienas variantas apskritimu.
- ~185 produktų vertinimo lentelė nuo 1 iki 5 su komentarų laukeliais.
- Progresas išsaugomas automatiškai naršyklėje (localStorage) - galima pildyti per kelis kartus.
- Užpildžius: **Spausdinti / PDF**, **Kopijuoti atsakymus** arba **Atsisiųsti .txt** ir nusiųsti specialistui.
- Atsakymai niekur nesiunčiami - viskas lieka kliento įrenginyje, kol jis pats pasidalina.

## Kaip naudoti savo anketai

Visa struktūra (skiltys, klausimai, pasirinkimai, vertinimų lentelė) aprašoma kaip duomenys, o `index.html` sugeneruojamas iš jų. Norint pritaikyti kitai sričiai - keičiamas klausimų sąrašas, viskas kita veikia taip pat.
