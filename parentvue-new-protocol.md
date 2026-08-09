# ParentVUE (New) — the protocol, observed

**Captured 2026-08-08, extended 2026-08-09.** Method: an intercepting proxy on a phone
running `ParentVUE/1.9.16` (iOS), driven by hand by the account holder through the app's own
UI, against one district's Synergy host. One parent reading their own children's records —
no replay, no fuzzing, no endpoints exercised that the UI did not reach.

> Every district, school, child, identifier, document title and credential below is replaced
> with a placeholder. The district host appears throughout as `<district>-psv.edupoint.com`.
> No token, cookie, session id or key value appears here in any form.

This document answers the question the rest of this repo could not: **what does the new app
actually speak?** Short answer — ordinary JSON over HTTPS, to the district's own Synergy
host, with no certificate pinning.

---

## 1. Shape

Every data call is a `POST` to:

```
https://<district>-psv.edupoint.com/api/v1/mobile/PXPWebServices/<MethodName>
```

The method name is in the path. There is no resource-oriented routing and no verb
negotiation — everything is POST.

**The envelope is double-encoded.** Parameters are a JSON object serialised to a *string*,
placed at `arguments.request`:

```http
POST /api/v1/mobile/PXPWebServices/Gradebook HTTP/1.1
Host: <district>-psv.edupoint.com
Authorization: Bearer <TOKEN>
edupointkeyversion: <KEY>
Content-Type: application/json
User-Agent: ParentVUE/1.9.16 CFNetwork/3860.700.1 Darwin/25.6.0

{"arguments":{"request":"{\"reportPeriod\":<INT>,\"concurrentSchOrgYearGU\":\"<GUID>\",\"childIntID\":<INT>,\"languageCode\":\"<LANG>\"}"}}
```

Responses share one envelope, carrying exactly one method-specific key:

```json
{"error": null, "data": {"<methodSpecificKey>": { }}}
```

Two hints that this is a JSON translation layer over something older: one payload key is
`reportPastAtteendanceXML` — misspelled, and named "XML" while arriving as JSON — and
gradebook responses carry `standardsGradebook: null` beside a populated
`traditionalGradebook`.

**Server fingerprint:** `Microsoft-IIS/10.0`, `X-AspNet-Version: 4.0.30319`, `X-Powered-By:
ASP.NET` — the same application server that hosts the legacy SOAP endpoint and the browser
portal. The "new" service is a new API layer on the existing stack, not separate
infrastructure.

---

## 2. The retirement is method-scoped, not endpoint-scoped

**This corrects a natural assumption, including one made earlier in this repo.** The new app
still calls the *old* SOAP endpoint on every cold start, and those calls succeed — HTTP 200,
well-formed data, **no `RT_ERROR`, no `D5517-00`**:

| `POST /Service/PXPCommunication.asmx` method | purpose |
|---|---|
| `GetSupportedLanguages` | language list |
| `GETACTIVATIONLINKSTATUS_PARENTVUE` | whether to show account activation |
| `SHOW_GET_FORGOT_PASSWORD_BUTTON_STATUS` | whether to show forgot-password |
| `GETSAMLSTATUS` | SAML/SSO configuration for the district |

All four are pre-authentication and carry no student data. So `D5517-00` is applied **per
method**, not to the endpoint: the student-data methods are gated, these configuration
methods are not. The endpoint is alive.

`GETSAMLSTATUS` also settles an open question: **SAML is a real per-district switch**, queried
by the app at launch. Whether any given district has it enabled is a separate matter.

---

## 3. Authentication

One `POST` to `/api/v1/mobile/PXPWebServices/AttemptLogin`:

- `Authorization: Basic <CREDENTIAL>` — the credential travels **in the header**.
- The body's inner request is `{"userID": null, "password": null, "userType": "<STR>"}` —
  the body's credential fields are null.

Response:

```json
{"access_token": "<TOKEN>", "refresh_token": "<TOKEN>",
 "token_type": null, "expires_in": null, "scope": null}
```

**The server advertises no lifetime, no type and no scope.** The access token is **88
characters, opaque, containing no dots — it is not a JWT**, so there is no `exp` claim to
inspect client-side. The refresh token is 152 characters and likewise opaque.

**Session cookies are sent by the app but are NOT required.** The app also carries
`ASP.NET_SessionId`, `PVUE` and `B100Serverpoolcookie` (the last is load-balancer affinity).
A call issued with **only** the bearer and `edupointkeyversion`, no cookies at all, returned
200 with populated data. So a client needs the token alone — no cookie jar, no affinity to
maintain. *(Verified 2026-08-09.)*

**`edupointkeyversion`** is a constant 44-character base64 (32-byte) header sent on every
`/api/v1/` call, identical across calls and children. Its name announces that it is expected
to rotate. Treat it as the most likely mechanism by which non-app clients get cut off — a key
version bump shipped in a routine app update would do it without any path or schema change.
Its behaviour when absent or stale was not tested.

**MFA** was not present in the observed exchange: Basic in, token out, no challenge, no
enrolment offer. That is not the same as unavailable.

---

## 4. Coverage — both lanes, including documents

### Gradebook

`POST …/Gradebook`, inner request
`{reportPeriod, concurrentSchOrgYearGU, childIntID, languageCode}`. ~68–80 KB per quarter.
**Assignments arrive inline** — there is no per-course or per-assignment second fetch:

```
data.traditionalGradebook
  ├ reportingPeriods[]   index, gradePeriod, startDate, endDate
  ├ reportingPeriod
  └ courses[]            period, title, courseName, courseID, room, staff, staffEMail,
                         staffGU, imageType, highlightPercentageCutOffForProgressBar,
                         usesRichContent, marks
       └ marks[]         markName, shortMarkName, calculatedScoreString,
                         calculatedScoreRaw, standardViews, gradeCalculationSummary,
                         assignments, assignmentsSinceLastAccess
```

**Quarter is a request parameter, not a response dimension** — one call per child per
reporting period. Valid values come from `reportingPeriods[].index` in the first response.

Note `assignmentsSinceLastAccess`: the server tracks per-parent read state.

### Documents

`POST …/GetStudentDocuments`, inner request `{childIntID, languageCode}`:

```
data.studentDocuments
  ├ showDateColumn / showDocNameColumn / showDocCatColumn
  ├ studentGU, studentSSY
  ├ changesPending, pendingChangeDate, pendingChangesMessage
  └ studentDocumentDatas[]   documentGU, documentFileName, documentDate,
                             documentType, studentGU, documentComment
```

`POST …/GetStudentDocumentContent`, inner request `{childIntID, documentGU}`:

```
data.studentAttachedDocumentData
  ├ deletemessage, documentCategoryLookups
  └ documentDatas[]   documentGU, studentGU, docDate, fileName, category, notes,
                      docType, base64Code, gbStudentID, gbTeacherID, gbGradeBookID
```

**The PDF is returned inline, base64-encoded, in the JSON response** (`base64Code`, decoded
leading bytes `%PDF-`). There is no separate URL, no CDN redirect, no signed link and no
second host — so the question "is the document URL separately authenticated" does not arise.
Authentication is the same bearer as everything else.

The null `gb*` fields suggest the same envelope also carries gradebook-attached files in
other cases; not observed.

---

## 5. Addressing multiple children

**`childIntID`, a plain JSON integer** — the same ordinal model the retired SOAP service used
(`ChildIntID`). It appears in the inner request of essentially every per-child method.
Switching child is a **parameter change, not a stateful step**; there is no "select child"
call.

`GetChildListData` is the enumeration call. Two other identifiers should not be confused with
`childIntID`: `studentGU` (36-char GUID, appears in responses) and `concurrentSchOrgYearGU`
(36-char GUID, a **required request parameter** for `Gradebook` that must be obtained from an
earlier response, not invented).

---

## 6. Endpoints observed

```
/Service/PXPCommunication.asmx                                (legacy, pre-auth config only)
/api/v1/mobile/PXPWebServices/AttemptLogin
/api/v1/mobile/PXPWebServices/GetChildListData
/api/v1/mobile/PXPWebServices/Gradebook
/api/v1/mobile/PXPWebServices/GetStudentDocuments
/api/v1/mobile/PXPWebServices/GetStudentDocumentContent
/api/v1/mobile/PXPWebServices/GetStudentPastAttendanceData
/api/v1/mobile/PXPWebServices/GetPXPContentMessage
/api/v1/mobile/PXPWebServices/GetUserDefinedModule
/api/v1/mobile/PXPWebServices/GetSynergyMailUnreadCount
/api/v1/mobile/PXPWebServices/GetOLRInitialDataResponse
/api/v1/mobile/PXPWebServices/GetParentTeacherConferenceResponse
/api/v1/mobile/PXPWebServices/UpdateDeviceToken
```

`UpdateDeviceToken` registers an iOS push token with the district server — the server knows
the device.

---

## 7. Hosts, telemetry, and pinning

**The app contacts exactly one host: the district's own Synergy server.** No Edupoint-central
service, no analytics, no crash reporting, no CDN, no third party of any kind.

This is worth stating carefully because the naive reading of a full-device capture is wrong.
The raw buffer contained Datadog, Sentry, Braze, Adjust, Firebase, Crashlytics and Sift
traffic — **all of it from other apps on the same phone**, identifiable by user-agent.
Filtering every flow by the `ParentVUE/1.9.16` user-agent across all capture windows yields
one host and nothing else.

**No certificate pinning.** The app completed its entire cold start, authentication, gradebook
load, document list and PDF download through an intercepting proxy on the first attempt, using
only the ordinary OS trust store. Nothing was bypassed or defeated.

Caveat: one client version, one platform, one district. Pinning can be conditional.

**No district discovery service was observed** — the app was already provisioned and never ran
district selection. That is a gap, not a negative finding.

---

## 8. What is still unknown

1. **Token lifetime.** `expires_in` is null and the token is opaque, so there is nothing to
   inspect. A measurement is running: a captured token is re-checked every four hours with a
   single minimal call. This will produce a growing lower bound and, eventually, the failure
   shape. **Not yet answered.**
2. **The refresh flow.** A refresh token is issued; it was never used during observation, so
   the refresh endpoint's path, parameters and response are unknown.
3. **What a populated `error` looks like.** Every observed call returned `error: null`. The
   failure shape of this API has never been seen — which matters, because this vendor
   delivered the entire `D5517-00` deprecation as an HTTP 200 with the error nested inside.
   Anything built here must distinguish "retrieved and understood nothing" from "nothing to
   report".
4. **`edupointkeyversion` enforcement** — whether the server rejects a request without it, or
   with a stale version.
5. **Whether SAML is enabled for any given district**, and whether MFA can be mandated.
6. **The district discovery/lookup service** behind the app's location/zip district selection.
7. **Rate limiting, concurrency limits or bot detection.** Nothing was pushed, so nothing was
   observed.
8. **Android, other app versions, other districts.** All observations are one client version
   on one device against one district.

---

## 9. Before you build on this

Read the **Terms of use** section of the [README](README.md). Nothing above changes it. The
operative language lives in each district's own `PXP2_Privacy.aspx`, it is
district-configurable, and in sampled copies it includes agreeing **not to "set their computer
to automatically login to the ParentVUE or StudentVUE site."** That is the closest thing to an
on-point rule that exists and it is not favourable to a scheduled, stored-credential process.
Read your own district's copy — it is the one that governs.

Two observations from the capture bear on it, pointing in opposite directions, and both belong
here rather than only the convenient one. The vendor's own app stores a credential and
re-authenticates unattended behind a local biometric, so automatic login is plainly not
prohibited *behaviour* — it is prohibited *user configuration*. Against that: `UpdateDeviceToken`
shows the server registering the specific device, portal terms note that all account activity
is recorded, and the retired SOAP service's `skipLoginLog` parameter **has no analogue anywhere
in this new surface**. Whatever runs will be visible, and visible as something that is not the
app.
