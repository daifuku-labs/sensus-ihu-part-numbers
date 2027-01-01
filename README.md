# Volvo Sensus IHU part numbers

Which version of the IHU (the head unit behind the centre screen) does my car have, and what do its part numbers mean? This is an unofficial, community-made list for Volvo cars with the tall (portrait) Sensus screen: IHU 3.0, 3.1 and 3.2.

**[See the full list: part-numbers.md](part-numbers.md)** (143 entries: hardware, exchange parts, assemblies, software, data and cables)

It holds part numbers only: **no Volvo software, no keys, no VINs, no serial numbers.** Please do not use it as a place to ask for or offer Volvo files.

**Do not order parts from this list alone.** Check the label on your unit, or ask a dealer.

## Which IHU version do I have?

Start with the **build week** of the car, not the model year or the first registration. This is Volvo's own split ([source](https://www.volvocars.com/uk/support/car/xc90-twin-engine/article/fd8110cde8418d5bc0a8015117d81be7/)):

| Car | Before 2017 week 46 | 2017 week 46 to 2018 week 16 | From 2018 week 17 |
|---|---|---|---|
| XC40, S60, V60, XC60 | IHU 3.0 | IHU 3.0 | **IHU 3.2** |
| S90, V90, XC90 | IHU 3.0 | **IHU 3.1** | **IHU 3.2** |

This table does not apply to cars with Google built in, or to older cars with a wide (landscape) screen.

**If you only know the month:** 2017 week 46 starts on 13 November 2017, and 2018 week 17 starts on 23 April 2018. Any other month is clear. Labels in the US and Canada show month and year, so 11/17 is November 2017, not week 11.

**If the car was built around a change, or the unit may have been replaced,** the build week is not enough:

- Look up the HW number in the [hardware table](part-numbers.md#hardware-hw). It settles the version only if the row does not say "inferred".
- The processor tells 3.0 from the later units: 3.0 has a Cortex-A9, 3.1 and 3.2 have a Cortex-A15. For 3.1, this comes from [one car](https://github.com/pengee/sensus-ihu-architecture/issues/4) so far, an XC90 built in February 2018.
- We do not know a sure test that tells 3.1 from 3.2.

**The software number alone does not settle it.** 32343706, 32343730 and 32343742 were read from 3.2 units, but also from a V90 that is probably a 3.1.

### Where to find the HW number

- **On the label of the unit:** the number after "HW". The number after "P" is a different one, the assembly number.
- **With a diagnostic tool:** the names can differ. In the readouts seen so far, "HW" or "HW Num." is the P number, and **"HW2" is the HW number used in this list**.

## Help wanted

1. **Units that are known to be IHU 3.1.** HW 31667760 may be one, but this rests on a single V90 built in November 2017, a month that covers both 3.0 and 3.1. Its software points away from 3.0. The unit may also have been replaced.
2. **What 8F09, 8F0E, 8F06 and 8F0D stand for.** A dealer can print the variant list of a car. The line to look for is **INFOTAINMENT HEAD UNIT, 8Fxx**.
3. **What the software parts SWL5, SWK1 and SWK2 are.**
4. **HW numbers that are missing here**, for example 31667538, 32141086, 32141087, 32343491 or 32343492.

To send a number or a correction, open an issue in this repository. Text is enough: HW number, P number, the three letters on the label (ROW, DAB, VIC, ...), build date, model year and country. **Never post the VIN, the serial number or the QR code, and do not upload a dealer printout: every page carries the VIN.**

## Licence

The list is free to use under [CC BY 4.0](LICENSE): please say where it came from.

Volvo and Sensus are trademarks of their owners. This list is not made or approved by Volvo.
