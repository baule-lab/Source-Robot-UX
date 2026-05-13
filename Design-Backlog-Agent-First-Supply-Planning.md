# Design Backlog — Agent-First Supply Planning
**Vision**: User chỉ cần prompt. AI Orchestrator decompose → execute end-to-end → user approve checkpoints.
**Mode mapping**: Mode 4 Orchestrator (chính) + Mode 5 Autonomous (background) + Mode 2 Co-pilot (fallback).
**Tổng**: 12 Epic × ~5 design task = ~60 task. Priority P0 (MVP, 8 tuần) → P1 (V1.1) → P2 (V2).

---

## Mục lục Epic

| # | Epic | Mô tả ngắn | Priority |
|---|---|---|---|
| E1 | Agent Workspace — Landing & Prompt Entry | Màn hình mở đầu thay dashboard, focus vào prompt | P0 |
| E2 | Prompt Refinement & Intent Confirmation | Agent xác nhận hiểu đúng ý user trước khi chạy | P0 |
| E3 | Execution Plan Preview | Agent show "tôi sẽ làm 5 bước này", user duyệt | P0 |
| E4 | Live Execution View | Realtime stream agent đang làm gì | P0 |
| E5 | Approval Checkpoints | Modal yêu cầu user quyết định ở điểm critical | P0 |
| E6 | Result Presentation | Output cuối: plan, KPI delta, change summary | P0 |
| E7 | Override & Refinement | User edit / re-prompt / re-run từ điểm bất kỳ | P0 |
| E8 | Trust UI & Explanation | Confidence, driver chain, alternatives | P0 |
| E9 | Multi-agent Coordination View | Khi nhiều sub-agent chạy đồng thời | P1 |
| E10 | Audit & History | Timeline mọi action, replay, export | P1 |
| E11 | Settings & Guardrails | Trust level, threshold, kill switch | P1 |
| E12 | Onboarding & First-run | Tutorial + sample prompt gallery | P2 |

---

## E1 — Agent Workspace (Landing & Prompt Entry)
**Mục tiêu UX**: User mở app lên thấy ngay ô prompt + lịch sử agent activity. KHÔNG phải pivot table.
**Reference platforms**: Linear (Inbox), Notion AI homepage, ChatGPT new chat, Cursor IDE landing, Salesforce Agentforce home.

### Tasks

- [ ] **E1.1** — Hero prompt input
  - States: empty / focused / typing / submitting / disabled (agent busy)
  - Variants: voice input icon, attach file, slash command (`/plan`, `/exception`, `/simulate`)
  - Width: 720–840px center, max-height 5 dòng auto-grow

- [ ] **E1.2** — Quick action chips (dưới prompt)
  - 4–6 chip: "Tạo plan tuần", "Giải quyết exception hôm nay", "Simulate scenario", "Daily digest", "Run MRP"
  - Click = pre-fill prompt với template

- [ ] **E1.3** — Recent agent activity feed (cột trái hoặc dưới hero)
  - Card mỗi item: thumbnail icon, agent action title, timestamp, status (running/done/needs-approval)
  - Empty state: "Chưa có hoạt động. Thử prompt đầu tiên?"
  - Pagination / infinite scroll

- [ ] **E1.4** — Saved prompts / Personal templates (sidebar)
  - User pin prompt hay dùng
  - Drag-drop để reorder
  - Share template với team (P1)

- [ ] **E1.5** — Workspace switcher (top bar)
  - Switch giữa workspace cá nhân / team / role-based (Supply Planner / Demand Planner)

- [ ] **E1.6** — Suggested prompts (contextual)
  - Dựa trên thời điểm trong cycle (vd: đầu tuần gợi ý "Review plan W23"), exception pending, etc.

---

## E2 — Prompt Refinement & Intent Confirmation
**Mục tiêu UX**: Agent confirm đã hiểu đúng trước khi chạy — tránh chạy sai lãng phí compute + tránh hậu quả nghiệp vụ.
**Reference platforms**: Cursor "Ask before edit", ChatGPT clarifying questions, Claude artifact preview, GitHub Copilot Chat.

### Tasks

- [ ] **E2.1** — Intent detection card
  - Sau khi user submit prompt, hiển thị "Tôi hiểu bạn muốn: [bullet 2–3 dòng]"
  - 2 button: Confirm / Refine

- [ ] **E2.2** — Missing parameter modal
  - Khi prompt thiếu thông tin (vd: không nói factory nào)
  - Form input ngắn: chọn factory, time range, scope
  - Pre-select smart default + cho phép override

- [ ] **E2.3** — Ambiguous prompt UI
  - Khi prompt có nhiều cách hiểu, show 2–3 interpretation card
  - User chọn 1 hoặc nhập lại

- [ ] **E2.4** — Permission / scope warning
  - Khi prompt yêu cầu action ngoài permission của user
  - "Hành động này cần approval của Manager. Tiếp tục?"

- [ ] **E2.5** — Slash command auto-complete
  - Gõ `/` → menu các action: /plan, /exception, /pr, /reconcile
  - Mỗi command có template prompt

---

## E3 — Execution Plan Preview (Pre-execution)
**Mục tiêu UX**: Trước khi chạy, agent show "tôi sẽ làm các bước này" để user duyệt. Tránh black-box.
**Reference platforms**: Anthropic Computer Use plan preview, Devin AI execution plan, n8n workflow preview, Zapier multi-step zap, Cursor agent plan.

### Tasks

- [ ] **E3.1** — Plan decomposition card
  - Numbered list of steps agent sẽ làm (3–10 bước)
  - Mỗi step: title, estimated time, tool/data source, output preview
  - Indent nested steps (sub-tasks)

- [ ] **E3.2** — Edit plan inline
  - User có thể: skip step, reorder, add custom step, change parameter
  - Save edit as template

- [ ] **E3.3** — Tools & data source preview
  - Icon row: "Agent sẽ đọc: ERP, Master Data, Capacity DB" + "Sẽ ghi: Production Plan, Notify Production Planner"
  - Click icon = xem chi tiết permission

- [ ] **E3.4** — Confidence + Risk indicator (per plan)
  - Overall confidence của agent với plan này
  - Risk badge nếu có step không thể rollback (vd: gửi PR external)

- [ ] **E3.5** — Run / Dry-run / Cancel buttons
  - Run: chạy thật
  - Dry-run: simulate, không touch master data (P1)
  - Cancel: huỷ, quay về workspace

- [ ] **E3.6** — Estimated cost / time badge
  - "Ước tính 2 phút, ~$0.30 token"
  - Cho user biết để quyết định

---

## E4 — Live Execution View
**Mục tiêu UX**: User xem realtime agent đang làm gì. Cảm giác minh bạch + có thể can thiệp.
**Reference platforms**: GitHub Actions live log, Vercel deployment, Devin live workspace, Cursor agent terminal, Cypress test runner.

### Tasks

- [ ] **E4.1** — Step progress timeline (chính)
  - Vertical list các step, mỗi step có status icon: pending / running / done / error / waiting-approval
  - Current step expand với detail
  - Click step = xem output

- [ ] **E4.2** — Streaming text panel
  - Real-time text từ agent: "Đang lấy Net Req cho MGP... Xong (1.2s). Đang check capacity..."
  - Auto-scroll với pause option

- [ ] **E4.3** — Intermediate output preview
  - Sau mỗi step, show snippet output (vd: bảng Net Req với 5 dòng đầu)
  - Click = mở full view trong panel bên phải

- [ ] **E4.4** — Control bar (sticky bottom)
  - Pause / Resume / Skip current step / Cancel all
  - Confirm dialog khi Cancel

- [ ] **E4.5** — Tool call visualization
  - Khi agent gọi tool/API, show card: "Calling: get_net_requirement(factory='MGP', week='W23')"
  - Status: success / failed (with retry button)

- [ ] **E4.6** — Multi-agent thread (nếu có sub-agent)
  - Indent sub-agent activity dưới parent agent
  - Visual: tree structure hoặc swim lane

- [ ] **E4.7** — Loading skeleton + error states
  - Network failure, timeout, agent stuck → clear messaging + recovery action

---

## E5 — Approval Checkpoints
**Mục tiêu UX**: Tại điểm critical, agent dừng, show "tôi định làm X — bạn duyệt?". User quyết định nhanh.
**Reference platforms**: Stripe approval modal, GitHub PR review, Linear merge confirmation, AWS IAM permission boundary, Salesforce Approval Process.

### Tasks

- [ ] **E5.1** — Checkpoint modal (chính)
  - Header: "Cần bạn duyệt: [action title]"
  - Body: agent proposal + impact summary (3 line: what / why / impact)
  - Footer: Approve / Edit / Reject + comment box

- [ ] **E5.2** — Impact / risk summary card
  - KPI delta dự kiến (DR +4.2%, DIO -0.8d)
  - Affected entities (5 SKU, 2 DC, 1 factory)
  - Cost / risk badge (low/medium/high)

- [ ] **E5.3** — Why panel (expandable trong modal)
  - Driver breakdown: vì sao agent đề xuất action này
  - Data sources cited
  - Alternative options agent đã xem xét nhưng không chọn

- [ ] **E5.4** — Inline edit before approve
  - User chỉnh số / parameter trước khi click Approve
  - Live recalc impact

- [ ] **E5.5** — Reject with reason
  - Khi reject, force chọn reason (dropdown): wrong data / wrong logic / wrong timing / other
  - Reason feeds back vào agent learning

- [ ] **E5.6** — Bulk approval (nhiều checkpoint cùng lúc)
  - Khi agent có 5+ checkpoint tương tự, gom thành 1 list để approve hàng loạt
  - "Approve all" với caveat warning

- [ ] **E5.7** — Auto-approve rules
  - User set rule "auto approve nếu impact < X"
  - Settings page (E11)

---

## E6 — Result Presentation
**Mục tiêu UX**: Sau khi agent done, show kết quả rõ, scannable, drill-down dễ.
**Reference platforms**: Notion AI summary, Linear cycle review, Vercel deploy preview, Hex notebook output, Tableau Pulse digest.

### Tasks

- [ ] **E6.1** — Result summary card (top)
  - Headline: "Plan W23 đã tạo. Submit ready."
  - 4 KPI delta tiles: DR, DIO, OEE, Total Quantity
  - Total time + token cost (audit)

- [ ] **E6.2** — Change summary
  - List 5–10 thay đổi quan trọng nhất
  - Before/After cho mỗi thay đổi
  - Click = drill xuống detail

- [ ] **E6.3** — Tabs: Plan / Changes / Validation / Audit
  - Plan: bảng plan đầy đủ (read-only)
  - Changes: diff với plan cũ
  - Validation: warning/error
  - Audit: timeline đầy đủ

- [ ] **E6.4** — Drill-down panel (right side)
  - Click bất kỳ cell/item = panel mở với "Why this number" + data lineage

- [ ] **E6.5** — Export & Share
  - Export Excel / PDF
  - Share link tới teammate
  - Save as scenario

- [ ] **E6.6** — Next step suggestions
  - "Bạn có thể: Submit / Edit / Compare with last week / Create scenario"
  - Card với CTA rõ

---

## E7 — Override & Refinement
**Mục tiêu UX**: Sau khi xem result, user muốn chỉnh — vẫn dùng agent, không phải fall back về manual.
**Reference platforms**: Cursor "re-roll", Midjourney variations, ChatGPT "regenerate", Notion AI continue, Figma AI suggestion.

### Tasks

- [ ] **E7.1** — Inline edit cell với agent context
  - Click cell trong result table = edit mode
  - Agent gợi ý alternative value
  - Save = trigger downstream recalc

- [ ] **E7.2** — "Re-run from here" button
  - User edit 1 cell → button xuất hiện "Re-run downstream steps?"
  - Agent chạy lại từ step bị ảnh hưởng

- [ ] **E7.3** — Re-prompt with adjustment
  - Sticky input ở bottom: "Bạn muốn điều chỉnh gì?"
  - Vd: "Tăng output line B 20%", "Loại bỏ SKU X khỏi plan"
  - Agent chạy delta plan

- [ ] **E7.4** — Compare scenarios side-by-side
  - User tạo 2–3 scenario song song
  - Split view với delta highlight

- [ ] **E7.5** — Revert / Undo per step
  - Undo single step thay vì undo cả plan
  - History stack rõ

- [ ] **E7.6** — Feedback loop after override
  - Sau khi user override, hỏi "Lý do?" để agent học
  - Tag categorize: wrong data / business judgment / personal preference

---

## E8 — Trust UI & Explanation
**Mục tiêu UX**: User tin agent dựa trên evidence, không phải mù quáng. Áp dụng 3P (Performance/Process/Purpose) từ Lee & See (2004).
**Reference platforms**: Tableau Pulse explain, Hex Magic reasoning, Perplexity citations, Anthropic Claude reasoning panel, Microsoft Copilot grounding.

### Tasks

- [ ] **E8.1** — Confidence indicator (per decision)
  - Color + label: High (xanh) / Medium (vàng) / Low (cam)
  - Hover = lý do confidence này (vd: "pattern lặp 8/10 tuần gần nhất")
  - KHÔNG dùng % trần (vd: "95% confidence" không context)

- [ ] **E8.2** — Driver chain visualization
  - Sankey / tree diagram show nguyên nhân → kết quả
  - Vd: Demand spike → Net Req tăng → Production tăng → Capacity overload warning

- [ ] **E8.3** — Data source citations
  - Mỗi number có badge nguồn: "from ERP at 14:23" / "from Master Data v3.1"
  - Click = mở source viewer

- [ ] **E8.4** — Alternative considered list
  - "Agent xem xét 3 option, chọn option 2 vì..."
  - Show 2 option còn lại với lý do bị loại

- [ ] **E8.5** — Historical accuracy widget
  - "Trong 30 ngày qua, đề xuất tương tự đúng 87%"
  - Click = mở dashboard accuracy chi tiết

- [ ] **E8.6** — Limitation disclosure
  - Agent chủ động flag: "Tôi không biết Tết Nguyên Đán, dự báo tuần đó độ tin cậy thấp"
  - Banner trên result

- [ ] **E8.7** — Replay reasoning step-by-step
  - "Show me how you got here" → unfold các logic step

---

## E9 — Multi-agent Coordination View
**Mục tiêu UX**: Khi 1 prompt trigger nhiều sub-agent (vd: Demand agent + Supply agent + MRP agent), user cần view tổng để hiểu.
**Reference platforms**: Temporal workflow UI, Airflow DAG view, n8n nodes, Devin team view, AutoGen Studio.

### Tasks

- [ ] **E9.1** — Agent orchestration map (DAG)
  - Visual graph các agent + dependency
  - Status per agent: pending / running / done / failed

- [ ] **E9.2** — Sub-agent activity panel
  - Click 1 agent trong DAG = panel xem hoạt động chi tiết
  - Log streaming per agent

- [ ] **E9.3** — Conflict resolution UI
  - Khi 2 agent đề xuất conflict (vd: Supply muốn tăng, Production không có capacity)
  - Modal show conflict + recommendation từ orchestrator

- [ ] **E9.4** — Resource utilization panel
  - Bao nhiêu sub-agent running, total token cost, throughput
  - For ops team monitor

- [ ] **E9.5** — Agent role identity
  - Mỗi agent có icon, color, role name rõ (vd: "Supply Agent", "MRP Agent")
  - Consistent across screens

---

## E10 — Audit & History
**Mục tiêu UX**: Mọi action có log đầy đủ, có thể truy ngược, replay, export cho audit.
**Reference platforms**: Stripe Dashboard logs, AWS CloudTrail, Datadog audit log, Linear changelog, Splunk timeline.

### Tasks

- [ ] **E10.1** — Activity timeline (chính)
  - Chronological list mọi action: agent + human
  - Filter: actor (agent/user), action type, time range
  - Search

- [ ] **E10.2** — Detail drawer per action
  - Click action = drawer mở: full payload, before/after, related actions

- [ ] **E10.3** — Replay execution
  - Replay button: re-run agent với cùng input, xem có ra cùng output không
  - Cho debugging + audit

- [ ] **E10.4** — Export audit report
  - PDF + CSV với watermark + signature
  - Date range chooser

- [ ] **E10.5** — Diff view (plan version comparison)
  - Compare 2 version bất kỳ
  - Highlight thay đổi

- [ ] **E10.6** — Action attribution
  - Mỗi action có actor badge: user avatar + role / agent icon + mode
  - "Submitted by: Agent (Mode 3 Specialist) — Approved by: Lê Chu Báu"

---

## E11 — Settings & Guardrails
**Mục tiêu UX**: User/Admin config mức độ tự chủ của agent theo task type. Có kill switch.
**Reference platforms**: AWS IAM policy, Stripe Radar rules, Vercel deployment protection, Salesforce permission set, GitHub branch protection.

### Tasks

- [ ] **E11.1** — Trust level matrix (chính)
  - Table: Task type × Mode (Off / Advisor / Co-pilot / Specialist / Orchestrator)
  - User set per task type
  - Default = conservative

- [ ] **E11.2** — Threshold configuration
  - Per task: auto-approve nếu impact < X, value < Y, confidence > Z
  - Input form với validation

- [ ] **E11.3** — Bounded scope definition
  - Agent chỉ được phép act trong: factory list / SKU category / value range
  - Multi-select + range slider

- [ ] **E11.4** — Kill switch (global)
  - Big red button: "Stop all agents now"
  - Confirm 2 step
  - Show impact (X agent đang chạy, sẽ bị huỷ)

- [ ] **E11.5** — Per-agent on/off toggle
  - List các agent đang deployed
  - Toggle individual

- [ ] **E11.6** — Notification preference
  - Khi agent làm gì → notify ai (in-app / email / Slack)
  - Per role + per severity

- [ ] **E11.7** — Audit retention policy
  - Bao lâu giữ log
  - Compliance settings

---

## E12 — Onboarding & First-run
**Mục tiêu UX**: First-time user hiểu nhanh agent có thể làm gì + có niềm tin để thử.
**Reference platforms**: Linear onboarding, Notion templates, ChatGPT example prompts, Cursor tutorial, Superhuman tutorial.

### Tasks

- [ ] **E12.1** — Welcome screen
  - 3 step: "Đây là agent / Agent có thể làm X / Thử prompt đầu tiên"
  - Skip option

- [ ] **E12.2** — Sample prompt gallery
  - 12–20 sample prompt theo role (Supply / Demand / Production)
  - Categorize + searchable
  - Click = try ngay

- [ ] **E12.3** — Capability tour (interactive)
  - Highlight UI element + tooltip
  - Pause-able, resumable

- [ ] **E12.4** — Trust setup wizard
  - "Bạn muốn agent autonomy mức nào?" — Conservative / Balanced / Aggressive
  - Maps tới preset trong E11

- [ ] **E12.5** — First success celebration
  - Sau khi user complete first prompt → confetti + tip "Next: thử Y"

- [ ] **E12.6** — Help & docs always-available
  - "?" icon top-right → mở docs panel
  - Search docs + watch videos

---

## Cross-cutting Design Tasks

### Component Library
- [ ] **X1** — Agent message bubble component (variants: thinking / output / error / approval-request)
- [ ] **X2** — Streaming text component (typewriter effect)
- [ ] **X3** — Confidence badge component (3 size, 4 color)
- [ ] **X4** — Tool-call card component
- [ ] **X5** — Diff view component (cell-level, row-level)
- [ ] **X6** — Approval button group (Approve / Edit / Reject)
- [ ] **X7** — Step timeline component (vertical + horizontal variant)

### Interaction Patterns
- [ ] **X8** — Keyboard shortcuts spec (⌘K open prompt, ⌘Enter submit, Esc cancel, ⌘Z undo)
- [ ] **X9** — Voice input UX (mic button + waveform + transcription)
- [ ] **X10** — Drag-drop file attach (Excel, image, doc)

### Responsive & Accessibility
- [ ] **X11** — Mobile responsive (chỉ view, không edit) — P2
- [ ] **X12** — Dark mode tokens
- [ ] **X13** — Screen reader / keyboard navigation
- [ ] **X14** — i18n: VN + EN

### Error & Edge States
- [ ] **X15** — Agent timeout / stuck state
- [ ] **X16** — Network failure recovery
- [ ] **X17** — Permission denied state
- [ ] **X18** — Quota exceeded (token / API call limit)
- [ ] **X19** — Master data missing → blocker UI

---

## Đề xuất Sprint Plan (8 tuần MVP)

### Sprint 1 (Tuần 1–2): Foundation
- E1 (Workspace landing) — full
- E2.1, E2.2 (intent detection + missing param)
- X1, X3, X6 (component library cơ bản)

### Sprint 2 (Tuần 3–4): Execution Flow
- E3 (Plan preview) — full
- E4.1, E4.2, E4.4 (live execution core)
- X2, X4, X7 (streaming + tool call + timeline)

### Sprint 3 (Tuần 5–6): Approval & Result
- E5 (Checkpoints) — full
- E6 (Result) — full
- X5 (diff view)

### Sprint 4 (Tuần 7–8): Trust & Override
- E7 (Override) — full
- E8 (Trust UI) — full
- X8 (keyboard shortcuts)
- Error states (X15–X19)

### V1.1 (Tháng 3–4): Power features
- E9, E10, E11

### V2 (Tháng 5–6): Polish
- E12 (Onboarding)
- X9, X10, X11–X14 (voice, mobile, a11y, i18n)

---

## Definition of Done — Mỗi design task

Mỗi task được coi là "done" khi có:
1. Figma file với tất cả state (default / hover / focus / disabled / loading / error / empty)
2. Component spec: padding, color token, typography token
3. Interaction note: animation timing, transition trigger
4. Accessibility note: keyboard nav, ARIA label
5. Variant matrix (size, color, state) nếu là component
6. Review với 1 dev + 1 PM
7. Handoff link cho dev (Figma Dev Mode)

---

## Reference Master List

**Agent-first products tham khảo trực tiếp:**
- Devin AI (Cognition Labs) — autonomous coding agent
- Cursor — inline AI edit + agent mode
- Anthropic Claude Computer Use — bounded GUI agent
- Salesforce Agentforce — enterprise agent platform
- Microsoft Copilot Studio — agent builder + governance
- OpenAI ChatGPT with Tools — multi-tool agent
- Linear "Asks" — AI triage

**Workflow / Orchestration:**
- n8n, Zapier, Temporal, Airflow

**Trust + Explainability:**
- Tableau Pulse, Hex Magic, Perplexity citations

**Supply Chain context:**
- Kinaxis RapidResponse Maestro AI Agent
- o9 Solutions AI Knowledge Graph
- SAP Joule (Supply Chain assistant)
- Blue Yonder Cognitive Planning

**Design system inspiration:**
- Vercel Geist
- Linear design system
- Stripe Connect UI
- Notion / Notion AI

---

**Tổng tasks**: 60 design task + 19 cross-cutting = ~79 tasks.
**Estimated**: 8 tuần MVP + 8 tuần V1.1/V2.
**Team size**: 1 Lead Designer + 1 Junior + design system support.
