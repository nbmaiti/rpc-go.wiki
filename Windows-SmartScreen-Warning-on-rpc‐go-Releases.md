# Windows SmartScreen Warning on `rpc-go` Releases — Options & Blockers

**Purpose:** decide how to remove the Windows "not commonly downloaded / Unknown Publisher"
warning shown when users download the `rpc_windows_*.exe` release binaries.
**Audience:** engineering management / release owners.
**Decision needed:** approve a code-signing certificate path (and its budget/provisioning).

---

## 1. Executive summary

- Our Windows release binaries currently trigger a **Windows SmartScreen warning** on
  download ("Windows protected your PC" / "not commonly downloaded" / "Unknown Publisher").
- This is **not a bug and not fixable in code alone.** SmartScreen only trusts an
  **Authenticode signature embedded in the `.exe`**, and that signature must come from a
  **commercial code-signing certificate** that vouches for our organization's identity.
- **GitHub does not issue code-signing certificates.** No GitHub-native feature
  (including Artifact Attestations) can remove this warning.
- The engineering wiring is **already built and validated** — the release pipeline will
  Authenticode-sign the binaries automatically **as soon as a certificate is provisioned**.
  Until then it safely no-ops and releases continue unchanged.
- **The only real blocker is a business/procurement decision:** which certificate to obtain,
  and who owns the Azure/CA account.

**Recommendation:** **Azure Trusted Signing** — cheapest option that clears the warning
*immediately*, requires **no secret key storage**, and is already wired in our pipeline.

---

## 2. Background — why the warning appears

| Signing type | What it proves | Embedded in `.exe`? | Does SmartScreen honor it? |
|---|---|---|---|
| **Cosign** (already shipped) | Built by our repo's workflow (provenance) | ❌ detached file | ❌ No |
| **GitHub Artifact Attestations** | Built by our repo's workflow (provenance) | ❌ detached | ❌ No |
| **Authenticode** (this proposal) | **Verified publisher identity** | ✅ inside the PE | ✅ **Yes** |

**Key point:** Cosign and GitHub Attestations are *supply-chain provenance* — valuable, and
already in place — but they live **outside** the file. Windows never reads them. SmartScreen
only reads the Authenticode signature **inside** the executable, and only trusts it if a
recognized Certificate Authority (CA) has verified our organization.

> There is no free, GitHub-native, or code-only way to remove this warning. It structurally
> requires a paid certificate from a CA.

---

## 3. Options

### Option A — Azure Trusted Signing  ⭐ recommended

Microsoft's managed code-signing service. The signing key lives in Azure; we sign via OIDC.

- **SmartScreen:** clears the warning **immediately** (Microsoft vouches for the verified identity).
- **Key storage:** **none** — no secret key to store, rotate, or leak. Matches the keyless
  model we already use for Cosign.
- **Cost:** ~**$10 / month**.
- **Provisioning blockers:**
  - Requires an **Azure tenant that is 3+ years old**, *or* a Microsoft
    **verified-organization exception**.
  - Organization identity verification (business validation) by Microsoft.
  - Set up an Azure Trusted Signing account + certificate profile.
- **CI fit:** ✅ Already wired (`sign-windows.sh` + `release.yml`). Just needs the repo
  variables/secrets populated.

### Option B — EV (Extended Validation) certificate

Traditional premium code-signing cert from DigiCert / Sectigo / etc.

- **SmartScreen:** clears the warning **immediately** (EV gets instant reputation).
- **Key storage:** must live on an **HSM / cloud HSM** (CA/Browser Forum rules; no `.pfx`
  in a secret). For CI, use a cloud HSM (Azure Key Vault or DigiCert KeyLocker).
- **Cost:** ~**$400–700 / year** + HSM.
- **Provisioning blockers:** rigorous org validation; hardware token or cloud-HSM setup.
- **CI fit:** ✅ Works headless via `azuresigntool` (Key Vault) or DigiCert's action.

### Option C — OV (Organization Validation) certificate

Standard org code-signing cert.

- **SmartScreen:** shows a **named, verified publisher** (big improvement over "Unknown"),
  **but does NOT immediately clear** the "not commonly downloaded" warning. OV reputation is
  **earned over time** as clean downloads accrue (days–weeks; slower for low-volume tools).
- **Key storage:** cloud HSM required (same rule as EV).
- **Cost:** ~**$200–400 / year** + HSM.
- **Provisioning blockers:** org validation; cloud-HSM setup.
- **CI fit:** ✅ Same `azuresigntool` / KeyLocker path as EV.
- **Caveat for us:** `rpc-go` is a niche/low-volume download, so OV reputation may take a
  while to build — the warning could persist for weeks.

### Option D — Do nothing (status quo)

- **SmartScreen:** warning stays indefinitely.
- **Cost:** $0.
- **Impact:** ongoing user friction/mistrust on every Windows download; some users may abandon.

---

## 4. Comparison at a glance

| | **0. Intel signing service** † | **A. Azure Trusted Signing** | **B. EV cert** | **C. OV cert** | **D. Do nothing** |
|---|---|---|---|---|---|
| Named publisher shown | ✅ (if it exists) | ✅ | ✅ | ✅ | ❌ |
| **Clears SmartScreen instantly** | ✅ (if EV-grade) | ✅ | ✅ | ❌ (earns over time) | ❌ |
| Cost | **$0 (if existing)** | ~$10/mo | ~$400–700/yr | ~$200–400/yr | $0 |
| Secret key to store | None (corporate HSM) | **None (keyless)** | Cloud HSM | Cloud HSM | — |
| Already wired in our CI | ⚠️ needs a new backend/swap | ✅ | ✅ (small change) | ✅ (small change) | — |
| Main blocker | **Unconfirmed it exists / is CI-accessible** | Azure tenant age / org verification | Cost + HSM setup | Reputation lag + HSM | User friction |

> † **Option 0 is not yet confirmed to exist.** A thorough search of the `orch-ci` reference
> codebase found **no internal Intel signing service** — its only signing is Cosign keyless
> (Sigstore), the same as ours. However, Intel is a large organization and a *central*
> corporate code-signing service may well exist outside this repo. Option 0's ✅ values above
> are **conditional on confirming** (a) such a service exists, (b) it is EV-grade / already
> SmartScreen-trusted, and (c) it is reachable from GitHub Actions CI. Treat this as the
> **first thing to investigate**, not a costed, ready option.

---

## 5. What engineering has already done (no further code needed to start)

- **`sign-windows.sh`** — Authenticode-signs the two Windows `.exe`s. It **no-ops safely**
  (exit 0) when no certificate is configured, so releases keep working today.
- **`release.yml`** — installs the signing tool and authenticates to Azure via OIDC; both
  steps are **skipped automatically** until the certificate variables are set.
- **Correct ordering** — Authenticode runs **before** Cosign, so Cosign signs the final
  (already-Authenticode-signed) bytes and verification stays valid.
- **Validated on a fork** — the pipeline runs green today; the Authenticode step correctly
  skips in the absence of a cert. It will activate automatically once provisioned.

> Provisioning is a **configuration + procurement** task, not a coding task.

---

## 6. Blockers requiring management action

0. **FIRST: confirm whether Intel's corporate code-signing service is available to CI**
   (Option 0). If yes, most of the blockers below disappear — no purchase, no new identity
   verification. Owner: release/security team.
1. **Choose a certificate path** (0 / A / B / C).
2. **Budget approval** for the chosen option (see costs above) — **$0 if Option 0**.
3. **Account/identity ownership:**
   - Option 0: internal access request to the corporate signing service from GitHub Actions.
   - Option A: an Azure tenant meeting the age requirement (or a verified-org exception) and
     an owner for the Trusted Signing account.
   - Options B/C: a CA vendor relationship (DigiCert/Sectigo) + a cloud HSM (Azure Key Vault
     or DigiCert KeyLocker).
4. **Organization identity verification** — legal/business validation by Microsoft or the CA
   (can take days to weeks; **start early**, this is the long pole).
5. **Populate repo configuration** once provisioned:
   - Variables: `AZURE_TS_ENDPOINT`, `AZURE_TS_ACCOUNT`, `AZURE_TS_CERT_PROFILE`
     (or the Key Vault equivalents for B/C).
   - Secrets (OIDC): `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`.

---

## 7. Recommendation & next step

**First, check Option 0 — reuse Intel's existing corporate code-signing service.** As an
Intel-owned project we very likely already have an established, SmartScreen-trusted "Intel
Corporation" signing identity. If CI can access it, this is free, instant, and already
trusted — strictly better than buying anything.

**If Option 0 is unavailable, adopt Option A (Azure Trusted Signing).** It is the only
*new-purchase* option that is simultaneously the **cheapest**, **clears SmartScreen
immediately**, and requires **no key management** — and it is already wired into our pipeline.

**Immediate ask of management:**
1. Ask the release/security team whether the corporate signing service is usable from GitHub
   Actions (Option 0).
2. If not, confirm whether we have (or can obtain) an eligible Azure tenant (Option A).
3. If Azure is not viable, fall back to an **EV cert** (Option B) for instant results, or an
   **OV cert** (Option C) only if budget-constrained and the reputation lag is acceptable.

Once a path is approved, engineering populates the configuration and the **next release signs
automatically** — no additional development required.
