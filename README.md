# ParentVUE / StudentVUE API notes

Unofficial notes on the Edupoint Synergy parent/student interfaces, written after the
**mobile SOAP service was switched off in August 2026**.

> **Not affiliated with, endorsed by, or supported by Edupoint Educational Systems.**
> ParentVUE, StudentVUE and Synergy are Edupoint's trademarks and are used here only to
> describe the systems these notes are about. Nothing here is a product of Edupoint or of
> any school district.

These are **notes, not an API**. No client library is offered here. Most of the value is in
what *broke*, what *still works*, what the new apps actually speak, and what has been
**ruled out** — so the next person does not repeat the search.

**Status: the new apps' protocol has now been observed.** Earlier revisions of this file
said it was completely unknown. That is no longer true, and the sections below have been
rewritten accordingly.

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

Four things worth knowing immediately:

1. **It is an application-layer error.** The old service still answers and still serves its
   WSDL. The transport is fine; the application refuses. Do not read a working TCP
   connection or a valid WSDL as evidence that the service is alive.
2. **The gate is applied per METHOD, not to the endpoint.** This is a correction to the
   obvious reading. `PXPCommunication.asmx` is not dead — several unauthenticated
   configuration methods on it still answer normally, and the *current* app still calls
   them. See "the legacy endpoint is still load-bearing" below.
3. **The retirement is mobile-only. Browser access to the web portal is unaffected.**
   Widely missed, and still the fastest route back to your data.
4. **It took every lane at once**, not just grades — gradebook, attendance, and
   **documents** (report cards, standardized-test reports, letters) all rode the same
   service.

As of the first revision of this file, a search for `D5517` returned nothing technical from
any community source. That is why this repo exists.

---

## The new apps speak REST-ish JSON

Observed by proxying the current iOS app's own traffic (see *Method and evidence quality*).

**Every data call is a POST** to a path that names the method:

```
POST https://<district>-psv.edupoint.com/api/v1/mobile/PXPWebServices/<MethodName>
```

There is no verb negotiation and no resource-oriented routing. Headers:

```
Authorization: Bearer <token>          (Basic on the login call only)
edupointkeyversion: <constant>         (see "the one header that matters")
Content-Type: application/json
User-Agent: ParentVUE/<version> CFNetwork/<...> Darwin/<...>
```

### The envelope is double-encoded — this is the part people will get wrong

The real parameters are a JSON object **serialised to a string** and placed at
`arguments.request`:

```json
{"arguments":{"request":"{\"childIntID\":0,\"languageCode\":\"en\"}"}}
```

Not a nested object. A string. This is consistent across every method observed.

**Responses** share one envelope, with exactly one method-specific key under `data`:

```json
{"error": null, "data": {"studentDocuments": { }}}
```

**Except the login call**, which returns a bare token object with **no `error` key at all**.
Two different envelopes. Do not write a parser that assumes one.

### Auth

A single `POST` to `AttemptLogin` with HTTP Basic, exchanged for an OAuth2-shaped pair:

- `Authorization: Basic <base64 of user:pass>`
- the body's inner request is `{"userID": null, "password": null, "userType": "parent"}` —
  **the credential fields in the body are null**; the credential travels in the header only

Response:

```json
{"access_token": "...", "refresh_token": "...",
 "token_type": null, "expires_in": null, "scope": null}
```

The access token is **88 characters and contains no dots — it is not a JWT.** It is an
opaque server handle, so there is no `exp` claim to inspect and **nothing about its expiry
can be determined client-side.** `expires_in`, `token_type` and `scope` were null on every
observation across four separate sessions.

ASP.NET session cookies (`ASP.NET_SessionId`, `PVUE`, `B100Serverpoolcookie`) are sent by
the app alongside the bearer, but were confirmed **incidental** — a call carrying the bearer
with no cookies at all returns 200 with populated data. No cookie jar and no load-balancer
affinity is needed.

**No certificate pinning.** The app worked through an intercepting proxy immediately, with
no errors and no coaxing.

**Two protocol constants** that are easy to burn time on, and whose failure mode is a failed
login: `userType` is `"parent"`, and `languageCode` is `"en"`.

### The one header that matters

Every `/api/v1/` request carries **`edupointkeyversion`**, a constant base64 value (32 bytes
decoded), identical across calls and across children. Its name says what it is: a versioned
key the client carries.

**Its value is not published here and should not be published anywhere.** It is the most
likely deliberate kill switch for non-app clients; posting it invites rotation, which breaks
it for everyone including you. Read it from your own client if you need it.

What is known: the server **accepts** it. What is **not** known: what the server does with a
stale, absent or rotated one. Nobody has yet provoked a rejection.

### Methods observed

```
AttemptLogin                 GetChildListData             Gradebook
StudentClassList             GetStudentDocuments          GetStudentDocumentContent
GetStudentPastAttendanceData GetPXPContentMessage         GetUserDefinedModule
GetParentTeacherConferenceResponse   GetConferenceData    GetStudentDisciplineData
GetStudentSpecialEdData      GetStudentHWNotes            GetSynergyMail*
GetContentAttachedDocToAssignmentList                     GenerateAuthToken
UpdateDeviceToken            GetSchoologoResponse         GetContentMyAccountData
GetOLRInitialDataResponse    GetSynergyMailUnreadCount
```

**Single host.** Filtering all captured traffic by the app's user agent, the complete list of
hosts it contacted is the district's own Synergy server. No Edupoint-central service, no
analytics, no crash reporting, no CDN, no third party. (Raw capture on a phone is noisy with
other apps' telemetry — attribute by user agent before concluding anything.)

`UpdateDeviceToken` is worth noting behaviourally rather than as a data endpoint: the app
registers a push token with the district server, so the server knows the device.

---

## Multiple children

**A small integer ordinal, `childIntID`** — the same addressing the retired SOAP service
used. Not an opaque id, not session state. It appears in the inner request of essentially
every per-child method, and switching child is a **parameter change, not a stateful step**;
there is no "select child" call in between.

`GetChildListData` is the enumeration call. Two adjacent identifiers should not be confused
with `childIntID`: `studentGU` (a GUID, appears in *responses*) and `concurrentSchOrgYearGU`
(a GUID, a *required request parameter* for `Gradebook`, which must be obtained from an
earlier response rather than invented — so the gradebook call is not self-contained).

---

## Documents: confirmed, first-class, and inline

This is worth stating loudly because the vendor's own current feature description **omits
documents entirely** — it lists attendance, events, assignments and scores, final grades,
teacher messages, health and discipline records, demographics, fee records, alerts and
reminders, with no mention of report cards, score reports or letters. **That omission is
stale marketing copy, not a limitation.** Two independent observations refute it.

**List:** `GetStudentDocuments`, inner request `{childIntID, languageCode}`.

```
data.studentDocuments
  ├ showDateColumn / showDocNameColumn / showDocCatColumn   (display flags)
  ├ studentGU, studentSSY
  ├ changesPending, pendingChangeDate, pendingChangesMessage
  └ studentDocumentDatas[]   keys: documentGU, documentFileName, documentDate,
                                   documentType, studentGU, documentComment
```

**Fetch:** `GetStudentDocumentContent`, inner request `{childIntID, documentGU}`.

```
data.studentAttachedDocumentData
  └ documentDatas[]   keys: documentGU, studentGU, docDate, fileName, category,
                            notes, docType, base64Code,
                            gbStudentID, gbTeacherID, gbGradeBookID
```

**The PDF is returned inline, base64-encoded, inside the JSON response.** There is no
separate URL, no CDN redirect, no signed link and no second host — so there is no PDF-URL
authentication question, because there is no URL. That is a simpler retrieval story than the
portal's and simpler than the old SOAP lane's. Decoded content begins `%PDF-`.

`documentType` values seen on one account, across both children:

- **Report Card**
- **Test Report** — state standardized-test reports and MAP Growth reports
- **Parent Letter** — including math placement letters
- **Quarterly Attendance Letters**
- **Survey**

The `gb*` fields being null suggests the same envelope also carries gradebook-attached files
in other cases; not observed.

---

## Gradebook

`Gradebook`, inner request `{reportPeriod, concurrentSchOrgYearGU, childIntID, languageCode}`.

**Assignments are inline** — there is no per-course or per-assignment second fetch.

```
data.traditionalGradebook
  ├ reportingPeriods[]   keys: index, gradePeriod, startDate, endDate
  ├ reportingPeriod      (the currently selected one)
  └ courses[]            keys: period, title, courseName, courseID, room, staff,
                               staffEMail, staffGU, imageType, usesRichContent, marks
       └ marks[]         keys: markName, shortMarkName, calculatedScoreString,
                               calculatedScoreRaw, standardViews,
                               gradeCalculationSummary, assignments,
                               assignmentsSinceLastAccess
```

**Quarter is a request parameter, not a response dimension.** Retrieving a full year is N
calls per child; valid `reportPeriod` values come from `reportingPeriods[].index` in the
first response.

`assignmentsSinceLastAccess` is notable: **the server tracks read state per parent.**

A `standardsGradebook: null` alongside the populated `traditionalGradebook` implies a second
gradebook mode some districts use. One payload key is `reportPastAtteendanceXML` —
misspelled, and named "XML" despite arriving as JSON, which suggests the JSON is a
translation layer over something older.

---

## ⚠ The failure mode that will bite you: HTTP 200 with the error inside

A `Gradebook` call for a child whose school does not run a gradebook returns:

```json
{"error": {"code": "2100",
           "message": "Grade Book data not available for this school",
           "stackTrace": null},
 "data": null}
```

**HTTP 200. `data: null`. The error nested in the body.** Parsed naively this reads as
"there is no gradebook data" forever, and a consumer will render a clean, empty, confident
screen over a dead lane.

`2100` is a stable machine-readable code and is the modern equivalent of the old SOAP
client's "not available for this school" string match — the message text is nearly
identical, which is good evidence the same server-side condition is being reported.

**Treat `2100` as benign-empty. Treat every other populated `error` as degraded. Do not
widen that allowlist beyond codes you have actually seen.**

This matters most for documents, where **no error has ever been observed**. Report cards
land a few times a year and letters land once — so a documents lane that silently returns
nothing can look perfectly healthy for months. Build something that can tell "I called
successfully and understood nothing" apart from "there is nothing to report."

Across every session to date — well over a thousand flows — **every response was HTTP 200**,
including the error case. No non-200 behaviour of this API has ever been seen.

---

## The legacy endpoint is still load-bearing

The current app **still calls `PXPCommunication.asmx`**, the same endpoint whose retirement
caused all this. On cold start, before any authentication, it makes several POSTs to it, and
these return HTTP 200 with well-formed data and **no `RT_ERROR` and no `D5517-00`**:

| method | purpose |
|---|---|
| `GetSupportedLanguages` | language list |
| `GETACTIVATIONLINKSTATUS_PARENTVUE` | whether to show account activation |
| `SHOW_GET_FORGOT_PASSWORD_BUTTON_STATUS` | whether to show forgot-password |
| `GETSAMLSTATUS` | SAML/SSO configuration for the district |

None carries student data. So the correct statement of the outage is that **the deprecation
gate is per method** — the student-data methods are gated, these configuration methods are
not.

Incidentally this settles a question the earlier revision listed as unknown: **SAML is a
real, per-district configuration** that the app queries at launch. Whether it is *enabled*
for any given district is separate.

### The new app is substantially a webview, and that is server-configured

`GetChildListData` returns district capability flags including:

```
showGBUsingPassThroughASPX          showCalenderUsingPassThroughASPX
showAttendanceUsingPassThroughASPX
```

Where these are set, the app opens `/PXP2_<Module>.aspx?token=<...>&mobile=true` pass-through
pages rather than rendering from JSON, and `GenerateAuthToken` mints the per-page session
tokens. A tab sweep produced overwhelmingly ASP.NET assets — `.aspx` pages, CSS/JS bundles,
`/txpapp/*` components, and `/api/GB/ClientSideData/Transfer?action=...`.

Legacy `.asmx` methods observed answering for the current app include
`/service/PXP2Communication.asmx/AttGetCalendarDay`, `/GetCourseHistoryDetails`,
`/GradebookFocusClassInfo` and `/DXDataGridRequest`.

**⇒ There is no native JSON calendar method.** The Calendar tab is a pass-through ASPX
screen backed by `AttGetCalendarDay`. If you need calendar data, it is legacy `.asmx` or
nothing. (One unchecked lead: `childrenList[]` carries a per-child `events` key.)

### Capability flags are district-scoped; errors are school-scoped

`showGradeBookModule` was **true** while that same child's `Gradebook` call returned `2100`,
and the app rendered the tile regardless. **The flags cannot be used to decide whether to
call a method for a given child.**

---

## What still works: the browser portal

Multiple district notices state the change affects mobile applications only. One, quoted
verbatim:

> "This change **only** impacts mobile applications. Web browser access remains completely
> unaffected."

Confirmed by observation: a district Synergy host continued serving portal pages normally
after the SOAP service began refusing, including `PXP2_Documents.aspx`.

**Portal shape (observed):** classic ASP.NET WebForms.

- `PXP2_Login_Parent.aspx` with `__VIEWSTATE` / `__EVENTVALIDATION` hidden fields and
  `ctl00$MainContent$username` / `ctl00$MainContent$password` form inputs
- a JSON-over-HTTP ASMX endpoint at `/service/PXP2Communication.asmx`, called by the page's
  own JavaScript
- responses from that endpoint are JSON objects with the keys
  `{Data, DataType, Error, FOCUS_KEY, __type}`

**Not determined:** the correct control names and parameters for that endpoint (guesses
returned an `Error`). Answerable by reading the portal's own client-side JavaScript, which
is public code and requires no proxy and no app.

---

## What is known about "ParentVUE (New)" as a product

**The rewrite is total, not incremental.**

| | old | new |
|---|---|---|
| Android package | `com.FreeLance.ParentVUE` | `com.edupoint.parentvue` |
| iOS app id | `412054615` (v12.5) | `6504305881` (v1.x) |

New bundle identifier, version numbering restarted. There is also a server-side version
floor — both the vendor and multiple districts state:

> "Only school districts using Synergy® SIS v2025 and higher can support the ParentVUE
> mobile application."

Consistent with the new `/api/v1/mobile/` surface being a new server component.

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

Everything documented above is an **observation of a private interface**, not a supported
one. It can change or close without notice, and nothing here is a promise that it will keep
working.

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
here, and knowing the protocol does not change it.

Three qualifications, none of which erase it:

- The text is **district-attributed and district-configurable**, so the operative terms are
  whichever district's, and they vary. **Do not rely on the sample above — read your own
  district's `PXP2_Privacy.aspx` directly.**
- The clause sits in a list plainly aimed at credential hygiene and account sharing, rather
  than at a parent's own retrieval of their own children's records. That is context, not an
  exemption.
- "Account activity is electronically recorded" is worth reading literally. Whatever you
  build is visible to your district in a login log, and the old service's `skipLoginLog`
  parameter has no analogue on this surface.

One observation that cuts the other way, recorded for completeness rather than as a
justification: **the vendor's own client stores a credential and re-authenticates without
human input** beyond a local biometric release.

---

## What has NOT been determined

Listed separately so it does not get skimmed past inside sections that otherwise read as
answers.

1. **Token lifetime.** `expires_in` is null and the token is opaque, so there is no claim to
   read. **This is the largest gap and the one that most affects whether any unattended
   process is viable.**
2. **Whether the refresh flow works and what it looks like.** A `refresh_token` is issued; it
   was never seen used, and its endpoint, parameters and response are unknown.
3. **`edupointkeyversion` rejection behaviour** — what happens with a stale, absent or
   rotated value. Never provoked.
4. **The documents lane's empty/error shape.** See the HTTP-200 warning above; this is the
   most consequential unknown for anyone building.
5. **Whether MFA can be mandated by a district.** None was present in what was observed;
   that is not the same as unavailable.
6. **Where `concurrentSchOrgYearGU` is obtained from.** Inferred to be `GetChildListData`
   from shape; the value was not traced through. (`childrenList[]` carries an `orgYearGU`
   that is very likely it.)
7. **Which discovery service the new apps use** to map a location or zip code to a district
   host. The observed app was already provisioned, so it never ran district selection — this
   is a gap, not a negative finding.
8. **Rate limiting, concurrency limits, or bot detection.** Nothing was observed because
   nothing was pushed.
9. **Whether the retired SOAP service's gated methods will be decommissioned entirely or
   merely stay gated.** It still answers and still serves its WSDL today.
10. **Any behaviour on Android, on another app version, or against another district.** One
    client version, one device, one district. **This is the biggest limit on everything
    above.**

---

## Prior art

Both of these document the **retired** SOAP surface only. They remain the best reference for
how the old service worked:

- [`StudentVue/docs`](https://github.com/StudentVue/docs) — "Documentation of the StudentVue
  SOAP RPC API"
- [`LoganMD/StudentVueApp-Docs`](https://github.com/LoganMD/StudentVueApp-Docs) — "API
  routes from the Official StudentVue App"; its example responses are dated February 2020

---

## Contributions welcome

The most useful things anyone could add:

- **Confirmation or contradiction from another district or another app version.** Everything
  in the JSON-API sections is one district, one device, one client version. That is the
  weakest thing about these notes.
- **Token lifetime**, measured. A captured token re-checked on a schedule until it fails
  yields a lower bound and the failure shape.
- **The refresh flow.**
- **A populated `error` from the documents lane**, or any non-200 response from this API at
  all — nobody has seen one.
- **The portal's client-side JavaScript**: the correct control names and parameters for
  `/service/PXP2Communication.asmx`. This is public client code.
- **Your district's `PXP2_Privacy.aspx` language**, if it differs materially from the sample
  above.

Please do not open issues or PRs containing credentials, cookies, session identifiers,
tokens, **the `edupointkeyversion` value**, student records, student names, student ids, or
district-identifying hostnames.

## Method and evidence quality

Three kinds of evidence, distinguished throughout:

- **Vendor and district documentation** read publicly.
- **Proxied observation of the current iOS app**, over several sessions, with the account
  holder operating the phone throughout and nothing replayed, varied or fuzzed. This is where
  the protocol, envelope, auth, method list and payload shapes come from.
- **Direct calls to the API** from a non-app client on one account, at that account holder's
  direction — four calls, no retries. This is where "a non-app client is accepted" comes
  from. Note that those calls carried the app's exact `User-Agent`, so it establishes that
  *UA + keyversion + Basic* is accepted, **not** that the server ignores User-Agent.

Where something was observed it says so; where it is inference it says so; where it is
unknown it is in the list above.

**No account, student, school or district data appears in this repository**, no credential or
token value appears in any form, and none of the observations above are reproduced here in a
form that identifies any person, school or district.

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
