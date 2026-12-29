# How AstralMap calculates a birth chart

[Back to the README](README.md) · [Methods and accuracy](https://astralmap.web.app/learn/en/methods-and-accuracy/)

AstralMap calculates where objects were in the sky and measures the angles between them. The astrological meanings assigned to those positions and angles are interpretations, not results of the calculation.

## Birth time and place

Enter the local birth date (1801 or later, not in the future) and local time in 24-hour format (HH:mm). AstralMap uses the selected IANA time zone to convert that local time to UTC. When clocks move forward, a skipped time is invalid. When clocks move back and a time occurs twice, choose the earlier or later occurrence.

City coordinates from GeoNames are approximate. If you enter coordinates manually, select the IANA time zone for the birthplace too. Coordinates locate the birthplace; the time zone determines which UTC instant the clock time represents.

**If the birth time is unknown**, AstralMap uses local noon. Positions are approximate, especially the Moon’s. The chart omits the Ascendant (rising sign), Midheaven (MC), houses, Vertex and Part of Fortune.

## Positions, signs and houses

AstralMap converts the UTC instant to a Julian day, a continuous count of days. Swiss Ephemeris, running in the browser through WebAssembly, calculates each object’s ecliptic longitude, its position in degrees along the zodiac. A negative speed in longitude indicates retrograde motion.

The ten main bodies are the Sun, Moon, Mercury, Venus, Mars, Jupiter, Saturn, Uranus, Neptune and Pluto. Additional points include the mean lunar nodes, mean Lilith and Chiron. The South Node is always 180° from the North Node.

The default zodiac is **tropical**. The **sidereal** option uses the Lahiri offset. Both divide the circle into 12 signs of 30° each, but they use different starting points.

The Ascendant and house boundaries depend on the exact birth time and place. Even a small time difference can change the rising sign near a sign boundary. **Placidus** is the default house system. Other options are Whole Sign, Equal and Koch. If Placidus or Koch fails, AstralMap retries with Equal houses and reports the change.

## Major natal aspects

An aspect is an angle between two bodies. For each pair of the ten main bodies in a birth chart, AstralMap compares their shortest separation around the circle with the angles below. The **orb** is the difference between the measured separation and the exact angle. The aspect counts when that difference is at or below the limit.

| Aspect | Exact angle | Maximum orb |
| --- | ---: | ---: |
| Conjunction | 0° | 8° |
| Sextile | 60° | 4° |
| Square | 90° | 6° |
| Trine | 120° | 6° |
| Opposition | 180° | 8° |

**Example across 0°:** One body is at 358° (28° Pisces) and another at 62° (2° Gemini). The shorter path crosses 0°, so the separation is (360° − 358°) + 62° = 64°. That is 4° from an exact sextile. It counts in the birth chart, but exceeds the 3° cap for a current-sky comparison.

## Comparing two calculators

1. Check that both use the same UTC instant and coordinates. Verify the time zone, any repeated-hour choice and whether either calculator assumed noon.
2. Match the zodiac, sidereal offset and house system actually used. Check for a fallback to Equal houses.
3. Compare longitudes before comparing aspects. If the positions agree but the aspect lists differ, check which bodies are included and which orb limits apply.
