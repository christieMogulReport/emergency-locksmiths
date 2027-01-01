# Nightly page backlog

Ranked by **expected** search demand (high-intent, everyday problems first). These are editorial estimates, not measured volumes: before writing each page, sanity-check with Google autocomplete/"People also ask". Every page needs sourced prices and a scam-avoidance angle. Mark `[x]` when published.

- [x] 1. Locked out of your house at night: what to do and what an emergency locksmith costs (`locked-out-of-house-at-night-cost`)
- [x] 2. Locked keys in your car: what to do and what an emergency car lockout costs (`locked-keys-in-car-lockout-cost`)
- [x] 3. How to tell if a locksmith is a scam (the full checklist, printable) (`how-to-tell-if-locksmith-is-scam-checklist`)
- [x] 4. How much does a locksmith cost? Price list by job (lockout, rekey, replace, car keys) (`locksmith-cost-price-list`)
- [x] 5. How to find a legitimate 24-hour locksmith near you (verify address, licence, vehicle) (`how-to-find-legitimate-24-hour-locksmith`)
- [x] 6. Rekey vs. replace locks: which to choose and what each costs (`rekey-vs-replace-locks-cost`)
- [x] 7. Rekeying your locks after a break-in: what to do in the first 24 hours (`rekeying-locks-after-break-in`)
- [x] 8. Lost your keys: should you rekey? (and what if your address was on the keychain) (`lost-keys-should-you-rekey`)
- [x] 9. Car key replacement when all keys are lost: locksmith vs. dealer cost (`car-key-replacement-all-keys-lost-cost`)
- [x] 10. Broken key stuck in the lock: what to do and what extraction costs (`broken-key-stuck-in-lock-extraction-cost`)
- [x] 11. Locked out of your apartment: landlord, locksmith, or maintenance? Who pays (`locked-out-of-apartment-who-pays`)
- [x] 12. Moved into a new home or apartment: rekey checklist and cost (`moved-into-new-home-rekey-checklist-cost`)
- [x] 13. What is the $19 locksmith quote? Bait-and-switch explained, with real complaints (`19-dollar-locksmith-quote-bait-and-switch`)
- [x] 14. Does homeowners or renters insurance cover a break-in lock repair? (`does-insurance-cover-break-in-lock-repair`)
- [x] 15. Locksmith after-hours fee: is the surcharge normal? (nights, weekends, holidays) (`locksmith-after-hours-fee-surcharge`)
- [x] 16. Smart lock locked out or dead battery: what to do (`smart-lock-dead-battery-locked-out`)
- [x] 17. Lockout with a child or pet inside: when to call 911 vs. a locksmith (`lockout-child-or-pet-inside-911-or-locksmith`)
- [x] 18. Does roadside assistance (AAA, insurance, car maker) unlock your car for free? (`does-roadside-assistance-unlock-car-free`)
- [x] 19. Business lockout: commercial locksmith emergency costs and what to ask (`business-lockout-commercial-locksmith-cost`)
- [x] 20. Locked out of a storefront or office after hours: landlord, alarm company, and locksmith order of calls (`locked-out-of-storefront-office-after-hours-who-to-call`)
- [x] 21. Door damaged after a break-in: emergency board-up, door repair, and lock replacement (`door-damaged-after-break-in-board-up-repair`)
- [x] 22. Mobile locksmith vs. locksmith shop: differences and which to call (`mobile-locksmith-vs-locksmith-shop`)
- [x] 23. Locksmith licensing by state: which states require it and how to check (`locksmith-licensing-by-state`)
- [x] 24. How to report a locksmith scam (FTC, state attorney general, BBB, card dispute) (`how-to-report-locksmith-scam`)
- [x] 25. Ex-partner or roommate moved out: when and how to change the locks (`ex-partner-roommate-moved-out-change-locks`)
- [x] 26. Locked out of a safe or lockbox: who can open it and the cost (`locked-out-of-safe-or-lockbox-cost`)
- [x] 27. Garage side door and sliding door lockouts: options that avoid damage (`garage-side-door-sliding-door-lockout`)
- [x] 28. How to pick a locksmith before you need one (save a number in your phone) (`how-to-pick-a-locksmith-before-you-need-one`)
- [x] 29. What to do when a locksmith wants cash only (`locksmith-wants-cash-only`)
- [x] 30. Keyless entry or key fob failure: locksmith vs. dealer (`key-fob-not-working-locksmith-vs-dealer`)
31. Emergency locksmith in [city] — repeatable city template, only with verified listings (expanded into 31a–31j below)
- [x] 31a. Emergency locksmith in Austin, TX (`emergency-locksmith-austin-tx`) — listings: `content/verified-listings/cities.json` → Austin (4 verified)
- [x] 31b. Emergency locksmith in Houston, TX (`emergency-locksmith-houston-tx`) — listings: `content/verified-listings/cities.json` → Houston (4 verified)
- [x] 31c. Emergency locksmith in Los Angeles, CA (`emergency-locksmith-los-angeles-ca`) — listings: `content/verified-listings/cities.json` → Los Angeles (5 verified)
- [x] 31d. Emergency locksmith in Chicago, IL (`emergency-locksmith-chicago-il`) — listings: `content/verified-listings/cities.json` → Chicago (4 verified)
- [x] 31e. Emergency locksmith in New York City, NY (`emergency-locksmith-new-york-city-ny`) — listings: `content/verified-listings/cities.json` → New York City (5 verified)
- [x] 31f. Emergency locksmith in Dallas, TX (`emergency-locksmith-dallas-tx`) — listings: `content/verified-listings/cities.json` → Dallas (4 verified, checked 2026-12-22)
- [x] 31g. Emergency locksmith in San Antonio, TX (`emergency-locksmith-san-antonio-tx`) — listings: `content/verified-listings/cities.json` → San Antonio (3 verified, checked 2026-12-22)
- [x] 31h. Emergency locksmith in Phoenix, AZ (`emergency-locksmith-phoenix-az`) — listings: `content/verified-listings/cities.json` → Phoenix (4 verified, checked 2026-12-22; Arizona has no locksmith license)
- [x] 31i. Emergency locksmith in Philadelphia, PA (`emergency-locksmith-philadelphia-pa`) — listings: `content/verified-listings/cities.json` → Philadelphia (4 verified, checked 2026-12-22; Pennsylvania has no locksmith license)
- [x] 31j. Emergency locksmith in San Diego, CA (`emergency-locksmith-san-diego-ca`) — listings: `content/verified-listings/cities.json` → San Diego (3 verified, checked 2026-12-22)

**City pages (item 31): repeatable structure.** Verified local locksmiths for the first five cities are saved in `content/verified-listings/cities.json` (see `content/verified-listings/README.md`), checked 2026-12-18; Dallas, San Antonio, Phoenix, Philadelphia and San Diego were added and checked 2026-12-22. Build one city page per night, in the order below. Each city page uses the same structure:
1. **Short answer** for someone locked out in that city right now.
2. **Local licensing lookup:** who licenses locksmiths there and the official lookup link (Texas DPS TOPS for Austin, Houston, Dallas and San Antonio; California BSIS/DCA for Los Angeles and San Diego; Illinois IDFPR for Chicago; NYC DCWP for New York City; Arizona and Pennsylvania have no locksmith license, so for Phoenix and Philadelphia explain what can be checked instead, such as Pennsylvania's home improvement contractor registration), linked to `/locksmith-licensing-by-state/`.
3. **Typical lockout price ranges**, from cited sources (national ranges already used on `/locksmith-cost-price-list/`, plus any cited local source). Never invent local prices.
4. **Scam warning signs** for that city, linked to `/how-to-tell-if-locksmith-is-scam-checklist/` and `/how-to-find-legitimate-24-hour-locksmith/`. Keep lead-gen and pay-per-call links off these pages.
5. **Verified local locksmiths table** from `content/verified-listings/cities.json`: name, street address, phone, website, 24/7 or emergency scope, and license status exactly as recorded (`verified_official`, `self_reported_on_site`, or `not_listed_on_site`). Say "call to confirm" and give the verification date. Re-check each business's site and license on the night of publishing; drop any that no longer check out, and never add unverified businesses.
- [x] 32. Locksmith costs on holidays (Thanksgiving, Christmas, New Year's) and how to avoid the holiday markup (`locksmith-holiday-cost-thanksgiving-christmas`)

**Added 2026-12-28 (items 1–32 all published).** New in-niche ideas, ranked by expected winter/everyday demand; X lockout chatter on 2026-12-28 showed frozen-lock posts, so 33 went first.
- [x] 33. Frozen lock on your car or front door: how to thaw it safely and when to call a 24-hour locksmith (`frozen-lock-car-or-house-what-to-do`)
- [x] 34. Will a locksmith ask for ID or proof of address? What legitimate locksmiths require before opening a door (`locksmith-id-proof-of-residence`)
- [x] 35. Key won't turn in the lock or car ignition: causes and when to call a locksmith (`key-wont-turn-in-lock-or-ignition`)
- [ ] 36. Can police or the fire department unlock your house or car? (`can-police-fire-department-unlock-door`)
- [x] 37. Locked out on New Year's Eve or New Year's Day: who's open and what it costs (`locked-out-new-years-locksmith`)
