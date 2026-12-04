# HSS access for IMS AS and DCSF: Sh / Sc (Diameter, XML) and N71 / N72 (HTTP, JSON): Design Spec

Date: 2026-12-04
Status: Draft for review
Companion doc: `docs/sh-n71-n72-register-and-dc-call-flow.md` (full message-by-message call flows)

## 1. Goal

The IMS AS and the DCSF in `go-mf` get basic read/write access to their service data stored in the HSS,
over either protocol:

| Client | Diameter (XML body) | HTTP/2 SBI (JSON body) | Service-Indication (default) |
|---|---|---|---|
| IMS AS | **Sh** | **N71** (`Nhss_ImsSDM`) | `DC-PROFILE` |
| DCSF | **Sc** | **N72** (`Nhss_ImsSDM`) | `DCSF-DATA` |

"Basic" means **repository data only**: read, create/update, and optionally subscribe/notify. Each client
chooses its transport (`HSS_TRANSPORT=diameter|http`) and its payload format (`HSS_DATA_FORMAT=xml|json`) by environment variable (§7.1).

## 2. Spec references (versions checked)

| Spec | Version | Used for |
|---|---|---|
| TS 23.228 | k10 | Annex AA.2.2.3: Sh ↔ Nhss_ImsSDM mapping. Annex AC.2.3/AC.3: N71/Sh for the IMS AS, N72/Sc for the DCSF, repository data |
| TS 29.328 | k00 | Sh procedures, sequence-number rules (§6.1.2), `ShDataType_Rel20.xsd` |
| TS 29.329 | j10 | Sh Diameter: commands, AVPs, result codes |
| TS 29.562 | k10 | `TS29562_Nhss_imsSDM.yaml`: repository-data resources, errors (§6.x application errors) |
| RFC 6733 | n/a | Diameter base (CER/CEA, DWR/DWA, header/AVP format) |
| TS 29.175 / 29.176 | k10 | Not used by this feature. They cover DC1 (Nimsas) and DC2 (Nmf); listed only to make the boundary clear |

**Sc note:** 23.228 names Sc (DCSF–HSS, Diameter), but no stage-3 spec defines it. 29.328 and 29.329 do
not mention the DCSF. **This design implements Sc as the Sh Diameter application (16777217), used
unchanged by the DCSF.** If 3GPP later defines Sc, only the application ID and command set need to change.

## 3. Scope

### In scope
- A Diameter peer connection to the HSS: CER/CEA, DWR/DWA, DPR/DPA.
- Sh/Sc: **UDR/UDA, PUR/PUA**. Optional: SNR/SNA and PNR/PNA.
- N71/N72: **GET and PUT** `repository-data/{serviceIndication}`. Optional: DELETE, `POST /subscriptions`,
  and a notification callback.
- XML codec for `Sh-Data/RepositoryData` and JSON codec for `RepositoryData`.
- One shared Go interface so the IMS AS and DCSF code does not depend on the protocol.
- A `fake-hss` binary that serves Diameter and HTTP from one shared store, for tests and the demo.
- Wiring: the IMS AS reads `DC-PROFILE` at third-party REGISTER and at INVITE; the DCSF reads `DCSF-DATA`
  at SESSION_ESTABLISHMENT_REQUEST.

### Out of scope
- Sh data references other than RepositoryData (0): IMSPublicIdentity, IMSUserState, S-CSCFName, iFC,
  location, DSAI, and so on.
- `Nhss_ImsUECM_*` (registering the AS instance), Sh-ee / `Nimsas_ImsEE`, and the Cx/N70 interfaces.
- Update-Eff (several repository data instances in one PUR), Wildcarded PSI.
- Diameter over SCTP, Diameter routing agents, TLS/IPsec on Diameter.
- NRF discovery of the HSS (the address comes from config).
- OAuth2 on N71/N72.

## 4. Data model

### 4.1 Canonical record (protocol independent)

```go
// internal/hss/model.go
type RepoData struct {
    ServiceIndication string
    SequenceNumber    uint16 // 0..65535. 0 = "newly created" on write
    ServiceData       []byte // raw payload; nil = no data stored
}
```

### 4.2 Payload inside ServiceData (shared by all four interfaces)

There are **two independent choices**, and both are set by environment variable (§7):

| Choice | Env var | Values | What it changes |
|---|---|---|---|
| Transport | `HSS_TRANSPORT` | `diameter` / `http` / `none` | Envelope: Diameter means Sh-Data **XML** in the User-Data AVP (Sh for the IMS AS, Sc for the DCSF). HTTP means `RepositoryData` **JSON** (N71 for the IMS AS, N72 for the DCSF). The 3GPP specs fix this envelope; it cannot be changed. |
| Data format | `HSS_DATA_FORMAT` | `xml` / `json` | The payload *inside* ServiceData / serviceData (our own content, which 3GPP leaves to the operator) |

That gives four combinations per NF:

| `HSS_TRANSPORT` | `HSS_DATA_FORMAT` | On the wire |
|---|---|---|
| `diameter` | `xml` | `<ServiceData><DcProfile>…</DcProfile></ServiceData>` |
| `diameter` | `json` | `<ServiceData><Json>{"dcEnabled":true,…}</Json></ServiceData>`: the JSON text is XML-escaped inside one `<Json>` element, because the XSD requires one element (`xs:any`) |
| `http` | `xml` | `"serviceData": base64("<DcProfile>…</DcProfile>")` |
| `http` | `json` | `"serviceData": base64("{\"dcEnabled\":true,…}")` |

Rules:
- **Writing** uses `HSS_DATA_FORMAT`.
- **Reading auto-detects** the format, so a reader never fails because the data was written in the
  other format:
  - first non-space byte is `{` → JSON;
  - `<Json>` wrapper → unwrap, then JSON;
  - anything else starting with `<` → XML.
- The canonical value stored in the HSS is the payload bytes: the XML element, or the JSON text. On HTTP
  they are base64-encoded. On Diameter an XML element is embedded as is, and JSON is wrapped in `<Json>`.
  So data written over Sh can be read over N71, and data written over Sc can be read over N72.
- Recommended default: `HSS_DATA_FORMAT=xml`. It needs no wrapper on Diameter and matches how most HSSs
  store Sh repository data.

IMS AS payload (`DC-PROFILE`), XML form:
```xml
<DcProfile>
  <DcEnabled>true</DcEnabled>          <!-- required: may this user use IMS DC -->
  <StandaloneDc>false</StandaloneDc>   <!-- optional, default false -->
</DcProfile>
```

DCSF payload (`DCSF-DATA`). 3GPP leaves this content to the operator; the fields below are this project's
choice:
```xml
<DcsfData>
  <AllowedApp>whiteboard</AllowedApp>  <!-- 0..n; none = all apps allowed -->
  <AllowedApp>caro</AllowedApp>
  <AppListUrl>https://dcsf.example.com/apps/1002</AppListUrl>  <!-- optional; bootstrap replaceHttpUrl -->
  <LastApp>whiteboard</LastApp>        <!-- optional; written by the DCSF -->
</DcsfData>
```

The same payloads in JSON form:
```json
{ "dcEnabled": true, "standaloneDc": false }
```
```json
{ "allowedApps": ["whiteboard", "caro"], "appListUrl": "https://dcsf.example.com/apps/1002", "lastApp": "whiteboard" }
```

Go types `DcProfile` and `DcsfData` carry both `xml:` and `json:` tags with the names above (XML
PascalCase, JSON camelCase). For example:
```go
type DcsfData struct {
    XMLName     xml.Name `xml:"DcsfData" json:"-"`
    AllowedApps []string `xml:"AllowedApp" json:"allowedApps,omitempty"`
    AppListUrl  string   `xml:"AppListUrl,omitempty" json:"appListUrl,omitempty"`
    LastApp     string   `xml:"LastApp,omitempty" json:"lastApp,omitempty"`
}
// payload.go
func EncodePayload(v any, format string) ([]byte, error) // "xml" | "json"
func DecodePayload(b []byte, v any) error                // auto-detects xml / <Json> / json
```
Unknown fields are ignored on read. In phase 1, read-modify-write of `LastApp` re-marshals only the known
fields; that is acceptable because only this project writes these service indications.

### 4.3 Sh-Data XML (Sh and Sc transport encoding)

This follows `ShDataType_Rel20.xsd`: no namespace, element order is fixed.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Sh-Data>
  <RepositoryData>
    <ServiceIndication>DCSF-DATA</ServiceIndication>
    <SequenceNumber>2</SequenceNumber>
    <ServiceData><DcsfData>...</DcsfData></ServiceData>
  </RepositoryData>
</Sh-Data>
```
Rules:
- **No data stored:** the UDA carries `<Sh-Data/>` with no `RepositoryData`, or a `RepositoryData` with no
  `ServiceData` (29.328 §6.1.1). Both map to `RepoData{ServiceData: nil}` and `ErrNotFound`.
- **Delete through Sh:** send a PUR whose `RepositoryData` has no `ServiceData` (29.328 §6.1.2).

### 4.4 JSON (N71 and N72 transport encoding)

`RepositoryData` from `TS29562_Nhss_imsSDM.yaml`:
```json
{ "sequenceNumber": 2, "serviceData": "PERjc2ZEYXRhPi4uLjwvRGNzZkRhdGE+" }
```
Both fields are required. Errors use `ProblemDetails` (`application/problem+json`) with a `cause`.

### 4.5 Sequence-number rules (identical for both protocols, 29.328 §6.1.2)

| Operation | SequenceNumber sent |
|---|---|
| Create (nothing stored yet) | `0` |
| Modify or delete | stored value `n` + 1, wrapping **65535 → 1** (0 is reserved for create) |
| Mismatch | HSS rejects: Diameter `5105` / HTTP `409 OUT_OF_SYNC` |

## 5. Protocol details

### 5.1 Diameter base (shared by Sh and Sc)

- Transport: **TCP**, port 3868, one long-lived connection per configured HSS peer.
- Header (RFC 6733 §3): version 1, 24-bit length, flags `R` (request) and `P` (proxiable), 24-bit command
  code, application ID, hop-by-hop ID, end-to-end ID.
- AVP: code, flags `V` (vendor) and `M` (mandatory), 24-bit length, vendor ID when `V` is set, data padded
  to 4 bytes.

| Command | Code | App-Id | Purpose |
|---|---|---|---|
| CER/CEA | 257 | 0 | Capability exchange, sent at connect. CER carries Origin-Host, Origin-Realm, Host-IP-Address, Vendor-Id=10415, Product-Name, Supported-Vendor-Id=10415, Vendor-Specific-Application-Id{Vendor-Id 10415, Auth-Application-Id 16777217} |
| DWR/DWA | 280 | 0 | Watchdog every `watchdog_sec` (default 30). Three unanswered DWRs → reconnect |
| DPR/DPA | 282 | 0 | Clean shutdown |

Base AVPs used:

| AVP | Code | Type |
|---|---|---|
| Session-Id | 263 | UTF8String |
| Origin-Host / Origin-Realm | 264 / 296 | DiamIdent |
| Destination-Host / Destination-Realm | 293 / 283 | DiamIdent |
| Host-IP-Address | 257 | Address |
| Vendor-Id / Supported-Vendor-Id | 266 / 265 | Unsigned32 |
| Product-Name | 269 | UTF8String |
| Auth-Application-Id | 258 | Unsigned32 |
| Vendor-Specific-Application-Id | 260 | Grouped |
| Auth-Session-State | 277 | Enumerated (1 = NO_STATE_MAINTAINED) |
| Result-Code | 268 | Unsigned32 |
| Experimental-Result | 297 | Grouped {Vendor-Id 266, Experimental-Result-Code 298} |

### 5.2 Sh / Sc commands (App-Id 16777217, 3GPP Vendor-Id 10415)

| Command | Code | Required | Basic? |
|---|---|---|---|
| **UDR / UDA** | 306 | yes | yes |
| **PUR / PUA** | 307 | yes | yes |
| SNR / SNA | 308 | optional | phase 2 |
| PNR / PNA | 309 | optional (HSS → client) | phase 2 |

Sh AVPs (Vendor-Id 10415, flags `V`+`M` unless noted):

| AVP | Code | Type | Value in this design |
|---|---|---|---|
| User-Identity | 700 | Grouped | { Public-Identity } |
| Public-Identity | 601 | UTF8String | `sip:1002@ims...` or `tel:+84...` |
| User-Data | 702 | OctetString | Sh-Data XML (§4.3) |
| Data-Reference | 703 | Enumerated | `0` = RepositoryData |
| Service-Indication | 704 | OctetString | `DC-PROFILE` / `DCSF-DATA` |
| Subs-Req-Type | 705 | Enumerated | 0 = Subscribe, 1 = Unsubscribe (SNR) |
| Server-Name | 602 | UTF8String | `sip:<own host>` (SNR) |

UDR (29.329 §6.1.1):
```
< UDR > ::= < Diameter Header: 306, REQ, PXY, 16777217 >
  < Session-Id > { Vendor-Specific-Application-Id } { Auth-Session-State = 1 }
  { Origin-Host } { Origin-Realm } [ Destination-Host ] { Destination-Realm }
  { User-Identity } { Service-Indication } { Data-Reference = 0 }
```
UDA: `Result-Code` or `Experimental-Result`, plus `User-Data` on success.

PUR (29.329 §6.1.3):
```
< PUR > ::= < Diameter Header: 307, REQ, PXY, 16777217 >
  < Session-Id > { Vendor-Specific-Application-Id } { Auth-Session-State = 1 }
  { Origin-Host } { Origin-Realm } [ Destination-Host ] { Destination-Realm }
  { User-Identity } { Data-Reference = 0 } { User-Data }
```
PUA: `Result-Code` or `Experimental-Result`.

SNR (phase 2): UDR AVPs plus `Subs-Req-Type`, `Server-Name`, and optionally `Send-Data-Indication` (710).
PNR from the HSS: `User-Identity` and `User-Data`. The client answers PNA with `Result-Code 2001`.

Each request gets a new Session-Id: `<origin-host>;<boot-time>;<counter>`. Requests time out after
`request_timeout_ms` (default 2000). Answers are matched to requests by hop-by-hop ID.

### 5.3 N71 / N72 HTTP (`Nhss_ImsSDM`, API `nhss-ims-sdm/v1`)

`{apiRoot}` comes from config, for example `http://hss.example.com:8090`. Use HTTP/2: h2c for
`http://`, TLS for `https://`. This matches the existing `newH2CClient` in `internal/dcsf`.

`{imsUeId}`: `impu-` + the public identity, for example `impu-sip:1002@ims.example.com` or
`impu-tel:+84901002`. Path-escape it once.

| Op | Request | Success | Basic? |
|---|---|---|---|
| Get | `GET {apiRoot}/nhss-ims-sdm/v1/{imsUeId}/repository-data/{serviceIndication}` | `200` + `RepositoryData` | yes |
| Create | `PUT .../repository-data/{si}` with body `sequenceNumber: 0` | `201` (+ `Location`) | yes |
| Update | `PUT .../repository-data/{si}` with body `sequenceNumber: n+1` | `200` or `204` | yes |
| Delete | `DELETE .../repository-data/{si}` | `204` | optional |
| Subscribe | `POST .../{imsUeId}/subscriptions` with `{nfInstanceId, callbackReference, monitoredResourceUris:[<repo-data URI>]}` | `201` + `Location` | phase 2 |
| Unsubscribe | `DELETE .../{imsUeId}/subscriptions/{subscriptionId}` | `204` | phase 2 |
| Notify (HSS → client) | `POST {callbackReference}` | client answers `204` | phase 2 |

Headers: `Content-Type: application/json`, `Accept: application/json, application/problem+json`.

### 5.4 Error mapping (one Go error set for all four interfaces)

| Go error | Diameter | HTTP (29.562 cause) | Client behaviour |
|---|---|---|---|
| `nil` | Result-Code 2001 | 200 / 201 / 204 | n/a |
| `ErrNotFound` | 2001 with no `ServiceData` in User-Data | 404 `DATA_NOT_FOUND` | Treat as "no data", then apply default policy (§7) |
| `ErrUserUnknown` | Exp 5001 `DIAMETER_ERROR_USER_UNKNOWN` | 404 `USER_NOT_FOUND` | Default policy, log a warning |
| `ErrOutOfSync` | Exp **5105** `TRANSPARENT_DATA_OUT_OF_SYNC` | **409** `OUT_OF_SYNC` | Re-read and retry (§5.5) |
| `ErrForbidden` | Exp 5101 `OPERATION_NOT_ALLOWED` / 5102 / 5103 | 403 `OPERATION_NOT_ALLOWED` | Do not retry |
| `ErrTooMuchData` | Exp 5008 | 413 `TOO_MUCH_DATA` | Do not retry |
| `ErrUnavailable` | 3002, 3004, 4100, 4101, timeout, no peer | 429, 500, 502, 503, timeout, connection refused | One retry after 200 ms, then fail (§7) |

### 5.5 Read-modify-write helper

```go
// Update reads the record, applies fn, and writes it back.
// If the HSS reports out-of-sync, it re-reads and retries, up to 3 attempts in total.
func Update(ctx context.Context, c RepoClient, impu, si string, fn func(cur []byte) ([]byte, error)) error
```
- Not found → write with `seq = 0`.
- Found with `seq = n` → write with `next(n)`, where `next(65535) = 1`.

## 6. Code layout (go-mf)

```
internal/hss/
  model.go          RepoData, DcProfile, DcsfData, errors, nextSeq()
  client.go         type RepoClient interface + New(cfg) returning the Sh/Sc or SBI implementation
  shxml.go          Sh-Data XML encode/decode (§4.3)
  sbi.go            N71/N72 HTTP client (§5.3), JSON + ProblemDetails mapping
  diameter/
    msg.go          Message/AVP encode/decode, grouped AVPs, padding
    dict.go         AVP and command codes used here (§5.1, §5.2)
    peer.go         TCP connect, CER/CEA, DWR/DWA, reconnect with backoff, hop-by-hop request map
  sh.go             UDR/UDA and PUR/PUA (also SNR and PNR in phase 2) on top of diameter.Peer
  update.go         Update() read-modify-write helper (§5.5)
  cache.go          small TTL cache keyed by (impu, si), used by the IMS AS
cmd/fake-hss/
  main.go           test HSS: Diameter on :3868 + HTTP on :8090, both backed by one in-memory map;
                    applies the §4.5 sequence rules; seed data from JSON file
```

Interface:
```go
type RepoClient interface {
    Get(ctx context.Context, impu, serviceIndication string) (*RepoData, error)
    Put(ctx context.Context, impu string, rd RepoData) error // create (seq 0) or update (seq n+1)
    Delete(ctx context.Context, impu string, serviceIndication string, seq uint16) error // optional
    Close() error
}
```

Diameter library choice: **hand-written minimal codec.** It needs about 20 AVPs and 6 commands, and keeps
`go.mod` free of a new dependency. If the scope later grows to Cx or other Sh data references, switch to
`github.com/fiorix/go-diameter/v4`.

## 7. Configuration

### 7.1 Environment variables (main switch)

The repo already uses env overrides (`MF_EXTERNAL_IP`, `RINGING_TIMEOUT_SEC`, `REDIS_HOST`, and others).
The IMS AS and the DCSF each run in their own container, so both use **the same variable names** and each
service sets its own values in `docker-compose.yml` / k8s.

**Precedence:** env var > `sys_config.json` > default.

| Env var | Values | Default | Meaning |
|---|---|---|---|
| `HSS_TRANSPORT` | `diameter` \| `http` \| `none` | `none` | IMS AS: `diameter` = Sh, `http` = N71. DCSF: `diameter` = Sc, `http` = N72. `none` = no HSS access (today's behaviour) |
| `HSS_DATA_FORMAT` | `xml` \| `json` | `xml` | Payload format written inside ServiceData / serviceData (§4.2) |
| `HSS_SERVICE_INDICATION` | string | IMS AS `DC-PROFILE`, DCSF `DCSF-DATA` | Repository data key |
| `HSS_FAIL_OPEN` | `true` \| `false` | `true` | If the HSS is unreachable: `true` allows DC with the default policy |
| `HSS_TIMEOUT_MS` | int | `2000` | Per-request timeout (Diameter answer or HTTP response) |
| `HSS_DIAMETER_HOST` | host/IP | n/a | HSS Diameter peer address (required when `diameter`) |
| `HSS_DIAMETER_PORT` | int | `3868` | |
| `HSS_DIAMETER_ORIGIN_HOST` | DiameterIdentity | `<service>.<domains.ims>` | Our Origin-Host, e.g. `ims-as.ims.mnc001.mcc452.3gppnetwork.org` |
| `HSS_DIAMETER_ORIGIN_REALM` | realm | `domains.ims` | |
| `HSS_DIAMETER_DEST_REALM` | realm | `domains.ims` | |
| `HSS_DIAMETER_DEST_HOST` | DiameterIdentity | unset | Optional Destination-Host |
| `HSS_DIAMETER_WATCHDOG_SEC` | int | `30` | DWR interval |
| `HSS_HTTP_API_ROOT` | URL | n/a | HSS `{apiRoot}` (required when `http`), e.g. `http://fake-hss:8090`. `http://` means h2c, `https://` means TLS |
| `HSS_PROFILE_CACHE_SEC` | int | `600` | IMS AS only: `DC-PROFILE` cache TTL |

Startup validation: an unknown `HSS_TRANSPORT` or `HSS_DATA_FORMAT` value, or a missing
`HSS_DIAMETER_HOST` / `HSS_HTTP_API_ROOT` for the chosen transport, makes the NF exit with a clear error.
At startup the NF logs one line, for example `HSS: transport=diameter(Sh) format=xml peer=fake-hss:3868`.

docker-compose example:
```yaml
  ims-as:
    environment:
      - HSS_TRANSPORT=diameter        # Sh
      - HSS_DATA_FORMAT=xml
      - HSS_DIAMETER_HOST=fake-hss
  dcsf:
    environment:
      - HSS_TRANSPORT=http            # N72
      - HSS_DATA_FORMAT=json
      - HSS_HTTP_API_ROOT=http://fake-hss:8090
  fake-hss:
    environment:
      - HSS_SEED_FILE=/app/config/hss_seed.json
```

### 7.2 sys_config.json (optional, same settings)

The same settings can also go in `config/sys_config.json` and `internal/config.Config`. Env vars override
them:

```json
"hss": {
  "diameter": {
    "host": "192.168.26.219", "port": 3868,
    "destination_realm": "ims.mnc001.mcc452.3gppnetwork.org",
    "destination_host": "hss.ims.mnc001.mcc452.3gppnetwork.org",
    "watchdog_sec": 30, "request_timeout_ms": 2000
  },
  "sbi": { "api_root": "http://192.168.26.219:8090", "request_timeout_ms": 2000 }
},
"services": {
  "ims_as": { "...": "...",
    "hss_transport": "diameter",          // "diameter" (Sh) | "http" (N71) | "none"
    "hss_data_format": "xml",             // "xml" | "json"
    "origin_host": "ims-as.ims.mnc001.mcc452.3gppnetwork.org",
    "service_indication": "DC-PROFILE",
    "profile_cache_sec": 600,
    "hss_fail_open": true
  },
  "dcsf": { "...": "...",
    "hss_transport": "http",              // "diameter" (Sc) | "http" (N72) | "none"
    "hss_data_format": "json",            // "xml" | "json"
    "origin_host": "dcsf.ims.mnc001.mcc452.3gppnetwork.org",
    "service_indication": "DCSF-DATA",
    "hss_fail_open": true
  }
}
```

(The comments above are explanatory only. The real file is plain JSON.)

- `HSS_TRANSPORT=none` / `hss_transport: "none"` (the default) keeps today's behaviour. No HSS is needed,
  so existing demos and tests are unaffected.
- `origin_realm` is taken from `domains.ims`.
- `hss_fail_open`: when the HSS is unavailable (`ErrUnavailable`), `true` treats the user as DC-allowed
  with the default DCSF policy, and `false` treats the user as not allowed.

## 8. Behaviour in the IMS AS and DCSF

### 8.1 IMS AS (Sh / N71)

1. **Third-party REGISTER (expires > 0):** `Get(impu, DC-PROFILE)` → cache it for `profile_cache_sec`.
   Do not block the 200 OK to the S-CSCF: fetch asynchronously after replying. On REGISTER with
   expires = 0, drop the cache entry.
2. **Initial INVITE or re-INVITE carrying DC m-lines** (served user = the caller for originating, the
   callee for terminating):
   - Cache hit → use it. Cache miss → `Get` synchronously, with the request timeout.
   - `DcEnabled=true` → continue with the existing DCSF Notify flow.
   - `DcEnabled=false` or `ErrNotFound` → strip the DC m-lines, skip the DCSF, and continue as a
     voice/video call (23.228 AC.4).
   - `ErrUnavailable` → follow `hss_fail_open`.
3. Phase 2: SNR / N71 subscribe at REGISTER, so that PNR / notify refreshes the cache.

### 8.2 DCSF (Sc / N72)

1. **On `SESSION_ESTABLISHMENT_REQUEST`** in `HandleSessionEventSubscription`: `Get(servedImpu, DCSF-DATA)`,
   where the served user is `callingIdentity` for `ORIGINATING_IMS_SESSION` and `calledIdentity` for
   `TERMINATING_IMS_SESSION`. Keep the result on the DCSF's per-session state.
   - Found → `AppListUrl` (if set) becomes the bootstrap `replaceHttpUrl`; `AllowedApp` filters the
     app list.
   - `ErrNotFound`, `"none"`, or fail-open → current default behaviour (current URL, all apps).
2. **On `MEDIA_CHANGE_REQUEST`** for an application DC: if `appBindingInfo.applicationId` is not in
   `AllowedApp` (when the list is non-empty), send `REJECT_MEDIA` for that media through the existing
   MediaInstruction path. Otherwise keep the current behaviour.
3. **`HandleMenu` / app list:** filter by the session's `AllowedApp`.
4. **Optional write:** after the user picks an app, `Update(servedImpu, DCSF-DATA, set LastApp)`. Run it
   asynchronously and never block the call; errors are only logged.

## 9. fake-hss (test and demo HSS)

- Diameter server: answers CER, DWR and DPR. Implements UDR and PUR for Data-Reference 0 only; any other
  Data-Reference → Exp 5100 (`USER_DATA_NOT_RECOGNIZED`).
- HTTP server: implements `GET`, `PUT` and `DELETE` on `/nhss-ims-sdm/v1/{imsUeId}/repository-data/{si}`
  (phase 2: `subscriptions` and notify), with ProblemDetails errors.
- **One store** keyed by (public identity, service indication). It holds the payload bytes as written,
  whether XML element or JSON text. The Diameter view embeds XML as is and wraps JSON in `<Json>`; the HTTP
  view base64-encodes the bytes. Data written via Sh can therefore be read via N71, and the reverse, in
  either data format (§4.2).
- Env: `HSS_SEED_FILE`, `HSS_DIAMETER_PORT` (3868), `HSS_HTTP_PORT` (8090), `HSS_DIAMETER_ORIGIN_HOST`.
- Applies the §4.5 sequence rules exactly.
- Seed file: `config/hss_seed.json`, for example
  `{"sip:1002@...": {"DC-PROFILE": "<DcProfile>…</DcProfile>"}}`.
- `docker-compose.yml` gets a `fake-hss` service. NFs only use it when `HSS_TRANSPORT` is not `none`.

## 10. Testing

| Level | Test |
|---|---|
| Unit: Diameter codec | Encode UDR/PUR and compare to golden bytes; decode UDA/PUA with Result-Code and with Experimental-Result; grouped AVPs; padding; vendor flag |
| Unit: XML | Sh-Data round trip; `<Sh-Data/>` → not found; `RepositoryData` without `ServiceData` → not found; output validates against `ShDataType_Rel20.xsd` (test uses `xmllint` if available, otherwise skip) |
| Unit: JSON | `RepositoryData` round trip; base64; ProblemDetails `cause` → Go error mapping (§5.4) |
| Unit: sequence | `nextSeq(0..65535)`, wrap 65535 → 1; `Update` retries on `ErrOutOfSync` and stops after 3 attempts |
| Unit: payload | `EncodePayload`/`DecodePayload` for `xml` and `json`; auto-detect of XML, `<Json>`-wrapped and bare JSON; JSON containing `<`, `&` and `"` survives the `<Json>` wrapper |
| Unit: config | Env overrides `sys_config.json`; invalid `HSS_TRANSPORT`/`HSS_DATA_FORMAT` or missing host/apiRoot → startup error |
| Integration (fake-hss) | Matrix of {IMS AS, DCSF} × `HSS_TRANSPORT` {diameter, http} × `HSS_DATA_FORMAT` {xml, json} (8 runs): get-missing → create(0) → get → update(1) → stale update(1) gets out-of-sync |
| Integration: cross-protocol / cross-format | Write via Sh with xml, read via N71 (and Sc ↔ N72); write with json, read with the other transport; reader auto-detects and decodes the same values and sequence number |
| Peer | Watchdog: fake-hss stops answering DWR → client reconnects; requests during the outage return `ErrUnavailable` |
| Behaviour | IMS AS: `DcEnabled=false` strips DC m-lines; DCSF: app not in `AllowedApp` → `REJECT_MEDIA`; `HSS_TRANSPORT=none` → existing tests unchanged |

## 11. Phasing

1. **Phase 1 (basic):** `internal/hss` (model, XML, JSON, SBI client, Diameter peer plus UDR/PUR), fake-hss,
   config, IMS AS and DCSF read paths, tests.
2. **Phase 2:** SNR/PNR and N71/N72 subscribe/notify with cache refresh; the DCSF `LastApp` write; DELETE.

## 12. Open questions

1. Is a real HSS available to test against? If so, which one, and does it support N71/N72 or only Sh?
   That decides the `HSS_TRANSPORT` to use.
2. Should the HSS be unreachable → **fail open** (DC allowed)? This spec defaults to `true` so the demo
   keeps working.
3. ~~Payload format~~: resolved. It is selectable with `HSS_DATA_FORMAT=xml|json`, and reads auto-detect
   (§4.2, §7.1). If a real HSS rejects the `<Json>` wrapper on Sh, use `xml` with that HSS.
