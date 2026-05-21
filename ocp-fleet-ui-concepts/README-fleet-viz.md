# OpenShift Fleet Intelligence Visualization

This package contains an interactive HTML visualization demonstrating how AI-powered fleet management concepts from the [ocp-fleet-mgt-poc](https://github.com/julienlim/ocp-fleet-mgt-poc/) repository can be integrated into OpenShift Console and Advanced Cluster Management UI experiences.

## Files Included

1. **`ocp-fleet-intelligence-viz.html`** - Interactive visualization app
2. **`fleet-intelligence-convergence-strategy.md`** - Detailed convergence strategy document

## Quick Start

### View the Visualization

Simply open the HTML file in your browser:

```bash
open ocp-fleet-intelligence-viz.html
# or
firefox ocp-fleet-intelligence-viz.html
# or
chrome ocp-fleet-intelligence-viz.html
```

No server required! The visualization uses CDN-hosted PatternFly CSS for authentic OpenShift Console styling.

## Features Demonstrated

### 🎯 Fleet Overview Tab
- Multi-cluster inventory with health status
- Real-time metrics dashboard (247 clusters example)
- Interactive AI-powered investigation workflow
- Cluster cards with status indicators

### 🤖 Agent Workflows Tab
- **Fleet Upgrade (Rolling Waves):** Automated upgrade planning with canary validation
- **Security Remediation:** ACS integration with CVE impact analysis
- **GitOps Drift Remediation:** Automated sync with policy gates
- CLI/API parity examples showing `oc fleet` commands

### 📋 Plan Approval Tab
- Interactive plan approval inbox
- Detailed plan visualization with blast radius estimation
- Evidence attachments (metrics, logs, ACS data)
- Separation of duties (SoD) approval workflow
- Approve/deny/request changes actions

### 🔄 UI Convergence Tab
- Side-by-side comparison: Single cluster vs. Multi-cluster patterns
- Detailed convergence strategy with design principles
- Implementation approach (4-phase plan)
- Example of converged deployment view
- Benefits analysis

### 📊 Audit & Metrics Tab
- Token usage dashboard with budget tracking
- Team-based token metering
- Recent audit events table
- Compliance features explanation
- Export capabilities for audit bundles

## Interactive Elements

The visualization includes several interactive features:

1. **Tab Navigation:** Click tabs to explore different sections
2. **"Investigate Degradation" Button:** Triggers AI investigation workflow
3. **"Approve Plan" Button:** Simulates plan approval process
4. **Cluster Cards:** Hover effects demonstrate interactivity
5. **Metric Cards:** Show trend indicators

## Design System

The visualization uses **PatternFly 5** (OpenShift Console's design system) for authentic look and feel:

- PatternFly components (buttons, tabs, cards)
- OpenShift color palette
- Red Hat typefaces (Red Hat Text, Red Hat Mono)
- Responsive grid layouts
- Accessible UI patterns

## Key Concepts Visualized

### Plan → Approve → Execute Pattern
Every operation follows this workflow:
1. **Context Gathering:** Agent or user collects evidence
2. **Plan Generation:** AI proposes or user creates change plan
3. **Human Approval:** Explicit approval with blast radius awareness
4. **Execution:** Controlled rollout with audit trail
5. **Audit Logging:** Immutable compliance records

### Convergence Strategy
The visualization demonstrates how three experiences converge:

```
OpenShift Console (single cluster)
    +
Advanced Cluster Management (multi-cluster)
    +
Fleet Intelligence (AI-powered operations)
    ↓
Unified Context-Aware Experience
```

**Key Insight:** No "separate tool" — fleet features appear as Console plugin that activates when ACM/Fleet Intelligence operators are detected.

## Architecture Highlights

### Progressive Disclosure
- **Level 0:** Standard Console (no fleet)
- **Level 1:** +ACM → Gain cluster inventory
- **Level 2:** +Fleet Intelligence → Gain AI operations

### Context Inheritance
AI sessions automatically receive:
- Current cluster context
- Visible logs/metrics
- Namespace/workload details
- Recent events

### Seamless Pivoting
Navigate fleet view → single cluster → back without context loss

## Use Cases Demonstrated

1. **Fleet Health Investigation:** AI analyzes 4 degraded clusters, proposes root cause hypothesis
2. **Fleet Upgrade:** 200-cluster rolling upgrade with canary waves
3. **Security Remediation:** Critical CVE across 47 clusters with network policy + image bump
4. **GitOps Drift:** 14 out-of-sync clusters with auto-sync vs PR options
5. **Compliance Audit:** Quarterly export with immutable logs

## CLI/API Parity

Every UI operation has equivalent CLI command:

```bash
# Investigation
oc fleet investigate --partition=prod-us --symptoms="API latency spike"

# Plan creation
oc fleet plan create --type=upgrade --version=4.16.3 --partition=prod-us

# Approval
oc fleet plan approve fi-upg-20260521-0843 --wave=1

# Audit export
oc fleet audit export --start=2026-01-01 --end=2026-03-31 --format=signed-bundle
```

## Convergence Benefits

### For Users
- **Learn once, use everywhere:** Same UI patterns for 1 cluster or 1,000
- **No tool switching:** Fleet and single-cluster in same Console
- **Choose your style:** Traditional forms or AI-assisted workflows

### For Developers
- **Single codebase:** Shared components, unified testing
- **Plugin architecture:** Fleet features as Console plugin
- **API-first:** All UI operations map to REST API

### For Enterprise
- **Gradual adoption:** Console → +ACM → +Fleet Intelligence
- **No rip-and-replace:** Existing workflows unchanged
- **Unified audit:** Same compliance format across all operations

## Implementation Phases

### Phase 1: Console Plugin Foundation (Q3 2026)
- Extend plugin SDK with fleet hooks
- Ship as Console plugin
- Auto-detect ACM/Fleet operators

### Phase 2: Fleet Inventory (Q4 2026)
- Fleet tab with cluster inventory
- Cross-cluster navigation
- Manual operations only

### Phase 3: Agentic Operations (Q1 2027)
- "Ask Agent" button (opt-in)
- Plan approval workflows
- Audit trail

### Phase 4: Full Convergence (Q2 2027)
- All operations create Plans
- Contextual fleet actions
- Seamless single/fleet pivoting

## Success Metrics Visualized

The Audit & Metrics tab shows example KPIs:

- **Adoption:** Token usage trends by team
- **Efficiency:** 247 clusters managed, 95% approval rate
- **Safety:** Plan execution success tracking
- **Compliance:** Audit event history, export capabilities

## Browser Compatibility

Tested with:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

Requires JavaScript enabled (no frameworks, vanilla JS).

## Customization

The HTML is self-contained and easy to modify:

1. **Colors:** Edit CSS variables in `:root` selector
2. **Data:** Update cluster counts, metrics in HTML
3. **Workflows:** Modify plan steps in tab content sections
4. **Branding:** Change header text/logo area

## Next Steps

After reviewing the visualization:

1. **Read the strategy doc:** See `fleet-intelligence-convergence-strategy.md` for detailed implementation plan
2. **Review the POC repo:** https://github.com/julienlim/ocp-fleet-mgt-poc/
3. **Try OpenShift Console:** https://github.com/openshift/console
4. **Explore PatternFly:** https://www.patternfly.org

## Key Takeaways

1. **Fleet management doesn't need a separate UI** — extend Console with context-aware plugins
2. **AI features are opt-in** — traditional workflows remain unchanged
3. **Plans are the convergence point** — manual and AI operations use same approval flow
4. **Audit is built-in** — every operation creates immutable compliance records
5. **Progressive disclosure** — users only see capabilities they've enabled

## Questions to Explore

- How should the "Ask Agent" button appear contextually?
- When should fleet actions appear in single-cluster views?
- What blast radius indicators need refinement?
- How to balance AI suggestions vs. manual control?
- What audit granularity is needed for compliance?

## Contributing Ideas

This is a **visualization and strategy document**, not production code. Use it to:

- Discuss UI/UX patterns with design teams
- Present convergence strategy to stakeholders
- Prototype interactions before implementation
- Align on terminology and mental models

---

**Created:** 2026-05-21  
**Purpose:** Demonstrate fleet management + AI convergence into OpenShift Console  
**Based on:** https://github.com/julienlim/ocp-fleet-mgt-poc/  
**Design System:** PatternFly 5 (OpenShift Console)
