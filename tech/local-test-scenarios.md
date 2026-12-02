---
description: "Every way data reaches UNI going wrong — search, sites, menus, the model, lists, geocoding — and every shape a public page must survive, ranked from most to least likely, each marked with the automated test that covers it and whether it can be seen on the PC. The inventory the local fake outside world is built from."
---

# Local test scenarios — what can go wrong, and whether we have seen it

**Started 2026-12-02**, when Paweł asked to see, on the PC, every scenario the real world can throw at UNI: broken search results, missing data, bad formats, a venue with 80 alcohol-free options. Production is strict; the PC should be the opposite, a place where every bad case can be clicked through.

**How to read the columns.**
- **Likely**: how often it happens in real sourcing. *High* = every run; *medium* = most weeks; *low* = seen once or expected rarely. Judged from the runs on the home server (15.11–02.12) where a figure exists, otherwise from the code.
- **Automated test**: the test that proves the app's answer, as `TestFile › test name`. *None* = nothing proves it.
- **On the PC**: *Yes* = the local seed shows it now; *Fake world* = seen with `UNI_FAKE_OUTSIDE=true` (the local fake outside world, below); *No* = cannot be seen locally today.

Two different things: the automated tests already fake every outside service (`Http::fake`, `Process::fake`, `FakeAnthropic`), so most of sourcing is *proven*. What is missing is *seeing* it: clicking the admin buttons on the PC and watching a bad answer land in a screen. That is what the fake outside world is for.

## A. Public pages: the shapes a venue can have

Seeded locally since 02.12 (`FakeVenueSeeder`, ~120 invented venues; `EdgeCaseVenueSeeder`, EC01–EC20).

| # | Scenario | Likely | Automated test | On the PC |
|---|---|---|---|---|
| A1 | A beer with no tasting notes yet (the catalogue before data entry) | High | FlavourNotesTest › a_beer_without_notes_shows_no_notes | Yes: Beck's Blue, Carlsberg 0.0 |
| A2 | Strength not confirmed ("ABV do potwierdzenia") on many lines | High | DecideMenuLineActionTest (strength rules) | Yes: Pinta, BezalkØ, Funky Fluid |
| A3 | A long beer list, 10–25 lines (a taproom) | High | FlavourNotesTest › each_beer_is_its_own_line_and_only_identical_ones_merge | Yes: Chmielarnia Pod Mostem, Kranówka Craft |
| A4 | A product with no style: notes lead the line, or the category name shows when there are no notes | Medium | FlavourNotesTest › a_product_with_no_style_leads_its_line_with_its_notes | Yes: Seedlip, Lyre's, Tyskie 0,0% |
| A5 | House drinks only, no catalogue product | Medium | None on the page | Yes: Mgła, Bar Kafel |
| A6 | One product only | Medium | None | Yes: Obiady Domowe u Hani |
| A7 | Out of date (checked over 180 days ago) and never checked | Medium | Freshness tests in Feature/ | Yes: every tenth venue; Kebab Królewski |
| A8 | A chain: one name, three branches | Medium | Chain title tests (v0.1.37) | Yes: Bistro Sąsiedzi, Kawiarnia Ziarno |
| A9 | No contact details, no district | Low | None | Yes: Zupa i Chleb |
| A10 | A very long name | Low | None | Yes: Restauracja i Winiarnia Pod Starym Kasztanowcem… |
| A11 | **80+ alcohol-free options on one venue** | Low | None | Yes: **Hala Zero** (83 + 10 house drinks) |
| A12 | **20+ house drinks** | Low | None | Yes: **Mocktail Lab** (24) |
| A13 | An owner's venue, switched-off venue, rotating menu (7 days) | Low | Owner and switch-off tests in Feature/ | Yes: Bar Szpilka, Bistro Pod Wiaduktem, Chmielarnia Pod Mostem |
| A14 | Hostile text in a name or description (HTML, emoji, quotes) | Low | EdgeCase seeder; escaping tests | Yes: EC02 |

**Not yet looked at:** A11 and A12 on a phone — how long the page gets, whether the accordion should open collapsed past some length, whether the tile's icon row overflows. This is what the seed is for; nothing is decided.

## B. Finding places: Brave and Google (Bright Data)

| # | Scenario | Likely | Automated test | On the PC |
|---|---|---|---|---|
| B1 | Results are directories, aggregators, delivery apps, not the venue's own site | High | SearchForVenuesActionTest › the_blocklist_covers_subdomains; LicenceListSourceTest › a_directorys_page_about_the_place_is_not_its_site | Fake world |
| B2 | No site found by either engine | High | SecondSearchTest › a_place_both_searches_missed_says_so_and_is_not_searched_a_third_time | Fake world |
| B3 | The query was sent recently: skipped | High | SearchForVenuesActionTest › a_query_sent_in_the_last_30_days_is_skipped_and_counted | Fake world |
| B4 | Google answers slowly or not at all (~16% retries measured 30.11) | Medium | SecondSearchTest › a_google_search_that_cannot_answer_keeps_braves_note_and_finishes_the_run | Fake world |
| B5 | A site found for a place belongs to another candidate (chain) | Medium | LicenceListSourceTest › a_site_another_candidate_holds_is_left_to_it_as_a_chain | Fake world |
| B6 | A multi-city site passes for the wrong city | Medium | SearchForVenuesActionTest › a_run_in_krakow_keeps_a_krakow_site_and_drops_a_warsaw_one | Fake world |
| B7 | Brave rate limit (429) or server error mid-run | Medium | FakeOutsideWorldTest › brave_out_of_requests_says_so_and_a_body_that_is_not_json_finds_nothing | Fake world |
| B8 | Malformed or empty JSON from Brave | Low | FakeOutsideWorldTest › brave_out_of_requests_says_so_and_a_body_that_is_not_json_finds_nothing | Fake world |
| B9 | No API key | Low | SearchForVenuesActionTest › without_a_key_the_run_fails_and_says_why | Yes (local has no keys) |
| B10 | Bright Data's monthly ceiling reached | Low | SecondSearchTest › past_the_monthly_ceiling_nothing_is_sent | Fake world |

## C. A place's own site and its menu

| # | Scenario | Likely | Automated test | On the PC |
|---|---|---|---|---|
| C1 | The site has no drinks menu at all | High | MenuFinderTest (weak guess, nothing fetched) | Fake world |
| C2 | Menu only as a photo or a scanned PDF without text | High | MenuTextExtractorTest › a_pdf_with_a_text_layer…; with_page_images… | Fake world |
| C3 | A cookie banner is all the page shows | High | ReadMenuActionTest › a_page_showing_only_a_cookie_banner_is_never_sent_to_the_model | Fake world |
| C4 | Page drawn by JavaScript (ChoiceQR and similar) | High | MenuTextExtractorTest › a_page_drawn_by_javascript_is_read_from_its_schema_org_menu | Fake world |
| C5 | The site gives the address only in metadata or on the contact page | Medium | MenuFinderTest › the_contact_page_gives_the_address_the_homepage_does_not | Fake world |
| C6 | Site down; up again on the second try | Medium | LicenceListSourceTest › a_site_back_up_on_the_second_try_becomes_the_places | Fake world |
| C7 | robots.txt refuses UNIbot; a TDM reservation | Medium | SafeFetcherTest › robots_txt_disallowing_unibot…; a_tdm_reservation… | Fake world |
| C8 | Redirect to another host; redirect loop | Medium | SafeFetcherTest › a_redirect_is_checked_again_and_the_final_address_kept; FakeOutsideWorldTest › a_redirect_loop_is_refused_after_the_redirect_limit | Fake world |
| C9 | Wrong code page (mojibake) | Low | MenuTextExtractorTest › a_page_in_the_wrong_code_page_is_looked_at_not_read | Fake world |
| C10 | A file far over the size limit, or an error page served as 200 | Low | SafeFetcherTest › an_error_page_or_an_oversized_file_is_not_a_menu | Fake world |
| C11 | A kids' or half-board menu offered as the drinks card | Low | MenuFinderTest › a_kids_or_half_board_menu_is_never_the_drinks_card | Fake world |
| C12 | The site is gone on a later refresh (venue possibly closed) | Low | RefreshMenuActionTest › a_page_that_no_longer_answers_is_flagged_as_possibly_closed | Fake world |

## D. Reading the menu: the model (Anthropic)

| # | Scenario | Likely | Automated test | On the PC |
|---|---|---|---|---|
| D1 | The two readings disagree on a line | High | ReadMenuActionTest › where_the_readings_differ_the_line_carries_both | Fake world |
| D2 | An alcoholic ingredient in a "mocktail" | Medium | ReadMenuActionTest › an_alcoholic_ingredient_either_reading_names_stays_on_the_line | Fake world |
| D3 | A drink printed above 0,5% | Medium | ReadMenuActionTest › a_drink_printed_above_half_a_percent_never_reaches_the_queue | Fake world |
| D4 | The model refuses; both models refuse | Low | ReadMenuActionTest › a_refused_reading_is_tried_once_on_the_fallback_model; a_menu_both_models_refuse_queues_nothing | Fake world |
| D5 | API error, timeout, answer without the tool call | Low | ReadMenuActionTest › an_api_error_is_recorded_for_a_person_to_read; LookUpMenuLineActionTest › an_answer_without_the_tool_call… | Fake world |
| D6 | The model answers outside the schema (unknown style, a 4th note, a note from another category) | Low | LookUpMenuLineActionTest › what_the_model_says_is_held_to_the_schema; tasting_notes_are_held… | Fake world |
| D7 | The day's AI budget is spent | Low | AutomaticProductLookupTest › the_lookups_stop_for_the_day_once_the_budget_is_spent | Fake world |

## E. Lists of places: the register CSV and Overture

| # | Scenario | Likely | Automated test | On the PC |
|---|---|---|---|---|
| E1 | A place without a street (678 of Warsaw's Overture places on 01.12) | High | MergeListingsTest › a_mention_without_a_name_or_number_or_gone_from_its_list_is_not_merged | Fake world |
| E2 | The same place in both lists under different names | High | MergeListingsTest (name rules, ties) | Fake world |
| E3 | A list's website is dead or wrong | High | OvertureImportTest › a_list_website_that_fails_leaves_the_place_waiting_for_a_search | Fake world |
| E4 | A place gone from the next release; back again | Medium | OvertureImportTest › a_place_missing_from_the_next_release_is_marked_gone…; LicenceListSourceTest › a_place_gone_from_the_list_and_back… | Fake world |
| E5 | Overture changes its schema | Low | OvertureImportTest › a_changed_schema_fails_the_import_visibly_and_imports_nothing | Fake world |
| E6 | DuckDB missing or failing | Low | OvertureImportTest › without_duckdb_installed…; a_duckdb_failure_is_written_on_the_import | Yes (no DuckDB on the PC) |
| E7 | The register CSV with a bad header, wrong encoding, or broken rows | Medium | FakeOutsideWorldTest › a_register_row_with_shifted_columns_or_nothing_in_it_is_skipped_and_the_rest_imported (wrong encoding: see below) | Fake world (files in `storage/app/fake-outside`) |
| E8 | The Overture catalogue URL down | Low | FakeOutsideWorldTest › overture_catalogue_down_fails_the_import_visibly | Fake world |

## F. Geocoding (GUGiK)

| # | Scenario | Likely | Automated test | On the PC |
|---|---|---|---|---|
| F1 | A street written with an initial ("E. Plater") or reversed | Medium | GugikGeocodingServiceTest › a_street_printed_in_reverse_order_matches; a_first_name_given_as_an_initial_is_asked_again_by_the_registers_name | Fake world |
| F2 | Address not found; GUGiK down | Low | GugikGeocodingServiceTest › a_failed_request_returns_null_and_is_not_cached_as_a_match | Fake world |

## Gaps found while writing this

1. ~~No test for a malformed answer from Brave~~ (B7, B8): **closed 02.12.** A 429 stops the run with "Limit zapytań Brave Search — spróbuj później."; a body that is not JSON finds nothing instead of crashing.
2. ~~No test for a malformed register CSV~~ (E7): **closed 02.12**, and it found two bugs, both fixed — see below.
3. ~~No test for a redirect loop or for the Overture catalogue being down~~ (C8, E8): **closed 02.12.** The loop is refused at the hop limit as `too_many_redirects`; a catalogue that answers 503 fails the import with "Nie udało się odczytać katalogu wydań Overture".
4. **Nothing checks the venue page past 30 lines** (A11, A12): still open — no test and no design decision. Hala Zero (93 lines) and Osiemdziesiątka (78 lines read from its fake site) show it on the PC.

## What the fake world found on its first run (02.12)

The whole pipeline was clicked through on a freshly seeded PC: register upload → Overture import → list websites checked → Brave/Google site search → source A search → menus found and read twice → venues created and placed by GUGiK. It ended with 36 candidates, 25 sites found, 15 menus, 154 lines waiting for review and 13 venues placed in their districts. Along the way:

1. **Bug, fixed: a register row with more fields than the header crashed the whole upload** (`array_combine` ValueError). Such a row has shifted columns and nothing in it can be trusted, so it is now skipped, as Overture's already were. A short row is still padded.
2. **Bug, fixed: an empty trailing row (`,,,,,`) became a blank listing.** Spreadsheet exports end with such rows; a row with neither a place nor an address is now skipped.
3. **Fixed 02.12 on Paweł's call: a register file saved in Windows-1250 instead of UTF-8 lost the names of 9 of its 31 places** (the Polish letters broke the name rule). The upload now detects a file that is not UTF-8, converts it from Windows-1250 (Excel's default on a Polish Windows), and says so in the result.
4. **Fixed 02.12 on Paweł's call: a quote left open swallowed the line after it with no word of why.** CSV pairs the open quote with the next line's first one, so one place is lost and reading picks up again after it. The upload now names the row and the lines it swallowed, lists any rows skipped for shifted columns, and keeps that result on screen until it is closed ("— sprawdź plik").

## The fake outside world: built 02.12

`UNI_FAKE_OUTSIDE=true` in the PC's `.env` (false in `.env.example`, and ignored anywhere `APP_ENV` is not `local`: production, the home server and the tests never see it). An orange bar across the admin says when it is on. With it on, every outside call is answered by `app/Support/FakeOutside` and anything it does not invent is refused, so no request reaches the real internet except PostHog and the app itself:

- **Brave and Google** (`FakeOutsideWorld`): a place's own name finds its invented site; other queries return a handful of sites with a directory, a delivery app and a shop among them. The same queries always fail the same way: some answer 429, some with HTML instead of JSON, some with nothing, and some Google calls time out (B1–B10).
- **30 invented venue sites** on `*.uni-fake.test` (`FakeSites`), one per scenario: HTML, PDF, photo and scanned menus, a cookie banner, JavaScript only, no menu, the address only in metadata or on the contact page, robots and TDM refusals, a redirect to another host and a redirect loop, a site down twice then up, a site down for good, mojibake, a file over the size limit, a kids' menu, an alcoholic "mocktail", a chain with two locations, an 80-line menu, unknown drinks, and the directory, delivery app and shop (C1–C12).
- **The model** (`FakeModel`) reads the menu it was sent: catalogue products become branded lines, lemonades and mocktails house drinks, the alcoholic section is left out. It refuses for Bar Odmowa, is overloaded for Bar Błąd, and gives two disagreeing readings for Dwa Zdania. "Zapytaj AI" finds catalogue products, invents a new beer, and answers one off the schema (D1–D7).
- **Overture** (`FakeLists`): each import moves one step through a four-release cycle — a first release; the next one with two places gone, one renamed and one new; a release whose schema changed; the catalogue down. The rows include places without streets, twins of venues already in UNI, a dead website, a hotel, other cities and a place in no city UNI covers (E1–E8).
- **Register files to upload by hand**, in `storage/app/fake-outside`: a good one, a Windows-1250 copy, wrong columns, broken rows, and an empty file.
- **GUGiK** places an address near its city's centre, always at the same spot, in one of Warsaw's districts. "Nieistniejąca" and "Polana" are not found, and "Awaryjna" makes it fail (F1–F2).

Every *Fake world* row above can now be seen on the PC.
