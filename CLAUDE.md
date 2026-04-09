# CLAUDE.md — Estate Manager Prototype

This is a prototype. There is no full backend. Mock all SAUL API calls using sample JSON defined as constants in `app/page.tsx`.

---

## What's Been Built

### Verify Case Details (✅ Shipped)

**Slug:** `verify_case_details` | **Task ID:** `k1`

SAUL runs automatically when the job becomes visible. The specialist opens the modal to find results already populated and verifies SAUL's output section by section.

**Flow:**
1. Job appears in To Do with a "Processing" badge — SAUL starts running automatically after a 1s delay
2. While processing: clicking the card opens the modal showing "SAUL is preparing case details for verification..."
3. When SAUL finishes: card transitions to normal To Do state, modal opens directly to REVIEW
4. REVIEW renders five KB-mapped sections, each with a status control (Confirmed / Corrected / Unknown where allowed):
   - **T5 Form Sequence** — forms used (DE-111, DE-160, DE-161), steps, deviations
   - **T6 County Logistics** — court name, address, phone, hours, e-filing, payment, fees
   - **T8 Pathway + Duration** — pathway used, opened/closed dates, actual duration in days
   - **T9 Deadline Observations** — observed deadlines with met/missed status and day delta
   - **T1/T2/T3/T4/T7 Observations** — specialist-confirmed notes on threshold, eligibility, transfer mechanisms, counting, fees
5. Specialist marks each section Confirmed, Corrected (requires a reason), or Unknown (T6 and observations only)
6. "Approve and stage" button is disabled until T5, T8, T9 are resolved and all corrected sections have reasons
7. Clicks "Approve and stage" → writes in-memory staging payload → 2s success state → modal closes → job moves to Completed

**Failure state:** 10% random failure rate for demo. Card shows "Error" badge. Modal shows error message + "Retry" button.

**No job sequencing:** `k1` is the only legal job. Approval marks it Completed with no downstream jobs.

---

## Codebase at a Glance

| | |
|---|---|
| **Framework** | Next.js (App Router), single `app/page.tsx` file, `'use client'` |
| **Styling** | Tailwind CSS v4, hardcoded hex colors throughout (see palette below) |
| **UI Library** | shadcn/ui — only `Button` (`components/ui/button.tsx`) and `Input` (`components/ui/input.tsx`) |
| **Icons** | Lucide React |
| **State** | React `useState` only — no Redux, no Context |
| **Dev server** | `npx next dev` |

**Color palette:**
- Dark: `#1a1a2e`, `#3d3d3d`, `#2d2d4e`
- Muted text: `#6b675f`, `#9b9b9b`
- Borders: `#e5e5e5`, `#d0d0d0`, `#f0f0f0`
- Light bg: `#f8f7f5`, `#fafafa`
- Accent purple: `#7c6fc4`, `#5a4fa0`

**Modal pattern** (used throughout — no Radix Dialog):
```tsx
<div className="fixed inset-0 z-50 flex items-center justify-center bg-black/40 p-4" onClick={closeModal}>
  <div className="bg-white rounded-xl shadow-2xl w-full max-w-5xl max-h-[90vh] flex flex-col overflow-hidden"
       onClick={e => e.stopPropagation()}>
    {/* header | body (left panel + right sidebar) | footer */}
  </div>
</div>
```

---

## Key Files

| File | What it contains |
|---|---|
| `app/page.tsx` | Entire app — all components, state, modals, data |
| `components/ui/button.tsx` | shadcn Button with CVA variants |
| `components/ui/input.tsx` | shadcn Input |
| `verify-case-details-agent-pack/01_product_and_scope.md` | Product objective, constraints, non-goals |
| `verify-case-details-agent-pack/02_feature_spec_verify_case_details.md` | Full modal flow spec, states, validation rules |
| `verify-case-details-agent-pack/03_mock_data_contracts.md` | `SAUL_VERIFY_CASE_DETAILS_RESPONSE` shape + staging payload contract |
| `verify-case-details-agent-pack/04_prompt_for_claude_or_cursor.md` | Prompt used to implement the feature |
| `verify-case-details-agent-pack/05_repo_pruning_instructions.md` | Instructions used to remove old legal flows |

---

## Jobs Board Data Model

Tasks are defined in the `JOBS_BOARD_TASKS` array (top of `app/page.tsx`):

```typescript
{
  id: string           // "k1", "c1", "c2", "c3"
  slug: string         // used to conditionally render custom modal UIs
  title: string
  assignee: string
  assigneeEmail: string
  reviewer: string
  createdAt: string
  updatedAt: string
  status: "todo" | "in-progress" | "awaiting-review" | "completed"
  priority: string
  jobVersion: number
  jobId: string
  steps: { done: number; total: number }
  description: string
  stepItems: Array<{ id: number; text: string }>
}
```

**Current tasks:**
- `k1` — `verify_case_details` — visible on load, auto-runs SAUL
- `c1–c3` — completed tasks (generic, no custom modal UI)

---

## Auto-Run Pattern

SAUL runs automatically when a job becomes visible. The card shows a "Processing" badge while running. State machine: `PROCESSING → REVIEW → APPROVED` (no IDLE state — SAUL always starts immediately).

```typescript
// Task processing state — separate from task visibility/status
const [taskProcessing, setTaskProcessing] = useState<Record<string, boolean>>({ k1: true })
const [taskError, setTaskError] = useState<Record<string, string | null>>({})

// Auto-start on mount
useEffect(() => {
  if (saulStartedRef.current.has("k1")) return
  saulStartedRef.current.add("k1")
  const timer = setTimeout(() => startSaulForTask("k1"), 1000)
  return () => clearTimeout(timer)
}, [])

const startSaulForTask = (taskId: string) => {
  setTaskProcessing(prev => ({ ...prev, [taskId]: true }))
  setTaskError(prev => ({ ...prev, [taskId]: null }))
  setTimeout(() => {
    if (Math.random() < 0.1) {
      setTaskError(prev => ({ ...prev, [taskId]: SAUL_ERROR_MESSAGES[taskId] ?? "An unexpected error occurred." }))
      setTaskProcessing(prev => ({ ...prev, [taskId]: false }))
    } else {
      if (taskId === "k1") setVerifyCaseData(SAUL_VERIFY_CASE_DETAILS_RESPONSE)
      setTaskProcessing(prev => ({ ...prev, [taskId]: false }))
    }
  }, 2500)
}
```

**Card badge logic:**
- `taskProcessing[id] === true` → show "Processing" badge (amber/gray)
- `taskError[id]` → show "Error" badge (red)
- Otherwise → normal card

**Modal open behavior:**
- If `taskProcessing[id]` → open to processing state with job-specific message
- If `taskError[id]` → open to error state with message + Retry button
- Otherwise → open directly to REVIEW state

---

## State Variables (legal job)

```typescript
const [taskProcessing, setTaskProcessing] = useState<Record<string, boolean>>({ k1: true })
const [taskError, setTaskError] = useState<Record<string, string | null>>({})
const [taskVisibility, setTaskVisibility] = useState<Record<string, boolean>>({})
const [taskStatuses, setTaskStatuses] = useState<Record<string, string>>({})
const [verifyCaseData, setVerifyCaseData] = useState<typeof SAUL_VERIFY_CASE_DETAILS_RESPONSE | null>(null)
const [verifyCaseApproved, setVerifyCaseApproved] = useState(false)
const [fieldStatuses, setFieldStatuses] = useState<Record<string, "confirmed" | "corrected" | "unknown">>({})
const [correctionReasons, setCorrectionReasons] = useState<Record<string, string>>({})
const [stagedPayloads, setStagedPayloads] = useState<any[]>([])
```

**Section keys used in `fieldStatuses` and `correctionReasons`:**
- `"t5"` — T5 Form Sequence (required; Unknown not allowed)
- `"t6"` — T6 County Logistics (optional; Unknown allowed)
- `"t8"` — T8 Pathway + Duration (required; Unknown not allowed)
- `"t9"` — T9 Deadline Observations (required; Unknown not allowed)
- `"obs"` — T1/T2/T3/T4/T7 Observations (optional; Unknown allowed)

---

## Approval Handler + Staging Payload

```typescript
const handleApproveVerifyCaseDetails = () => {
  const payload = {
    estate_id: "estate_001",
    job_slug: "verify_case_details",
    data_status: "UNVERIFIED",   // never promoted — prototype only
    captured_by: "specialist_123",
    captured_at: new Date().toISOString(),
    jurisdiction: { state: "CA", county: "Alameda" },
    kb_rows: [
      { table: "T5", row_data: verifyCaseData?.sections.t5_form_sequence ?? {} },
      { table: "T6", row_data: verifyCaseData?.sections.t6_county_logistics ?? {} },
      { table: "T8", row_data: verifyCaseData?.sections.t8_pathway ?? {} },
      { table: "T9", row_data: verifyCaseData?.sections.t9_deadlines ?? {} },
      { table: "T1", row_data: { observation: verifyCaseData?.sections.t1_t4_t7_observations.t1_threshold_observed } },
      { table: "T2", row_data: { observation: verifyCaseData?.sections.t1_t4_t7_observations.t2_eligibility_observed } },
      { table: "T3", row_data: { observation: verifyCaseData?.sections.t1_t4_t7_observations.t3_transfer_mechanisms_used } },
      { table: "T4", row_data: { observation: verifyCaseData?.sections.t1_t4_t7_observations.t4_counting_observations } },
      { table: "T7", row_data: { observation: verifyCaseData?.sections.t1_t4_t7_observations.t7_fee_observations } },
    ],
  }
  setStagedPayloads(prev => [...prev, payload])  // in-memory only
  setVerifyCaseApproved(true)
  setTimeout(() => {
    setTaskModalOpen(false)
    setVerifyCaseApproved(false)
    setTaskStatuses(prev => ({ ...prev, k1: "completed" }))
  }, 2000)
}
```

**Approval button disabled when:**
- T5, T8, or T9 section has no status set (`fieldStatuses` key missing)
- Any section with status `"corrected"` has an empty `correctionReasons` entry

---

## SAUL Mock Constant

Defined immediately after `JOBS_BOARD_TASKS` in `app/page.tsx`:

```typescript
const SAUL_VERIFY_CASE_DETAILS_RESPONSE = {
  estate_id: "estate_001",
  jurisdiction: { state: "CA", county: "Alameda" },
  sections: {
    t5_form_sequence: {
      forms: [
        { form: "DE-111", step: 1, status: "prepared" },
        { form: "DE-160", step: 2, status: "filed" },
        { form: "DE-161", step: 3, status: "served" },
      ],
      deviations: ["Notice served 2 days after plan due to clerk backlog"],
    },
    t6_county_logistics: {
      court_name: "Alameda County Superior Court - Probate",
      address: "1225 Fallon St, Oakland, CA",
      phone: "(510) 891-6000",
      hours: "Mon-Fri 8:30a-3:00p",
      efiling_available: true,
      efiling_method: "Tyler",
      payment_methods: ["Card", "Check"],
      approx_fees_paid_usd: 465,
    },
    t8_pathway: {
      pathway_used: "PROBATE_INDEPENDENT_ADMINISTRATION",
      opened_at: "2025-02-10",
      closed_at: "2026-03-28",
      actual_duration_days: 411,
    },
    t9_deadlines: {
      observed: [
        { deadline: "Lodge will", status: "missed", days_delta: 12 },
        { deadline: "Notice to heirs", status: "met", days_delta: 0 },
      ],
    },
    t1_t4_t7_observations: {
      t1_threshold_observed: "SEA threshold exceeded",
      t2_eligibility_observed: "No surviving spouse",
      t3_transfer_mechanisms_used: ["POD_TOD", "TRUST", "PROBATE"],
      t4_counting_observations: "Joint tenancy home excluded from probate count",
      t7_fee_observations: "No filing fee waiver",
    },
  },
}
```

---

## Prototype Conventions

- No real API calls, no real auth, no real state persistence
- SAUL auto-runs on task visibility — no manual trigger buttons
- 10% random failure rate on all SAUL calls for demo purposes
- 1s delay before SAUL starts, 2.5s processing delay
- Approval writes staging payload to `stagedPayloads` state (in-memory only — `data_status: "UNVERIFIED"`)
- All state in `EstateManagementPage` via `useState` + `useEffect` (mount-time auto-start for `k1`)
- Field statuses are per-section (not per individual field within a section)
- The `openTaskModal` function resets `verifyCaseApproved`, `fieldStatuses`, and `correctionReasons` on each open

---

## Adding a New Legal Job

To add another SAUL job alongside or after `k1`:

1. Add a task entry to `JOBS_BOARD_TASKS` with a unique `id` and `slug`.
2. Add its mock response constant after `SAUL_VERIFY_CASE_DETAILS_RESPONSE`.
3. Add state variables for its data and approval flag.
4. Add the error message to `SAUL_ERROR_MESSAGES`.
5. Add a branch in `startSaulForTask` to set its data on success.
6. If it should appear after `k1` is approved, update `handleApproveVerifyCaseDetails` to call `setTaskVisibility` and `startSaulForTask` for the new task ID.
7. Add a `task.slug === "your_new_slug"` branch in the modal body and footer.
8. Update `openTaskModal` to reset any new state on open.
