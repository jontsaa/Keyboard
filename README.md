# Keyboard (oikeanappis)

Oma mekaanisen näppäimistön piirilevy, suunniteltu KiCadilla. Täysikokoisen näppäimistön päälohko ISO-asettelulla ja Å/Ä/Ö-näppäimillä, ilman numeronäppäimistöä.

> **Tila: keskeneräinen.** Komponentit ovat piirilevytiedostossa, mutta vetoja ja levyn ulkoreunaa ei ole vielä tehty. Levyä ei voi vielä tilata.

## Ominaisuudet

- 88 näppäintä, Alps-jalanjäljet
- Mikrokontrolleri: ATmega32U4, 16 MHz kide
- USB-C (HRO TYPE-C-31-M-12)
- ESD-suojaus (PRTR5V0U2X) ja polyfuse USB-liitännässä
- Näppäinmatriisi 6 riviä × 17 saraketta, diodi (SOD-123) joka näppäimelle
- Reset-painike
- SMD-passiivit 0805-koossa

## Tiedostot

| Tiedosto | Sisältö |
|---|---|
| `oikeanappis.kicad_pro` | KiCad-projekti |
| `oikeanappis.kicad_sch` | Pääkytkentäkaavio: MCU, USB, virransyöttö |
| `matrix.kicad_sch` | Näppäinmatriisi |
| `oikeanappis.kicad_pcb` | Piirilevy |
| `oikeanappis-backups/` | KiCadin automaattiset varmuuskopiot |

## Avaaminen

Tarvitset KiCad 7:n tai uudemman.

```sh
git clone https://github.com/jontsaa/Keyboard.git
```

Avaa `oikeanappis.kicad_pro`.

### Kirjastot

Projekti käyttää näitä ulkoisia kirjastoja, jotka eivät ole mukana repossa:

- MX_Alps_Hybrid
- Type-C.pretty
- random-keyboard-parts.pretty

Piirilevyn näppäimet käyttävät lisäksi `Alps_Only`-jalanjälkikirjastoa.

`sym-lib-table` ja `fp-lib-table` viittaavat paikallisiin polkuihin (`/home/bontsa/Desktop/...`), joten lisää kirjastot ja päivitä polut omalle koneellesi.

## Tehtävää

- [ ] Levyn ulkoreuna (Edge.Cuts)
- [ ] Vedot
- [ ] DRC-tarkistus
- [ ] Gerber-tiedostot
- [ ] Firmware (esim. QMK)
