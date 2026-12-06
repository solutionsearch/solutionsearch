# Criteria for choosing a smartphone for an elderly user in Ukraine (signal, blackouts, banking, accessibility, durability, alerts)

Research budget was about 15 tool calls. Several sub-questions could not be sourced and are listed under Gaps. Nothing below is filled from memory without a source.

## 1. Weak mobile signal: reception, bands, VoLTE/VoWiFi, SIM/eSIM, 5G, chipsets

### Takeaway
The most actionable criterion is a phone that is officially sold in Ukraine and on the operator's VoLTE/VoWiFi list, with both enabled. All three operators run Wi-Fi calling, which requires VoWiFi-capable firmware, a 4G SIM and a working Wi-Fi connection. 5G (n78) is only a pilot in a few cities (as of July 2026), so it should not drive the choice. I found no operator-published LTE band lists and no independent chipset antenna/modem comparisons.

### Cited Findings
- Vodafone Ukraine VoLTE requires: 4G/LTE-capable SIM (check via *222#), an official phone intended for the Ukrainian market, up-to-date firmware; activation via USSD *888*7# or the My Vodafone app, then switching "VoLTE calls" on in phone settings. VoLTE works only inside Vodafone LTE coverage, and does not work in roaming. No model list is on the page; it says the list may be incomplete. — [Vodafone VoLTE/VoWiFi](https://www.vodafone.ua/en/volte-vowifi)
- Vodafone: iPhone needs iOS 17.0+. When both VoLTE and VoWiFi are on, iPhones prioritise VoLTE then VoWiFi; Android prioritises VoWiFi then VoLTE unless changed. — [Vodafone VoLTE/VoWiFi](https://www.vodafone.ua/en/volte-vowifi)
- Vodafone says eSIM works correctly only on devices certified in Ukraine. — search snippet of [Vodafone eSIM page](https://www.vodafone.ua/en/services/esim) (snippet only, I did not fetch the full page)
- VoWiFi launch dates: lifecell Sept 2022 (first in Ukraine), Vodafone 2 Dec 2024, Kyivstar 11 Dec 2024. Supported-device counts at Feb 2025: lifecell 33 Apple/129 Samsung/13 Google/76 Xiaomi/27 Huawei/37 Motorola/others; Vodafone 28 Apple/58 Samsung/5 Xiaomi/6 Nokia/10 Motorola; Kyivstar 28 Apple (iOS 17+) and about 10 vendors in progress. Needs USIM with 4G, model on operator's list, Wi-Fi coverage; not in roaming; in airplane mode calls work only about 10 minutes. Activation: Kyivstar automatic; Vodafone *888*7#; lifecell button on site. — [Mind.ua, 14 Feb 2025](https://mind.ua/publications/20285137-vowifi-vid-kiyivstar-vodafone-ukrayina-ta-lifecell-skilki-abonentiv-uzhe-koristuyutsya-tehnologie)
- Later press says Kyivstar's VoWiFi list has over 300 models and VoLTE list almost 300 models; in Dec 2025 over 8.5M Kyivstar subscribers used VoLTE and 1.4M used VoWiFi. — search summaries of [Interfax-Ukraine](https://interfax.com.ua/news/press-release/1069446.html) and [ITC.ua](https://itc.ua/ua/novini/abonenty-kyyivstar-zgeneruvaly-40-golosovogo-trafiku-z-volte-ta-vowifi-lviv-ta-kyyiv-v-liderah/) (search snippets, not fully read)
- VoWiFi purpose: calls over home Wi-Fi when mobile signal is weak or absent (semi-basements, thick walls); billed as ordinary calls. Android path is Connections / Wi-Fi calling (names vary). lifecell activation USSD *127#; Kyivstar 4G check *245*4#. The article notes that base stations often lose power or get overloaded in outages. — [dev.ua](https://dev.ua/news/mobilna-merezha-liahla-yak-dzvonyty-cherez-wi-fi-za-dopomohoiu-vowifi-1770108433)
- lifecell (H1 2026): 4.5M VoLTE-compatible smartphones = 66% of subscriber devices; VoLTE also on eSIM smartwatches; eSIM share of new connections 22% (8% in 2022); active eSIMs +34% YoY. — search summary of [dev.ua / lifecell](https://dev.ua/news/lifecell-za-rik-zbilshyv-kilkist-korystuvachiv-volte-u-25-razy-tretyna-holosovoho-trafiku-u-merezhi-kompanii-ide-cherez-4g-1773238461) and [dev.ua eSIM](https://dev.ua/news/kozhne-piate-nove-pidkliuchennia-v-lifecell-prypadaie-na-esim-1783596398) (snippets)
- Vodafone made all prepaid tariffs available as eSIM. — [ITC.ua](https://itc.ua/ua/novini/vodafone-go-full-esim/amp/) (headline from search results only)
- 5G in Ukraine: pilot, NSA mode, 100 MHz blocks in n78 (3500 MHz) per operator. Kyiv open test started 22 July 2026 (fourth city after Lviv, Borodianka, Kharkiv; Odesa next). Vodafone about 150 sites on Nokia, also LTE B38 on the same antenna; Kyivstar mixed Ericsson/Huawei; lifecell Ericsson, fewest sites. Source is MZU community measurements. — [dev.ua, 24 Jul 2026](https://dev.ua/news/tekhnichni-detali-5g-v-kyievi-1784895810)
- 5G access needs USIM/eSIM and a phone with n78. — search summary of [Thepage.ua](https://thepage.ua/ua/news/yak-pidklyuchiti-5g-v-ukrayini-instrukciya-dlya-kiyivstar-vodafone-ta-lifecell) (snippet)
- Kyivstar is refarming 2100 MHz for LTE (1.5x speed claimed in those locations). — search summary of [dev.ua](https://dev.ua/news/tekhnichni-detali-5g-v-kyievi-1784895810) (snippet, not verified on the page)

### Inferences
- Since all three VoWiFi lists are per-model and firmware-gated, a phone should be checked against the current operator list for the aunt's operator before purchase; having a SIM that supports 4G is also a precondition.
- Wi-Fi calling helps only where Wi-Fi exists and the router and ISP are powered. During a blackout the home router is often off, so VoWiFi is mainly useful for poor indoor coverage, not for total outages (inference; dev.ua does not state this).
- Practical band set to look for (LTE B1/B3/B7/B8/B20 mentioned in the brief) could not be confirmed per operator; treat as unverified.
- n78 5G is only in pilot cities, so 5G support is nice-to-have, not a signal criterion.

### Gaps
- Per-operator LTE band lists (B1/B3/B7/B8/B20 etc.) for Kyivstar, Vodafone, lifecell: not found on operator sites in the searches I ran. Only B38 (Vodafone) and 2100 MHz refarming were mentioned.
- Whether phones sold in Ukraine ship with VoLTE/VoWiFi enabled: not found; operators say the phone must be official and on the list, and Vodafone needs USSD activation first.
- Dual-SIM dual-VoLTE vs dual-standby behaviour in Ukraine: not found.
- Operator eSIM compatible-device lists and Kyivstar eSIM page: not fetched; only press snippets.
- 5G impact on battery/signal in weak coverage: no sourced Ukraine-specific or independent data found.
- Independent tests of antenna/modem quality across Qualcomm/MediaTek/Exynos/Unisoc: none found.

## 2. Blackouts: battery, charging, power banks, low-power, silicon-carbon

### Takeaway
Independent tests show large silicon-carbon batteries (6800 to 8000 mAh) give long browsing/video/call times, but results depend heavily on SoC efficiency and tuning, not capacity alone. For power-bank and portable-station compatibility, charge-limit features, reverse charging and cold or weight drawbacks of Si-C, I found no usable sourced data.

### Cited Findings
- Android Authority (Oct 2026) test: Oppo Find X10 Pro Max (8000 mAh Si-C, Dimensity 9600) beat OnePlus 15 (7300 mAh), Galaxy S26 Ultra (5000 mAh) and Pixel 11 Pro XL (5100 mAh) in 4K playback, capture, web browsing and Zoom; web or video-call time over 14 hours; author got about two days typical use. Credits the 2nm chip and tuning, not only the cell. Charging took about 80 minutes (mostly near 30 W). Si-C packs now range 6000 to 10000 mAh; flagship Ultra/Pro Max near $1500, OnePlus 15 $900, 15R $699. Article does not discuss weight, cold, cycle life or safety. — [Android Authority](https://www.androidauthority.com/silicon-carbon-battery-test-3719519/)
- PhoneArena figures as relayed by TechRepublic: OnePlus 15 (7300 mAh Si-C) 14 h 16 min gaming, over 30 h browsing; Xiaomi 17 Ultra (6800 mAh) 7 h 10 min gaming, 22 h 39 min browsing. Processor efficiency, display and thermals matter as much as capacity. — [TechRepublic](https://www.techrepublic.com/article/news-smartphones-biggest-batteries-compared/) (via search summary)
- Notebookcheck: silicon expands up to about 300% on charge, which threatens stability and lifespan; makers mitigate with nano-structuring, carbon coating and silicon oxide. — [Notebookcheck](https://www.notebookcheck.net/Smartphone-battery-capacity-race-7000mAh-becomes-new-benchmark.934933.0.html) (via search summary)
- GSMArena called the Realme GT 7 (7000 mAh) the battery-life king in its lab tests (June 2025); hour figures not retrieved. — [GSMArena](https://m.gsmarena.com/newscomm-67976.php)
- GSMArena (Apr 2025) noted Samsung, Apple and Google had not adopted silicon batteries. — [GSMArena](https://www.gsmarena.com/new_chinese_flagships_at_the_end_of_the_year_to_have_at_least_7000_mah_batteries-news-67323.php)

### Inferences
- For a user whose main load is calls, banking and news, a 6000+ mAh Si-C phone with an efficient chip could plausibly last 2+ days, but the tests above are flagship models; mid-range figures were not found.
- Slower real-world charging in the Oppo test means higher capacity does not shorten blackout recharge dependence automatically.

### Gaps
- Independent runtimes for 5000 mAh vs 6000 vs 7000+ mAh mid-range phones: only flagship data found.
- USB-PD / power bank / small portable station guidance and phones that do not charge from them: nothing sourced.
- Reverse charging phone list; battery protection/charge-limit features: not researched.
- Si-C drawbacks (weight, cold, safety): no source found; Android Authority explicitly does not cover them.
- Low-power-mode features: not researched.

## 3. Banking apps: Android versions, Play Integrity, root, Huawei, NFC

### Takeaway
PrivatBank states that root, unlocked bootloader, custom ROMs and Android versions no longer supported by Google can trigger Play Integrity failure and block functionality (documented for its Terminal merchant app). Exact current minimum Android versions for Privat24, monobank and Diia could not be confirmed.

### Cited Findings
- PrivatBank page on Play Integrity: device must have original certified Android; root, unlocked bootloader, custom ROMs (LineageOS, PixelExperience), test builds, and Android versions no longer supported by Google are listed as causes for failing; failing blocks payment acceptance automatically. It lists models with widespread restrictions (some Pixel, Samsung, Xiaomi, Ulefone, Doogee, rugged and POS devices). It names no minimum Android version. This concerns the "Термінал" app, not Privat24 itself. — [PrivatBank handbook](https://privatbank.ua/handbook/bezpeka-ta-google-play-integrity)
- Google docs: the "basic" integrity verdict passes even with root or unlocked bootloader; "device" and "strong" verdicts need certified Android build; "meets-strong-integrity" on Android 13+ requires a security update within the last year. — [Android Developers blog](https://android-developers.googleblog.com/2025/10/stronger-threat-detection-simpler.html) and [verdict docs](https://developer.android.com/google/play/integrity/verdict) (via search summary)
- Older, possibly stale figures: a PrivatBank apps page states Android 4.4+ for Privat24 (page may be outdated); a 2018 monobank reply on Minfin cited Android 4.4. — [PrivatBank apps](https://privatbank.ua/apps), [Minfin](https://minfin.com.ua/ua/company/monobank/review/116945/) (snippets only, treat as stale)

### Inferences
- A phone with a long vendor security-update window reduces the risk of becoming "unsupported" for strong Play Integrity; an official locked-bootloader device with Google services is the safe baseline.

### Gaps
- Current minimum Android for Privat24, monobank, Diia, Oschadbank: not found.
- Whether Huawei phones without Google services work with these banks: not found.
- NFC requirements beyond payments (e.g. card activation, Diia): not found.
- Documented cases of apps dropping old Android versions: only a generic finance.ua article title surfaced ([finance.ua](https://news.finance.ua/ua/bankivs-kyy-zastosunok-ne-pracyuye-pislya-onovlennya-yak-ce-vypravyty)); contents not read.
- Google Pay/NFC in Ukraine: not researched.

## 4. Accessibility for a person in glasses

### Takeaway
Little authoritative sourcing found. Hearing-aid compatibility is rated M/T (M4/T4 best), and reviewers recommend adjustable font size, loud volume, vibration alerts. Screen-size sweet spot, brightness, simple modes and the RNIB/AARP/Which? guidance were not found.

### Cited Findings
- Hearing-aid compatibility rating M4/T4 is the highest; some guides treat M3/T3 as the practical floor; iPhone 16e is cited as M3/T4. Source is senior-oriented and partly affiliate content, not AARP/RNIB/Which?. — [SeniorList](https://www.theseniorlist.com/cell-phones/best/hearing-impaired/) and [HearingTracker](https://hearingtracker.com/resources/best-smartphones-for-hearing-loss-and-hearing-aids)
- Guides highlight volume range, easy volume controls and vibrating alerts, and adjustable font size for vision. — same search results, e.g. [NCOA](https://ncoa.org/adviser/cell-phones/best-cell-phones-for-seniors)

### Inferences
- Because M/T ratings are mainly a US (FCC) concept, availability on phones sold in Ukraine is unknown.

### Gaps
- No AARP, RNIB or Which? pages surfaced. Screen size sweet spot, outdoor brightness, Samsung Easy Mode / Xiaomi Simple mode / Moto / Android's own options, voice assistant in Ukrainian, loudspeaker and ringtone volume measurements, haptics: not found.

## 5. Durability and carrying

### Takeaway
No sources gathered.

### Cited Findings
- None.

### Gaps
- IP54 vs IP67 vs IP68, Gorilla Glass, drop-test and plastic vs glass evidence: not researched in this pass.

## 6. Air-raid alert apps and aggressive battery management

### Takeaway
The problem is documented. The developer of "Повітряна тривога" (Ajax Systems) tells users on Xiaomi and Huawei to enable autostart/background running, and Dontkillmyapp ranks Huawei, Xiaomi, OnePlus and Samsung as the worst offenders while Google/Pixel and Android One are the best.

### Cited Findings
- Ajax says some manufacturers added settings that block apps' notification attempts; Xiaomi needs Autostart enabled; Huawei needs Auto-launch, Secondary launch and Run in background in Battery/Launch settings. — [Ajax Systems blog](https://ajax.systems/ua/blog/air-alert-update/)
- Dontkillmyapp ranking: Huawei #1, Xiaomi #2, OnePlus #3, Samsung #4 (each 5 poo emoji), Oppo #8 (4), Motorola #13 (3), Google AOSP (Android One/Pixel/Nexus) 0. The site says these makers "prefer battery life over proper functionality of your apps". — [dontkillmyapp.com](https://dontkillmyapp.com/)
- The app has been updated with an official alert map and API (v3). — [DOU](https://dou.ua/lenta/news/air-alarm-application-version-3/)

### Inferences
- Phones from Pixel/Android One class, or Motorola, need less setup; for Xiaomi/Huawei/Samsung/Oppo the aunt's phone should be configured once (autostart, unrestricted battery, notification permission) and re-checked after updates.

### Gaps
- No Ukraine-specific independent test comparing alert delivery by brand; ranking is global and dated, and Huawei phones sold now lack Google services.
