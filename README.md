# iSmile Dental Clinic LLC — unofficial website preview

A bilingual preview site (English at `/`, Arabic at `/ar`) for iSmile Dental Clinic LLC,
Al Rigga – Al Sabkha, Deira, Dubai. Made for the clinic's review. Not the clinic's official
site, not indexed.

Live: https://flyboiilii.github.io/ismile-dental-clinic-demo-instinct/

## No-website check, before anything was built

Run 17 December 2026, and it is the reason this clinic was built at all:

- The clinic's Google listing (place ID `ChIJd_Lhp5hDXz4RM7NGtTvuVsE`) has **no website
  field**. Its website slot is a WhatsApp link, `https://wa.me/971547128458`, and the
  listing still shows Google's "Add website" prompt.
- Searches for the clinic in English and Arabic return only directories (Dentsouq, Zavis,
  BookBeauty, AppointPanda, AE Dental Clinic, Yalqa, HiDubai, DubaiDirectory,
  BestDentalClinicsUAE, Tebcan). No site of its own appears.
- Candidate domains do not resolve (`ismile.ae`, `ismiledental.ae`, `ismiledentalclinic.ae`,
  `ismiledental.ae`), and `ismiledentalclinic.com` is parked for sale on GoDaddy.
- `ismileuae.com` is **not** this clinic: it belongs to iSmile Dental Center in Ras
  Al Khaimah (Al Dhait South and Al Nakheel, phones +971 7 222 2207 / 72222208 /
  54 569 7099). Neither the phone nor the address matches this row.
- Instagram: `@ismile_dentalclinics` links to `ismiledentists.com`, a practice in Arizona
  and Utah. `@i.smileuae` is the Ras Al Khaimah clinic. `@ismiledentalclinic` is a clinic
  in Jordan. `@ismile_dental` is in Kosovo. No Instagram belonging to this Dubai clinic
  was found, and no Facebook page could be attributed to it either.

So the only web presence this clinic has is a WhatsApp link on its listing, which is the
lead shape worth the most: they have already decided to be reachable online and have
nothing to show.

## Still-trading check

Run 17 December 2026, before the build: the newest review on the listing is three weeks
old, the two after it are a month old, the listing's open/closed status reads OPERATIONAL,
and the booking link the listing publishes (`wa.me/971547128458`) is live and opens a chat.
No Instagram or Facebook could be attributed to the clinic, so there is no social activity
to check. Nothing here suggests the clinic has closed.

## Facts and sources (all checked 17 December 2026)

| Fact on the site | Value used | Source |
| --- | --- | --- |
| Trading name | iSmile Dental Clinic LLC | Google Business listing |
| Arabic name | آي سمايل (a transliteration, marked as such) | The clinic publishes no Arabic name anywhere it controls; the listing's name is English only. The page uses a transliteration and never presents it as the clinic's own wording |
| Address | GCC Exchange, Nobel Showroom building, opposite Jovial Center, Al Rigga – Al Sabkha, Deira, Dubai | Google listing, including "Located in: GCC Exchange Deira" |
| Plus code | 7893+CF Dubai | Google listing |
| Phone / WhatsApp | +971 54 712 8458 (`wa.me/971547128458`) | The listing's phone field and its website field are the same number |
| Hours | Every day, 10:00 am – 10:30 pm | Google listing hours, corroborated by AppointPanda and AE Dental Clinic, both reading the listing |
| Google rating | 4.9 from 1,409 reviews (5★ 1,379 · 4★ 15 · 3★ 2 · 2★ 0 · 1★ 13) | Google listing review panel |
| Listing description | "A smile is a curve that sets everything straight." | The clinic's own Google listing description line |
| Distance to metro | about five minutes' walk from Baniyas Square | Measured from the listing's coordinates (25.2686, 55.3037) against the station |

### WhatsApp status: unconfirmed as a Business account

`wa.me/971547128458` opens a chat page that reads "Chat on WhatsApp with +971 54 712 8458".
It shows **no business name**, which is the only positive evidence of a WhatsApp Business
account, so this number is on WhatsApp but is not confirmed as a Business profile. The
button ships anyway, and the page shows the same number the button messages.

### No landline published

The listing carries one number and no landline, so the details block says exactly that
rather than inventing a second line.

### Doctors

The clinic publishes no doctor list: there is no site, no roster on the listing, and no
attributable Instagram. So there is no doctors section. The DHA register is not the
clinic's own publication and is not used here.

### Review quote

Rasel Kumar, a month before this page was built: "First time here with ismile dental
clinic! I love that we haven't done any unnecessary work on my son's teeth." Chosen as a
typical recent review rather than the most enthusiastic one: it is about a check-up, an
explanation and work that was not added on, which is what most of the clinic's reviews
describe. The English text is the original; the Arabic route carries a translation
labelled as one.

## Palette

Measured from the clinic's own listing photographs:

- treatment-chair and equipment blue `#204E77` → base `#1f4e77`, lighter `#2e6fa8`
- reception's cream stone wall `#CAB89A` → accent `#cab89a`
- black sign panel and dark timber doors `#14181C` → ink `#101418`

Type: Instrument Serif for display (with italic emphasis), Manrope for text, Amiri for
Arabic. All self-hosted in `assets/fonts/`, nothing from a CDN or another clinic's repo.

## Structure

```
index.html            English route
ar/index.html         Arabic route (dir="rtl", mirrored layout, Arabic-Indic numerals)
assets/style.css      all styles, self-hosted @font-face
assets/site.js        loader lift, sticky header, reveal-on-scroll, case slot
assets/fonts/         Instrument Serif, Manrope, Amiri — self-hosted woff2
photos/               the clinic's own listing photos (webp; the two soft ones upscaled 2x)
favicon.svg
robots.txt            disallow all
404.html
```

No build step. The repository is the source and GitHub Pages serves it from `main`.
Every asset path is relative, so the site works from the project subpath.

## The before/after slot

The AI before/after section is Hady's standing rule and another builder owns the
component. It mounts here:

- the section is `#illustrations` (`data-slot="ai-before-after"`, `hidden` until filled)
- the component lands as `assets/cases.js` and defines `window.mountBeforeAfter(container)`
- `assets/site.js` calls it against `#case-slot` and unhides the section

Until that file exists the section stays hidden, so the page never ships someone else's
patient photos labelled as illustrations.

## Motion

- The loader is a brand-only overlay covering first paint. The hero is already painted
  underneath it and has no entrance animation, so nothing in the first viewport can be
  invisible at any moment.
- Reveal-on-scroll is armed by JavaScript after measuring, and only for blocks below the
  first viewport. If the script fails, nothing is hidden.
- `prefers-reduced-motion` disables both.

## Arabic route

Real translation, not a mirror of English strings: `dir="rtl"`, logical CSS properties so
the layout mirrors, `letter-spacing: 0` on every element, heading line-height 1.34 / 1.4,
Arabic-Indic numerals for every number on the route, phone numbers written without spaces
so they cannot reorder inside the RTL line. The review quote is labelled as a translation
and the English original is shown beside it.
