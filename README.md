# Theme – Stylized platformer

Mirjana Mravičić · Unity 6.3 LTS · URP

---

## DZ1 – FX_LandImpact

**Događaj:** Igrač doskače na tlo nakon skoka. Efekt potvrđuje trenutak dodira, pokazuje da je pogođeno tlo (prašina se širi po tlu i izlijeće "debris/kamenčići") i koliko je doskok bio težak. Varijanta pokriva teški doskok s veće visine.

**Referenca:** Super Mario Odyssey – doskok i ground pound: https://youtu.be/ckyiVAejalA?t=27 (00:27–00:31)
<!-- DOPUNI: naslov videa i kanal -->

Referenca sadrži oba intenziteta, pa je analiziran frame po frame (30 fps, 1 frame ≈ 0,033 s):

| | lagani doskok | ground pound |
|---|---|---|
| Pojava | Sve se pojavilo u **jednom frameu**, odmah blizu pune veličine | Sve se pojavilo u **jednom frameu**, odmah blizu pune veličine |
| Broj pufova | ~6 malih | ~10, oko 3× većih |
| Ukupno Trajanje | 9 frameova | 14 frameova |
| Razlike | **nema streaks** - žute impact linije | **ima streaks** - žute impact linije |

Preuzeto iz reference: rough stylized shapes, mali broj čestica, pojava bez fade-ina, nestajanje **smanjivanjem uz zadržanu neprozirnost**, i razlika lagano/teško kroz **veličinu, broj i jedan dodatni sloj**, a ne kroz trajanje.

Nije preuzeto iz reference: bijela boja pufova (paleta traži dust) da nebi izgledali kao oblaci.

**Faze:**
- **Anticipacija:** nema je — doskok je reakcija na pad, a ne najava. Igrač je pad već vidio, pa bi najava samo usporila povratnu informaciju.
- **Akcija (0–0,10 s):** Scuff, Flash, Puff i Debris pojavljuju se u istom frameu, odmah blizu pune veličine. Flash traje 2–3 framea. U varijanti se u istom trenutku pale i Streaks.
- **Rezidual (0,10–0,55 s):** pufovi putuju prema van i gore, naglo koče (Limit Velocity), zatim se smanjuju zadržavajući neprozirnost; "debris/kamenčići" padaju i staju; Scuff nestaje zadnji.


| Sloj | Uloga | Ključni modul |
|----------|------------------------------------------------------------|-----------------------------------------------------------|
| Scuff | tamna mrlja na tlu – čitljivost na svijetloj pozadini i nosi rezidual (najdulji sloj) | 0.55 sec · Burst · Horizontal Billboard · Color over Lifetime |
| Flash | glavni trenutak dodira, 2–3 framea | 0.08 sec · Burst · Additive (M_Glint) · Billboard · Size over Lifetime |
| Puff | val prašine po tlu – smjer i snaga udarca | 0.40 sec · Burst · Shape Cone· **Texture Sheet Animation 4×2** · Limit Velocity over Lifetime |
| Debris | sitno kamenje – težina i dokaz da je pogođeno tlo | 0.3 - 0.45 sec · Burst · Gravity Modifier · Shape Hemisphere · Stretched Billboard |
| Streaks | žute impact crte u trenutku udara – **samo u varijanti** | 0.12 sec · Burst · Additive · Stretched Billboard · kratak Start Lifetime |

Na svim slojevima: **Looping isključen**, Start Delay 0 (referenca pokazuje da sve kreće istovremeno), Color over Lifetime završava na alfi 0, Size over Lifetime na više slojeva.


**Varijanta:** FX_LandImpact_Heavy (Prefab Variant) – teški doskok s veće visine. Promijenjeno u odnosu na osnovni prefab:
1. **Veličina:** Puff, Flash i Scuff znatno veći (preko 1,5× osnovnog)
2. **Novi sloj Streaks** – žute imapct crte po tlu, kao kod ground pounda u referenci
3. **Debris:** više komada **i** veći komadi (ne samo veći broj)

Razlika lagano/teško preuzeta je izravno iz reference: ista dva događaja u istom isječku razlikuju se veličinom, brojem i jednim dodatnim slojem, a ne trajanjem.

**Izvori:**
- Sve teksture su preuzete sa infoeduke.
- AI (Claude) je korišten kao pomoć pri provjeri svih potrebnih zahtjeva za DZ1, pisanje ovog README-a, pri analizi reference frame-po frame (AI Made 1 png file with multiple frames, so it was easier to look at everything at once) 

---

## Projekt – plan

**Tema igre:** Stylized platformer – 3D platformer: igrač skače, doskače, skuplja power-ups.

**Paleta:** 
- **Brown** - Prašina + Ground/Environment
- **Yellow/Orange** - Power Up  + Krijesnice
- **White** - Speed Lines
- **Dark Blue/Purple** - Ground/Environment

**The game takes place at night.** Browns and Dark Blue/Puples are making the environment while Power Ups, Speedlines and Fireflies "pop with more vibrant colours"

**Popis efekata 1–4:**

| # | Uloga | Prefab | Zadaća/Projekt |
|---|----------------------|---------------------|------------------------------------------------------------|
| 1 | Glavni (hero) | FX_PowerUp | DZ2 |
| 2 | Povratna informacija | FX_LandImpact | DZ1 |
| 3 | Ambijent | FX_Fireflies | Projekt |
| 4 | Ekran / okolina | FX_SpeedLines | Projekt |
