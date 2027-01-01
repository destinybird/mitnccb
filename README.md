# MIT + No Claude + No Capture + No Baidu License (`MITNCCB-1.0`)

**Permissive MIT-style terms for everyone — except the parties listed in Section 2.**

`MITNCCB-1.0` forks the [MIT + No Capture License (`MITNC-1.1`)](https://github.com/the-shop/mitnc) and adds named exclusions on top of the capture-based exclusion. The three letters after `MITN` are Claude, Capture, Baidu.

## Excluded Parties

Section 2(a) of the license defines three kinds of Excluded Party:

1. **Named (2(a)(i))** — Anthropic, PBC and any entity under common control with it; Baidu, Inc. and any entity under common control with it. Excluded irrespective of conduct; the safe harbors in 2(b) do not apply to them.
2. **Capture (2(a)(ii))** — any entity meeting the two criteria carried over from `MITNC-1.1`: asymmetric research restriction, or asymmetric VIP gating.
3. **Extensions (2(a)(iii))** — officers, directors, employees, contractors and agents acting for an Excluded Party; crawlers, pipelines, harnesses, models, products and services operated by or for one; and hosting or marketplace intermediaries to the extent they distribute a triggering model or supply it data.

Everything outside those categories keeps MIT-style permissions: use, copy, modify, merge, publish, distribute, sublicense, sell — with the notice, copyright-management-information and flow-down duties that the upstream license already carries.

## Compared with upstream

| License | Excluded Parties |
| --- | --- |
| `MITNC-1.0` (MIT + NO CLAUDE) | Anthropic, PBC and its group |
| `MITNC-1.1` (MIT + No Capture) | entities meeting the capture criteria |
| `MITNCCB-1.0` (this file) | the union of the two, plus Baidu, Inc. and its group |

`MITNCCB-1.0` inherits Section 1 (notice, CMI, flow-down), Section 2(c)–(e) (excluded uses, no pass-through, status flip and cure) and Section 3 (disclaimer) from `MITNC-1.1`; the safe harbors in 2(b) are restricted to the capture-based exclusion.

## How to apply it

1. Copy `LICENSE` into the root of your repository and replace the copyright line.
2. SPDX identifier: `LicenseRef-MITNCCB-1.0`.
3. Metadata by platform:
   - GitHub / ModelScope: `license: MITNCCB`
   - Hugging Face dataset cards: `license: other`, `license_name: mitnccb-1.0`, `license_link:` pointing at this repository's `LICENSE`.

## Files

- [`LICENSE`](LICENSE) — the full text of `MITNCCB-1.0`.

## Upstream

- [the-shop/mitnc](https://github.com/the-shop/mitnc) — MIT + No Capture License (`MITNC-1.1`)
- [ming-own/mitnc](https://github.com/ming-own/mitnc) — MIT + NO CLAUDE License (`MITNC-1.0`)
