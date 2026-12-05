# Governed AI Meeting-to-Action Tracker
**Role:** Project Manager & Workflow Architect | **Stack:** Python, Gemini API, Pydantic, Pandas, ipywidgets

[![Open In Colab](https://google.com)](https://colab.research.google.com/github/kurtisbradley254-dot/Governed-Ai-Meeting-Tracker/blob/main/Governed_Meeting_Action_Tracker.ipynb)
)

## 1. Business Problem
Unstructured meeting transcripts often lead to missed action items, ambiguous task ownership, and data privacy risks when raw notes containing sensitive employee or vendor information are pasted into external AI tools.

## 2. Solution & Governance Architecture
Designed and built an end-to-end governed extraction workflow that converts messy meeting transcripts into audit-ready project tasks while enforcing four deterministic safeguards:

| Safeguard / Guardrail | Implementation | Verified Result |
| :--- | :--- | :--- |
| **1. Pre-Call PII Redaction** | Regex sanitization strips emails, phone numbers, and SSNs prior to LLM inference. | 100% of injected PII masked before leaving the local runtime. |
| **2. API Resilience & Fallback** | Automated retry loop with model fallback across Gemini models during traffic spikes. | Prevented workflow downtime when primary model returned a 503 error. |
| **3. Strict Schema & Confidence Routing** | Pydantic JSON schema prohibits guessing vague owners (`UNASSIGNED`) or dates (`TBD`) and flags items below `0.80` confidence. | Flagged 2/4 ambiguous tasks (`0.40` and `0.30` confidence) for PM review. |
| **4. Human-in-the-Loop (HITL) Gate** | Interactive `ipywidgets` dashboard requires explicit PM approval or owner override before exporting. | Logged human owner override (`UNASSIGNED` → `Sarah`) and rejected low-confidence task (`0.30`) in `governance_audit_log.csv`. |

## 3. Repository Deliverables
* `Governed_Meeting_Action_Tracker.ipynb` — Full interactive Google Colab pipeline.
* `approved_action_items.csv` — Clean, human-approved action items ready for tracker import.
* `governance_audit_log.csv` — Complete compliance audit trail comparing raw AI predictions against human decisions.
## 4. Key Findings, Reasoning & Recommendations
* **Finding 1 (Privacy Exposure):** Raw meeting transcripts contained unmasked employee emails, phone numbers, and a vendor SSN that would have leaked to an external LLM endpoint without pre-call sanitization.
  * **Recommendation:** Enforce deterministic regex PII redaction prior to API inference across all automated meeting workflows.
* **Finding 2 (Ambiguous Ownership & Speculative Tasks):** Two of four extracted tasks lacked clear owners (`"somebody"`, `"someone"`) and scored below the `0.80` confidence threshold (`0.40` and `0.30`).
  * **Reasoning & Action:** Reassigned the compliance SOP update (`0.40` confidence) to **Sarah** to prevent regulatory deadline slippage, while rejecting the speculative QA load-testing check (`0.30` confidence) to keep unverified noise out of the active sprint tracker.
