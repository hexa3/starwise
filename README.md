# Starwise

a live sky map of all 5,070 naked-eye stars that tells u **where** every star is and **why** its there

**[▶ Open Starwise in your browser](https://hexa3.github.io/starwise/)** · [writeup](https://sheheryar.xyz/starwise/) · [all my projects](https://sheheryar.xyz/projects)

<img src="docs/sky-map.jpg" width="900" alt="Starwise showing the sky over Dubai with Vega selected: the all-sky chart on the left, and on the right where to look, rise and set times and why Vega is there">

*the sky over Dubai right now, with Vega picked. left is the whole sky, right is where to look and why its there*

## What is it?

most star apps tell u *what* a star is called. Starwise also tells u *why* its in that spot tonight, and why it looks the way it does. click any star and u get:

- **where to look right now**: compass direction, how high up it is (in fists at arms length, so u dont need to know what 24° looks like), and when it rises, gets highest and sets for ur location
- **why its there**: its fixed address on the sky, Earth spinning, ur latitude, the season, and the slow drift from precession and the stars own motion
- **why it looks like it does**: how far away it is, when the light u see left it, how bright it really is compared to the Sun, its temperature and spectral type
- **3D view**: see a constellation from Earth, then turn sideways to see how far apart its stars really are (spoiler: they are not neighbours)
- **deep time**: scrub ±60,000 years and watch the pole star change and the constellations get bent out of shape

theres also a red light mode for using it outside, so ur eyes stay dark adapted.

## How it works

its one self-contained `index.html` (about 500 KB, most of it the star catalog) with no build step. the catalog is embedded as JSON right in the page.

for deep time, every star gets moved along its own space velocity, then the whole sky gets precessed. Earths axis does one full wobble every 25,772 years, theres a preset that jumps to the year 13,700, when Vega is near the pole.

`prep.py` is the script that built the embedded catalog: every star down to magnitude 6.0 from HYG, with Bayer letters, proper names and space velocities, plus the constellation lines matched to the stars.

## Running it

open `index.html`, or:

```sh
python3 -m http.server   # then open http://localhost:8000
```

## Acknowledgments

- stars: [HYG Database v3.8](https://github.com/astronexus/HYG-Database) (Hipparcos, Yale Bright Star, Gliese), CC BY-SA 4.0
- constellation figures: [d3-celestial](https://github.com/ofrohn/d3-celestial) by Olaf Frohn, BSD-3-Clause

## Contact

if u have any questions (or a cool star u found) [email me](mailto:hello@sheheryar.xyz) :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/starwise)
