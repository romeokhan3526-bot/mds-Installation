# Setup
1. Supabase SQL Editor mein `setup.sql` chalayein.
2. Authentication > Users > Add user (Auto Confirm). Public sign-ups band karein.
3. SQL ki aakhri line apni email ke saath chalayein.
4. `config.js` mein URL aur publishable key daalein.
5. `index.html, admin.html, cms.js, config.js` ek folder mein host karein (sirf pehli baar deployment).
6. `/admin.html` kholein. Local test: `python3 -m http.server`.

# Editable controls
| Website hissa | Controls |
|---|---|
| Header, menu, hero, offers, services, gallery, about, standard, steps, areas, FAQ, CTA, contact, privacy, footer, sticky call | Click karke text, link, image, alt, style, hide, duplicate, delete |
| Sections (main) | Drag ya arrows se reorder; duplicate, hide, delete, restore |
| Images, logos | Upload/replace, center crop, uploaded file delete |
| Design | CSS color/font variables, Google Fonts, buttons, per-element style, mobile overrides |
| Form | Labels, options, required, hide, success/error message, access key, submissions |
| SEO | Title, description, share image, favicon, noindex |
| Publishing | Draft, desktop/mobile preview, publish, last 20 versions restore |

Testimonials website par nahi hain, isliye add nahi kiye.

# Limitations
- Drag-handle crop nahi, sirf center crop. Ratios fixed hain.
- Bilkul naya khali section/form field nahi banta; maujooda ko duplicate karein (form field duplicate na karein).
- Header/footer reorder nahi hote. CSS background images ke liye "background-image: url(https://...)" likhein.
- Social apps (WhatsApp/Facebook) JavaScript nahi chalate, isliye share preview ka title/image nahi badlega; uske liye server-side rendering chahiye.
- Email recipient Web3Forms key se tay hota hai, dashboard se email address nahi.
- Submissions Supabase mein tab save hoti hain jab Web3Forms bhejne mein kamyab ho. Public insert par captcha/rate limit nahi.
- Privacy Policy mein Supabase storage ka zikr add karein.
- Database sirf changes rakhta hai; original content `index.html` mein hai. `index.html` ka HTML badla to saved edits galat element par lag sakte hain.
- Publish ke baad page refresh karne par nazar aata hai; load par purana content ek pal dikh sakta hai.
