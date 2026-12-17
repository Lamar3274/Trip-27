# Changelog

## 2026-12-17: faster sheet syncs (triphq-v15)
- The sheet script (version 5) reads and saves its month-tab memory in one go instead of hundreds of separate calls, so a sync takes about 6 seconds instead of 17. Totals and behaviour are unchanged. Copy script gives this version.

## 2026-12-13: Trip HQ keeps itself in step (triphq-v14)
- Trip HQ now syncs with the Travelling £ sheet whenever it's opened or brought back to the front (at most every 10 minutes, straight away if a spend is waiting), and when signal returns. Spending logged in the Life Dashboard shows in Trip HQ's Budget without tapping Sync now.

## 2026-12-10: month tabs fixed (Trip HQ triphq-v13)
- The sheet script now fills the month tabs itself from the Trip spending rows. It's the only writer, so Trip HQ and the Life Dashboard can no longer disagree and create phantom "Typed in the Dec tab" rows (the £351.86 Eating out one came from this). A number typed into a month tab is still kept, as a row on Trip spending. Copy script gives this new version.

## 2026-12-10: merged (Trip HQ triphq-v12)
- Brings together the 7 Dec booking changes (v10, v11: hotel bookings overtake planned stays; a linked booking counts as Booked) and the sheet-script update below.

## 2026-12-09: sheet script matches the live one
- More › Data › Copy script now includes the read-only summary that Life Dashboard's Travel fund reads (carried-forward Savings formulas aren't counted twice). It is the same script that runs in the Travelling £ sheet, so pasting it again no longer breaks the dashboard link.

## 2026-11-28: Adventure List new look (adv-v5)
- Same palette as Trip HQ (sand and lagoon teal, night lagoon in dark), the same country colours on the country and place headers, soft cards, and outline icons in the bottom bar with a tinted pill for the current tab. Priority shows as a dot instead of a coloured edge.

## 2026-11-26 (later): new look (Trip HQ triphq-v9)
- Warmer colours: sand background, lagoon-teal buttons, and one colour per country (saffron Thailand, jade Vietnam, ocean Philippines) on dates, headings and the Next up card. Bricolage headings to match the bucket list. Works in light and dark.
- Quick spend: Just me / Split ÷2 / Split ÷3.

## 2026-11-26 (later): Now page, connect link (Trip HQ triphq-v8, Adventure List adv-v4)
- Adventure List: Map and Journal pages removed. New Now page: your current or first stop and the next one with their bucket lists and side trips, what to book in the next 6 weeks, and must-dos not booked yet. Existing journal entries still show in Recap.
- Trip HQ: a connect link (#sync=…) sets up the spreadsheet on another device in one tap. The sync code can be edited.

## 2026-11-26 (later): sync fills your month tabs (Trip HQ triphq-v7)
- The spreadsheet sync now also fills the GBP and BHAT cells in the Travelling £ month tabs, per category, and never touches formulas. Numbers you type there come back to the app as adjustments.

## 2026-11-26 (later): map removed (Trip HQ triphq-v6)
- The schematic map is gone from Trip HQ. Saved places are a plain list under More › Places, and each one still has Open in Maps.

## 2026-11-26: itinerary planner (Trip HQ triphq-v5, Adventure List adv-v3)
Trip HQ
- The itinerary is now the home screen: a "Next up" countdown, month shortcuts, stays grouped by month and country, nights per stay, and Booked / Planned / Idea labels.
- A stay only shows as Booked when a booking with a confirmation number is linked to it. It can't be set to Booked by hand.
- Warnings for overlapping stays, nights with nowhere planned, overlapping hotel bookings, and side trips over nights you've already paid for.
- Tap a stay to see its bookings, flights in and out, side trips, ideas, and the bucket-list items for that place (read from and saved to the Adventure List).
- Your new route from the brief is loaded as Planned. The old route is kept under More › Data › Itinerary versions.
- Philippines or more Thailand (30 Jan – 17 Feb) is a switch; the option you're not using is kept, not deleted.
- Pai is a 19–21 Dec side-trip idea under Chiang Mai. The Chiang Mai hotel is unchanged.
- Chaba Loft: confirmation number, Booking.com, payment scheduled, free cancellation until 11 Dec, price kept at £190.
- Editing a stay's dates can move every later planned stay with it. Booked stays never move.
- New Bookings tab: things to check, deadlines (free cancellation, scheduled payments, tasks due soon), and Needs booking (stays without accommodation plus "book ahead" activities).
- New Ideas tab: type "Maybe visit Pai for two nights" and it works out the place, region, nights, suggested dates and starter activities. Then add it to the itinerary or bucket list, edit it, or dismiss it.
- ChatGPT / Claude import: copy a prompt, paste the reply, then preview and tick what to apply. Booked stays are protected, duplicates are skipped, bookings are never imported, and a version is saved first.
- Search across stays, bookings, bucket list, ideas and checklist. The map shows your route in order.
- Budget: syncs spending with a Google Sheet tab ("Trip spending") through a small Apps Script, in both directions; the newest change wins. CSV download added.
- Fixed: the bookings merge used to overwrite and blank fields you'd typed. It now only fills empty fields.
- Fixed: on the public (redacted) copy, a fresh install only created one of the four bookings.

The Adventure List
- Statuses: Idea, Interested, Planned, Booked (needs a reference), Done, Skipped. Old ones carry over.
- New fields: booking needed, duration, suggested time, booking reference and date, price. New categories: Shopping, Working base.
- Place dates now come from the Trip HQ itinerary, so moving a stay moves its activities' dates too.
- About 40 bucket-list items from the brief added (Pai, Bohol, Cebu, Siargao, Similan, Maya Bay, Ha Long cruise and more), with no duplicates. Mae Kampong is now a day trip.
- A "Completed experiences" section on the home screen.

## 2026-11-25
Trip HQ (service worker triphq-v3)
- Unreadable saved data is now copied aside (key triphq-corrupt-<time>) instead of overwritten; a message tells you to restore a backup.
- A snapshot (triphq-snap) is saved before any migration runs.
- Visible warning if saving fails.
- More > Data: Download full backup (JSON, includes Wallet photos), Restore from file, last-backup date.
- "Update ready" banner (Reload / Later); never reloads on its own.

The Adventure List (service worker adv-v1)
- Now an installable offline PWA: manifest, service worker, icons. Only deletes its own adv- caches.
- Google Font cached after first online visit, with system-font fallback.
- Same safe-load, snapshot (adv-snap), backup file (includes journal photos), restore-from-file and update banner.
- today() now uses the local calendar date (it used the UTC date before).

Not yet done: real iPhone test; Home-screen backup reminder; Adventure List photos still live inside localStorage (about 5 MB limit).

## 2026-11-25 (later): one site, two apps
- New landing page (index.html) with buttons for both apps; small "switch app" link at the top of each app.
- Service workers bumped: triphq-v4, adv-v2 (existing installs will show the Update ready banner).
- Merge import now also matches bookings by title + date, so real booking details update a redacted placeholder instead of duplicating it. Verified: merging twice changes nothing.
- Seeded flight item title no longer contains the booking reference.

## Hotel bookings now overtake the plan (triphq-v10)
- Adding, editing or importing a hotel booking links it to the matching planned stay (or adds one), copies the booking dates, trims or hides planned stays it overlaps, and never touches stays that are already Booked.
- Accommodation is recognised by type Hotel, or Other with a hotel-style name. A missing check-out date is read from "N nights" in the title or notes.
- Runs once on load for bookings not yet linked. A saved version ("Before booking: ...") is made first so the old plan can be restored.
- A stay with any linked booking now shows Booked (a confirmation number is no longer required), so it no longer says "Needs accommodation" (v11).
