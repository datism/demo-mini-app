# IMS DC: Registration and DC Call Flow with Sh / N71 / Sc / N72 examples

Sources: 3GPP TS 23.228 (k10) Annex AA/AC, TS 24.186 (k10) clause 9, TS 29.328 (k00) / 29.329,
TS 29.562 (k10) Nhss_imsSDM, TS 29.175 (k10) Nimsas, TS 29.176 (k10) Nmf_MRM, TS 29.571 (k10).

Example values:

| Item | Value |
|---|---|
| Caller (UE-A) | `sip:1002@ims.example.com` |
| Callee (UE-B) | `sip:1003@ims.example.com` |
| IMS AS | `ims-as.example.com` (Diameter Origin-Host), HTTP `https://ims-as.example.com` |
| DCSF | `dcsf.example.com` |
| HSS | `hss.example.com` |
| MF | `mf.example.com` |
| IMS AS service indication | `DC-PROFILE` |
| DCSF service indication | `DCSF-DATA` |

Interfaces you implement (basic = repository data read/write):

| Client | Diameter | HTTP |
|---|---|---|
| IMS AS ↔ HSS | Sh (UDR/UDA, PUR/PUA) | N71 `nhss-ims-sdm` GET/PUT |
| DCSF ↔ HSS | Sc (= Sh messages; no own stage-3 exists) | N72 `nhss-ims-sdm` GET/PUT |

Lines marked **[context]** are Cx/Rx/HSS-auth messages that the CSCFs do. They are shown so the flow is
complete, but they are not part of Sh/N71/N72.

---

## 1. Registration flow

```
UE-A        P-CSCF       I-CSCF       S-CSCF        HSS         IMS AS        DCSF
 |-1 REGISTER->|            |            |            |            |             |
 |             |-2 REGISTER>|            |            |            |             |
 |             |            |-3 UAR / ImsUECM_Authorize ->|        |             |   [context]
 |             |            |<-4 UAA ---------------------|        |             |   [context]
 |             |            |-5 REGISTER>|            |            |             |
 |             |            |            |-6 MAR / ImsUEAuthenticate ->|         |   [context]
 |             |            |            |<-7 MAA ----|            |             |   [context]
 |<-8 401 (challenge) ------------------|             |            |             |
 |-9 REGISTER (Authorization) -> P -> I (UAR/UAA again) -> S       |             |
 |             |            |            |-10 SAR / ImsUECM_Registration + ImsSDM_Get ->| [context]
 |             |            |            |<-11 SAA (user profile, iFC) |         |   [context]
 |<-12 200 OK (Feature-Caps: g.3gpp.datachannel) ---|   |            |             |
 |             |            |            |-13 3rd-party REGISTER ->|------------>|
 |             |            |            |<-14 200 OK --------------------------|
 |             |            |            |            |<-15 Sh UDR / N71 GET ---|   <== Sh/N71 example
 |             |            |            |            |-16 UDA / 200 ---------->|
 |             |            |            |            |<-17 (opt) Sh SNR / N71 subscribe
 |             |            |            |            |-18 (opt) SNA / 201 ---->|
```

The DCSF does nothing at registration because it is not in the SIP path. It reads N72 at call time
(section 2).

### 1. UE-A → P-CSCF: REGISTER

```
REGISTER sip:ims.example.com SIP/2.0
Via: SIP/2.0/UDP [2001:db8::a]:5060;branch=z9hG4bK-r1
Max-Forwards: 70
From: <sip:1002@ims.example.com>;tag=r1
To: <sip:1002@ims.example.com>
Call-ID: reg-1002-1
CSeq: 1 REGISTER
Contact: <sip:1002@[2001:db8::a]:5060>;expires=600;+g.3gpp.icsi-ref="urn%3Aurn-7%3A3gpp-service.ims.icsi.mmtel";+sip.app-subtype="webrtc-datachannel"
Authorization: Digest username="1002@ims.example.com",realm="ims.example.com",uri="sip:ims.example.com",nonce="",response=""
Supported: path
Content-Length: 0
```

`+sip.app-subtype="webrtc-datachannel"` tells the network that this UE supports DC (TS 24.186 §9.2.1.1).

### 2–11. [context] P-CSCF / I-CSCF / S-CSCF with the HSS

| # | Diameter (Cx) | SBI (N70) | Key content |
|---|---|---|---|
| 3/4 | UAR/UAA (300) | `Nhss_ImsUECM_Authorize` | Public/Private Identity, Visited-Network → S-CSCF name |
| 6/7 | MAR/MAA (303) | `Nhss_ImsUEAuthenticate_Get` | auth vectors |
| 10/11 | SAR/SAA (301) | `Nhss_ImsUECM_Registration` + `Nhss_ImsSDM_Get` (profile-data) | Server-Assignment-Type=REGISTRATION → User-Data (IMS subscription with iFCs). One iFC has SPT `Method=REGISTER`, which points to the IMS AS. |

### 12. S-CSCF → UE-A: 200 OK

```
SIP/2.0 200 OK
...
Contact: <sip:1002@[2001:db8::a]:5060>;expires=600;+sip.app-subtype="webrtc-datachannel"
Feature-Caps: *;+g.3gpp.datachannel
P-Associated-URI: <sip:1002@ims.example.com>, <tel:+84901002>
Service-Route: <sip:orig@scscf.ims.example.com;lr>
Content-Length: 0
```

`Feature-Caps: g.3gpp.datachannel` tells the UE that the network supports DC (TS 24.186 §9.2.1.1). Without
it, the UE must not offer DC.

### 13. S-CSCF → IMS AS: third-party REGISTER

```
REGISTER sip:ims-as.example.com SIP/2.0
Via: SIP/2.0/UDP scscf.ims.example.com;branch=z9hG4bK-3p1
From: <sip:scscf.ims.example.com>;tag=3p1
To: <sip:1002@ims.example.com>
Call-ID: 3preg-1002-1
CSeq: 1 REGISTER
Contact: <sip:scscf.ims.example.com>;expires=600
Content-Type: message/sip
Content-Length: ...

REGISTER sip:ims.example.com SIP/2.0
...
Contact: <sip:1002@[2001:db8::a]:5060>;expires=600;+sip.app-subtype="webrtc-datachannel"
...
```

The IMS AS stores two facts: user 1002 is registered, and the UE is DC capable (TS 24.186 §9.2.1.2). The
original REGISTER appears in the body only if the iFC sets `IncludeRegisterRequest`.

### 14. IMS AS → S-CSCF: 200 OK

### 15/16. IMS AS reads its DC service data from the HSS. **This is the Sh / N71 example.**

The IMS AS needs to know whether user 1002 is subscribed to DC (23.228 AC.3). It reads this once here,
caches it, and uses it later for INVITEs. Choose one of the two protocols.

**Option A: Sh (Diameter, XML)**

UDR (306, R-bit):
```
Session-Id                     = ims-as.example.com;1733300000;1
Vendor-Specific-Application-Id { Vendor-Id = 10415, Auth-Application-Id = 16777217 }
Auth-Session-State             = NO_STATE_MAINTAINED (1)
Origin-Host                    = ims-as.example.com
Origin-Realm                   = example.com
Destination-Realm              = example.com
User-Identity                  { Public-Identity = "sip:1002@ims.example.com" }
Data-Reference                 = RepositoryData (0)
Service-Indication             = "DC-PROFILE"
```

UDA (306):
```
Session-Id   = ims-as.example.com;1733300000;1
Result-Code  = DIAMETER_SUCCESS (2001)
Origin-Host  = hss.example.com
Origin-Realm = example.com
User-Data    =
<?xml version="1.0" encoding="UTF-8"?>
<Sh-Data>
  <RepositoryData>
    <ServiceIndication>DC-PROFILE</ServiceIndication>
    <SequenceNumber>4</SequenceNumber>
    <ServiceData>
      <DcProfile>
        <DcEnabled>true</DcEnabled>
        <StandaloneDc>false</StandaloneDc>
      </DcProfile>
    </ServiceData>
  </RepositoryData>
</Sh-Data>
```

**Option B: N71 (HTTP/2, JSON)**

```http
GET /nhss-ims-sdm/v1/impu-sip:1002@ims.example.com/repository-data/DC-PROFILE HTTP/2
Host: hss.example.com
Accept: application/json
```
```http
HTTP/2 200
Content-Type: application/json

{ "sequenceNumber": 4, "serviceData": "PERjUHJvZmlsZT48RGNFbmFibGVkPnRydWU8L0RjRW5hYmxlZD48U3RhbmRhbG9uZURjPmZhbHNlPC9TdGFuZGFsb25lRGM+PC9EY1Byb2ZpbGU+" }
```
`serviceData` is base64 of whatever bytes you store. Here it holds the same `<DcProfile>` XML, but JSON
works just as well. Use one format for both Sh and N71 so the same stored data reads the same either way.

### 17/18. (optional) Get notified when DC-PROFILE changes

Sh SNR (308):
```
... same header AVPs as UDR ...
User-Identity       { Public-Identity = "sip:1002@ims.example.com" }
Data-Reference      = RepositoryData (0)
Service-Indication  = "DC-PROFILE"
Subs-Req-Type       = Subscribe (0)
Server-Name         = "sip:ims-as.example.com"
```
→ SNA: Result-Code 2001. Later, the HSS sends PNR (309) carrying the new `Sh-Data`.

N71:
```http
POST /nhss-ims-sdm/v1/impu-sip:1002@ims.example.com/subscriptions HTTP/2
Content-Type: application/json

{
  "nfInstanceId": "8a3c1f0e-0000-4000-8000-0000000000a5",
  "callbackReference": "https://ims-as.example.com/hss-notify/1002",
  "monitoredResourceUris": [
    "https://hss.example.com/nhss-ims-sdm/v1/impu-sip:1002@ims.example.com/repository-data/DC-PROFILE"
  ]
}
```
→ `201 Created`, with a `Location: .../subscriptions/{subscriptionId}` header.

---

## 2. DC call flow (originating side, bootstrap DC + P2P application DC)

This follows TS 23.228 AC.7.1 (bootstrap) and AC.7.2.1 (P2P application DC). The terminating network
repeats steps 3–10 with its own IMS AS, DCSF and HSS.

```
UE-A    P-CSCF   S-CSCF    IMS AS          DCSF            HSS          MF        (term side / UE-B)
 |-1 INVITE (audio + bootstrap DC)->|       |               |             |            |
 |        |-------->|-2 INVITE (iFC)>|      |               |             |            |
 |        |         |       [3 check DC-PROFILE: cache, or Sh UDR / N71 GET] ---------->|
 |        |         |        |-4 Nimsas_SessionEventControl Notify (ESTABLISHMENT_REQUEST)->
 |        |         |        |              |-5 Sc UDR / N72 GET DCSF-DATA ->|          |  <== N72 example
 |        |         |        |              |<-6 UDA / 200 ---|            |            |
 |        |         |        |<-7 Nimsas_MediaControl MediaInstruction-|     |            |
 |        |         |        |-8 Nmf_MRM Create (POST /contexts) --------------->|      |
 |        |         |        |<-9 201 Created -----------------------------------|      |
 |        |         |        |-10 200 (MediaInstruction result) ->|          |            |
 |        |         |        |<-11 204 (Notify) --|           |              |            |
 |        |         |<-12 INVITE (SDP with MF addresses) ---------------------------------->|
 |        |         |-------------------------------------------- 13 180 / 200 OK <--------|
 |        |         |        |-14 Notify (ESTABLISHMENT_SUCCESS) ->|          |            |
 |        |         |        |<-15 204 -----------|            |              |            |
 |<-16 200 OK ------|<-------|                    |            |              |            |
 |-17 ACK ------------------------------------------------------------------------------->|
 |== 18 bootstrap DC: HTTP GET / ==========================================>| MF rewrites URL
 |        |         |        |              |<== 19 HTTP (MDC1) from MF ======|           |
 |<= 20 app list / app download (via MF) ======|            |              |            |
 |        |         |        |              |-21 (opt) Sc PUR / N72 PUT DCSF-DATA ->|   |  <== N72 update example
 |-22 re-INVITE (add app DC, stream-id 1000, a=3gpp-req-app) ->|           |            |
 |        |         |        |-23 Notify (MEDIA_CHANGE_REQUEST) ->|          |            |
 |        |         |        |<-24 204 (P2P, no MF anchoring) ----|          |            |
 |        |         |<-25 re-INVITE forwarded --------------------------------------------->|
 |<-26 200 OK ... ACK; Notify (MEDIA_CHANGE_SUCCESS) / 204         |              |            |
 |-27 BYE --> ... IMS AS: Notify (SESSION_TERMINATION) → 204; Nmf_MRM DELETE /contexts/{id} → 204
```

### 1. UE-A → P-CSCF: INVITE with audio + bootstrap DC

```
INVITE sip:1003@ims.example.com SIP/2.0
Via: SIP/2.0/UDP [2001:db8::a]:5060;branch=z9hG4bK-i1
Max-Forwards: 70
From: <sip:1002@ims.example.com>;tag=a1
To: <sip:1003@ims.example.com>
Call-ID: call-1002-1003-1
CSeq: 1 INVITE
Contact: <sip:1002@[2001:db8::a]:5060>;+g.3gpp.icsi-ref="urn%3Aurn-7%3A3gpp-service.ims.icsi.mmtel";+sip.app-subtype="webrtc-datachannel"
Accept-Contact: *;+g.3gpp.icsi-ref="urn%3Aurn-7%3A3gpp-service.ims.icsi.mmtel"
P-Preferred-Service: urn:urn-7:3gpp-service.ims.icsi.mmtel
Supported: 100rel,timer,precondition
Content-Type: application/sdp
Content-Length: ...

v=0
o=- 1 1 IN IP6 2001:db8::a
s=-
c=IN IP6 2001:db8::a
t=0 0
m=audio 40000 RTP/AVP 96
a=rtpmap:96 AMR-WB/16000
m=application 40002 UDP/DTLS/SCTP webrtc-datachannel
a=sctp-port:5000
a=max-message-size:1024
a=setup:actpass
a=fingerprint:SHA-256 4A:AD:...:9B
a=tls-id:a1b2c3
a=dcmap:0 subprotocol="http"
a=dcmap:10 subprotocol="http"
m=application 40004 UDP/DTLS/SCTP webrtc-datachannel
a=sctp-port:5000
a=max-message-size:1024
a=setup:actpass
a=fingerprint:SHA-256 4A:AD:...:9B
a=tls-id:a1b2c4
a=dcmap:100 subprotocol="http"
a=dcmap:110 subprotocol="http"
a=3gpp-bdc-used-by:sender
```

Stream IDs 0/10 are the bootstrap DC to the local (originating) network. Stream IDs 100/110 are the
bootstrap DC towards the remote network (TS 24.186 §9.3).

### 2. S-CSCF → IMS AS: INVITE (the iFC for MMTel INVITE matches; the INVITE is forwarded unchanged)

### 3. IMS AS checks the DC subscription

The IMS AS uses the `DC-PROFILE` cached from registration step 15. On a cache miss it repeats the exact
Sh UDR or N71 GET from step 15. If `DcEnabled=false`, it removes the DC m-lines and continues as a normal
voice call (23.228 AC.4 / AC.7.1 step 2).

### 4. IMS AS → DCSF: Nimsas_SessionEventControl Notify

Sent to the DCSF's configured notification URI (29.175 §6.1.5.2):
```http
POST /dcsf/v1/session-events HTTP/2
Host: dcsf.example.com
Content-Type: application/json

{
  "notificationEvent": { "eventType": "SESSION_ESTABLISHMENT_REQUEST", "eventInitiator": "SERVED_IMS_SUBSCRIBER" },
  "sessionId": "as-sess-7781",
  "sessionInfo": {
    "callingIdentity": "sip:1002@ims.example.com",
    "calledIdentity": "sip:1003@ims.example.com",
    "sessionCase": "ORIGINATING_IMS_SESSION"
  },
  "mediaInfoList": {
    "m1": { "mediaId": "m1", "mediaType": "AUDIO" },
    "m2": { "mediaId": "m2", "mediaType": "DC",
            "dcMediaSpec": {
              "streams": { "0": { "streamId": 0, "subprotocol": "http" },
                           "10": { "streamId": 10, "subprotocol": "http" } },
              "maxMessageSize": 1024,
              "receivedDcEndpoint": { "sctpPort": 5000, "fingerprint": "SHA-256 4A:AD:...:9B",
                                      "tlsId": "a1b2c3", "securitySetup": "actpass" } } },
    "m3": { "mediaId": "m3", "mediaType": "DC",
            "dcMediaSpec": {
              "streams": { "100": { "streamId": 100, "subprotocol": "http" },
                           "110": { "streamId": 110, "subprotocol": "http" } },
              "bdcUsedBy": "SENDER",
              "receivedDcEndpoint": { "sctpPort": 5000, "fingerprint": "SHA-256 4A:AD:...:9B",
                                      "tlsId": "a1b2c4", "securitySetup": "actpass" } } }
  }
}
```
The DCSF does not answer yet. It answers with step 11 after the media is set up (29.175 §5.2.2.2.2,
step 2a).

### 5/6. DCSF reads its own service data from the HSS. **This is the N72 / Sc example.**

The DCSF needs its per-user policy: which apps are allowed and which app-list URL to use for the
bootstrap DC (23.228 AC.3: "DCSF service specific data ... stored as repository data ... retrieved via
N72/Sc"). 3GPP does not define what goes inside it; the content below is just an example.

**Option A: N72 (HTTP/2, JSON)**
```http
GET /nhss-ims-sdm/v1/impu-sip:1002@ims.example.com/repository-data/DCSF-DATA HTTP/2
Host: hss.example.com
Accept: application/json
```
```http
HTTP/2 200
Content-Type: application/json

{
  "sequenceNumber": 2,
  "serviceData": "eyJhbGxvd2VkQXBwcyI6WyJ3aGl0ZWJvYXJkIiwiY2FybyJdLCJhcHBMaXN0VXJsIjoiaHR0cHM6Ly9kY3NmLmV4YW1wbGUuY29tL2FwcHMvMTAwMiJ9"
}
```
Decoded `serviceData`:
`{"allowedApps":["whiteboard","caro"],"appListUrl":"https://dcsf.example.com/apps/1002"}`

**Option B: Sc (Diameter, the Sh messages reused, XML)**

UDR:
```
Session-Id          = dcsf.example.com;1733300100;7
Vendor-Specific-Application-Id { Vendor-Id = 10415, Auth-Application-Id = 16777217 }
Auth-Session-State  = NO_STATE_MAINTAINED (1)
Origin-Host         = dcsf.example.com
Origin-Realm        = example.com
Destination-Realm   = example.com
User-Identity       { Public-Identity = "sip:1002@ims.example.com" }
Data-Reference      = RepositoryData (0)
Service-Indication  = "DCSF-DATA"
```
UDA:
```
Result-Code = DIAMETER_SUCCESS (2001)
User-Data   =
<Sh-Data>
  <RepositoryData>
    <ServiceIndication>DCSF-DATA</ServiceIndication>
    <SequenceNumber>2</SequenceNumber>
    <ServiceData>
      <DcsfData>
        <AllowedApp>whiteboard</AllowedApp>
        <AllowedApp>caro</AllowedApp>
        <AppListUrl>https://dcsf.example.com/apps/1002</AppListUrl>
      </DcsfData>
    </ServiceData>
  </RepositoryData>
</Sh-Data>
```

If the user has no data, the DCSF applies its default policy, or rejects DC (REJECT_MEDIA in step 7).

### 7. DCSF → IMS AS: Nimsas_MediaControl MediaInstruction

```http
POST /nimsas-mc/v1/call-sessions/as-sess-7781/media-instruction HTTP/2
Host: ims-as.example.com
Content-Type: application/json

{
  "sessionId": "as-sess-7781",
  "mediaInstructionSet": {
    "m2": {
      "mediaId": "m2",
      "mediaResourceType": "DC",
      "mediaInstruction": "TERMINATE_MEDIA",
      "dcMediaSpecification": {
        "mediaProxyConfig": "HTTP_PROXY",
        "streams": { "0": { "streamId": 0, "subprotocol": "http" },
                     "10": { "streamId": 10, "subprotocol": "http" } },
        "replaceHttpUrls": { "0": { "streamId": 0, "replaceHttpUrl": "https://dcsf.example.com/apps/1002" } },
        "mdc1EndpointDcsf": { "ip": "10.0.0.20", "portNumber": 8443 }
      }
    },
    "m3": {
      "mediaId": "m3",
      "mediaResourceType": "DC",
      "mediaInstruction": "TERMINATE_AND_ORIGINATE_MEDIA",
      "dcMediaSpecification": {
        "mediaProxyConfig": "HTTP_PROXY",
        "streams": { "100": { "streamId": 100, "subprotocol": "http" },
                     "110": { "streamId": 110, "subprotocol": "http" } },
        "bdcUsedBy": "SENDER"
      }
    }
  }
}
```
`replaceHttpUrl` comes from the N72 data read in step 6. That is how the HSS data reaches the media plane.

### 8/9. IMS AS → MF: Nmf_MRM_Create

```http
POST /nmf-mrm/v1/contexts HTTP/2
Host: mf.example.com
Content-Type: application/json

{
  "terminations": [
    { "terminationId": "t-ue-a",
      "medias": [ {
        "mediaId": "m2",
        "mediaResourceType": "DC",
        "remoteMbEndpoint": { "ip": "2001:db8::a", "transport": "UDP", "portNumber": 40002 },
        "dcMedia": {
          "mediaProxyConfig": "HTTP_PROXY",
          "streams": { "0": { "streamId": 0, "subprotocol": "http" },
                       "10": { "streamId": 10, "subprotocol": "http" } },
          "replaceHttpUrl": { "0": { "streamId": 0, "replaceHttpUrl": "https://dcsf.example.com/apps/1002" } },
          "mdc1Info": { "remoteMdc1Endpoint": { "ip": "10.0.0.20", "portNumber": 8443 } },
          "remoteDcEndpoint": { "sctpPort": 5000, "fingerprint": "SHA-256 4A:AD:...:9B", "tlsId": "a1b2c3", "securitySetup": "actpass" }
        } } ] }
  ]
}
```
```http
HTTP/2 201
Location: https://mf.example.com/nmf-mrm/v1/contexts/ctx-55
Content-Type: application/json

{ "contextId": "ctx-55",
  "terminations": [ { "terminationId": "t-ue-a",
    "medias": [ { "mediaId": "m2", "mediaResourceType": "DC",
      "localMbEndpoint": { "ip": "2001:db8::f", "transport": "UDP", "portNumber": 50002 },
      "dcMedia": { "mediaProxyConfig": "HTTP_PROXY",
                   "streams": { "0": { "streamId": 0 }, "10": { "streamId": 10 } },
                   "localDcEndpoint": { "sctpPort": 5000, "fingerprint": "SHA-256 7C:11:...:E0", "tlsId": "mf01", "securitySetup": "passive" },
                   "mdc1Info": { "localMdc1Endpoint": { "ip": "10.0.0.30", "portNumber": 9443 } } } } ] } ] }
```
(The second termination for m3, the remote bootstrap DC, is created the same way and is left out here.)

### 10. IMS AS → DCSF: 200 OK to the MediaInstruction (the negotiated MDC1 info)

### 11. DCSF → IMS AS: 204 No Content to the Notify from step 4

### 12. IMS AS → S-CSCF → terminating network: INVITE

The SDP keeps the audio. The m=application line for stream IDs 0/10 is removed, because it is terminated
on the originating MF and answered back to UE-A with MF addresses. The 100/110 line is rewritten with the
MF address and port (24.186 §9.3.2.2.1). **The terminating IMS AS repeats steps 3–11 for 1003: it reads
DC-PROFILE of 1003 over Sh/N71, and its DCSF reads DCSF-DATA of 1003 over Sc/N72.**

### 13. 180 Ringing / 200 OK come back from UE-B

### 14/15. IMS AS → DCSF: Notify SESSION_ESTABLISHMENT_SUCCESS → 204

```json
{ "notificationEvent": { "eventType": "SESSION_ESTABLISHMENT_SUCCESS" },
  "sessionId": "as-sess-7781" }
```

### 16/17. 200 OK → UE-A (SDP answer for 0/10 = MF `2001:db8::f:50002`, fingerprint 7C:11...), ACK

QoS is set up by the P-CSCF over Rx/N5 **[context]**.

### 18–20. Bootstrap DC traffic

UE-A sends `GET /` on stream 0. The MF replaces `/` with `https://dcsf.example.com/apps/1002`, which is
the URL from N72, and forwards the request over MDC1 to the DCSF. The DCSF returns the app list, filtered
by `allowedApps` from N72 (whiteboard, caro). UE-A downloads the whiteboard app.

### 21. (optional) DCSF writes back to the HSS. **This is the N72 / Sc update example.**

Example: remember the last app the user chose.

N72:
```http
PUT /nhss-ims-sdm/v1/impu-sip:1002@ims.example.com/repository-data/DCSF-DATA HTTP/2
Host: hss.example.com
Content-Type: application/json

{
  "sequenceNumber": 3,
  "serviceData": "eyJhbGxvd2VkQXBwcyI6WyJ3aGl0ZWJvYXJkIiwiY2FybyJdLCJhcHBMaXN0VXJsIjoiaHR0cHM6Ly9kY3NmLmV4YW1wbGUuY29tL2FwcHMvMTAwMiIsImxhc3RBcHAiOiJ3aGl0ZWJvYXJkIn0="
}
```
→ `HTTP/2 204`. The sequence number is 2+1. If another writer got there first, the HSS answers `409` and the
DCSF re-GETs and retries.

Sc (PUR, 307):
```
Session-Id          = dcsf.example.com;1733300100;8
... same header AVPs as UDR ...
User-Identity       { Public-Identity = "sip:1002@ims.example.com" }
Data-Reference      = RepositoryData (0)
User-Data           =
<Sh-Data>
  <RepositoryData>
    <ServiceIndication>DCSF-DATA</ServiceIndication>
    <SequenceNumber>3</SequenceNumber>
    <ServiceData>
      <DcsfData>
        <AllowedApp>whiteboard</AllowedApp>
        <AllowedApp>caro</AllowedApp>
        <AppListUrl>https://dcsf.example.com/apps/1002</AppListUrl>
        <LastApp>whiteboard</LastApp>
      </DcsfData>
    </ServiceData>
  </RepositoryData>
</Sh-Data>
```
→ PUA: `Result-Code = 2001`, or `Experimental-Result-Code = 5105` (TRANSPARENT_DATA_OUT_OF_SYNC) if the
sequence number is wrong.

### 22. UE-A → re-INVITE adding the whiteboard application DC (P2P)

The SDP keeps the bootstrap m-lines and adds:
```
m=application 40006 UDP/DTLS/SCTP webrtc-datachannel
a=sctp-port:5000
a=max-message-size:65536
a=setup:actpass
a=fingerprint:SHA-256 4A:AD:...:9B
a=tls-id:a1b2c5
a=dcmap:1000 label="whiteboard";subprotocol="wb"
a=3gpp-req-app:1000 app-id="whiteboard"
```
(Application DC stream IDs start at 1000; `a=3gpp-req-app` carries the binding info, TS 26.114 §6.2.13.)

### 23/24. IMS AS → DCSF: Notify MEDIA_CHANGE_REQUEST

```json
{ "notificationEvent": { "eventType": "MEDIA_CHANGE_REQUEST", "eventInitiator": "SERVED_IMS_SUBSCRIBER" },
  "sessionId": "as-sess-7781",
  "mediaInfoList": { "m4": { "mediaId": "m4", "mediaType": "DC",
      "dcMediaSpec": { "streams": { "1000": { "streamId": 1000, "subprotocol": "wb" } },
                       "appBindingInfo": { "applicationId": "whiteboard" },
                       "receivedDcEndpoint": { "sctpPort": 5000, "tlsId": "a1b2c5" } } } } }
```
The DCSF checks `whiteboard` against `allowedApps`. It can use the values cached from step 6, or GET over
N72 again. For P2P without MF anchoring it answers `204` with no MediaInstruction. If the app is not
allowed, it first sends a MediaInstruction with `REJECT_MEDIA` for m4.

### 25/26. The re-INVITE is forwarded, 200 OK, ACK; then Notify MEDIA_CHANGE_SUCCESS → 204

### 27. BYE

The IMS AS sends Notify `SESSION_TERMINATION` → 204, then `DELETE /nmf-mrm/v1/contexts/ctx-55` → 204.

---

## 3. Where Sh / N71 / Sc / N72 appear (summary)

| When | Who | Diameter | HTTP | Data |
|---|---|---|---|---|
| Registration (after 3rd-party REGISTER) | IMS AS | Sh UDR/UDA | N71 GET | `DC-PROFILE` (is DC allowed) |
| Registration (optional) | IMS AS | Sh SNR/SNA (+PNR) | N71 POST subscriptions (+notify) | watch `DC-PROFILE` |
| INVITE, cache miss | IMS AS | Sh UDR/UDA | N71 GET | `DC-PROFILE` |
| Notify SESSION_ESTABLISHMENT_REQUEST received | DCSF | Sc UDR/UDA | N72 GET | `DCSF-DATA` (allowed apps, app-list URL) |
| After app selection (optional) | DCSF | Sc PUR/PUA | N72 PUT | `DCSF-DATA` (seq+1) |
| Admin/provisioning (optional) | IMS AS | Sh PUR/PUA | N71 PUT | `DC-PROFILE` (seq+1) |
