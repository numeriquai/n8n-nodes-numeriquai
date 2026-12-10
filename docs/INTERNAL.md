# n8n-nodes-numeriquai — Internal Documentation

**Audience:** Numeriquai engineering and operations  
**Package:** `n8n-nodes-numeriquai` (v0.2.0)  
**Repository:** https://github.com/numeriquai/n8n-nodes-numeriquai  
**npm:** https://www.npmjs.com/package/n8n-nodes-numeriquai

---

## 1. Overview

This repository is a custom **n8n community node package** that exposes Numeriquai capabilities inside n8n workflows. It lets teams combine data from multiple workflow steps and send it to the Numeriquai audit API for guideline-based rule evaluation.

The package ships two operations on a single node:

| Operation       | Purpose                                      | Calls Numeriquai API? |
|-----------------|----------------------------------------------|------------------------|
| **Flat Merge**  | Deep-merge JSON from multiple inputs         | No                     |
| **Evaluate Rules** | Run a guideline against merged input data | Yes                    |

Typical use case: collect applicant or case data from CRM, forms, databases, or webhooks → merge into one payload → evaluate against a Numeriquai guideline → route or act on the API response in downstream n8n nodes.

---

## 2. What Gets Shipped

The published npm package contains only compiled output under `dist/`:

- **Node:** `dist/nodes/Numeriquai/Numeriquai.node.js`
- **Credentials:** `dist/credentials/numeriquaiApi.credentials.js`
- **Assets:** icons and node metadata copied from `nodes/`

Registration is declared in `package.json` under the `n8n` key (nodes API version 1).

---

## 3. Project Structure

```
n8n-nodes-numeriquai/
├── credentials/
│   ├── numeriquaiApi.credentials.ts   # API Key + base URL credential type
│   └── index.ts
├── nodes/Numeriquai/
│   ├── Numeriquai.node.ts             # Node definition and operation routing
│   ├── Numeriquai.node.json           # n8n node metadata (codex)
│   ├── index.ts
│   ├── utils.ts                       # deepMerge, safeParseJSON
│   └── operations/
│       ├── flatMerge.ts               # Flat Merge implementation
│       └── evaluateRules.ts           # Evaluate Rules / API call
├── docs/
│   └── INTERNAL.md                    # This document
├── package.json
├── tsconfig.json
└── README.md                          # Public-facing documentation
```

**Tech stack:** TypeScript (ES2019, CommonJS), `n8n-workflow` peer dependency, ESLint with `eslint-plugin-n8n-nodes-base`.

---

## 4. Features

### 4.1 Numeriquai Node

- **Display name:** Numeriquai  
- **Category:** Transform  
- **Dynamic inputs:** Flat Merge exposes 1–10 input connectors (configured via “Number of Inputs”); Evaluate Rules uses a single input.  
- **Credentials:** Numeriquai API credential is **required on the node** for both operations (Flat Merge does not use the API, but n8n still requires the credential to be set).

### 4.2 Operation: Flat Merge

Merges all items from all connected inputs into **one output item** using recursive deep merge.

**Behavior:**

- Reads items from each input index `0 … numberOfInputs - 1`.
- For each item, string values are passed through `safeParseJSON` (handles JSON strings and `{{...}}` double-wrapped JSON).
- Nested objects are merged recursively; arrays and primitives from later items overwrite earlier values.
- Output is always a single JSON object (not an array).

**Example:**

| Input 1 | Input 2 | Output |
|---------|---------|--------|
| `{ "name": "John", "age": 30 }` | `{ "city": "Paris", "profile": { "tier": "gold" } }` | `{ "name": "John", "age": 30, "city": "Paris", "profile": { "tier": "gold" } }` |

**Parameters:**

- **Number of Inputs:** 1–10 (must match the number of wires connected).

### 4.3 Operation: Evaluate Rules

Sends the first input item’s JSON to the Numeriquai audits API.

**Endpoint:** `POST {apiUrl}/api/v1/audits`  
**Default base URL:** `https://api.numeriquai.com` (overridable in credentials)

**Request body (built by the node):**

```json
{
  "reference": "Application run N8N guideline HH:MM",
  "description": "N8N application run",
  "guideline_id": "<guidelineId>",
  "external_reference_id": "<referenceId>",
  "inputs": { },
  "error_on_non_existent_variable": true,
  "error_on_incorrect_value_type": true,
  "error_on_non_existent_enumeration": true,
  "rule_ids": ["optional", "comma-separated"]
}
```

- `reference` includes the current time (`HH:MM`) at execution time.
- `external_reference_id` is the **Reference ID** entered on the node, sent in the same way as `guideline_id`. It is omitted when the field is empty.
- `inputs` is the full JSON from the first input item (typically output of Flat Merge).
- `rule_ids` is included only when **Rule IDs (Optional)** is set (comma-separated list).

**Parameters:**

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| Guideline ID | Yes | — | Guideline to run |
| Reference ID | No | empty | Sent as `external_reference_id`, such as a loan ID. Omitted when empty. |
| Rule IDs (Optional) | No | empty | Limit run to specific rules |
| Error on Non-Existent Variable | No | `true` | API validation flag |
| Error on Incorrect Value Type | No | `true` | API validation flag |
| Error on Non-Existent Enumeration | No | `true` | API validation flag |

**Headers:** `X-API-Key`, `Content-Type: application/json`  
**Timeout:** 30 seconds  
**Local dev note:** `localhost` in the API URL is rewritten to `127.0.0.1` to avoid IPv6 resolution issues.

**Error handling:** API errors surface `detail` from the response when present. With **Continue on Fail** enabled, errors are returned as JSON `{ error, errorType, detail? }` instead of stopping the workflow.

### 4.4 Numeriquai API Credentials

Credential type: **Numeriquai API**

| Field | Description |
|-------|-------------|
| API Key | Bearer-style key sent as `X-API-Key` (stored as password field) |
| API URL | Base URL, default `https://api.numeriquai.com`. Use a custom URL for staging or local API. |

**Credential test:** `GET {apiUrl}/api/v1/auth/verify` with the API key.

---

## 5. Recommended Workflow Pattern

```
[Source A] ──┐
[Source B] ──┼──► [Numeriquai: Flat Merge] ──► [Numeriquai: Evaluate Rules] ──► [Downstream nodes]
[Source C] ──┘
```

1. Connect each data source to **Flat Merge**; set **Number of Inputs** to match.
2. Connect Flat Merge output to **Evaluate Rules**.
3. Configure **Guideline ID** and the same **Numeriquai API** credential on both nodes.
4. Use the Evaluate Rules output (audit result) in IF nodes, Slack, email, CRM updates, etc.

---

## 6. Installation & Usage

### 6.1 Production / Shared n8n Instance

1. Open n8n → **Settings** → **Community Nodes**.
2. Install: `n8n-nodes-numeriquai`
3. Restart n8n if prompted.
4. In the node palette, search **Numeriquai** (Transform group).
5. Create **Numeriquai API** credentials (API key from Numeriquai; use custom API URL if not production).

### 6.2 Local Development (npm link)

**Prerequisites:** Node.js ≥ 18.17, npm, n8n installed globally or available via `npx`.

```bash
git clone https://github.com/numeriquai/n8n-nodes-numeriquai.git
cd n8n-nodes-numeriquai
npm install
npm run build

# Link into n8n's community nodes directory
npm link
mkdir -p ~/.n8n/nodes && cd ~/.n8n/nodes
npm link n8n-nodes-numeriquai

# Restart n8n
n8n start
```

Open http://localhost:5678 and confirm the Numeriquai node appears.

### 6.3 Local Development (watch mode)

The `dev` script rebuilds on TypeScript changes, recopies assets, and restarts n8n:

```bash
npm run dev
```

This runs concurrently:

- `tsc-watch` + icon copy on successful compile  
- `nodemon` watching asset files  
- `nodemon` restarting `n8n start` when `dist/` changes (2s delay)

Ensure `n8n` is on your PATH when using `npm run dev`.

### 6.4 Build & Quality Commands

```bash
npm run build      # Compile TS + copy icons/json to dist/
npm run lint       # ESLint on nodes/ and credentials/
npm run lintfix    # Auto-fix lint issues
npm run format     # Prettier on nodes/ and credentials/
```

`prepublishOnly` runs build + lint before npm publish.

---

## 7. Verification Checklist

### Node availability

- [ ] Numeriquai appears in node search under Transform  
- [ ] Both operations selectable; subtitle updates (Flat Merge / Evaluate Rules)  
- [ ] Numeriquai API credential can be created and passes **Test** (verify endpoint)

### Flat Merge smoke test

- [ ] Two Code nodes output `{ "a": 1 }` and `{ "b": 2 }`  
- [ ] Flat Merge with 2 inputs outputs `{ "a": 1, "b": 2 }`

### Evaluate Rules smoke test

- [ ] Valid API key and guideline ID  
- [ ] Request hits `{apiUrl}/api/v1/audits` (check n8n execution log or API logs)  
- [ ] Response JSON returned on success  
- [ ] Invalid guideline or key fails clearly (or returns error object with Continue on Fail)

### Build artifact check

```bash
npm run build
ls dist/nodes/Numeriquai/
ls dist/credentials/
```

---

## 8. Troubleshooting (Internal)

| Symptom | Things to check |
|---------|------------------|
| Node not in palette | Rebuild, confirm `~/.n8n/nodes` link or community install, restart n8n |
| Credential test fails | API key, `apiUrl`, network to `/api/v1/auth/verify` |
| Evaluate Rules 4xx/5xx | Guideline ID, input shape vs guideline schema, `detail` in error body |
| Local API unreachable | Use `http://127.0.0.1:PORT` or rely on localhost→127.0.0.1 rewrite |
| Flat Merge missing fields | Input count vs **Number of Inputs**; later inputs overwrite keys |
| Stale code after edit | `npm run build` or use `npm run dev`; clear `~/.n8n/.cache` if needed |

---

## 9. Publishing (Maintainers)

Current version is managed in `package.json`. Publishing flow:

```bash
npm login
npm version patch   # or minor / major
npm run build
npm publish
git push && git push --tags
```

Alternatively: `npx n8n-node release` (builds, lints, bumps version, publishes).

Only the `dist/` tree is included in the published package (`files` in `package.json`).

---

## 10. Architecture Notes

- **Operation dispatch:** `Numeriquai.node.ts` `execute()` routes to `executeFlatMerge` or `executeEvaluateRules`.
- **No shared state:** Each execution is stateless; the `reference` timestamp is per-run.
- **Single-item Evaluate Rules:** Only `items[0].json` is sent as `inputs`; use Flat Merge upstream to combine sources.
- **Peer dependency:** `n8n-workflow` is not bundled; n8n provides it at runtime.

---

## 11. Support & Contacts

- **Internal:** Numeriquai engineering  
- **Package issues:** GitHub repository issues  
- **API / product:** https://numeriquai.com  
- **Public node docs:** Repository `README.md` (user-oriented; may lag code slightly—prefer this doc and source for internal accuracy)

---

*Last updated for package version 0.2.0. Update this document when adding operations, credential fields, or API contract changes.*
