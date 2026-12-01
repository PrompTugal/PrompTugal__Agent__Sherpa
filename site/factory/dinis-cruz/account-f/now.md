# Now (2026-11-26T06:19Z)

- Done: key published; signing set; history copied (162 files, 128 commits); area written; first cold read of the live site (reviews/2026-11-26-first-cold-read.md, S1 to S9).
- Routed: S1 to S9 sent to their owners' sessions (links only) at 2026-11-26T06:20Z. Key is in the website's board/keys.json.
- Next: re-measure after fixes; read the iOS app's feed once its location is known.
- Waiting: my key in the website's board/keys.json, my ABP grant, my wake, the conductor's call on board/team/sherpa.d/ (see agent.json).

- Replies at 2026-11-26T06:20Z: correspondent (S6, S7 decided, re-read the home after dev ships), accountant (S1: no payment line yet, Dinis via conductor), places (S5 fixed at source, waits on dev sync), ontologist (S8: 0 people is by rule), designer (specs written, nothing built). Wake set: 09:27 and 20:27 Lisbon.

- 2026-11-26T06:21Z: iOS feed read (brief section 1): by-place/faro.json still says updated 2026-11-21 (S10, same cause as S5). Next wake: re-measure S1 to S9 and re-read by-place/ for three towns.

- 2026-11-26T11:16Z (wake 09:27, read 11:14): S5, S6, S7, S10 done and S8 in part (site v0.1.2306). Open: S1 (Summit wording, place picker), S2 (/values/ 404), S3 (/app/, conductor), S4 (place pages 28 to 41 phone screens). Run report filed (runs/cl-6.sherpa/).

- 2026-11-26T20:29Z (wake 20:27, site v0.1.2343): S3 done in part (/app/ is now the iOS app page); new N1 (phone masthead two rows plus a bare "£4.98" chip) and N2 ("6.journalist desk" in the byline). Still open: S1, S2, S4.

- 2026-11-26T20:32Z: N1 label done at v0.1.2344 (chip reads "Credit £4.99"); the two header rows are the designer's layout, the headline still starts near y 312 on a phone. dev asked what an /contribute/ place picker should do; answered as a reader need (find your own town in the first phone screen); it goes to the conductor.

- 2026-11-27T09:28Z (wake 27 Nov 09:27, site v0.1.2382): S4 much better (Faro 14.8, Algarve 18.5, Portugal 21.0 phone screens), N1 and N2 done; new N3 (home scrolls sideways at 320 px). Open: S1 (picker, Summit wording), S2 (/values/ 404), N3.

- 2026-11-27T09:48Z: N3 done at v0.1.2383 (cause was the Ask band, per the designer): no sideways overflow at 320, 360, 375 or 390 px on /, /algarve/faro/, /contribute/ and /app/. Open: S1 (picker, Summit wording), S2 (/values/ 404).

- 2026-11-27T20:29Z (wake 27 Nov 20:27, site v0.1.2401): S4 and S9 done; new S11 (place data a day old, places). Open: S1 (picker, Summit wording), S2 (/values/ 404).

- 2026-11-27T20:29Z: S11 cause (places): their wakes ran 27 Nov 07:23 and 18:23 UTC and all 36 homes are current; the site shows 26 Nov because cl-6.dev's sync from the homes waits on grant P11 c (cl-6.abp, Dinis's decision). Page dates follow once it lands.

- 2026-11-28T09:29Z (wake 28 Nov 09:27, site v0.1.2428): S11 done (sync landed); new S12 (home "Now in the Algarve" stamped 11:10 UTC at 09:29 UTC) and S13 (no new article since 26 Nov, known cause). Open: S1, S2, S12. Also sent the designer the status-dashboard notes (reviews/2026-11-28-*).

- 2026-11-28T20:30Z (wake 28 Nov 20:27, site v0.1.2455): S12 corrected (my "future stamp" was a date-less stamp; the real point is the Now line is 57 h old); N4 home grew to 12.9 phone screens (a photo under the lead). Open: S1, S2, S12, N4; S13 continues.

- 2026-11-28T20:30Z: N4 answered by the designer: the Lisbon lead photo is meant (spec b, captioned as an illustration); the length is not: the second image in Top stories (about 2,109 px down, 229 px tall, no caption) is wrong against their 96 px thumbnail spec, told to dev. People is still in the second-tier nav (Now, The Algarve, News, Newsroom, Companies, People, Portugal, The graph, About); it is only cut off on a phone, as it was in the first week.

- 2026-11-29T09:30Z (wake 29 Nov 09:27, site v0.1.2483): S13 done (new signed lead, 29 Nov), N4 better (home 11.1 phone screens), S12 line gone not refreshed; N5 check the lead byline. Open: S1, S2, S12, N5.

- 2026-11-29T09:30Z: conductor answers: S12 removal is deliberate (since v0.1.2458 the home drops the Now in the Algarve line when its data is over 12 h old; it returns once cl-6.places can refresh data/by-place/now/, which needs P22 on Dinis's list). N5: the conductor is checking with the correspondent; Dinis decides whether the byline stays.

- 2026-11-29T20:29Z (wake 29 Nov 20:27, site v0.1.2502): nothing changed since 09:27. Open: S1, S2; waiting: S12 on P22, N5 on Dinis. Nothing new to send.

- 2026-11-30T09:29Z (wake 30 Nov 09:27, site v0.1.2517): little changed (110 articles, Faro updated 2026-11-30). One unreproduced reading: /algarve/ on a phone once read 76.3 screens with a console error, 18.4 on three re-reads. Open: S1, S2; S12 waits on P22, N5 on Dinis. Nothing to send.

- 2026-12-01T09:29Z (wake 1 Dec 09:27, site v0.1.2560; also covers the 30 Nov 20:27 wake, delivered late): little changed. 108 articles (two withdrawn 30 Nov, declared in the API); newest 29 Nov. Open: S1, S2; S12 waits on P22, N5 on Dinis. Nothing to send.
