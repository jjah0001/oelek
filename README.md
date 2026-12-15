# Oelek

An English atlas of Indonesian sambal: 260 sambals across 35 provinces, each illustrated as a card, with a province map, sambal of the day, dish pairing, a spice primer and a "Which sambal are you?" quiz.

Plain HTML, CSS and JavaScript with no build step (fonts load from Google Fonts). Open `index.html` in a browser.

## Layout

```
index.html                 page markup; loads the scripts below in order
style.css
js/data/
  sambals.js               flavour axes (DIMS), the 34 core profiles (S) and the four families (STYLE: raw, boiled, cooked, fermented)
  sambals-regional.js      the 207 regional profiles l0–l206, pushed onto S
  sambals-additional.js    16 further documented profiles, pushed onto S
  sources.js               citation keys and every linked source URL (SRC)
  provinces.js             province codes and names (PROV)
  spices.js                spice primer (SPICES)
  quiz.js                  quiz questions and weights (QUIZ)
  social-icons.js          brand marks for the share buttons (Simple Icons, CC0), as data URIs
  moments.js               moments listed on About us, with English explanations
  hari-besar.js            holiday dates the kampung celebrates (update yearly from the SKB)
js/
  core.js                  helpers and the sambal index (byId)
  art.js                   procedural recipe illustrations
  dialog.js                flavour radar and the detail dialog
  home.js                  sambal of the day and families panel
  map.js                   province map
  atlas.js                 card grid and filters
  rempah.js                spice primer page
  pairing.js               dish pairing (Claude + keyword fallback)
  recipe.js                AI-written recipe on each sambal card
  warung.js                chat with Bu Lastri at her warung
  quiz.js                  personality quiz
  share.js                 share the quiz result as an image to social apps
  app.js                   hash routing and boot
  kampung.js               animated Merapi kampung backdrop and synthesised soundscape
worker/                    Cloudflare Worker that proxies pairing requests to Claude
build.js                   optional: inlines everything into dist/oelek.html
```

The scripts share globals and must load in the order listed in `index.html`: data first, then `core.js`, then the pages, then `app.js`. To add a sambal, append an object to `js/data/sambals-regional.js` and add any new source URL to `js/data/sources.js`.

`node build.js` produces a single self-contained `dist/oelek.html` for use as a claude.ai artifact, where pairing calls Claude directly.

## Notes

- **Warung (`#warung`):** a chat with Bu Lastri, a 61-year-old Javanese Muslim cook who travelled Indonesia learning sambal (abroad only to visit her granddaughter in the Netherlands, to Singapore and Malaysia, and to Mecca for the hajj; what she knows of other countries comes from her family and her guests, so she never names their shops or brands) and came home to open a warung at the foot of Merapi. She is played by Claude through the Worker's `/warung` route; her persona is written in Indonesian (`warungPrompt` in `worker/worker.js`, mirrored in `js/warung.js` for claude.ai), already knows the visitor's country when she greets them (the Worker's `/negara` route, from Cloudflare's country-level `request.cf.country`) and the kampung's time of day and date: on hari besar and kampung days (Lebaran, Idul Adha, Ramadan, 1 Suro, Sekaten and Maulid, 17 Agustus, Natal, Tahun Baru, Imlek, Cap Go Meh, the ogoh-ogoh eve and Nyepi, Jumat Agung, malam Paskah and Paskah, Waisak, Labuhan Merapi, merti desa) she greets the visitor for the day, and `?tgl=` previews it (`warungHari` in js/warung.js; the Worker accepts only those keys), answers in the visitor's language (and greets guests from Indonesia in Bahasa Indonesia, with Indonesian suggested questions), and asks about them (about food, not where they live). The conversation is not stored anywhere: it lives in the open page only (the Worker forwards it to Claude and keeps nothing), and a reload starts a new visit. Pictures in `img/`: the warung scene (round 2: a blek kerupuk, a senthir, a teh poci and glasses on the counter), its counter as a separate layer so she stands behind it, and Bu Lastri herself: `bu-lastri-poses.webp` holds every pose (listening, glancing at what the visitor types, talking, grinding while she chats, demonstrating the ulek stroke, offering a spoonful to taste, welcoming, a farewell wave and nod, and in-between frames so her hand travels to the spoon, the open palm or the ulekan instead of dissolving), `bu-lastri-face.webp` the blink and mouth overlays fitted to each face, and `bu-lastri-feel.webp` her reaction faces (laugh, sympathy, waduh, thinking), which `js/warung.js` picks from the feeling of the sentence she is speaking and loads only when she first needs one. `bu-lastri-sambal.webp` holds what is in her cobek at each stage (whole chillies and shallots when a visit starts, coarse after the visitor's first message, smooth from the third), cut frame by frame to the artist's masks so her fingers, the ulekan and the spoon stay in front. `js/warung.js` picks her pose from the sentence too and animates it from `js/data/bu-lastri.js`. These are built from the artist's sheets in `art/bu-lastri/` by `python3 scripts/build-bu-lastri.py`, which registers every frame to one camera by the cobek; rerun it whenever a sheet changes. After dark a painted night version of the scene and counter (`warung-malam.webp`, `warung-malam-meja.webp`, same size and layout) fades in, she switches to her lamp-lit frames (`bu-lastri-*-malam.webp`, loaded at nightfall; poses the artist did not relight are graded to match), and the senthir's flickering glow lights her. Around her run small loops (`warung-loop-*.webp`): steam from the teh poci, a sleeping cat, a strip of kopi sachets swaying from the beam, and at night a cicak on the beam. The plates, counter strips and loops are built from `art/warung/` by `python3 scripts/build-warung-scene.py`, which also writes where each loop sits (`js/data/warung-scene.js`). The artist's round 2 notes are in `art/warung/round-2-handoff.md`. Round 3 (stronger laugh and sympathy faces, the sambal masks, lamp-lit chat-grind frames) is noted in `art/bu-lastri/round-3/handoff.md`. Round 4 (the ulek stroke lit by the senthir) is noted in `art/bu-lastri/round-4/handoff.md`; the build also stands every frame's cobek on one line, so it does not hop when she changes pose.
- **About us (`#tentang`):** what Oelek is for, the sources and notes (moved from the footer), where its sambals come from, the kampung backdrop and its year, the sounds (and why voices such as the adzan are not imitated), Claude, and privacy, with links to preview other times and hari besar. Its "Moments to visit" lists 42 moments (times of day, the rice year, village and palace customs and every holiday), each explained in plain English for readers who know no Indonesian (`js/data/moments.js`). Opening one shows a strip naming the moment, a "Just the kampung" button that fades the page away, and "Back to now".
- **Map:** every sambal is on the map. Each province ring counts its sambals, and a dashed ring west of Sumatra holds the sambals made all over Indonesia. Zoomed in, sambals with a recorded place get a solid pin there; those recorded only by province get a hollow pin, grouped in a tidy block at the province centre rather than at an invented spot.
- **Dish pairing:** inside claude.ai the pairing asks Claude directly. Elsewhere, including GitHub Pages, it asks Claude through the `oelek-pair` Cloudflare Worker in `worker/`. If the Worker is busy or unavailable, the page falls back to its built-in keyword matcher.
- **Recipes:** every sambal card has a recipe written by Claude on request (the "✦ Recipe" button). It is built from the card's region, ingredients and notes and written in the voice of an oma from the sambal's own region who is known for that sambal, for the visitor's country (Cloudflare's country-level `request.cf.country` in the Worker, or the browser's language region inside claude.ai; nothing finer is read or stored), with that country's units, substitutes and where to find Indonesian ingredients. It is kept in the visitor's browser once written, and cached by the Worker's `/recipe` route for 30 days per sambal and country, so each one is generated once. Each recipe says how long the sambal keeps at room temperature, in the fridge and in the freezer, and when to throw it out; fermented and fish-based sambals also get a food-safety note.
- **Kampung backdrop:** behind every page is a village at the foot of Merapi that follows the visitor's clock (dawn mist, egrets, midday cicadas, afternoon kites, bats at dusk, fireflies and lava glow at night, afternoon rain on some wet-season days). The sawah is split into plots at different stages (flooded, young, green, turning gold) with a gubuk, an orang-orangan sawah and farmers in caping during the cool working hours; the kampung has a masjid with a tajug roof. The moon shows its real phase. After dark the whole page switches to its night colours (unless the host forces `data-theme="light"`), so the veil never sits pale over a night sky. The round speaker button (no label) plays a soundscape synthesised in Web Audio: roosters with their own voices, kutilang, prenjak, sparrows and emprit, perkutut, hens, cicadas, bats, frogs, crickets, tokek, an owl, sapi, kambing, a far-off pecut, sapu lidi in the morning yard, motorbikes on the road, the tukang bakso's tok-tok, sendaren humming on the kites, the bedug before each prayer, rain on the genteng and the talang, the night watch's kentongan striking the hour, and a neighbour's gamelan rehearsing in the evening. Sound is on by default: it starts with the page where the browser allows, otherwise on the visitor's first tap, click or key press, since browsers block audio until then. Turning it off is remembered. Preview another hour with `?jam=21.5`, another day with `?tgl=2027-03-09` and rain with `?hujan=1`.
- **Hari besar in the kampung:** all through August every house flies a merah putih and umbul-umbul line the road; on the evening of 16 August there is tirakatan with obor along the road and a murmuring crowd; on the 17th there is panjat pinang in the lapangan with cheers, whistles and applause, and the siren at 10:00. In Ramadan a sahur patrol of kentongan, bedug and galon passes with torches around 02:30–03:45, the road fills with motorbikes for ngabuburit, the maghrib bedug for buka is longer, and kids set off petasan after tarawih. On malam takbiran (before Idul Fitri and Idul Adha) lampion and obor move along the road, bedug roll from every langgar, kembang api burst over the kampung and petasan go off; on the morning of the Id the kampung walks to the lapangan after the bedug. Ketupat hang under the eaves until Bakda Kupat, and silaturahmi brings more motorbikes for three days. Before Idul Adha goats and cows are tethered by the houses and bleat and low more often, and sate smoke rises for the days after. In the seven days before Maulid the slow pelog gamelan of Sekaten replaces the evening gamelan (resting from Thursday night to Friday prayer), and on malam 1 Suro the kampung keeps quiet: no motorbikes, bakso, gamelan or kentongan, and a silent torch walk (tapa bisu) around midnight. Islamic dates are in `js/data/hari-besar.js`: 2027 follows the SKB 3 Menteri (1 Ramadan from BRIN's forecast); later years are Umm al-Qura estimates to replace with each year's SKB.
- **The kampung's other neighbours:** a small gereja, a klenteng and a pura stand in the kampung every day beside the masjid. From mid-December to Epiphany a star hangs on the gereja and fairy lights twinkle on the houses nearby; on 24 December candles gather for the misa and the bells ring that night and on Christmas morning. The gereja rings every Sunday morning; its bells are silent from Kamis Putih to the Gloria of the Easter Vigil, when candles fill the yard, and ring joyfully on Easter morning. On the evening before Nyepi an ogoh-ogoh parade with torches and baleganjur passes along the road; on Nyepi the pura stays dark and penjor bend over its gate. On Waisak night lanterns rise from Borobudur away to the west and the vihara's genta carries across the valley. Red lanterns hang at the klenteng from the eve of Imlek to Cap Go Meh, with fireworks at midnight, a barongsai dancing in the lapangan on Imlek day and Cap Go Meh night (and a liong carried along the road that night), and rain is likelier on Imlek (it brings rezeki). New Year's Eve has fireworks, petasan and terompet. Dates are in `js/data/hari-besar.js` (`HARI_RAYA`): 2027 from the SKB 3 Menteri, later years estimated.
- **Padi, merti desa and Labuhan Merapi:** the sawah follows three crops a year (ploughing from 15 November, 15 March and 15 July; `MUSIM_TANAM` in `js/data/hari-besar.js`), each plot a few days ahead of or behind its neighbours: a traktor tangan churns the mud, a line of planters does the tandur, farmers weed the young padi, the ripening padi turns gold while tins rattle from the gubuk and emprit swarm, the harvest moves across each plot with the gebyok thudding and karung of gabah stacked, and the stubble is burnt in the late afternoon. After the second harvest the kampung holds merti desa on the first Saturday from 16 July: a kirab of gunungan along the road in the morning and wayang kulit in a tarub in the lapangan all night (gamelan, kendhang and the dalang's keprak). On Labuhan Merapi (30 Rejeb; `LABUHAN`) abdi dalem with gold payung carry the uba rampe up the slope towards Sri Manganti from six in the morning, marked by the bende, after a night of wayang up the valley.
- **Map and cards together:** zooming the map into a province (or picking it from the province menu) filters the cards to that province's sambals; "All of Indonesia" or "Show all of Indonesia" resets both. Pins from neighbouring provinces fade, and tapping one moves to that province. Hovering or focusing a card lights up its pin.
- **Quiz results:** not saved anywhere. Each visit starts the quiz fresh, and a result an older version saved in the browser is cleared on load.
- **Sharing a quiz result:** works like Tea Time. The result becomes a 1080×1350 image (sambal, persona, match, flavour radar and site link) that fits Instagram, Facebook, WeChat and WhatsApp. "Share my result" opens the phone's share menu, which reaches any installed app; there are also Save image, Copy image and Copy link buttons. One button per app covers Instagram, Facebook, WhatsApp, WeChat, Messenger, X, Threads, Telegram, LINE, Xiaohongshu, Weibo and TikTok. On a phone, the image is copied and the app opens ready to paste. On a computer, the image is copied or saved and the app's web share page opens where it has one. Brand marks are from Simple Icons (CC0); each brand's own guidelines apply.
- **Sources:** each sambal links to its source. Heat levels, flavour profiles, illustrations and persona texts are editorial.

## Profile coverage

Every sambal has the same profile: there is no separate "listed" tier, flag or filter. Each has representative ingredients, suggested pairings, a six-axis editorial flavour profile, a description and source links. Regional recipes vary; supporting seasonings are editorial reconstructions where a source records only a defining ingredient. Province-only records appear in the map panel without invented coordinates. Original catalogue IDs are preserved. The source spelling Picak corrects the old Pikak entry, which remains searchable as an alias. Duo Sale now uses dried small fish, correcting the original mango/coconut data.

## Live website

https://jjah0001.github.io/oelek/

GitHub Actions deploys `index.html`, `style.css` and `js/` to GitHub Pages on every push to `main`. The ingredient illustrations are drawn in code, so there are no image files. Dish pairing calls the Worker at `PAIR_PROXY` in `js/pairing.js`.

## Pairing proxy (Cloudflare Worker)

`worker/` holds a small Worker that forwards pairing (`/pair`), recipe (`/recipe`) and warung chat (`/warung`) requests to the Anthropic API. Your API key stays server-side, the Worker only accepts calls from `https://jjah0001.github.io`, and each IP is limited to 10 requests a minute.

```sh
cd worker
npm install
npx wrangler deploy                          # https://oelek-pair.<subdomain>.workers.dev
npx wrangler secret put ANTHROPIC_API_KEY    # once
```

After that first setup, `.github/workflows/worker.yml` deploys the Worker whenever `worker/` changes on main, and can be run by hand from the Actions tab (Deploy Worker, Run workflow). It needs the repository secret `CLOUDFLARE_API_TOKEN`, a Cloudflare API token made from the "Edit Cloudflare Workers" template.

If the URL changes, update `PAIR_PROXY` in `js/pairing.js`. To change the model, edit `ANTHROPIC_MODEL` in `worker/wrangler.toml`.

### My sambal shelf

Open any sambal profile to save it as **On my shelf**, **Want to try**, or
**Tried before**. The shelf includes neutral jar illustrations, status/province
grouping, optional grams remaining, personal ratings, tasting notes, and a
province journey map. There are no colour categories.

Collection data is stored only in this device's browser localStorage under
`oelek.shelf.v1`. No account, server storage, or automatic device sync is used.
Clearing site data removes the shelf. Export creates a JSON backup; Import
merges a valid Oelek backup, updating matching entries and preserving others.
Storage is specific to the site's origin: local previews and the deployed site
have separate shelves. If storage is blocked, changes remain in memory and the
interface prompts the user to export them.

## Community star ratings

Each profile has five tappable stars, a public average/count, a 5-to-1 breakdown,
and an option to change or remove your vote. Atlas cards show average ratings.
Community stars are independent of the **private shelf rating**: shelf imports,
notes, and private ratings are never uploaded automatically.

### Activate ratings (site owner only)

1. Use your existing [Supabase](https://supabase.com/dashboard) account/project
   from Tea Time, or create a project. Oelek uses separate `oelek_*` tables and
   does not modify Tea Time's data.
2. In the project's **SQL Editor**, run `supabase/schema.sql`. It creates the
   catalogue, ratings, private hourly counters, own-vote read policy, public
   aggregate view, and voting function. Re-running it preserves existing votes.
3. Enable **Authentication → Sign In / Providers → Allow anonymous sign-ins**.
4. Copy the project's URL and **publishable** API key (a legacy `anon` key also
   works). Never use a secret or `service_role` key in website configuration.
5. In the Oelek GitHub repository, **Settings → Secrets and variables → Actions
   → Variables**, add `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`.
6. Re-run the **Deploy Oelek** workflow or push to `main`.

Visitors don't create accounts or enter an email/password. On their first vote,
Supabase creates an anonymous session stored in this browser. The database
allows one vote per session per sambal and up to 60 changes/removals per hour;
the UI also has a four-second cooldown. Clearing site data or changing browser
creates a fresh identity, so this is not a guarantee of one vote per person.
Existing public votes remain in the database after browser data is cleared;
that browser can no longer manage those votes without its original session.

Only public vote totals can be read by everyone. Each session can read its own
votes and write only through the validated `oelek_rate` function. The shelf
continues using localStorage only, without cloud sync. Unconfigured/offline
ratings display an honest status instead of fake averages or local-only totals.

For a local preview, set the same environment variables and run
`node scripts/configure-ratings.js`, then `node build.js` for the standalone
copy. GitHub Pages generates its config from repository variables on deployment.
The Supabase browser SDK is loaded from a pinned CDN URL only when configured.

Setup references: https://supabase.com/docs/guides/auth/auth-anonymous and
https://supabase.com/docs/guides/getting-started/api-keys.

## Additional profiles

Nineteen source-linked profiles bring the current catalogue to 260, including three boiled (rebus) sambals: Sambal Mie Ayam (the jar on every bakmi, mie ayam and bakso cart; Pairing always puts it first for noodle, meatball and soto dishes: `CLASSIC` in js/pairing.js pins the sambal Indonesians actually eat with a dish ahead of Claude's or the matcher's other picks, and tells Claude about it), Sambal Terasi Tomat Rebus and Sambal Cabai Hijau Rebus. These are independently documented additions, not a reconstruction of the 257 entries in the UGM survey. Home-recipe locations are labelled as such; flavour scores and suggested pairings remain editorial. Existing IDs and card templates are unchanged.

For an existing Supabase project, run the **contents** of `supabase/additional-sambals.sql` in its SQL Editor to enable voting on the new profiles (re-run it after each addition; it is idempotent). This only registers their IDs and leaves votes untouched. Fresh installations can use the updated `supabase/schema.sql`.
