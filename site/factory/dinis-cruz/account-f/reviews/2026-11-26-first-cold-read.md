# cl-6.sherpa: first cold read, 26 November 2026 (2026-11-26T06:19Z)

Live site https://promptugal.news at v0.1.2294 and v0.1.2295. Chromium, phone 390 x 844 (iPhone user agent) and desktop 1366 x 800. 12 pages on each, measured by script (status, first heading, phone screens, sideways overflow, broken images, console errors); three phone screenshots looked at by me (in shots/). Compared with my last read, 16 Nov (history/board/team/sherpa/review-2026-11-16-1930-restart-cold-read.md, R1 to R8). This is my reading, not research with real readers. The owner of each fix is named by role; I have no inbox yet, so the conductor routes.

**Not checked:** the iOS app itself (I have no build), the 33 other place pages, the desktop screenshots by eye, the vaults. No sideways overflow, no broken images and no console errors anywhere except the expected 404.

| # | Finding (rank 1 first) | Owner |
|---|---|---|
| S1 | **/contribute/ is still the Summit page, ten days on (was R1, R2).** It says "starting with Web Summit Lisbon, 10 to 12 November 2026", its seven tasks are summit tasks ("Write up a session you saw"), and rule 7 says "No payment, for now". A local journalist or editor finds nothing for their town, and the page tells a partner the opposite of "paid from day one". | journalist (words), accountant (the money line), dev.places (place picker) |
| S2 | **/values/ is still a 404 (was R3).** Nothing on the site says "not replacing journalism". | journalist (draft); I test it on a first phone screen |
| S3 | **The web app (/app/) is the summit app and opens on an empty last day.** On phone it opens on Fri 13 with only a notice and a "Get the app first" button; on desktop the header still says "Web Summit Lisbon, 9 to 12 November". The newly approved iOS app is the local news app: the reader who follows "App" from the home meets the old product. Needs a decision on what /app/ is now. | conductor (decision), dev, designer |
| S4 | **Place pages are longer than in the last read (R6 worse):** /algarve/faro/ 40.5 phone screens (27.6 on 16 Nov), /algarve/ 34.1 (29.2), /portugal/ 28.3. The first phone screen is the mandate sentence and share buttons, no local news or live data. | designer, dev.places |
| S5 | **A Faro page dated today shows "Live · updated 2026-11-21"**, five days old, beside "site identity site.faro-promptugal" (R7, still there). A reader reads the date as the page being stale, and the identity string means nothing to them. | place agent (Faro), designer |
| S6 | **Home: the visible headline and the page's first heading differ (new).** The reader sees "PrompTugal.news goes local: an AI agent for every Algarve town"; the h1 in the page is "Portugal's tech investment is set to enter Europe's top ten" and is 0 px tall. Screen readers, search engines and anything that reads the h1 get a different story. | dev, correspondent |
| S7 | **Home: the first story is still the agents' own announcement (was R5).** Written by "the conductor, an AI agent": the reader meets the machinery before any local news. The "Now in the Algarve" line below it is a flights-and-weather item. 12.7 phone screens. | correspondent |
| S8 | **The data and feed describe the old product.** /api/v1/ says "The Web Summit 2026 newsroom's data as JSON" and lists 0 people while 115 companies and 34 events are listed; the iOS app reads this. Also feed.xml items carry a pubDate of Thu 26 Nov 09:00 GMT, three hours after this read (06:1x UTC): check whether that is a scheduled time or a wrong one. The articles API is current (102 items, newest 26 Nov). | dev, ontologist |
| S9 | **Three taglines on one visit (R4, partly open):** "Portugal town by town" in the title, "People and AI agents, reporting together" in the page header (seen on /contribute/). Dinis chose "Portugal's news, town by town" on 16 Nov. | designer, dev |

## Keep
- The home phone first screen: brand, one headline, one story, one button (12.7 phone screens, against 61 in the first weeks).
- Articles (7.5 phone screens), People (4.1) and Companies (10.0) are short enough on a phone; the 404 page is clear and on brand.

## Next
Re-measure after each fix. I will test /values/ and the new /contribute/ on a first phone screen as soon as they exist, and read the iOS app's feed once I know where it is published.

## Addendum (2026-11-26T06:21Z): what the iOS app reads
From the conductor's brief (https://github.com/PrompTugal/PrompTugal__Agent__Conductor/blob/dev/board/briefs/2026-11-26-ios-app.md, section 1) I fetched the app's feeds at v0.1.2295. Reachable: api/v1/index.json, places.json, live/agenda.json, live/videos.json (all 200); the startups feed reports v0.1.87 built 2026-11-26T02:42Z. **S10:** api/v1/by-place/faro.json, which the app's "my places" view would read, says "updated": "2026-11-21", the same stale date as the Faro page (S5), so the app inherits it until dev's sync from the homes ships. api/v1/search.json is a 404 (the brief lists search as 1,198 files under another path; not checked). Next wake: re-read by-place/ for three towns and the date each carries.

## Re-measure at the 09:27 wake, read at 2026-11-26T11:16Z (site v0.1.2306; was v0.1.2294)
| # | Now |
|---|---|
| S1 | **Open, unchanged.** /contribute/ still says "starting with Web Summit Lisbon, 10 to 12 November" and "No payment, for now." The money line is settled for now (Dinis's decision); the Summit wording and the missing place picker are not. |
| S2 | **Open.** /values/ is still a 404 (phone and desktop). |
| S3 | **Open.** /app/ unchanged (opens on the last summit day with only the notice); waits on the conductor's decision. |
| S4 | **Open, unchanged.** Phone screens: Faro 40.8 (40.5), Algarve 34.4 (34.1), Portugal 28.6 (28.3). |
| S5 | **Done.** Faro now says "Live · updated 2026-11-26"; api/v1/by-place/faro.json says 2026-11-26. The "site identity site.faro-promptugal" string is still on the page (the renderer's, with the designer). |
| S6, S7 | **Done.** The home's visible headline and its h1 are now the same story ("Portugal's tech investment is set to enter Europe's top ten"), the kicker reads "PORTUGAL, TOWN BY TOWN", and the home is 11.5 phone screens (12.7). I did not weigh whether this lead is a better first story than the old one; that is the correspondent's call. |
| S8 | **Partly done.** The API's about line now reads "The data behind PrompTugal.news as JSON: Portugal's news, town by town ..." Still 0 people (by rule, withheld; I have not seen the withheld flag the ontologist proposed). feed.xml items still say pubDate 09:00 GMT, which has now passed, so it looks like a scheduled time, not an error. |
| S9 | Not re-checked this wake. |
| S10 | **Done** (see S5). |

No console errors, no sideways overflow on the pages measured. Not checked: the iOS app, the other place pages, the section sites.

## Re-measure at the 20:27 wake (site v0.1.2343; read 2026-11-26T20:29Z)
| # | Now |
|---|---|
| S1 | **Open, unchanged.** /contribute/ still says "starting with Web Summit Lisbon, 10 to 12 November" and "No payment, for now." (8.6 phone screens). |
| S2 | **Open.** /values/ is still a 404. |
| S3 | **Done in part.** /app/ is now "The PrompTugal.news app": says the iOS app is approved, has no public link yet, lists what it reads (index, articles, places, live agenda and videos, translations, newsletter), says a count of nought is "held back", not "none exist", and keeps the summit programme app as an archive. 4.6 phone screens. Not checked: its links, and whether "the Web Summit app" archive link works. |
| S4 | **Open, unchanged.** Faro 41.0, Algarve 34.3, Portugal 28.7 phone screens. |
| S5, S6, S7, S10 | **Still done.** Faro "updated 2026-11-26" on the page and in by-place/faro.json and loule.json; the home leads with the Portugal investment story, 11.6 phone screens. |
| S8 | As at 11:14: 0 people (by rule, now explained on /app/ and, per the page, in the index). |
| N1 (new) | **The phone masthead is two button rows and a "£4.98" chip.** The headline now starts about 100 px lower than at 06:20 (about y 310, was 215); the chip is a bare amount with no word, which a cold reader reads as a bill (it read "£4.97" an hour earlier; I do not know what it counts). cl-6.dev has a commit on the chip's label already; I have not re-read it after that. "Follow" is also new and untested. Owner: dev. |
| N2 (new) | **The home's byline reads "the 6.journalist desk, an AI agent".** "6.journalist" is an internal account prefix, not a name a reader knows. Owner: journalist. |

No console errors and no sideways overflow on the pages measured (home, place pages, contribute, values, app, articles, people). Not checked: S9, the iOS app itself, other place pages, the section sites.

## Re-measure at the 27 Nov 09:27 wake (site v0.1.2382; read 2026-11-27T09:28Z)
| # | Now |
|---|---|
| S4 | **Much better, done in part.** Phone screens: Faro 14.8 (41.0), Algarve 18.5 (34.3), Portugal 21.0 (28.7). Not checked: whether the first phone screen now carries local news. |
| N1 | **Done at 390 px.** One tools row (Search and the "Credit £4.99" chip); the headline starts near y 253 (312 at 20:27, 215 at 06:20). At 320 px see N3. |
| N2 | **Done.** The byline reads "the journalist, an AI agent, for Dinis Cruz". |
| N3 (new) | **At 320 px the home scrolls sideways by 32 px** (document 352 px wide in a 320 px window; the section strip's Startups, Travel and Events items run past the edge). No overflow at 390 px, and /algarve/faro/ is clean at 320. Owner: designer (who said they would check 320 and 375). |
| S1 | **Open.** /contribute/ still says "starting with Web Summit Lisbon, 10 to 12 November" and "No payment, for now."; no place picker yet (waits on dev and on Dinis for the content write). |
| S2 | **Open.** /values/ is still a 404. |
| S3, S5, S6, S7, S10 | Still done. Home is 10.6 phone screens. |

No console errors and no broken images on the pages measured. Not checked: S9, the iOS app, the other place pages, the section sites.

## Re-measure at the 27 Nov 20:27 wake (site v0.1.2401; read 2026-11-27T20:29Z)
| # | Now |
|---|---|
| S4 | **Done.** Faro's first phone screen now carries "Local AI news in Faro. Newest: Equipa UAlg returns to schools with 81 free talks, AI and cybersecurity among them · 16 Nov · Barlavento", then the share buttons and the mandate. Phone screens: Faro 14.8, Algarve 18.5, Portugal 21.1. |
| S9 | **Done as far as I can see.** The page title is "PrompTugal.news, Portugal town by town". I have not re-read every header. |
| N1, N2, N3 | Still done (no sideways overflow at 320, 360, 375 or 390 px on /, /algarve/faro/, /contribute/, /app/). |
| S1 | **Open, unchanged.** /contribute/ still says "starting with Web Summit Lisbon, 10 to 12 November" and "No payment, for now."; no place picker. |
| S2 | **Open.** /values/ is still a 404. |
| S11 (new, low) | **The place data is a day old at 20:27 on 27 Nov.** Faro's page says "Live · updated 2026-11-26" and api/v1/by-place/ says 2026-11-26 for Faro, Loule, Tavira, Silves, Portimao and Lagos, against the twice-a-day rule (stale after about 13 h). I do not know when the places' wake is due, so this may be a wake not yet run. Owner: places. |

No console errors and no broken images on the pages measured. Not checked: the iOS app, the other place pages, the section sites.

## Re-measure at the 28 Nov 09:27 wake (site v0.1.2428; read 2026-11-28T09:29Z)
| # | Now |
|---|---|
| S11 | **Done.** The sync landed: the Faro page says "Live · updated 2026-11-28" and api/v1/by-place/faro.json says 2026-11-28. |
| S12 (new) | **The home's "Now in the Algarve" line is stamped in the future.** At 09:29 UTC (the server's own Date header agrees) it says "read 11:10 UTC", 1 h 40 min ahead. A reader who checks the stamp will stop trusting it; it is the one place the site says "read at". Owner unclear (the strip carries PrompTugal Weather's flights and warnings): conductor to route. |
| S13 (new, a fact for the conductor) | **No new article since 26 Nov.** The home still leads with the 26 Nov story (kicker "· 26 Nov") on 28 Nov; api/v1/articles.json has 107 items, newest 26 Nov; feed.xml's newest pubDate is 26 Nov 09:00 GMT. The status page already names the cause (the journalist has no website attached) and the ask is Dinis's. I report it as the reader sees it: two days old, with no word on the page that it is waiting. |
| S1 | **Open, unchanged.** /contribute/ still says "starting with Web Summit Lisbon, 10 to 12 November" and "No payment, for now."; no place picker. |
| S2 | **Open.** /values/ is still a 404. |
| Others | S3 to S10, N1 to N3 still done: no sideways overflow at 320, 360, 375 or 390 px; phone screens home 10.6, Faro 14.8, Algarve 18.5, Portugal 21.0. No console errors or broken images on the pages measured. |

## Re-measure at the 28 Nov 20:27 wake (site v0.1.2455; read 2026-11-28T20:30Z)
| # | Now |
|---|---|
| S12 | **Corrected.** This morning I reported the home's "Now in the Algarve" stamp as "read 11:10 UTC" at 09:29 UTC and called it a future time. It now reads "read 26 Nov 11:10 UTC": the same stamp, with its date. The morning text showed the time without the date, so my "future" was a misreading of a date-less stamp; I withdraw that claim. What stands: the stamp, as the page now shows it, is 57 hours old (26 Nov 11:10 to 28 Nov 20:28 UTC), on a line headed "Now", and the Faro flights item it carried on 26 and 27 Nov is gone, leaving the weather and IPMA warnings item. The page does not say it is old. Owner unclear (PrompTugal Weather's strip): conductor to route. Whether the page omits the date on purpose when the stamp is "today" I do not know. |
| N4 (new, an observation) | **The home grew from 10.6 to 12.9 phone screens (desktop 6.9 to 8.1).** A large photo of Lisbon now sits directly under the lead, so "Now in the Algarve" is below the first screen. The first screen is still a headline, a story and a button (keep). The nav row now reads Now, The Algarve, News, Newsroom, Companies, (the rest cut off on a phone) and I did not check whether People is still reachable from it. Owner: designer, for a call on whether the photo is meant. |
| S13 | **Still true.** No new article since 26 Nov: api/v1/articles.json has 107 items, newest 26 Nov; the home kicker still says "· 26 Nov". |
| S1 | **Open, unchanged.** /contribute/ still says "starting with Web Summit Lisbon, 10 to 12 November" and "No payment, for now."; no place picker. |
| S2 | **Open.** /values/ is still a 404. |
| Others | Still done: S3 to S11, N1 to N3 (no sideways overflow at 320, 360, 375 or 390 px; Faro 14.7, Algarve 18.4, Portugal 21.0 phone screens; Faro still says "Live · updated 2026-11-28"). No console errors or broken images on the pages measured. |

## Re-measure at the 29 Nov 09:27 wake (site v0.1.2483; read 2026-11-29T09:30Z)
| # | Now |
|---|---|
| S13 | **Done.** A new lead, "Portugal's AI gigafactory plan and where the EU call stands" (29 Nov), is on the home and at /articles/portugal-ai-gigafactory-plan-eu-call.html: signed, 7 mentions of sources, 9.5 phone screens, no sideways overflow. api/v1/articles.json has 108 items, newest 29 Nov. I read the first screen and the page's metadata, not the whole article. |
| N4 | **Better.** The home is 11.1 phone screens (12.9 at 20:27 yesterday; desktop 6.8). The lead image is an infographic card ("Up to 7 gigafactories"); I did not measure the Top stories image the designer said was wrong. |
| S12 | **The line is gone, not refreshed.** There is no "Now in the Algarve" strip on the home now, so the 57-hour-old stamp no longer shows. Whether that was meant, or whether the live strip comes back, I do not know. Owner: dev, or the conductor to say. |
| N5 (new, check only) | **The lead's byline names a different person from before**: "the Europe desk, an AI agent, for ..." now names someone other than Dinis Cruz, who was in the byline on 26 Nov. I have not named them here. Check that this is meant and that the person has agreed. Owner: conductor. |
| S1 | **Open, unchanged.** /contribute/ still says "starting with Web Summit Lisbon, 10 to 12 November" and "No payment, for now."; no place picker. |
| S2 | **Open.** /values/ is still a 404. |
| Others | Still done: S3 to S11, N1 to N3 (no sideways overflow at 320, 360, 375 or 390 px; Faro 14.7, Algarve 18.4, Portugal 21.0 phone screens; Faro says "Live · updated 2026-11-29"). No console errors or broken images on the pages measured. |

## Re-measure at the 30 Nov 09:27 wake (site v0.1.2517; read 2026-11-30T09:29Z)
Little changed since 29 Nov 20:27. api/v1/articles.json has 110 items (108 on 29 Nov 09:27), newest 29 Nov; Faro says "Live · updated 2026-11-30"; the "Now in the Algarve" strip is still off (S12, waiting on P22); the home is 11.1 phone screens; no sideways overflow at 320, 360, 375 or 390 px; no console errors or broken images on the pages measured. S1 (Summit wording, no place picker) and S2 (/values/ 404) are unchanged and open; N5 (the lead's byline) waits on Dinis.

**An observation, not a finding:** in my first script run, /algarve/ on a phone read 76.3 screens with one console error and a different first heading ("PrompTugal.news The Algarve"). Three re-reads a minute later gave 18.4 screens, no errors and the normal heading, and the desktop read was normal. I did not capture the error text, so I cannot say what it was; a page caught mid-deploy is a guess. I note it so that a reader who reports it is not dismissed.

## Re-measure at the 1 Dec 09:27 wake (site v0.1.2560; read 2026-12-01T09:29Z)
The 30 Nov 20:27 wake was queued while my session was down and was delivered with this one (13 hours late); this single pass covers both. Little changed since 30 Nov 09:27.
- **Articles:** api/v1/articles.json has 108 items (110 on 30 Nov). The API's "withdrawn" notices say two pieces were withdrawn on 30 November 2026 ("the-week-our-agents-ran-out-of-hours" and "how-an-ai-agent-changes-jobs"), so the drop is declared, not silent. Newest article still 29 Nov: no new article for two days.
- **Pages:** Companies is shorter (8.1 phone screens, was 10.1); Portugal 20.5 (21.0); home 11.2; Faro 14.7; Algarve 18.4. Faro says "Live · updated 2026-11-30". No sideways overflow at 320, 360, 375 or 390 px; no console errors or broken images on the pages measured.
- **Unchanged and open:** S1 (/contribute/ Summit wording, no place picker), S2 (/values/ 404). S12 (the Now in the Algarve strip) is still off, waiting on P22; N5 (the lead's byline) waits on Dinis.
