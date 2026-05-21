# OpenShift Fleet Intelligence UI Convergence Strategy

## Executive Summary

This document outlines how **OpenShift Console** (single-cluster management) and **Fleet Intelligence** (AI-powered multi-cluster management) can converge into a unified, context-aware experience that serves both use cases without forcing users to learn separate tools or interfaces.

---

## Current State Analysis

### OpenShift Console (Single Cluster)
- **Purpose**: Manage one cluster at a time with rich, detailed controls
- **Strengths**: 
  - Mature PatternFly-based UI
  - Dynamic plugin SDK for extensibility
  - Deep integration with K8s API
  - Developer-friendly workflows
- **Limitations**: 
  - No native fleet awareness
  - Manual operations only
  - No cross-cluster visibility

### Advanced Cluster Management (ACM)
- **Purpose**: Multi-cluster inventory, policy governance, GitOps
- **Strengths**:
  - Hub-spoke topology
  - Policy-based governance
  - GitOps integration
- **Limitations**:
  - Separate UI from Console
  - Limited AI/agent capabilities
  - Manual at scale

### Fleet Intelligence (Proposed)
- **Purpose**: AI-powered agentic operations across fleets
- **Strengths**:
  - Plan-based automation
  - Approval workflows
  - Comprehensive audit
  - Context-aware AI assistance
- **Challenges**:
  - Risk of creating yet another separate UI
  - Potential user confusion between tools

---

## Convergence Vision: Context-Aware Adaptive UI

### Core Principle
**The same UI framework adapts based on detected cluster context, progressively revealing capabilities without overwhelming users.**

```
┌─────────────────────────────────────────────────────────────┐
│  OpenShift Console (Base Layer)                             │
│  ├─ PatternFly Components                                   │
│  ├─ Dynamic Plugin SDK                                      │
│  └─ Single Cluster Operations                               │
│                                                              │
│  + ACM Detected → Gain Multi-Cluster View                   │
│  ├─ Fleet Inventory Tab                                     │
│  ├─ Cluster Selector                                        │
│  └─ Policy Governance                                       │
│                                                              │
│  + Fleet Intelligence Detected → Gain Agentic Operations    │
│  ├─ 🤖 "Ask Agent" Contextual Actions                       │
│  ├─ Plan Approval Workflows                                 │
│  ├─ Audit & Compliance                                      │
│  └─ Token Usage Metering                                    │
└─────────────────────────────────────────────────────────────┘
```

---

## Technical Convergence Architecture

### 1. Unified Plugin SDK Extension

**Extension Points:**
```javascript
// New fleet-aware hooks for Console plugins
import { useFleetContext, useClusterSelector } from '@openshift/console-fleet-sdk';

function MyDeploymentView() {
  const { isFleetMode, currentPartition, clusters } = useFleetContext();
  
  if (isFleetMode) {
    // Render with fleet-aware actions
    return <DeploymentViewWithFleetActions clusters={clusters} />;
  }
  
  // Standard single-cluster view
  return <StandardDeploymentView />;
}
```

**New Components:**
- `<FleetClusterSelector>` - Multi-cluster picker with partition awareness
- `<PlanCard>` - Unified plan visualization (manual or AI-generated)
- `<BlastRadiusBadge>` - Risk indicator for cross-cluster operations
- `<AgentSessionPanel>` - AI interaction side panel
- `<EvidenceAttachments>` - Logs/metrics/ACS data aggregation

### 2. Backend API Convergence

**Unified Proxy Layer:**
```
Console Backend (Go/Node.js)
├─ /api/kubernetes/* → K8s API (single cluster)
├─ /api/fleet/* → Fleet Intelligence Hub API
│   ├─ /plans → Plan CRUD operations
│   ├─ /investigations → Agent sessions
│   ├─ /audit → Compliance logs
│   └─ /partitions → Fleet topology
└─ /api/acm/* → Advanced Cluster Management API
```

**Benefits:**
- Single authentication boundary
- Unified CSP (Content Security Policy) enforcement
- Consistent error handling and telemetry
- Session state shared across single/fleet contexts

### 3. Navigation & URL Structure

**Unified Routing Pattern:**
```
# Single Cluster Context (existing)
/k8s/cluster/:clusterId/ns/:namespace/deployments/:name

# Fleet Context (new, coexists)
/fleet/:partition/clusters
/fleet/:partition/plans/:planId
/fleet/:partition/audit

# Deep Linking: Fleet → Single Cluster
/fleet/prod-us/clusters/prod-us-east-042
  └─ Clicking cluster → /k8s/cluster/prod-us-east-042
     (seamless pivot to familiar Console view for that cluster)
```

**Breadcrumb Example:**
```
Fleet: prod-us > Clusters > prod-us-east-042 > Workloads > Deployments > nginx-web
└─ Click "Fleet: prod-us" → Return to fleet view
└─ Click "prod-us-east-042" → Stay in single-cluster context
```

### 4. Contextual Action Menus

**Progressive Enhancement Pattern:**

#### Current: Single Cluster Only
```
Deployment: nginx-web
Actions: [Scale | Edit YAML | Delete]
```

#### Enhanced: Fleet Context Detected
```
Deployment: nginx-web
Actions: [Scale | Edit YAML | Delete]
         ─────────────────────────────
Fleet Actions:
  • 🤖 Ask Agent: "Why is this failing?"
  • Compare across 247 clusters
  • Apply change to similar deployments
  • View fleet-wide resource usage
```

**Implementation:**
- Action menu items registered via plugin SDK
- Fleet Intelligence plugin contributes additional actions
- Actions only appear when fleet context available (graceful degradation)

---

## Design Patterns for Convergence

### Pattern 1: Progressive Disclosure

**Level 0 (No Fleet):**
- Standard OpenShift Console
- Single-cluster operations only

**Level 1 (ACM Installed):**
- Gain "All Clusters" top-level tab
- Basic multi-cluster inventory
- Policy governance views

**Level 2 (Fleet Intelligence Enabled):**
- 🤖 "Ask Agent" button appears in relevant contexts
- Plan approval workflows activated
- Audit trail and token metering visible

### Pattern 2: Plan-Centric Operations

**Every operation becomes a Plan** (whether manual or AI-generated):

```
Manual Operation:
  User fills form → Creates Plan → Auto-approved → Executes

AI-Assisted Operation:
  User asks agent → Agent generates Plan → Human approves → Executes

Multi-Step Workflow:
  Agent proposes → User refines → Plan updated → Approval → Execution

Result: Unified approval flow, consistent audit trail
```

**Benefits:**
- Same Plan card UI for all operations
- Consistent blast radius visualization
- Unified audit format (manual vs AI indistinguishable from audit perspective)
- GitOps-friendly (plans are YAML artifacts)

### Pattern 3: Context Inheritance

**Agent sessions inherit current UI context:**

```
User in Console viewing:
  Namespace: production
  Deployment: api-server
  Pod: api-server-7b4c9d-xyz
  Container logs: [last 100 lines visible]

User clicks: 🤖 "Ask Agent"

Agent receives context automatically:
  {
    "cluster": "prod-us-east-042",
    "namespace": "production",
    "kind": "Deployment",
    "name": "api-server",
    "visibleLogs": [...],
    "recentEvents": [...],
    "metrics": {...}
  }

Agent can immediately answer:
  "Based on the logs I see, the pod is failing because..."
  (no need for user to manually copy/paste logs)
```

### Pattern 4: Seamless Cluster Pivoting

**From fleet view → single cluster view (and back):**

```
Fleet Inventory View:
┌─────────────────────────────────┐
│ Cluster: prod-us-east-042       │  ← Click cluster name
│ Status: Critical                │
│ • etcd leader elections failing │
└─────────────────────────────────┘
         ↓
Single Cluster Console View (for prod-us-east-042):
┌─────────────────────────────────┐
│ ← Back to Fleet: prod-us        │  ← Breadcrumb back to fleet
│                                 │
│ OpenShift Console               │
│ (Standard single-cluster view)  │
└─────────────────────────────────┘
```

**Implementation:**
- Fleet tab stores partition context in URL/session
- Clicking cluster name navigates to `/k8s/cluster/:id`
- Breadcrumb/back button returns to fleet view with context preserved

---

## User Experience Scenarios

### Scenario 1: Developer (No Fleet Awareness Needed)

**Context:** Developer working on single application in one namespace

**Experience:**
- Opens Console → Navigates to their namespace
- Sees familiar Deployments, Services, Routes
- **Fleet features hidden** (partition not selected, no fleet context)
- Zero cognitive overhead from fleet capabilities

**Outcome:** Unchanged single-cluster experience

---

### Scenario 2: Platform SRE (Fleet-Aware, Manual First)

**Context:** SRE managing 50 production clusters

**Experience:**
1. Opens Console → Sees new **"Fleet"** tab (ACM detected)
2. Clicks Fleet → Views cluster inventory with health status
3. Notices 3 clusters with warnings
4. **Option A (Traditional):** Clicks each cluster → Investigates in standard Console
5. **Option B (Agentic):** Clicks "🤖 Investigate Degradation" → Agent analyzes all 3 clusters → Proposes hypothesis → SRE reviews evidence → Accepts or investigates manually

**Outcome:** SRE chooses their preferred workflow (traditional or AI-assisted)

---

### Scenario 3: Security Team (Requires SoD Approval)

**Context:** Critical CVE detected across fleet

**Experience:**
1. ACS sends alert → Security engineer opens Fleet Intelligence
2. Clicks "View CVE Impact" → Sees 47 affected clusters
3. Clicks "🤖 Propose Remediation" → Agent generates plan:
   - Step 1: Network policies (immediate mitigation)
   - Step 2: Image bumps (permanent fix)
4. Security engineer reviews plan → **Approves**
5. Plan enters **Platform Team's approval queue** (SoD enforcement)
6. Platform SRE reviews blast radius → **Approves execution**
7. Plan executes across 47 clusters → Audit trail created

**Outcome:** Multi-stakeholder approval with full audit compliance

---

## Migration Path (No Rip-and-Replace)

### Phase 1: Console Plugin Foundation
**Timeline:** Q3 2026
- Extend Console dynamic plugin SDK with fleet hooks
- Ship Fleet Intelligence as Console plugin (not separate UI)
- Auto-detection of ACM/Fleet Intelligence operators
- No changes to existing single-cluster workflows

**User Impact:** None (unless ACM installed)

### Phase 2: Fleet Inventory Integration
**Timeline:** Q4 2026
- Fleet tab appears when ACM detected
- Cluster inventory view with health status
- Basic cross-cluster navigation
- Manual operations only (no AI yet)

**User Impact:** SREs gain fleet visibility in familiar Console

### Phase 3: Agentic Operations (Opt-In)
**Timeline:** Q1 2027
- "🤖 Ask Agent" button available (requires Fleet Intelligence operator)
- Plan approval workflows activated
- Audit trail and token metering
- **Users must explicitly enable agentic mode per partition**

**User Impact:** Progressive opt-in to AI features

### Phase 4: Full Convergence
**Timeline:** Q2 2027
- All single-cluster operations create Plans (unified audit)
- Contextual actions fully fleet-aware
- Agent sessions inherit full UI context
- Seamless pivoting between single/fleet views

**User Impact:** Unified experience, no "separate tools"

---

## Implementation Checklist

### Console Core Changes
- [ ] Add `FleetContextProvider` to Console app shell
- [ ] Extend plugin SDK with fleet hooks (`useFleetContext`, `useClusterSelector`)
- [ ] Update router to handle `/fleet/*` routes
- [ ] Add fleet-aware breadcrumbs and navigation
- [ ] Extend action menu system for contextual fleet actions

### Fleet Intelligence Plugin
- [ ] Package as Console dynamic plugin (not standalone app)
- [ ] Implement operator auto-detection (ACM + Fleet Intelligence CRDs)
- [ ] Create fleet-specific components (`<FleetClusterSelector>`, `<PlanCard>`, etc.)
- [ ] Add agent session panel with WebSocket streaming
- [ ] Implement plan approval UI with SoD support
- [ ] Build audit trail viewer with export capabilities

### Backend API
- [ ] Add `/api/fleet/*` proxy routes to Console backend
- [ ] Implement unified authentication (same session for K8s API + Fleet API)
- [ ] Add CSP directives for fleet plugin resources
- [ ] Create fleet topology resolver (partition → clusters mapping)

### Design System
- [ ] Create PatternFly extension for fleet components
- [ ] Design blast radius visualization patterns
- [ ] Define evidence attachment card layouts
- [ ] Standardize agent interaction patterns (side panel vs modal)

### Testing & Validation
- [ ] E2E tests: Single cluster mode (no regression)
- [ ] E2E tests: Fleet mode with ACM
- [ ] E2E tests: Agentic workflows with approval gates
- [ ] Accessibility audit for all new components
- [ ] Performance testing with 1,000+ cluster inventory

---

## Success Metrics

### Adoption Metrics
- **Target:** 80% of ACM users enable Fleet Intelligence within 6 months
- **Measure:** Fleet tab engagement vs traditional ACM UI

### User Satisfaction
- **Target:** Net Promoter Score (NPS) ≥ 40 for fleet features
- **Measure:** Quarterly user surveys

### Operational Efficiency
- **Target:** -30% mean time to remediate P1 fleet incidents (vs manual baseline)
- **Measure:** Incident tracking system correlation with plan execution times

### Safety & Trust
- **Target:** ≥95% of approved AI plans execute without rollback
- **Measure:** Plan audit trail analysis (success rate)

### Compliance
- **Target:** 100% of enterprise customers use audit export for compliance
- **Measure:** Quarterly audit bundle generation tracking

---

## Risk Mitigation

### Risk: User Confusion (Two Tools)
**Mitigation:** 
- Ship as Console plugin, not separate UI
- Progressive disclosure hides fleet features until ACM detected
- Unified navigation prevents context switching

### Risk: Performance Degradation (Large Fleets)
**Mitigation:**
- Pagination for cluster inventory (max 100 per page)
- WebSocket streaming for long-running agent sessions
- Backend caching for fleet topology queries

### Risk: AI Trust & Safety
**Mitigation:**
- All plans require explicit approval (no auto-execution)
- Blast radius estimation shown before approval
- Rollback contracts validated pre-execution
- Immutable audit trail for accountability

### Risk: Breaking Existing Workflows
**Mitigation:**
- Zero changes to single-cluster Console workflows
- Fleet features additive only (no removal of manual controls)
- Feature flags for gradual rollout per customer

---

## Comparison: Before vs After Convergence

### Before (Fragmented Experience)

```
SRE managing 200 clusters needs to:

1. Check fleet health → Open ACM UI
2. Investigate cluster issue → Switch to OpenShift Console for that cluster
3. Apply fix across fleet → Write custom scripts or use ACM policies
4. Generate compliance report → Manual log aggregation + spreadsheet

Tools used: 3-4 different UIs/CLIs
Context switches: 5-10 per incident
Audit trail: Fragmented across systems
```

### After (Unified Experience)

```
SRE managing 200 clusters:

1. Open OpenShift Console → Fleet tab shows health overview
2. Click "🤖 Investigate" → Agent analyzes across clusters → Presents hypothesis
3. Review proposed plan → Approve with one click
4. Track execution → Real-time progress in same UI
5. Export compliance report → One-click audit bundle generation

Tools used: 1 (OpenShift Console with fleet context)
Context switches: 0 (seamless single→fleet pivoting)
Audit trail: Unified immutable log
```

---

## Conclusion

The convergence of OpenShift Console (single-cluster) and Fleet Intelligence (multi-cluster + AI) **is not about building a new UI**, but about **extending the existing trusted Console experience with context-aware capabilities**.

### Key Takeaways

1. **No Rip-and-Replace:** Fleet features ship as Console plugin, preserving all existing workflows
2. **Progressive Enhancement:** Users only see capabilities they've enabled (ACM, Fleet Intelligence)
3. **Unified Mental Model:** Same UI patterns whether managing 1 cluster or 1,000
4. **Plan-Centric Design:** Every operation (manual or AI) creates an auditable Plan
5. **Seamless Pivoting:** Navigate from fleet view → single cluster → back without cognitive overhead

This approach ensures **enterprise customers can adopt fleet management incrementally** without retraining teams or abandoning familiar Console workflows, while gaining powerful AI-assisted operations for those who opt in.

---

## References

- **Fleet Management POC:** https://github.com/julienlim/ocp-fleet-mgt-poc
- **OpenShift Console:** https://github.com/openshift/console
- **PatternFly Design System:** https://www.patternfly.org
- **ACM Documentation:** https://access.redhat.com/documentation/en-us/red_hat_advanced_cluster_management_for_kubernetes

---

**Document Version:** 1.0  
**Last Updated:** 2026-05-21  
**Author:** Fleet Intelligence Product Team
