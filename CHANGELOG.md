# Changelog

All notable changes to the `@apifreaks/openapi-specs` package are documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.6.7] - 2027-01-01

### Fixed: Screenshot API specs

- **Bulk Screenshot response**: the `url` object of each result now lists every field, including `error`, `message`, `status`, `path` and `timestamp` for a URL that failed. `ttl` and `error_message` are removed, since the API does not return them.
- **Bulk Screenshot request**: takes the same per-URL options as the single API, except `output`, `zero_retention`, `multiple_scrolling` and `sizes`. `ttl`, `enable_caching` and `destroy_screenshot` are removed.
- **Wording**: parameter, response and error descriptions match the reference pages in both specs. Bulk examples are live responses.
- **`ocr_model`**: removed from the request and response of both specs. The captcha solver takes no model as input.
- **`output: image`**: documented as a 302 redirect to the file, not raw bytes in a 200.
- **Option rules**: videos do not support extraction, `video` and `scrolling_screenshot` cannot be combined, `sizes` is rejected without `multiple_scrolling`, and `lazy_load` overrides `scroll_to_element` and `adjust_top`.

## [0.6.6] - 2026-12-30

### Changed: Screenshot API moves to v2.0 and is now a POST with a JSON body

- **Endpoint**: `POST /v2.0/screenshot`. Every option goes in the JSON body. Only the API key can still go in the query. The Bulk Screenshot API stays on v1.0 and is unchanged.
- **Removed**: `ttl` and `enable_caching`, which v2.0 ignores, and `format`, since the response is always JSON.
- **Renamed**: `destroy_screenshot` is now `zero_retention`.
- **Nested objects**: `clip` and `pdf_options` are objects, and `sizes` is an array of `id`, `width` and `height`.
- **`fresh`**: defaults to `false`, so a repeated request can return the stored capture.
- **`proxy`**: a proxy URL such as `http://user:pass@host:8000`, not a JSON string. **`headers`**: `Name: value` pairs, not `name=value`.
- **Limits and defaults**: `duration` up to 100 seconds, `height` default 876, `click_recursion` 0 to 50 with a default of 0, `scroll_delay` 0 to 30000, `image_quality` 1 to 100. `file_type` accepts `jpg`, and `wait_for_event` accepts `networkidle`.
- **Response**: no `format` or `ttl`. Options are repeated with the type they were sent in. With `multiple_scrolling`, `screenshot` is an object with one link per size. Examples are live responses.
- **Errors listed, as returned live**: new codes for a blocked URL, PDF options, sizes, scroll speed, wait event, a private proxy and a page that is too large, plus the platform errors for the API key, path and body.
- **Errors listed, not reproduced**: the target site, browser, captcha solver and platform errors taken from v1.0 and the platform error table. `ERR_CONNECTION_REFUSED` is now a 502. `invalid_proxy` is replaced by `INVALID_PROXY_FORMAT`.

### Changed: Email Checker, Bulk Email Validation and both Disposable Email Checker APIs match the live API

- **Risk score**: `riskScore` (0 to 100) and `riskLevel` (`low`, `medium`, `high`) added to the Email Checker and Bulk Email Validation responses. Both are left out when `success` is `false`.
- **Alias services**: `domain.alias` and `domain.aliasType` (`free`, `premium`) added.
- **`reason`**: `timeout` added, with status `unknown` or `accept_all`.
- **`success`**: can be `false` on a 200 when a check could not finish. The bulk spec said it was always `true`.
- **`domain`**: no longer required. A timed out check returns none, and the Disposable Email Checker leaves it out when the domain lookup fails.
- **Malformed addresses**: the domain flags are returned when a domain can be read from the address, and left out only when there is none.
- **Request**: `email` no longer has the `email` format, since a malformed address is a valid request. `ip` is an IPv4 or IPv6 address in every email spec. `format` defaults to json, and request examples are added.
- **IP data**: required and optional location fields marked, `cloud_provider` can be an empty string, and an invalid IP returns only `validIpAddress`.
- **Response**: examples are live responses, plus the XML success bodies. The greylisted, full mailbox and timeout examples come from the reference page and were not reproduced.
- **Errors listed, as returned live**: 400 for a missing API key, a missing email, an empty or malformed list, a repeated `emailData` and a null or blank entry. 401 for an invalid key, 404, 406, 413 for more than 100 entries and for a body over 3 MB, and 500 for a body that cannot be read.
- **Errors listed, not reproduced**: 408 and the 429 rate limit from the reference page. From the platform error table, 401 for a blocked IP, every 402 credit error, the 403 account, credit and role errors, the 429 concurrency limit, the general 500, 502, 503 and 504.

## [0.6.5] - 2026-12-28

### Changed: ZIP Code Radius Search API matches the live API

- **Title**: now "ZIP Code Radius Search API", the name used on the site.
- **Order**: results are sorted by distance within each page. The order starts again on the next page, so the claim that the whole search is sorted nearest first is removed.
- **Maximum radius**: 100 miles is its own limit, about 161 km, and not the equivalent of 100 km. `radius` must be above 0: 0, a negative number or NaN returns a 500.
- **Center**: which parameters go together, which pair wins when both are sent, that a search from a code stays in its country and leaves the center code out, and that a search from coordinates crosses borders and includes it.
- **Nullable fields**: `region`, `region_code` and `district` can be `null`. `district` was documented as an empty string, and is always present.
- **Leading zeros**: some US codes that start with 0 are matched and returned without the zero.
- **Empty search**: a 200 with a total of 0.
- **Response**: examples are live responses, plus the XML success and error bodies.
- **Errors listed, as returned live**: every 400, including a missing API key, a missing center, an invalid number, unit, longitude and page. 401 for an invalid key, 404 for an unknown code, a page past the end and a wrong path or method, 406, and the 500 above.
- **Errors listed, from the platform error table**: 401 for a blocked IP, every 402 credit error, the 403 account, credit and role errors, 429, the general 500, 502, 503 and 504, each with an example body. These were not reproduced.

## [0.6.4] - 2026-12-24

### Changed: ZIP Code API and Bulk ZIP Code Lookup API match the live API

- **Title**: `zip-code-api` is now "ZIP Code API", the name used on the site.
- **Nullable fields**: `region`, `region_code` and `locality` can be `null`. `locality` was documented as an empty string, and is always present.
- **More than 100 codes**: returns a 413, not a 400.
- **Bulk results**: sorted by code, repeated codes returned and charged once, and `country` read from the body only.
- **`code`**: which separators can be left out, and that ZIP+4 codes are not found.
- **Response**: examples are live responses, plus the XML success and error bodies.
- **Errors listed, as returned live**: 400 for a missing API key, a missing code, an empty or malformed list and an invalid country. 401 for an invalid key, 404, 406, 413 and 415.
- **Errors listed, from the platform error table**: 401 for a blocked IP, every 402 credit error, the 403 account, credit and role errors, 429, 500, 502, 503 and 504, each with an example body. These were not reproduced.

## [0.6.3] - 2026-12-24

### Fixed: Bulk Domain Checker API matches the live API

- **Input**: URLs, subdomains, uppercase, surrounding spaces and internationalised names are reduced to the registrable domain with `source=dns` and `source=whois`. `domain` returns that name, not the text sent.
- **Repeats and blanks**: the same text sent twice returns one result, two spellings of one domain return two and are billed as two, and empty strings sent with other names are skipped. The 100 entry limit counts all of them.
- **`message`**: added to bulk results. It gives the reason for a failed domain, and `Restricted` for a restricted one.
- **`source`**: no longer described as lowercase only.
- **Partial success**: an XML example is added for 206.
- **Errors listed, from the platform error table**: 401 for a blocked IP, every 402 credit error, the 403 account, credit and role errors, 429, 500, 502, 503 and 504, each with an example body. These were not reproduced.

### Fixed: Domain Availability and Suggestions APIs match the live API

- **`domain`**: uppercase letters and surrounding spaces are accepted. They are no longer listed as a 400.

## [0.6.2] - 2026-12-24

### Changed: Domain Reputation API matches the live API

- **`verdict`**: `low_risk`, `malicious` and `unknown` are added to `safe` and `suspicious`. `suspicious` is documented and was not returned in live tests.
- **`registration` and `backlinks`**: two blocks the API returns and the spec did not have. `backlinks` is left out when backlink data could not be read.
- **Nullable fields**: `uses_free_ssl`, `has_spf`, `has_dmarc`, `mx_provider`, the SPF policy and record, the DMARC policy, the DKIM `found` flag and `newly_registered` can be `null`.
- **Value lists**: every trust signal code with its weight, mail issue codes, threat types, trust bands and grades. `grade` is a word, not a letter.
- **Response**: examples are live responses for a safe domain, a listed phishing domain, an unregistered domain and a partial result, plus XML.
- **Errors listed, as returned live**: 400 for a missing API key, a missing or blank domain, a single label, an unrecognized TLD, an IP address and a name over 253 characters, plus the XML error body. 401 for an invalid key, 404 and 406.
- **Errors listed, from the platform error table**: 401 for a blocked IP, every 402 credit error, the 403 account, credit and role errors, 429, 500, 502, 503 and 504, each with an example body. These were not reproduced.

## [0.6.1] - 2026-12-23

### Changed: Subdomain Finder API matches the live API

- **`status`**: the `active` default is removed. Leaving it out returns active and inactive subdomains.
- **Parameters**: descriptions now say what each one does live: `after` and `before` match the inactive date with `status=inactive`, a page past the last one returns an empty list, and a URL as `domain` returns nothing.
- **Response**: examples are live responses for nasa.gov, plus the empty result and the XML success and error bodies.
- **Errors listed**: 400 for a missing API key and a badly formatted date, 401, 404 and 406 as returned live. 402, 403, 429, 500, 502, 503 and 504 follow the platform error table and were not reproduced. The 408 is carried over and was not reproduced.

### Fixed: domain availability `lifecycle_stage` values and field descriptions

- Add `pending_delete` to the `lifecycle_stage` values returned with `source=whois`.
- Describe where `expiry_date` and `domain_status` come from and when `message` is `Restricted`.

## [0.6.0] - 2026-12-23

### Changed: Domain Availability, Suggestions and Bulk Domain Checker APIs (breaking)

- **v2.0**: all three specs now use `https://api.apifreaks.com/v2.0` with `info.version` 2.0.0. Parameters are unchanged.
- **Response**: the boolean `domainAvailability` is replaced by `availability` (`AVAILABLE`, `UNAVAILABLE`, `UNKNOWN`). Unavailable domains carry `lifecycle_stage` (`registered`, `restricted`, `redemption`, `expired`). `source=whois` also returns `expiry_date` and `domain_status`. A restricted single result carries `message`.
- **Schemas**: `source=dns` and `source=whois` have their own named schemas for single, suggestion and bulk responses. `redemption` and `expired` were seen only with `source=whois`.
- **Errors listed**: 400, 401, 404, 406 and 413 as returned by the live API, the 206 partial responses, and the 400 result body for invalid characters. The 408 is carried over and was not reproduced.

## [0.5.1] - 2026-12-18

### Changed: Bulk Screenshot API

- **Errors listed**: every error seen in live tests is now in the spec. Request level: 400 for a missing API key, and 503 service unavailable. Per URL: `invalid_url`, `INVALID_PROXY_FORMAT`, three `invalid_parameters` messages (multiple scrolling is not supported in bulk, sizes required, sizes not allowed), 408 `timeout_error` for a selector that is not found, `internal_server_error`, a second 408 `timeout_error` message, 403 `ERR_CONNECTION_REFUSED` for localhost and blocked hosts, and the gateway error object that has no `error` or `message` field. The messages for `too_many_redirects`, `url_required`, `ERR_SSL_PROTOCOL_ERROR`, `invalid_input_syntax`, `invalid_scrolling_file_type` and `feature_not_supported` now match the live API.
- **Live behaviour noted**: a failed URL is not charged, and a malformed URL string or an unsupported `file_type` returns `internal_server_error` for that URL.
- **Request and response fields aligned**: `clip` is one nested object (`x`, `y`, `width`, `height`); the flat `clip[x]` style is ignored in bulk. `output` accepts only `json`. `multiple_scrolling` is removed from the result object and `sizes` is documented as always `null`. The result `ttl` is described as a cache deadline, not the deletion time; hosted files are kept 90 days.
- **Live behaviour noted, added**: a batch that contains an address that never answers returns `503` after about 60 seconds with no results for any URL and no charge.

## [0.5.0] - 2026-12-17

### Added: OCR API

- **New spec** `specs/document/ocr.json`: `POST /ocr/predict` with the `model`, `url`, `page_range`, `zone` and `new_line` parameters, a multipart `file` field, the `OCRText` response with nine examples (image, link, handwriting, table, PDF pages, zones, one string per line, CAPTCHA, ZIP), separate schemas for text and lines, and the 400, 401, 404 and 500 errors. The 400, 401 and 404 bodies are live responses: a missing key and a bad or missing model both return 400, and only an invalid key returns 401. The 500 has no example yet. `src/manifest.ts` is regenerated.

### Changed: Website Screenshot API

- **ttl wording**: the `ttl` parameter and response field are described as cache time only, 30 days by default and at most. File retention stays 90 days, with zero retention mode deleting the file soon after it is made.

## [0.4.37] - 2026-12-16

### Changed: Website Screenshot API

- **Title and summary**: `info.title` is now "Screenshot API" and the operation summary is "Capture a web page", in place of the marketing wording. The description names the formats, what the response holds and the credit costs, without promotional claims.
- **Zero retention mode**: `destroy_screenshot` is described as zero retention mode. Without it the file is kept for 90 days, with it the file is deleted soon after it is made.
- **Errors documented**: 403, 409, 422, 500 and 504 are added, and the 400, 403, 408 and 495 descriptions list the error codes the API returns, next to the existing 310, 407, 444 and 503. The 200 description now covers the JSON response and the file itself. The success response schema gains `stealth`, `classic_proxy`, `country`, `pdf_options`, `imagesUrl` and `markdown_file`, which the live API returns, the `ttl` description says it is cache time and not retention, and the examples are live responses (default, full page, extraction, scrolling video). Every documented error has an example body with its `error` code and message, taken from live responses where the code could be reproduced. Account and plan errors (401, 402, 404 and 429) are left out on purpose.
- **Parameter descriptions**: all 96 descriptions are rewritten for agent readers, with exact values, defaults, units, dependencies between parameters, credit add-ons and the error each bad input returns. The `ttl` response field is described as the cache time, not the retention time, and `latitude` and `longitude` are numbers.
- The 96 parameters, their names, types and defaults are unchanged. `src/manifest.ts` is regenerated.

## [0.4.36] - 2026-12-15

### Changed: IP Threat Intelligence API and Bulk IP Threat Intelligence API

Checked against the live `https://api.apifreaks.com/v1.0/ip/security` endpoint (GET for one address, POST for a list).

- **Titles and descriptions**: `info.title` is now "IP Threat Intelligence API" and "Bulk IP Threat Intelligence API", in place of the marketing titles. The descriptions no longer say "real-time" or "0-100", and each names the other method on the same endpoint.
- **Security object**: three fields the live API returns are added, `proxy_days_seen_30d`, `proxy_days_seen_7d` and `proxy_provider_count_30d`, described only as the day and provider counts they are (every response checked returned 0). The `threat_score` description no longer states a 0 to 100 range and the confidence descriptions no longer state one either, because live results only show the values seen.
- **Errors documented**: GET gains 401, 404, 406 and 414 and the missing-key 400. POST gains 401, 404, 413 and 415, the missing-key 400 and the nested-list 400. No credits are charged for any of them, and a failed entry inside a list costs none.
- **Examples**: live responses replace the stale samples (a clean Google address, a Tor exit node with attacker, bot and spam signals, a list with a bogon and an invalid entry).
- `src/manifest.ts` is regenerated.

### Changed: IP Geolocation API and Bulk IP Geolocation API

- **Errors documented**: 401, 404, 405, 415, 423, 429, 499 and 5xx responses, with the 400 and 413 descriptions aligned to the live API (committed after 0.4.35 and recorded here).

## [0.4.35] - 2026-12-14

### Changed: Bulk IP Geolocation Lookup API

Checked against the live `https://api.apifreaks.com/v2.0/geolocation/lookup` endpoint.

- **Title**: `info.title` is now "Bulk IP Geolocation Lookup API", in place of the marketing title "Bulk IP Geolocation Lookup API - Instantly Geolocate Thousands of IP Addresses". No path, parameter or response changed.
- `src/manifest.ts` is regenerated.

## [0.4.33] - 2026-12-10

### Added: Subdomain Typosquatting API

Checked against the live `https://api.apifreaks.com/v1.0/subdomains/typosquatting` endpoint.

- **New spec** `domain/subdomain-typosquatting.json`: `GET /subdomains/typosquatting` finds subdomains whose label is a typo variant of a brand keyword, or matches a wildcard pattern. A request takes either `keyword` or `pattern`, never both, and an optional `format` (`json` or `xml`) and `pageToken`.
- **Keyword**: 3 to 63 characters, letters, digits and hyphens, a single label, no leading or trailing hyphen.
- **Pattern**: `*` matches zero or more characters and `?` exactly one, at most 2 wildcards, at least 5 characters besides the wildcards with 3 consecutive, at most 63 characters, no leading hyphen.
- **Response**: `status`, `totalRecords`, `currentPage`, `totalPages`, `hasNextPage`, `nextPageToken` and up to 100 `subdomains` a page, each with `subdomain`, `domain`, `status` (`active` or `inactive`), `lastSeen`, and `firstSeen` and `inactiveFrom` when known. Every page costs 90 credits.
- **Examples**: live captures for a keyword search, a pattern search, a second page and the XML response, plus the 400 cases (missing parameter, both parameters, short, dotted and hyphenated keywords, short and hyphenated patterns, no three consecutive characters, three wildcards, an invalid and a lone `pageToken`, a missing `apiKey`), the 401, the 404 for no match (JSON and XML) and the 406 for an unsupported `format`.
- `specs/README.md` lists the new spec and `src/manifest.ts` is regenerated.

### Changed: Domain Typosquatting API

Checked against the live `https://api.apifreaks.com/v1.0/domain/typosquatting` endpoint.

- **Pattern**: the description now says a dot or a space returns 400, in place of "any other regex character".
- **Examples**: a last-page response with no `nextPageToken` replaces the empty-result example, and an XML keyword response is added.
- **Errors documented**: the 400 cases (missing parameter, short, long, dotted and spaced keywords, short and long patterns, more than 3 wildcards, a dotted pattern, an invalid and a lone `pageToken`), the 401 cases, the 404 for no match (JSON and XML, no credits charged), the 406 for an unsupported `format`, and the 408, 412, 413, 429, 499, 500, 503, 504 and 505 platform responses, with the concurrency headers.

## [0.4.32] - 2026-12-09

### Changed: Email Checker and Bulk Email Validation moved to v2.0

Checked against the live `https://api.apifreaks.com/v2.0/email-validation` endpoints. The request body, the `apiKey` or `X-apiKey` authentication and the 100 email limit on the bulk endpoint are unchanged.

- **Both specs**: the server is now `https://api.apifreaks.com/v2.0` and `info.version` is `2.0.0`.
- **Both specs**: the response has `status` instead of `validEmail`. It is always one of `valid`, `accept_all`, `invalid`, `risky` or `unknown`. `app_server_blocked` and the stray `INVALID_EMAIL` value are gone.
- **Both specs**: `reason` is now a fixed code, always present: `accepted_email`, `rejected_email`, `invalid_email`, `invalid_domain`, `mailbox_full`, `greylisted`, `unavailable_smtp` or `unknown`. The sentence that used to be in `reason` is now in the new `message` field, which is left out when `status` is `valid`.
- **Both specs**: `domain.catchAll` is removed. A catch-all domain is reported as `status: accept_all`.
- **Both specs**: a greylisted address is `unknown` with reason `greylisted` (it was `risky`), and a server that blocks the verifier is `unknown` with reason `unavailable_smtp` (it was `app_server_blocked`).
- **Both specs**: `validSyntax` says a failed syntax check returns `invalid` with reason `invalid_email` or `invalid_domain`.
- **Examples**: the 200 examples are live captures: valid, malformed address, rejected mailbox, no domain, null MX, catch-all, no MX record, unavailable SMTP and IP enrichment. A greylisted example is added from the service handover, because it did not appear in live testing.
- **Errors**: a 401 invalid API key response is added to both specs, and a missing `apiKey` 400 example is added to both. The error paths now match what the service returns.

### Other repo updates

- `specs/README.md`: email validation and bulk email validation are listed with the `v2.0` servers.
- `.github/workflows/publish.yml`: the GitHub release title is cut from the changelog heading for both `### Changed — summary` and `### Changed: summary`. Headings written with a colon used to leave `### ` in the title.
- `src/manifest.ts` regenerated with `npm run generate`.

## [0.4.31] - 2026-12-09

### Fixed: DNS Lookup `cnameDepth` range

- **DNS Lookup**: `cnameDepth` accepts 0 to 15, not 0 to 4, the same as `cname_depth` on the Bulk DNS Lookup. The out-of-range 400 example now says 0 and 15.

## [0.4.30] - 2026-12-09

### Changed: Bulk DNS Lookup checked against the live API

- **Bulk DNS Lookup**: `cname_depth` accepts 0 to 15, not 0 to 4. A value outside that range returns a 400, with a new example.
- **Bulk DNS Lookup**: XML examples added for the 200 and 206 responses and for the 400, 401 and 413 errors. With `format=xml` the errors are returned as XML as well.

## [0.4.29] - 2026-12-08

### Changed: DNS History examples and descriptions

- **DNS History**: the 200 example is now the live MX history of github.com (9 records in 4 snapshots), with an XML example of the same request.
- **DNS History**: `host-name` says a hostname such as github.com is expected and a full URL returns 404, with a 404 example for a URL passed as `host-name`.
- **DNS History**: `page` says each page holds up to 100 snapshots and is billed as one request, and that a value below 1 or not a number returns page 1.

## [0.4.28] - 2026-12-04

### Changed: DNS Lookup examples

- **DNS Lookup**: response examples updated to match live API responses.

## [0.4.27] - 2026-12-04

### Added: new DNS Lookup, Bulk DNS and Reverse DNS parameters

- **DNS Lookup**: `isAuthoritative`, `cnameDepth` (0 to 4) and `relativeRecords`.
- **Bulk DNS Lookup**: `isAuthoritative` and `cname_depth` (0 to 4).
- **Reverse DNS Lookup**: `sort` (`asc` or `desc`, by last-seen time); `exact` description updated.

## [0.4.25] - 2026-11-25

### Changed — specs aligned with the live API (scraper, financial, DNS, commodity, phone, weather, geocoding)

Checked against live responses; spec and website now agree.

- **Web Scraper** — `jsEnabled` defaults to `true` (any value other than `false` runs in the browser); static mode must be requested with `jsEnabled=false`. New 400 examples for inappropriate instructions, missing form fields, captcha not enabled and browser-path failures, plus a 503.
- **VAT Supported Countries** — `type` takes `vat`, `iban` or `swift` and returns only that list; omitted or unrecognised returns all three. No default. Added a 406 and an "all lists" example.
- **DNS** — DNS Lookup: `host-name` optional (either `host-name` or `ipAddress`), `PTR` a valid `type`, `type` no longer has to be `all` with `ipAddress`. Bulk DNS: `PTR` added to `type`. DNS History and Reverse DNS: PTR/paging/IPv6/CIDR errors documented.
- **Commodity Symbols and Phone Validation (single + bulk)** — `format` is `json` only.
- **Air Quality** — added `precision` (`hourly` only).
- **Geocoding** — Forward: `limit` states 1–40; `format` (JSON only) added to Forward and Reverse Geocoding; viewbox and range errors documented, plus the 500 for unresolvable coordinates.
- **Weather** — `format` (JSON only) added to Live Weather and the other weather APIs (astronomy supports XML); date-window wording corrected; zero lat/long behaviour documented; bulk `timezone` removed from items.
- **All categories above** — missing-key 400, invalid-key 401, wrong-method 404 and unsupported-`format` 406 responses added; parameter descriptions no longer state error behaviour.

## [0.4.24] - 2026-11-25

### Changed — WHOIS specs checked against the live API (25 Nov 2026)

- **Domain WHOIS, Bulk WHOIS** — `whois_server` is no longer required on a record (the live API does not return it at the top level). Added `domain_handle`, `abuse_contact`, `eligibility_info`, `domain_registrar.handle` and `registry_id`, and contact `id` and `handle`. Added a 404 response for a wrong path, and corrected the inactive-TLD 403 example.
- **Bulk WHOIS** — entries are not returned in request order, so the response description says to match by `domain_name`. A failed entry's `status` is `false` for an unsupported extension but `true` for an invalid name, so `status_code` is the field to test. A name sent twice returns one entry and is charged each time. Added the 400 examples for a `domainNames` list that holds non-text values and for a body that is not sent as `application/json`.
- **WHOIS History** — `query_time`, `create_date`, `update_date` and `expiry_date` are optional on a record (older records omit them). Added `domain_registrar.handle` and `registry_id`, the 406 response, and a 404 example for a wrong HTTP method.
- **IP WHOIS** — the operation notes that private, loopback and other reserved addresses return the IANA special-use block and are charged like any lookup, and that `::1` returns only the raw registry reply.
- **429 removed** from Domain WHOIS, Bulk WHOIS, WHOIS History, IP WHOIS, ASN Lookup, Phone Validation and Bulk Phone Validation. These APIs have no concurrency limit (see the concurrency limits page), and a burst of 360 requests at up to 30 at a time on IP WHOIS returned no 429.
- **Contact `id_type`** added to Domain WHOIS and Bulk WHOIS contacts (seen as `cnpj` and `Registry`).
- **XML** — every success response that could be captured live now has an `application/xml` example: 200 on all four APIs and the Bulk WHOIS 206.

## [0.4.23] - 2026-11-25

### Changed — DNS Lookup: `host-name` is now optional

- `host-name` is no longer required: either `host-name` or `ipAddress` can be supplied. The 400 example for a missing parameter is relabelled accordingly, and the `host-name` and `ipAddress` descriptions say either one can be sent.

## [0.4.22] - 2026-11-25

### Changed — Website Screenshot + Bulk Screenshot parameter descriptions tightened

- **`wait_until`** — values are now `load`, `domcontentloaded`, `networkidle0` and `networkidle2` (replaces `networkidle`); description explains each and when to use `networkidle2`.
- **`delay`** — notes that values above 30000 are cut to 30 seconds without failing the request.
- **`scroll_delay`** — notes that a very high value on a long page can exceed `timeout` and fail the request.
- **`block_specific_requests`** — documents exact-URL matching and `*` wildcard behaviour, with an example.
- **Captcha solver** — `solve_captcha`, `captcha_image`, `captcha_submit`, `captcha_error` and `captcha_retries` descriptions clarify supported captcha types, the 30-second wait, and failure behaviour.

## [0.4.21] - 2026-11-20

### Changed — DNS, WHOIS, timezone, geography, VAT, weather and commodity specs refreshed

- **WHOIS** — Domain WHOIS, Bulk WHOIS, WHOIS History, Reverse WHOIS, IP WHOIS and ASN Lookup gain expanded examples and response schemas.
- **DNS** — DNS Lookup and Bulk DNS Lookup: `format` is `json` only; `dnsTypes` is no longer required; added the unregistered-domain example (200 with `domainRegistered: false`).
- **Timezone** — Timezone Lookup and Converter updated.
- **Geography** — Supported Flags example refreshed (organization list and countries).
- **Financial / Weather / Commodity** — Bulk VAT Rates by Country, Time Series Weather and Historical Commodity Prices updated.

## [0.4.20] - 2026-11-17

### Changed — Website Screenshot + Bulk Screenshot aligned with the website

Both specs now match the website's screenshot reference (`screenshot-response.tsx`): same parameters, defaults, values and descriptions.

- **Website Screenshot** — all 96 query parameters carry the website's descriptions and defaults (for example `fresh=true`, `width=1680`, `height=867`, `timeout=100000`, `ttl=2592000`, `scroll_delay=500`, `file_type=PNG`). `duration` is an integer. `file_type` accepts `MP4`/`GIF`/`WEBM` as well as lowercase. `blur_selector` / `remove_selector` are plain comma-separated selectors.
- **Website Screenshot response** — added `extracted_html`, `extracted_text`, `custom_html`, `block_text_track`, `block_event_source`, `block_specific_requests`, `clip`, `scroll_delay`, `video`; descriptions match the website. Added the `ERR_ADDRESS_UNREACHABLE` 400 example.
- **Bulk Screenshot** — per-URL object uses the same parameters, defaults and descriptions (nested `pdf_options.*`), plus `output` and `format`. `multiple_scrolling` and `sizes` removed (not supported in bulk). Added the scrolling-GIF request/response examples and the 401 and 500 responses.

## [0.4.19] - 2026-10-30

### Changed — Disposable Email Checker (single + bulk) moves to `/v2.0/email/disposable-check`

- **Single** (`disposable-email-checker.json`) — path `/email/disposable` is now `/email/disposable-check`; server base `https://api.apifreaks.com/v1.0` is now `https://api.apifreaks.com/v2.0`.
- **Bulk** (`bulk-disposable-email-checker.json`) — path `/email/disposable/bulk` is now `/email/disposable-check/bulk`; server base moves to `v2.0`.
- Error example `path` values updated to the new `/v2.0/email/disposable-check…` paths. Request and response shapes are unchanged.
- Matches `AF_API.DisposableEmailChecker` / `BulkDisposableEmailChecker` in `@apifreaks/af-react-comp` 1.1.7 and the website's updated Disposable Email Checker pages.

## [0.4.18] - 2026-10-27

### Added — Commodity Intraday Rates API (`commodity/commodity-intraday-rates.json`)

New spec for `GET /v2.0/commodity/rates/intraday`: timestamped prices of one commodity through a UTC day at intervals from 1 minute to 1 day, up to 100 points per response with `nextStartTime` for paging, flat 50 credits per request.

- **Parameters** — `symbols` (exactly one), `interval` (enum of 12 values), `date` (`YYYY-MM-DD`), optional `startTime` (`HH:mm`, default `00:00`) and `metadata` (default `true`).
- **Responses** — 200 (three examples: partial day, a full first page of 100 one-minute points, `metadata=false`), 400 (11 validation examples), 404 (`SYMBOL_NOT_FOUND`, `DATA_NOT_FOUND`).
- **Schemas** — `CommodityIntradayResponse`, `CommodityIntradayMetadata`, `ErrorResponse`. Checked against the website's docs, playground and reference pages: same parameters, response fields, error messages and sample values.

## [0.4.17] - 2026-10-16

### Changed — Disposable Email Checker (single + bulk)

- Removed behavior notes (malformed address, invalid or reserved IP, failed IP lookup, when `ip`/`address` appear) from the 200 responses and from the `ip` / `address` descriptions. Those notes belong in the website docs, not the spec.
- `ip` fields (request and response, single + bulk) now use `anyOf` of `format: ipv4` / `format: ipv6` instead of the nonstandard `format: ip`.

## [0.4.16] - 2026-10-16

### Changed — Disposable Email Checker (single + bulk): POST with JSON body, optional `ip`

- **Single** (`disposable-email-checker.json`) — `GET /email/disposable` is now `POST /email/disposable` with a JSON body `{ "email": "...", "ip": "..." }` (`ip` optional). The `email` query parameter is replaced by a request body (`DisposableEmailCheckRequest`); the old `missingEmail` 400 example is removed (handled by the gateway).
- **Bulk** (`bulk-disposable-email-checker.json`) — body changes from `{"emails": [...]}` to `{"emailData": [{ "email": "...", "ip": "..." }, ...]}`; limit stays 100. New 400 messages: `Please pass at least one entry in 'emailData'.` and `'emailData' must not contain null entries or entries without a valid 'email'.`
- **Response** — new `ip` and `address` fields on a single result and on each bulk item, only when an `ip` was sent. `address` reuses the Email Checker's `AddressObject` / `EmailLocation` / `EmailSecurity` schemas. An invalid or reserved IP still returns 200 with `address.validIpAddress: false`; if the IP lookup fails, `address` is omitted and the disposable result is unaffected.

## [0.4.15] - 2026-10-14

### Added — new `network` and `security` fields in the IP Intelligence specs (4 files)

The live API now returns fields that weren't in any IP Intelligence schema. Verified live against `/v2.0/geolocation/lookup` (with and without `include=security`, single and bulk) and `/v1.0/ip/security` (single and bulk): the `security` object is identical across all four endpoints (27 fields, same order and types).

- **`Network`** (`ip-locator`, `bulk-ip-lookup`) — `is_cdn` (boolean) and `cdn_provider_name` (string, empty unless `is_cdn` is true). Live-checked with Cloudflare, Fastly, Akamai and Amazon CloudFront IPs.
- **`Security`** (`ip-locator`, `bulk-ip-lookup`, `ip-threat-intelligence`, `bulk-ip-threat-intelligence`) — `bot_confidence_score`, `bot_operator_name`, `bot_type`, `is_known_good_bot`, `bot_last_seen` (after `is_bot`), and `is_corporate_gateway`, `corporate_gateway_type`, `corporate_gateway_provider_name` (after `cloud_provider_name`). `bot_confidence_score`, `is_known_good_bot` and `is_corporate_gateway` added to `required` (always present, like the existing flags and confidence scores). `bot_type` and `corporate_gateway_type` descriptions list the known values; they are left as plain `string` (no `enum`) because new values can be added. Live-checked with a Bing crawler IP (`search_engine`, known good bot) and Zscaler gateway IPs (`secure_web_gateway`).
- **Examples** — every 200 example now includes the new fields with the live values for its IP (all empty/false for `8.8.8.8` and `1.1.1.1`).
- **`info.description`** of both IP Threat specs now mentions bot type / known-good-bot detection and corporate gateways.

## [0.4.14] - 2026-10-14

### Added — full error catalog for Website Screenshot API (single + bulk)

Documented every per-capture error the underlying rendering service can return, sourced from the service's own public error docs (not independently curled, per request). `website-screenshot.json`: added `310` (too_many_redirects), expanded `400` with 14 new examples (url_required, invalid_file_type, invalid_proxy, Invalid_geolocation_parameter, invalid_css_url, invalid_js_url, invalid_js_code, invalid_clipped_area, invalid_input_syntax, ERR_SSL_PROTOCOL_ERROR, ERR_SSL_UNRECOGNIZED_NAME_ALERT, feature_not_supported, invalid_scrolling_file_type, request_aborted) alongside the existing invalid_url and missing-url examples, added `407` (network_connection_failed, ERR_TUNNEL_CONNECTION_FAILED), `444` (ERR_CONNECTION_CLOSED, ERR_EMPTY_RESPONSE), `495` (ssl_version_or_cipher_mismatch), and `503` (temporary_unavailable, ERR_SOCKET_NOT_CONNECTED). Deliberately excluded billing/account errors (401 token_required/subscription_inactive, 402, 403, 404 team_not_found, 429) since this spec does not document account-level failures. `bulk-screenshot.json`: added a second `200` example (`perUrlCaptureErrors`) showing all 22 of the same per-URL capture error codes embedded in `results[].url`, matching how the bulk endpoint already reports individual URL failures while the overall response stays 200/success; no changes to the bulk endpoint's own request-level `400`/`413` responses.

## [0.4.13] - 2026-10-13

### Changed — Bulk Email Validation API limit raised from 10 to 100

Verified live: `POST /email-validation/bulk` now accepts up to 100 `emailData` entries in one request (`200`), 101 entries fails `413 Payload too large Exception` / "Maximum request body size limit exceeded" (unchanged error shape, same `maxItems` boundary pattern as the Disposable Email Checker bulk endpoint). Updated `bulk-email-validation.json`: `info.description`, the operation `description`, the `413` response description, and `BulkEmailRequest.emailData.maxItems` (10 → 100).

## [0.4.12] - 2026-10-13

### Added — missing `format` query parameter on Disposable Email Checker (single + bulk)

Found while building the Postman collection for 0.4.11: both `disposable-email-checker.json` and `bulk-disposable-email-checker.json` were missing the `format` query parameter, even though the live API actually supports it. Verified live — `format=xml` on both `GET /email/disposable` and `POST /email/disposable/bulk` returns real XML (`<DisposableEmailResponse>`/`<BulkDisposableEmailResponse>` wrappers). Added `format` (optional, `json`/`xml`, default `json`) to both specs' parameters, matching the convention already used by every other product in this repo.

## [0.4.11] - 2026-10-13

### Added — new Disposable Email Checker API (single + bulk)

Two new spec files, `disposable-email-checker.json` (`GET /email/disposable`) and `bulk-disposable-email-checker.json` (`POST /email/disposable/bulk`), both base `https://api.apifreaks.com/v1.0`. Every shape below was captured from live responses before writing any schema, following the same no-shortcuts verification used for every other entry in this changelog.

- **Single** (`GET /email/disposable?email=...`): returns `email`, `validSyntax`, `domain` (`name`, `validDomain`, and — only when the domain resolves and syntax is valid — `disposable`, `free`, `spam`), `account.role`, and `dns` (`mxRecord` and/or `aRecord`). Confirmed live: disposable domains (`sogetthis.com`, `mailinator.com`, `yopmail.com`, `guerrillamail.com`), free webmail (`gmail.com`), role accounts (`support@`), domains with only an `aRecord` and no MX (`000.pl`, `rotodirect.com`), a null-MX domain (`mxRecord: ["."]`), syntactically invalid input (minimal shape — no `account`/`dns`, `domain` only has `name`/`validDomain`), and a nonexistent domain (`validDomain: false`, `account` present, `dns` entirely absent). `domain.spam` stayed `false` on every real and spam-sounding domain tried (spamhaus.org, uceprotect.net, spamcop.net, mailblacklist.com, etc.) — documented as a boolean with no live positive example available, consistent with how `email-checker`'s `catchAll`/`warning`-style flags are handled elsewhere in this repo.
- **Bulk** (`POST /email/disposable/bulk`, body `{"emails": [...]}`): returns `{"disposableEmailResponse": [...]}`, one result per input in the same order, same per-item shape as the single endpoint. Verified live: 100 emails succeeds (`200`), 101 fails `413 Payload too large Exception` / "Maximum request body size limit exceeded" (`maxItems: 100`). An empty or missing `emails` array fails `400 Invalid request body Exception` / "Please provide data in required format in request body". A null, empty-string, or whitespace-only entry anywhere in the array rejects the *whole* request with `400 Missing or Invalid Parameters` / "'emails' must not contain null or blank entries." — no partial success.
- **Credits**: confirmed live via `X-AF-Credits-Cost` — 15 credits per record on both endpoints (single: 15; bulk of 3: 45). No cost header on error responses (request rejected before billing).
- **Errors**: both endpoints share the standard `ErrorResponse` envelope (`error`/`message`/`path`/`status`/`timestamp`) used throughout this repo — `400` (missing/invalid params, missing apiKey, bad bulk body), `401` (invalid apiKey), `404`, `413` (bulk only). Deliberately did not document `408`/`429`: every other spec in this repo just copies the same generic boilerplate example for those since they can't be triggered live, and here there's no live source for them at all — left out rather than invented.

## [0.4.10] - 2026-10-09

### Added — new bank-data fields on SWIFT lookup and IBAN validation

Verified live against both endpoints with multiple real SWIFT codes and IBANs before writing anything:

- **`swift-code-lookup`**: `SwiftCodeLookup` gained `institType` (always present, `"FIIN"`/`"NFIN"`), `branchName` (nullable — confirmed null live for at least one bank), and `postalCode` (nullable — confirmed null live for two of eight tested banks, e.g. HSBC Hong Kong). Added a second example (`nullablePostalCode`) showing the null case.
- **`iban-validation`**: `IbanBankData` gained `instit_type`, `branch_name`, and `postal_code` — all nullable, all three confirmed `null` live whenever `bank_data` already nulls out the rest of the record (invalid structure, unsupported country, or a bank the registry doesn't have institution/branch detail for). All three existing examples (`validIban`, `invalidIban`, `unsupportedCountry`) updated to include them.

## [0.4.8] - 2026-09-16

### Fixed — `format: date-time` incorrectly set on non-ISO timestamp fields (13 files, WHOIS/DNS/SSL/Weather)

Several timestamp fields were typed `format: date-time`, which per JSON Schema means strict RFC3339/ISO 8601 (`YYYY-MM-DDTHH:mm:ss.sssZ`). Strict SDK codegen (Go, Java, Rust, etc.) generates real `Date`/`Instant`/`DateTime` types for `format: date-time` fields and fails to parse the actual live values, which are not ISO 8601. Verified live before and after every change.

- **WHOIS** (`asn-lookup`, `whois-domain-lookup`, `bulk-whois-lookup`, `domain-whois-history-lookup`) — `query_time` (top-level and nested `registry_data.query_time`) is `YYYY-MM-DD HH:mm:ss`, space-separated, no `T`/`Z`/milliseconds. Removed `format: date-time`, description now states the real shape. (`whois-ip-lookup` and `reverse-whois` already had this typed correctly as plain `string` — not touched.)
- **DNS** (`dns-lookup`) — `queryTime` same space-separated shape, same fix. (`reverse-dns-lookup`, `dns-history-lookup`, `bulk-dns-lookup` were already correct — two already use `format: date` correctly for date-only fields, one is already a plain string.)
- **SSL** (`ssl-certificate-lookup`, `ssl-certificate-chain-lookup`) — `queryTime` same space-separated shape; `validityStartDate`/`validityEndDate` are `YYYY-MM-DD HH:mm:ss UTC` — space-separated **and** a literal `UTC` suffix instead of a `Z`/offset. All three fixed in both files.
- **Weather** (`air-quality`, `bulk-live-weather`, `historical-weather`, `live-weather`, `marine-weather`, `time-series-weather`) — hourly/current/minutely `timestamp` fields are `YYYY-MM-DDTHH:mm` — has the `T` separator but is missing seconds **and** the timezone offset, so it's a different broken variant from the WHOIS/DNS/SSL one, but still fails a strict `format: date-time` parser. Fixed 11 fields across 6 files. One field, `time-series-weather`'s `HistoricalDaily.timestamp`, is actually plain `YYYY-MM-DD` (daily granularity) — changed to `format: date` (correct format, not removed) rather than treated the same as the hourly fields.

**Not changed:** `ErrorResponse.timestamp` (gateway-level error envelope) across all specs — verified live, this one actually is full ISO 8601 with milliseconds and `Z`, `format: date-time` is correct there. Also did not touch `timezone-converter`'s `original_time`/`converted_time` — inspected the spec directly and neither has `format: date-time` set already (already plain `string`); if an SDK audit still flags these, the mismatch isn't in this repo's schema. Also flagged but not fixed (out of scope of this pass, no live verification done): `commodity-prices`' `CommodityNotFoundError.timestamp`, and `format: date-time` on PDF (`pdf-file-status`, `pdf-generator`, `pdf-generator-bulk`) and screenshot (`bulk-screenshot`, `website-screenshot`) `created_at`/`expiration_time`/`fileCreationTime` fields — same class of bug may exist there, needs its own live-verification pass.

## [0.4.7] - 2026-09-15

### Fixed — `bulk-user-agent-parser` max batch size was wrong by 500x: 100, not 50,000

`uaStrings`' `maxItems` said `50000` (and the description/summary text said "up to 50,000 User-Agent strings"). Verified live: a batch of exactly 100 strings succeeds (`200`); 101 fails with **`413 Payload too large Exception` / "Maximum request body size limit exceeded"** — a status code that wasn't documented at all before this (only `400` was). Fixed `maxItems` to `100`, updated all three "50,000" mentions (`info.description`, operation `description`, schema property `description`), and added the missing `413` response with a live-captured example. No `X-AF-Credits-Cost` header on the `413` — verified live, request is rejected before billing logic runs (same pattern as other gateway-level errors).

## [0.4.6] - 2026-09-15

### Changed — currency `amount` query parameter is now `number` (was `string`)

`currency-converter.json`, `historical-currency-converter.json`, and `geolocalized-currency-conversion.json`: the `amount` query parameter's schema type changed from `string` to `number` (`format: float`), and its `default` from `"1"` to `1`. It's a numeric input value — typing it as `string` produced wrong client codegen (fields/validation as text instead of numeric). Query parameters are always transmitted as strings on the wire regardless of this schema type, so this is a documentation/codegen-correctness fix, not a wire-format change. Verified live against all three endpoints with integer, decimal, default (omitted), and negative amounts before and after — behavior unchanged, all still accept decimals and reject non-numeric values with a 400.

## [0.4.5] - 2026-09-14

### Fixed — corrected the post-`updates`-removal cadence claim: ~1 minute, not ~10 minutes

`commodity-prices.json`'s `info.description`, and the matching Postman "Live Commodity Prices API" folder + request descriptions, said prices would be "updated on a rolling ~10 minute cadence" once the `updates` query parameter was removed (see 0.4.4). That was wrong — per product confirmation, once `updates` is gone the gateway's default cadence is **~1 minute**, not ~10 minutes. Corrected both to say "~1 minute cadence." No other change; this is a documentation-only correction of a 0.4.4 claim, published as its own patch rather than editing the 0.4.4 tag/release after the fact.

## [0.4.4] - 2026-09-14

### Changed — Rewrote all five commodity `info.description` fields

Each `info.description` had accumulated redundant clauses across several rounds of edits (restating parameter formats already covered by the parameter objects, spelling out every error status already covered by the `responses` object). Rewrote all five from scratch as a single tight paragraph — what the endpoint returns plus the one or two behavioral quirks that aren't obvious from the schema (206 partial results, monthly-commodity `0` values, historical fallback). No functional/schema change. The Postman "APIFreaks" workspace, "Commodity APIs" collection description and all five folder descriptions were rewritten to match (kept the parameter/response/error reference tables — those are structured reference material, not prose noise).

### Changed — `commodity-prices` (Live Commodity Prices) — `updates` query parameter removed

Per product decision (not yet deployed live — backend cutover expected this evening), the `updates` query parameter has been **removed entirely** from `GET /commodity/rates/latest`:

- APIFreaks is switching this endpoint to sit directly on top of the upstream provider's `latest` endpoint, which has no per-request update-frequency knob — rates are simply served on a rolling ~10 minute cadence (previously `updates=10m` was already APIFreaks' default; `updates=1m` is no longer offered).
- `specs/commodity/commodity-prices.json`: removed the `updates` parameter object, the `invalidUpdates` 400 example (that failure mode no longer exists — an invalid `updates` value can't be sent), the `updates` value from the `missingSymbols`-adjacent example URLs, and reworded the endpoint description to drop the "10-minute or 1-minute" language in favor of "rolling ~10 minute cadence."
- **Not a breaking removal of a required param in the sense of new failures** — `symbols` remains the only required query parameter. Existing callers that still send `updates=10m` or `updates=1m` should continue to work once the backend ignores/accepts the extra query param (unverified — backend change lands separately from this spec update).
- Postman "APIFreaks" workspace, "Live Commodity Prices API" folder/request updated to match (param, curl examples, and the invalid-updates 400 example removed).
- The `af_website` docs/playground/reference pages for this endpoint **have not been updated yet** — tracked as follow-up, to be done after the backend change is confirmed live.

### Fixed — monthly-updated commodities return `open`/`high`/`low` as `0`

`commodity-time-series` and `historical-commodity-prices`: documented and added dedicated `200 OK` examples for monthly-updated commodities (`updateInterval: PER_MONTH`, e.g. `NG-EU`) where only `close` is a real value — `open`, `high`, and `low` come back as `0`, and the date snaps to the first day of the month. This was previously undocumented and looked like a bug when first encountered live.

## [0.4.3] - 2026-09-14

### Changed — Commodity APIs migrated from v1.0 to v2.0

All five Commodity API specs now target the `v2.0` server (`https://api.apifreaks.com/v2.0`) instead of `v1.0`. This was verified against the live v2.0 API using a real API key (all request/response shapes below were captured from actual live calls, not inferred).

Affected files:

- `specs/commodity/commodity-prices.json` (Live Commodity Prices — `/commodity/rates/latest`)
- `specs/commodity/commodity-fluctuation.json` (`/commodity/fluctuation`)
- `specs/commodity/commodity-time-series.json` (`/commodity/time-series`)
- `specs/commodity/historical-commodity-prices.json` (`/commodity/rates/historical`)
- `specs/commodity/commodity-symbols.json` (`/commodity/symbols`)

All five files bump `info.version` from `1.0.0` to `2.0.0`.

**Request parameters are unchanged.** Every query parameter (`symbols`, `updates`, `quote`, `startDate`, `endDate`, `date`, `format`) was re-verified live on v2.0 and accepts the exact same names, types, and required/optional status as v1.0. No parameter was added, removed, or renamed.

#### Response/behavior changes found live on v2.0

1. **New `206 Partial Content` response on `rates/latest`, `fluctuation`, `time-series`, and `rates/historical`.** If some (but not all) requested symbols can't be resolved, the endpoint no longer treats it as a hard failure — it returns `206` with the resolved data plus an `unresolved` object. If *no* requested symbol resolves, it's still a `404 SYMBOL_NOT_FOUND` as before. Verified live: `symbols=XAU,FAKESYM` → `206` with `rates.XAU` populated and `unresolved.FAKESYM` present; `symbols=FAKESYM` alone → `404`. Added a `206` response block with example to all four specs, and added `unresolved` as an optional property directly on each success schema (`LiveCommodityPricesResponse`, `CommodityFluctuationResponse`, `CommodityTimeSeriesResponse`, `HistoricalCommodityPricesResponse`) so `200` and `206` share one schema.

2. **`unresolved` entries can include a `suggestions` array of close-match symbols**, e.g. requesting `ZW` (ambiguous/retired) returns `unresolved.ZW = { "message": "Did you mean ZW-SPOT (Wheat Spot) or ZW-FUT (Wheat Futures)?", "suggestions": ["ZW-SPOT", "ZW-FUT"] }`. This applies both on `206` partial success and on `404 SYMBOL_NOT_FOUND`. Added `suggestions` (optional string array) to the `unresolved` schema everywhere it appears.

3. **New `402 Payment Required` / `PAYMENT_REQUIRED` response** documented on all four rate endpoints for exceeding the maximum symbols per request. Not reproducible against the current live catalog (244 active symbols in one request still returned `200`/`206` normally), but this is a confirmed, shipped v2.0 error path — documented per confirmed product changelog, without a fabricated live example payload beyond the standard error envelope shape.

4. **`rates/historical` falls back to the last available rate before the requested date** instead of 404ing, when the exact date has no data (e.g. weekends, or a date after a symbol's last historical print). The returned `rates.<symbol>.date` reflects the actual date used, which can differ from the requested `date`. Verified live with a deprecated symbol (`UANEU`, deprecated 2024-04-14): requesting `date=2024-06-10` returned its `2024-04-14` closing rate. `RATE_NOT_FOUND` (404) now only fires when there's no rate at all on or before the requested date. Schema and description updated to describe this explicitly.

5. **`commodity/fluctuation`**: monthly-updated commodities compute the fluctuation between the first day of the start month and the first day of the end month (not the exact requested dates), and all numeric values are rounded to 2 decimal places. Documented in the endpoint description; not a schema change.

6. **`commodity/time-series`**: a symbol counts as "resolved" if it appears on *at least one* date in the range — missing individual days for an otherwise-resolved symbol are not reported as unresolved, only symbols absent from every date go into `unresolved`. Monthly-updated commodities only have closing rates available. Documented in the endpoint description.

7. **`commodity/symbols` gained new fields**: `description` (string, currently empty for all 245 live symbols but present in the schema), `exchange` (optional string, e.g. `"World Bank"` — present on ~55 of 245 live symbols), `deprecationDate` (optional `YYYY-MM-DD`, present only when a symbol is deprecated), and `status` is now a documented enum (`active` | `inactive`) rather than an always-`active` string. One live symbol (`UANEU`) is currently `inactive`. `updateInterval` gained five more enum values beyond `PER_SECOND`/`PER_MINUTE`: `PER_10_MINUTES`, `PER_HOUR`, `PER_DAY`, `PER_WEEK`, `PER_MONTH`. Added two new examples (an `exchange`-bearing monthly symbol and an `inactive` deprecated symbol) alongside the original two.

8. **`historical-commodity-prices` error envelope was wrong/outdated and has been corrected to match live behavior.** The old spec claimed integer millisecond `timestamp` and a `status` field only. Live v2.0 responses show:
   - `timestamp` is an **ISO 8601 string**, not an integer.
   - Service-level errors (`VALIDATION_ERROR`, `SYMBOL_NOT_FOUND`, `RATE_NOT_FOUND`) use a **`code`** field instead of `status` (gateway-level errors like `Invalid Param Exception` still use `status`).
   - This is the same dual `status`/`code` pattern already documented in `commodity-fluctuation` and `commodity-time-series`; `historical-commodity-prices`'s `ErrorResponse` schema has been rewritten to match that pattern exactly (previously it was a bespoke, inaccurate schema).
   - Added a `missingSymbols` 400 example (gateway-level `Invalid Param Exception`), which the endpoint returns but the old spec never documented.

9. **`commodity/symbols` catalog has grown from 130+ to 245+ commodities**, and gained six new categories beyond the originally-documented Metals/Energy/Agriculture/Livestock: **Industrial, Raw Materials, Oils and Meals, Textiles, Meats, Poultry**. Descriptions in `commodity-symbols.json` and `commodity-prices.json`/`historical-commodity-prices.json` (which referenced "130+ commodities") were updated to "245+" and the full category list.

10. **`rates/latest` `updates` parameter default changed to `10m`.** Per product direction, the APIFreaks latest-rates endpoint should default to the 10-minute update frequency rather than 1-minute (the upstream commodity data provider itself has no such granularity knob — this `updates` parameter is an APIFreaks-specific control on top of it). `updates` remains **required** with allowed values `10m` and `1m`; only the documented/schema default and enum ordering changed (`10m` now listed first/default). No functional request change — this parameter already existed and already worked exactly this way; only the documented default flipped.

11. **`rates/latest` gained an optional `warning` string field** on success responses, present only when currency conversion for the requested `quote` is temporarily unavailable (rates then fall back to each commodity's default currency). Not reproducible on demand live, documented per confirmed product changelog.

12. All inline `path` fields inside example error payloads that hard-coded `/v1.0/...` were updated to `/v2.0/...`.

13. Every `200` success example across all five specs was refreshed with freshly captured live response payloads (new timestamps/prices) to keep examples realistic; response **shapes** for successful `200` responses were otherwise unchanged from v1.0 (still `success`, `timestamp`/`date`/`startDate`+`endDate`, `rates`, `metadata` as applicable).

#### Not changed

- Authentication (`X-apiKey` header / `apiKey` query param), the `X-AF-Credits-Cost` response header, and all 400 validation error messages for `fluctuation` and `time-series` (invalid date format, date doesn't exist, start-after-end, range-exceeded) were re-verified live and are byte-identical to what was already documented.

### Other repo updates

- `specs/README.md`: the "Servers" section now lists all five commodity endpoints under the v2.0 group (previously commodity was undocumented there and implicitly assumed v1.0).
- `src/manifest.ts` regenerated via `npm run generate` to pick up the spec changes (auto-generated file, no manual edits).
- `dist/specs/commodity/*.yaml` regenerated via `npm run generate:yaml`.
