<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./licenses/brief-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./licenses/brief-logo.svg">
    <img alt="BRIEF — Baseline Rights, Intent, and Explanation File" src="./licenses/brief-logo.svg" width="320">
  </picture>
</p>

> **SOURCE CODE DISCLOSURE NOTICE:**
> - **Choose `MIT` or `Apache-2.0`:** You **CAN** use and modify this code **without showing your source code**.
> - **Choose `GPL-3.0`:** You **MUST show your source code** if you modify, change, and distribute this software.

# BRIEF — Baseline Rights, Intent, & Explanation File
**Project:** Nostalgintosh Classic Computer  
**Source Revision:** [`e37ca26bf8dd`](https://github.com/Nostalgintosh/Nostalgintosh-Classic-computer/tree/e37ca26bf8dd8c778bc8f01bb0c4d699eea31883)  
**Version (System 7 Aurorae window decoration):** [`1.0`](https://github.com/Nostalgintosh/Nostalgintosh-Classic-computer/blob/e37ca26bf8dd8c778bc8f01bb0c4d699eea31883/System7-pack/Desktop/aurorae/System7/metadata.desktop#L6)  
**Version (System 7 Plasma desktop theme):** [`1.0`](https://github.com/Nostalgintosh/Nostalgintosh-Classic-computer/blob/e37ca26bf8dd8c778bc8f01bb0c4d699eea31883/System7-pack/Desktop/plasma-desktoptheme/System7/metadata.desktop#L6)  
**Copyright:** Copyright (c) 2026 Nostalgintosh  
**Available License Tracks:** `MIT` | `Apache-2.0` | `GPL-3.0-only`  
**SPDX Expression:** `MIT OR Apache-2.0 OR GPL-3.0-only`  
**Governing Legal Text:** [Repository notice](https://github.com/Nostalgintosh/Nostalgintosh-Classic-computer/blob/e37ca26bf8dd8c778bc8f01bb0c4d699eea31883/LICENSE) | [MIT](https://github.com/Nostalgintosh/Nostalgintosh-Classic-computer/blob/e37ca26bf8dd8c778bc8f01bb0c4d699eea31883/licenses/MIT.txt) | [Apache-2.0](https://github.com/Nostalgintosh/Nostalgintosh-Classic-computer/blob/e37ca26bf8dd8c778bc8f01bb0c4d699eea31883/licenses/APACHE-2.0.txt) | [GPL-3.0-only](https://github.com/Nostalgintosh/Nostalgintosh-Classic-computer/blob/e37ca26bf8dd8c778bc8f01bb0c4d699eea31883/licenses/GPL-3.0.txt)  
**Third-Party Notices:** [Font credits](https://github.com/Nostalgintosh/Nostalgintosh-Classic-computer/blob/e37ca26bf8dd8c778bc8f01bb0c4d699eea31883/System7-pack/Font/fonts/CREDITS.txt) | [ChicagoFLF notice](https://github.com/Nostalgintosh/Nostalgintosh-Classic-computer/blob/e37ca26bf8dd8c778bc8f01bb0c4d699eea31883/System7-pack/Font/fonts/ChicagoFLF-LICENSE.txt)

---

## 1. Purpose of This File
This repository is multi-licensed. Before integrating this code into commercial, internal, or distributed software, adopting teams are expected to review the obligations of the specific license track they intend to use.

> **Legal Notice:** This `BRIEF.md` file is a plain-English compliance summary and does not replace or modify the legal text of the underlying OSI-approved licenses. It is non-binding. In the event of a conflict, the official license text in `/licenses/` governs.

---

## 2. Proprietary vs. Public Breakdown

Before choosing a track, decide whether your derived work will stay **proprietary (private)** or remain **public (open-source)**:

### 🔒 Can Be Made Proprietary (Permissive Tracks: `MIT`, `Apache-2.0`)
- You **can** use, modify, and integrate this code into closed-source, private, or commercial products.
- You **do not** have to release your own source code.
- **Your obligation:** Keep the original copyright and license notices (and document modified files + preserve `NOTICE` if using Apache 2.0).

### 🌐 Must Remain Public (Copyleft Track: `GPL-3.0-only`)
- You **cannot** turn distributed derivative works into closed-source proprietary software.
- If you distribute software containing or derived from this code, you **must** make the complete corresponding source code public under `GPL-3.0`.
- **Exception:** Purely internal use (never distributed outside your organization) does not trigger public disclosure.

---

## 3. License Track Comparison Matrix

| Obligation / Right | MIT (`MIT`) | Apache 2.0 (`Apache-2.0`) | GNU GPL v3 (`GPL-3.0-only`) |
| :--- | :--- | :--- | :--- |
| **Commercial Use** | Permitted | Permitted | Permitted |
| **Closed-Source Distribution** | Permitted | Permitted | **Prohibited** (Derivatives must be GPL-3.0) |
| **Explicit Patent Grant** | No (Implied at best) | **Yes** (Includes patent retaliation) | **Yes** (Includes patent retaliation) |
| **State Changes Required** | No | **Yes** (Document modified files) | **Yes** (State changes & dates) |
| **Attribution / Notice** | Retain copyright & license | Retain copyright, license, & `NOTICE` | Retain copyright, license, & source offer |
| **Liability / Warranty** | None (As-Is) | None (As-Is) | None (As-Is) |

---

## 4. Track-Specific Breakdown ("The Fine Print")

### Track A: MIT License
* **Best for:** Teams wanting minimal friction and maximum flexibility.
* **What you must actually do:** Include the original copyright notice and the full MIT permission notice in all copies or substantial portions of the software.
* **What you do NOT get:** An explicit patent grant or trademark rights.

### Track B: Apache License 2.0
* **Best for:** Enterprise teams requiring explicit patent protection.
* **What you must actually do:**
  1. Preserve the `LICENSE` and any `NOTICE` text file in distributions.
  2. Add prominent notices to any files you modify, stating that you changed them.
* **Watch out for:** The patent termination clause—if you sue any entity alleging this project infringes a patent, your patent licenses under Apache 2.0 for this project terminate as of the date that lawsuit is filed.
* **What you do NOT get:** Trademark rights (Section 6); the project's name and marks are not licensed.

### Track C: GNU General Public License v3.0 (only)
* **Best for:** Teams building open-source software who want every downstream copy to stay open.
* **What you must actually do:**
  1. License any distributed work that contains or is derived from this code under `GPL-3.0` as a whole.
  2. Provide the complete corresponding source code (or a written offer for it) with every binary you distribute.
  3. Mark modified files with prominent notices stating that you changed them and the relevant date.
  4. Keep all copyright notices, license notices, and the absence-of-warranty notice intact.
  5. Impose no further restrictions on recipients (no extra license terms, and installation information for consumer devices under Section 6).
* **Watch out for:** This track is GPL-3.0 **only**, not "or later." GPL-3.0 code cannot be combined with code licensed GPL-2.0-only. Starting a patent lawsuit over this code ends your rights under the license.
* **What you do NOT get:** The ability to ship closed-source derivatives, or trademark rights.

---

## 5. Internal Adoption Declaration

Adopting teams may copy this block into their own records to document which track they chose. It is a record-keeping aid, not a contract with the copyright holder.

```text
Project adopted:        Nostalgintosh Classic Computer
Source / version:       ____________________________ (commit or release)
License track chosen:   [ ] MIT   [ ] Apache-2.0   [ ] GPL-3.0-only
Intended use:           [ ] Internal only
                        [ ] Distributed, closed-source  (MIT or Apache-2.0 only)
                        [ ] Distributed, open-source
Notices retained:       [ ] Copyright and license text kept with all copies
Modified files marked:  [ ] Yes   [ ] Not applicable (MIT, or unmodified)
Reviewed by / date:     ____________________________
```

---

## 6. Project-Specific Notes

* **Earlier releases:** Versions published before this file was added were released under MIT alone. Copies of those versions remain available under the terms they were released with.
* **Not covered by these tracks:**
  * `System7-pack/Font/fonts/ChiKareGo2.ttf` and `FindersKeepers.ttf` are by Giles Booth under Creative Commons Attribution (CC-BY); credit him if you redistribute them. See `System7-pack/Font/fonts/CREDITS.txt`.
  * `System7-pack/Font/fonts/ChicagoFLF.ttf` is in the public domain; see `ChicagoFLF-LICENSE.txt`.
  * `System7-pack/Wallpapers/` holds an upscaled System 7 desktop pattern; the original pattern is Apple's.
* **Related projects:** The themes linked in the README's "Related Projects" table are not included here and are licensed by their own authors.
* **Trademarks:** Macintosh, Mac OS and System 7 are Apple trademarks. This project recreates their look and is not affiliated with Apple.
