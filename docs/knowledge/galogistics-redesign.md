# GA Logistics Redesign: პროექტის გადაცემა
(შედგენილია მხოლოდ repo-დან: კოდი, README.md, CONTENT-NOTES.md და git ისტორია. 18.12.2026.)

## 0. პროექტის ბარათი
- **Repo:** `easyvibesuxui-sketch/GALogisticsRedesign`, ბრენჩი `claude/website-redesign-scroll-effects-uhw89w` (HEAD `c3573b7`, 42 commit, 18.08–08.12.2026). სხვა ბრენჩი არ არის. 4 commit `github-actions[bot]`-ისაა (ფოტოების ჩამოტვირთვა workflow-ით).
- **PR:** არ არის (`git ls-remote`-ში `refs/pull/*` არ ჩანს).
- **Live:** https://easyvibesuxui-sketch.github.io/GALogisticsRedesign/ (`.github/workflows/pages.yml` ყოველ push-ზე აწყობს და აქვეყნებს; curl 200, `last-modified` 08.12.2026). `netlify.toml` არსებობს, მაგრამ Netlify-ზე deploy მოხდა თუ არა, უცნობია. ერთფაილიანი preview (`npm run preview:file`) სადმე გამოქვეყნდა თუ არა, უცნობია.
- **დიზაინის ასლი:** `/opt/projects/knowledge/artifacts/`-ში ამ პროექტის ასლი არ მოიძებნა.
- **Stack:** Astro 7 (static output), GSAP + ScrollTrigger, Lenis, plain CSS tokens-ით; Node 22. ფონტები Google Fonts-იდან: Archivo (wdth ღერძით) და Inter Tight.
- **გაშვება:** `npm install` → `npm run dev` (http://localhost:4321) → `npm run build` (`dist/`) → `npm run preview`. მედია: `npm run media:list`, `media:placeholders`, `media:fetch`, `media:optimise`. Pages-ისთვის build-ის შემდეგ ეშვება `node scripts/rebase.mjs "/GALogisticsRedesign"`. ავტომატური ტესტები არ არის.

## 1. მიზანი
README-ის მიხედვით: galogisticsllc.com-ის რედიზაინი. კონტენტი და URL-ების სტრუქტურა იგივე რჩება, იცვლება UI, სექციების კომპოზიცია და მოძრაობა (premium, scroll-driven). მოძრაობის რეფერენსად მოთხოვნაში იყო mvplogistics.eu; ის build-ის გარემოდან არ იხსნებოდა, ამიტომ მოძრაობა brief-ის მიხედვით აეწყო (CONTENT-NOTES.md). GA Logistics LLC აშშ-ის სატვირთო გადაზიდვების კომპანიაა. ახალი საიტი რეალურ დომენზე გავა თუ არა, უცნობია.

## 2. რა გაკეთდა
15 სტატიკური route ცოცხალი საიტის მისამართებით, trailing slash-ის ჩათვლით: `/`, `/about-us/`, `/our-services/`, 8 სერვისის გვერდი `/services/<slug>/` (transportation, dispatching, port-to-destination-logistics, trailer-rental, truck-trailer-parking-rental, car-carrier-dispatch, shop, truck-dispatching-courses), `/our-team/`, `/gallery/`, `/contact-us/`, `/404`, `/sitemap.xml`, `/robots.txt`.
კომპონენტები: Header, Footer, Hero, PageHero, ServiceTrack, PillarStack, StatBand, CtaBand, Marquee, Media, Logo, ScrollReel, SectionHead, Button. მთელი ტექსტი `src/data/`-შია (`site.js`, `services.js`, `pages.js`), markup-ში ტექსტი არ წერია.
მედია: 47 ფოტო-slot WebP-ად (Unsplash, `public/media/ATTRIBUTION.md`), კლიენტის ლოგო `logo.webp`, გუნდის 3 ფოტო კლიენტისგან, ორი სქროლზე მიბმული ვიდეო (`reel`, `reel2`, MP4 + WebM), `og.jpg`. სულ ~21 MB.
ეტაპები:
- 18.08: საიტი Astro-ზე აეწყო (`922d703`). Reveal-ები ScrollTrigger-ზე გადავიდა (`582d0f6`). მედიის pipeline და ერთი ბრენდის ფერი (`c6b957e`). SVG placeholder-ები 52 slot-ზე (`610ce16`). კლიენტის ლოგო და მწვანე `#49ef45` (`3df71df`).
- 19.08: slot-ის შევსება ბმულით (`117aa56`). Netlify config (`11c5c75`). ერთფაილიანი preview (`269571a`). Pinned სერვისების სექციაში შესვლა გასწორდა (`0e7a062`). პირველი სქროლ-ვიდეო (`c963f77`).
- 20.08: გუნდის ფოტოები და თანამდებობები (`a1b2d2c`, `c94ddd8`). Parking-ის URL გასწორდა (`7d0d3e3`). ნომრები მოიხსნა (`0ea2304`). მეორე სქროლ-ვიდეო (`4b13226`). ტიპოგრაფია შემცირდა (`78e565f`). Hero გადაკეთდა (`c133149`, `ec8ed14`). GitHub Pages (`4b3af4c`, `8780dc8`, `d5f0da4`). ფოტოების workflow (`c929ddf`, `cc28138`).
- 21.08: ფოტოები GitHub runner-ზე ჩამოიტვირთა, დუბლიკატები მოიხსნა, WebP-ად გადაკოდირდა SSIM-ით (`978d316`…`6763a26`, `cc7473b`). ფოტოები ერთი „მინის“ ქვეშ (`ba4493b`). Hero glass ბარათით (`f6ed2f6`). Magnetic ღილაკები და stacked ბარათები გასწორდა (`3ae58c1`, `ac41798`).
- 08.12: ფუტერში ავტორის credit ბმული (`c3573b7`, Paperclip).

## 3. გადაწყვეტილებები
- კონტენტი და URL-ები უცვლელია, რომ SEO რეიტინგი გვერდ-გვერდ გადავიდეს. ორი slug კლიენტმა დაადასტურა; parking `/services/parking/`-დან `/services/truck-trailer-parking-rental/`-ზე გადავიდა.
- `--brand-500: #49ef45` ერთადერთი ავტორული ბრენდის ფერია, ლოგოდან აღებული. ღია და მუქი ტონები `color-mix`-ით მიიღება, ერთი ხაზი მთელ საიტს ცვლის. მწვანეზე ტექსტი მუქია (`--accent-fg`), რადგან თეთრი არ იკითხებოდა. არადეკორატიული ტექსტი WCAG AA-ზე შემოწმდა.
- ვიდეოს ავტოპლეი არ აქვს: playhead სქროლზეა მიბმული, ვიდეო ყოველთვის paused-ია. კლიპები გადაკოდირდა keyframe-ით ყოველ 5 კადრში, რომ seek არ დაიჭედოს.
- ორდინალური ნომრები (01/02, „01 / 08“ counter) მოხსნილია; progress rail დარჩა.
- გუნდის slot-ებში სტოკ-სახეები არ ჩაიდება: რეალური ადამიანის სახელის ქვეშ ყალბი ფოტო შეცდომაა. თანამდებობები გამოცნობით არ იწერება.
- ფოტოები repo-ში ფაილებად ინახება და არა hotlink-ით. WebP, ზომა = ეკრანზე გამოთვლილი ზომა ×2, ხარისხი SSIM ≥ 0,985.
- ყველა ფოტოს ერთი grade და ფერადი მინის ფენა აქვს, რომ ერთ ბიბლიოთეკად წაიკითხოს.
- Hero: მარცხნივ სათაური, მარჯვნივ glass ბარათი ორი CTA-თი (მოწოდებული რეფერენსით). რეფერენსის „01/06“ counter არ გადმოვიდა.
- Pages-ის sub-path `src/`-ში არ იწერება: build-ის შემდეგ `rebase.mjs` ბმულებს გადაწერს.

## 4. ტექნიკური დეტალები
- `src/scripts/motion.js` (750 ხაზი) სქროლის ერთადერთი მფლობელია: Lenis აწვდის ScrollTrigger-ს. ეფექტები data-ატრიბუტებით იწერება: `data-reveal`, `data-split`, `data-parallax`, `data-count`, `data-marquee`, `data-pin-track` / `data-pin-lane`, `data-stick-scale`, `data-magnetic` (მაქს. 10px), `data-hero-*`.
- `ScrollReel`: `reel` ფარავს hero-დან სექცია [02]-მდე. `reel2`: `mode="fixed" from="#coverage" to="#site-footer"`; სექციებს `on-reel` კლასი აქვთ, footer-ს `bodyClass="tail-reel"`. ffmpeg ბრძანება README-შია (`-g 5 -keyint_min 5`), კოდირების სკრიპტი `scripts/encode-reels.mjs`.
- მედიის slot-ის რიგი: ფაილი `public/media/<slot>.*` → `url` `src/data/media-sources.js`-ში → placeholder. `.generated.json` placeholder-ებს აღნიშნავს, `.photos.json` უკვე არჩეულ ფოტოებს.
- `.github/workflows/fetch-media.yml` ხელით ეშვება, სჭირდება repo secret `UNSPLASH_ACCESS_KEY`. Unsplash-ის demo app საათში 50 მოთხოვნას უშვებს; workflow-ს შეუძლია მხოლოდ დასახელებული slot-ების ჩამოტვირთვა.
- Tokens (`src/styles/tokens.css`): `--ink-900 #08090b`, `--ink-800 #101317`, `--bone-100 #f6f5f2`, `--brand-500 #49ef45`, `--steel-400 #8d99a8`, `--fg #f2f3f4`, `--fg-muted #99a1ab`, `--media-grade saturate(0.74) contrast(1.05) brightness(0.82)`; ფლუიდური შკალა 360–1600px; `--wdth-display 84`, `--wdth-hero 72`.
- 900px-ზე ვიწრო ეკრანზე pinned სერვისების track snap-scroll რიგად იქცევა. Reduced-motion-ზე ყველა ეფექტი ითიშება; JS-ის გარეშე არაფერი იმალება.
- საკონტაქტო ფორმა: `formEndpoint = ''`, ამიტომ ვალიდაციის შემდეგ ფორმა ელფოსტის პროგრამას ხსნის. კომპანიის კონტაქტები და თანამშრომლების სახელები `src/data/`-შია; აქ არ იწერება.

## 5. რა დარჩა
- ცოცხალი საიტის ზუსტი ტექსტი ვერ წაიკითხეს (დომენი დაბლოკილი იყო); ტექსტი საძიებო ინდექსიდან აღდგა. ახალი სექციების სათაურები კლიენტის დასტურს ელოდება (CONTENT-NOTES.md, „Needs your input“). დადასტურდა თუ არა, უცნობია.
- ღია საკითხები CONTENT-NOTES.md-დან: CDL მძღოლების ვაკანსიის გვერდი, ფუტერის იურიდიული ტექსტი (USDOT), ლოგოს სრული lockup (`logo-full.svg`).
- `formEndpoint` ცარიელია, ფორმა სერვერზე არაფერს აგზავნის.
- ფოტოები Unsplash-ის placeholder-ია; ATTRIBUTION.md ითხოვს გაშვებამდე კლიენტის ფოტოებით შეცვლას.
- README ნაწილობრივ ძველია: ჯერ კიდევ `/services/parking/` და „52 slots“ წერია.

## 6. ტერმინები
Asset-based carrier: გადამზიდი საკუთარი სატვირთოებით. Dispatching: რეისების დაგეგმვა და მძღოლების კოორდინაცია. Drayage: კონტეინერის მოკლე გადაზიდვა პორტიდან. Dry van / Flatbed / Step deck / Reefer: მისაბმელების ტიპები (დახურული, ღია ბრტყელი, საფეხურიანი, მაცივარი). CDL: სატვირთოს მართვის კომერციული მოწმობა. USDOT: აშშ-ის ტრანსპორტის დეპარტამენტის სარეგისტრაციო ნომერი. Slot: სურათის ადგილი სახელით. Reel: სქროლზე მიბმული ვიდეო-ფონი. Keyframe: ვიდეოს სრული კადრი, საიდანაც seek იწყება. SSIM: ორი სურათის მსგავსების საზომი. Rebase pass: build-ის შემდეგ ბმულების sub-path-ზე გადაწერა.
