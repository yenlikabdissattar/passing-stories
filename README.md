# Passing Stories

A history map of Sinchon, Seoul: walk around Yonsei, Ewha and Sinchon station and read what happened where.
Team 5 hi-fi prototype for the Interaction Design course (Yonsei UIC, Fall 2026).

**Open it:** https://yenlikabdissattar.github.io/passing-stories/

- On a phone it fills the screen like an app. In Safari use Share > Add to Home Screen (Chrome: menu > Add to Home screen) to open it full screen.
- On a laptop you see the phone. The ‹ Screens › bar at the top steps through every screen and opens the full list.
- For user tests, open https://yenlikabdissattar.github.io/passing-stories/?test (hides the Screens bar). Add `&fresh` for each new participant (`?test&fresh`): it clears the stamps, reading history and tips saved on that device.

This is a class demo with sample data. Kept stamps, notes and photos are stored only in your own browser. Please don't enter personal information.

## Sinchon Archive Finds (updated daily)

**Open it:** https://yenlikabdissattar.github.io/passing-stories/archive/

Public-archive records about the Sinchon area (photos, maps, documents) that a scheduled collector finds every day. The page reads `archive/finds.json`, which the collector rewrites and pushes after each run with `archive/build_finds.py`.

Every record, image and description comes from the source named on its entry (mainly the Seoul Historical Archive / Seoul Museum of History). Rights stay with those sources and reuse follows each record's licence. English titles and notes are our translations. Passing Stories takes no responsibility for what these sources deliver; check the original record before using anything.

The images in `archive/img/` are copies of the archive's own preview images (KOGL Type 1, except two KOGL Type 2 plans), credited to the Seoul Museum of History on every view.

## What's inside

- Map of Sinchon you can drag and zoom, with 21 history pins (13 stories + 8 added from the archive) and walking routes. It opens on you, with the nearest story you haven't kept at the bottom.
- All 93 archive records on the map as small round pins (story pins are larger and labelled). Zoom in to see their photos; tap one to see it full size with its date, place, description and source link. Records that cover the whole area sit in the middle of Sinchon; positions of the others are approximate unless the record names an address.
- Search by place name (English or Korean), year, topic or words in the story
- A story for every place: a 1-minute summary and a longer detailed version (2–5 min), with archive photos inside the story. The Yun Dong-ju stone has the full 5-minute version.
- Archive button: all 93 Seoul Historical Archive records about Sinchon, filtered by photos, maps and decade, each opening full size with its source link. Place cards show the archive photos for that spot. Images are saved in `archive/img/`.
- Year buttons on the map: 1942, 1927 and 1861 maps, and the 1420s (King Sejong's Yeonhuigung), with a slider to fade into today's map
- Atlas: kept stories become stamps (it shows how many you've kept, not a total to finish); turn one over to add a photo and a short note. After keeping, the app suggests the next place nearby.
- English and Korean (EN / 한 button). Story texts are in English for now; everything around them is in both languages.
- Account button in the top corner of the Atlas (design only): sign in with Google, Apple or email, then see your stamps, reading and notes, sign out or delete the account. Sign-in is simulated: nothing leaves the phone and no password is stored.
- A 3-step tutorial; the rest is explained by one-time tips the first time you meet it

## Credits

- Archive photos and historical maps: Seoul Museum of History, Seoul Historical Archive (서울역사아카이브), KOGL Type 1 (credit the source). Record numbers are shown in the app. The 1861 map (srd-415198) is from the museum collection; its licence still needs checking on its record page.
- Building photos: Korea Heritage Service (국가유산청)
- Base maps: © Mapbox © OpenStreetMap contributors. Walking distances: Mapbox Directions.
- Map library: Leaflet 1.9.4 (BSD-2-Clause), included in the page.
