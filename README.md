# ParentVUE / StudentVUE API notes

Unofficial notes on the Edupoint Synergy parent/student interfaces, written after the
**mobile SOAP service was switched off in August 2026**.

> **Not affiliated with, endorsed by, or supported by Edupoint Educational Systems.**
> ParentVUE, StudentVUE and Synergy are Edupoint's trademarks and are used here only to
> describe the systems these notes are about. Nothing here is a product of Edupoint or of
> any school district.

These are **notes, not an API** — but as of **2026-08-08 the protocol the new app speaks has
been captured and is documented here**: see **[parentvue-new-protocol.md](parentvue-new-protocol.md)**.
It is ordinary JSON over HTTPS to the district's own Synergy host, with no certificate
pinning, and it carries **both** the gradebook and documents. It remains an undocumented,
unsanctioned private surface owned by a vendor that has just demonstrated it will switch such
surfaces off without warning — read the Terms section before building anything.

The rest of the value below is in what *broke*, what *still works*, and what has been **ruled
out** — so the next person does not repeat the search.

---

## The error you probably searched for

If an integration against the ParentVUE/StudentVUE mobile web service stopped working, it
is most likely returning this, server-side, for every method and every student:

```
RT_ERROR ERROR_MESSAGE="This app is deprecated. To continue, please download
ParentVUE (New)." Error code: D5517-00.
```

**This is not a credential problem, a rate limit, or an outage.** Retrying, backing off,
rotating credentials and changing user agents all make no difference.

Three things worth knowing immediately:

1. **It is an application-layer error.** The old service still answers and still serves its
   WSDL. The transport is fine; the application refuses. Do not read a working TCP
   connection or a valid WSDL as evidence that the service is alive.
2. **The retirement is mobile-only. Browser access to the web portal is unaffected.**
   This is the single most useful fact here and it is widely missed. See below.
3. **It takes every lane at once**, not just grades. Anything that rode
   `PXPCommunication.asmx` — gradebook, attendance, and **documents** (report cards,
   standardized-test reports, letters) — went down together, because they were all the same
   service.

As of this writing, a search for `D5517` returns nothing technical from any community
source. That is why this repo exists.

---

## What still works: the browser portal

Multiple district notices state the change affects mobile applications only. One, quoted
verbatim:

> "This change **only** impacts mobile applications. Web browser access remains completely
> unaffected."

This was confirmed by observation: on a district Synergy host, the portal continued to serve
its pages normally after the SOAP service began refusing, including `PXP2_Documents.aspx`.

**Portal shape (observed):** classic ASP.NET WebForms.

- `PXP2_Login_Parent.aspx` with `__VIEWSTATE` / `__EVENTVALIDATION` hidden fields and
  `ctl00$MainContent$username` / `ctl00$MainContent$password` form inputs
- a JSON-over-HTTP ASMX endpoint at `/service/PXP2Communication.asmx`, called by the page's
  own JavaScript
- responses from that endpoint are JSON objects with the keys
  `{Data, DataType, Error, FOCUS_KEY, __type}`

**Not determined:** the correct control names and parameters for that endpoint (two guesses
returned an `Error`), and therefore whether gradebook data is rendered server-side into the
HTML or fetched by a separate XHR. That question is answerable by reading the portal's own
client-side JavaScript, which is public code and requires no proxy and no app.

---

## What is known about "ParentVUE (New)"

**The rewrite is total, not incremental.**

| | old | new |
|---|---|---|
| Android package | `com.FreeLance.ParentVUE` | `com.edupoint.parentvue` |
| iOS app id | `412054615` (v12.5) | `6504305881` (v1.9) |

New bundle identifier, version numbering restarted at 1.x. That is a from-scratch build with
different lineage, which makes it *unlikely* the new client speaks the old SOAP dialect. It
says nothing about what it speaks instead.

**There is a server-side version floor**, which is the strongest available hint that a new
server component exists. Both the vendor and multiple districts state:

> "Only school districts using Synergy® SIS v2025 and higher can support the ParentVUE
> mobile application."

A client-only redesign would not require a server version floor. So there is very likely a
new or newly-required **server-side** service behind the new apps.

> **Superseded 2026-08-08.** Its name, path and protocol are no longer unknown — the surface
> is `POST /api/v1/mobile/PXPWebServices/<Method>` on the district's own Synergy host, JSON
> over HTTPS. Full capture in **[parentvue-new-protocol.md](parentvue-new-protocol.md)**.
> Note also that the SOAP retirement turns out to be **method-scoped, not endpoint-scoped**:
> the new app still calls `PXPCommunication.asmx` successfully for four pre-auth
> configuration methods, with no `D5517-00`.

**The new apps DO expose Documents.** This is worth stating explicitly because the vendor's
own current feature description omits documents entirely — it lists attendance, school
events and announcements, assignments and scores, final grades, messages from teachers,
health and discipline records, demographic information, fee records, alerts and reminders,
with no mention of report cards, score reports or letters. **That omission is stale
marketing copy, not a limitation.** A populated Documents screen in the new app was observed
carrying, as PDFs, at least these document categories:

- **Report Card**
- **Test Report** — including state standardized-test reports and MAP Growth reports
- **Parent Letter** — including math placement letters
- **Survey**

So a client-API-shaped replacement would have the documents half in scope. Do not assume
otherwise from the vendor's feature list.

---

## What has been ruled out

**There is no sanctioned, parent-scoped programmatic interface.** Every programmatic surface
Edupoint publishes is institutional — district-to-vendor data plumbing, not "a parent
reading their own child's record", and not obtainable by a household:

- OneRoster 1.1
- Ed-Fi
- the "ST Development Toolkit", which licenses the Synergy framework and application source
  to a district or partner

Edupoint publishes no developer portal, no API reference, and no parent-facing programmatic
access, and positions itself as having no relationship with the parent at all:

> "Support for ParentVUE and StudentVUE is provided through your school or district. Please
> inquire with your child's school for assistance."

### ⚠ A name collision that will waste your afternoon

Searching for "Edupoint Synergy API documentation" surfaces **`developers.totalsynergy.com`**
near the top, with a plausible-looking REST API description — developer portal, public and
private keys, standard verbs.

**That is a different company.** Total Synergy is an Australian architecture/engineering
practice-management vendor. It has nothing to do with Edupoint. Anyone claiming "Synergy has
a documented REST API with a developer portal" is almost certainly quoting that page.

---

## Terms of use — read this before building anything

This section is here because leaving it out would make these notes dishonest.

**Edupoint corporate is silent** on programmatic access, APIs, automated access and
scraping. The operative language is not theirs — it is in a **district-controlled** page,
`PXP2_Privacy.aspx`, served by each district's own Synergy host. Sampling one unrelated
district's copy, these are fragments of a list of things users agree to:

> "not set their computer to automatically login to the ParentVUE or StudentVUE site."

> "not share their password with anyone."

> "not attempt to access information for any account assigned to another user."

> "All ParentVUE and StudentVUE account activity is electronically recorded."

> "The District reserves the right to limit or terminate ParentVUE or StudentVUE for viewing
> student information without notice."

(Sampled from [md-ccps-psv.edupoint.com/PXP2_Privacy.aspx](https://md-ccps-psv.edupoint.com/PXP2_Privacy.aspx).)

**The first clause is the closest thing to an on-point rule that exists, and it is not
favourable.** A stored-credential process that logs itself in on a schedule is a
recognisable instance of "set their computer to automatically login." That is not softened
here.

Three qualifications, none of which erase it:

- The text is **district-attributed and district-configurable**, so the operative terms are
  whichever district's, and they vary. **Do not rely on the sample above — read your own
  district's `PXP2_Privacy.aspx` directly.**
- The clause sits in a list plainly aimed at credential hygiene and account sharing, rather
  than at a parent's own retrieval of their own children's records. That is context, not an
  exemption.
- "Account activity is electronically recorded" is worth reading literally. Whatever a
  replacement does is visible to the district in a login log.

---

## What has NOT been determined

Listed separately so it does not get skimmed past inside sections that otherwise read as
answers.

Several items originally listed here were answered by the 2026-08-08 capture — protocol and
shape, token issuance, child addressing, SAML's existence as a per-district switch, and
certificate pinning. See [parentvue-new-protocol.md](parentvue-new-protocol.md) §8 for the
current, shorter list. What remains open:

1. **Token lifetime, and the refresh flow.** `expires_in` comes back null and the token is
   opaque, so nothing is inspectable. A measurement is in progress; the refresh endpoint has
   never been observed.
2. **What a populated `error` looks like** on the new API. Every observed call succeeded.
3. **Whether MFA can be mandated by a district**, and whether SAML is enabled for any given
   district. SAML is confirmed to *exist* as a per-district switch the app queries at launch.
4. **Whether the new apps are native clients or webview wrappers**, their build framework,
   permission set, or Data Safety declarations. (The observed traffic is native-shaped, but
   that was not the question being tested.)
5. **Which discovery service the new apps use** to map a location to a district host, and
   whether the legacy `HDInfoCommunication.asmx` endpoint still functions. Not observed — the
   captured device was already provisioned.
6. **Whether districts apply rate limiting, bot detection, or session-concurrency limits.**
   Nothing was pushed hard enough to find out.
7. **Whether the retired SOAP service will be decommissioned entirely or merely gated.** It
   still answers, still serves its WSDL, and still serves four pre-auth configuration methods
   to the *new* app today; that could change without notice.
8. **Android, other app versions, other districts.** All protocol observations come from one
   iOS client version against one district.

---

## Prior art

Both of these document the **retired** SOAP surface only. They remain the best reference for
how the old service worked, and neither yet covers the 2026 apps:

- [`StudentVue/docs`](https://github.com/StudentVue/docs) — "Documentation of the StudentVue
  SOAP RPC API"
- [`LoganMD/StudentVueApp-Docs`](https://github.com/LoganMD/StudentVueApp-Docs) — "API
  routes from the Official StudentVue App"; its example responses are dated February 2020

---

## Contributions welcome

The most useful things anyone could add:

- **Any observation of the new apps' network traffic** — this is the gap that blocks
  everything else.
- **Confirmation or contradiction from other districts**, especially whether the
  mobile-only scope of the retirement holds everywhere, and whether Documents appears in the
  new app for you.
- **The portal's client-side JavaScript**: the correct control names and parameters for
  `/service/PXP2Communication.asmx`. This is public client code.
- **Your district's `PXP2_Privacy.aspx` language**, if it differs materially from the sample
  above.

Please do not open issues or PRs containing credentials, cookies, session identifiers,
tokens, student records, student names, student ids, or district-identifying hostnames.

## Method and evidence quality

Most of the above is from vendor and district documentation read publicly, plus direct
observation of one district's portal and one account's new-app Documents screen. Where
something was observed it says so; where it is inference from a document it says so; where
it is unknown it is in the list above. The old service's failure was reproduced directly
against a live host.

**No account, student, school or district data appears in this repository**, and none of the
observations above are reproduced here in a form that identifies any of them.

---

## Licence

**[CC0 1.0 Universal](LICENSE) — public domain dedication.** Take any of this, for anything,
without asking and without attribution.

That is deliberate. The point of these notes is that the next person hitting `D5517-00` does
not repeat the search, and the fastest way for that to happen is for the useful parts to be
lifted straight into other people's documentation, issue threads and answers — including
into [`StudentVue/docs`](https://github.com/StudentVue/docs) or
[`LoganMD/StudentVueApp-Docs`](https://github.com/LoganMD/StudentVueApp-Docs), where they
would arguably serve people better than here. Attribution requirements are friction against
exactly that. Most of this is plain fact about a vendor's behaviour anyway, and facts are not
copyrightable.

**If this repo ever carries code**, that code should ship under a separate, conventional
software licence (MIT or Apache-2.0) stated at the time, rather than being folded under CC0.
CC0 is the right instrument for prose and observations and the wrong one for a library.
