# Fleet Intelligence UI Convergence: Technical Implementation Examples

This document provides concrete code examples showing how the OpenShift Console and Fleet Intelligence convergence would be implemented technically.

---

## 1. Console Plugin SDK Extensions

### Fleet Context Provider

```typescript
// packages/console-fleet-sdk/src/context/FleetContext.tsx
import React, { createContext, useContext, useEffect, useState } from 'react';

interface FleetContextType {
  isFleetMode: boolean;
  currentPartition: string | null;
  clusters: ClusterInfo[];
  agentEnabled: boolean;
  switchPartition: (partition: string) => void;
  exitFleetMode: () => void;
}

const FleetContext = createContext<FleetContextType | undefined>(undefined);

export const FleetContextProvider: React.FC = ({ children }) => {
  const [isFleetMode, setIsFleetMode] = useState(false);
  const [currentPartition, setCurrentPartition] = useState<string | null>(null);
  const [clusters, setClusters] = useState<ClusterInfo[]>([]);
  const [agentEnabled, setAgentEnabled] = useState(false);

  // Auto-detect ACM and Fleet Intelligence operators
  useEffect(() => {
    const detectOperators = async () => {
      const hasACM = await checkOperatorInstalled('advanced-cluster-management');
      const hasFleetIntel = await checkOperatorInstalled('fleet-intelligence-operator');
      
      setIsFleetMode(hasACM);
      setAgentEnabled(hasFleetIntel);
      
      if (hasACM) {
        // Load fleet topology
        const fleetClusters = await fetchFleetClusters();
        setClusters(fleetClusters);
      }
    };
    
    detectOperators();
  }, []);

  const switchPartition = (partition: string) => {
    setCurrentPartition(partition);
    // Update URL to /fleet/:partition
    history.push(`/fleet/${partition}`);
  };

  const exitFleetMode = () => {
    setCurrentPartition(null);
    history.push('/');
  };

  return (
    <FleetContext.Provider
      value={{
        isFleetMode,
        currentPartition,
        clusters,
        agentEnabled,
        switchPartition,
        exitFleetMode,
      }}
    >
      {children}
    </FleetContext.Provider>
  );
};

export const useFleetContext = (): FleetContextType => {
  const context = useContext(FleetContext);
  if (!context) {
    throw new Error('useFleetContext must be used within FleetContextProvider');
  }
  return context;
};
```

### Fleet-Aware Action Extension

```typescript
// packages/console-fleet-plugin/src/extensions/deployment-actions.ts
import { Action } from '@openshift/console-dynamic-plugin-sdk';
import { useFleetContext } from '@openshift/console-fleet-sdk';

export const useDeploymentActions = (deployment: K8sResourceCommon): Action[] => {
  const { isFleetMode, currentPartition, agentEnabled } = useFleetContext();
  
  // Standard single-cluster actions (always available)
  const baseActions: Action[] = [
    {
      id: 'scale-deployment',
      label: 'Scale',
      cta: () => openScaleDialog(deployment),
    },
    {
      id: 'edit-deployment',
      label: 'Edit YAML',
      cta: () => openYAMLEditor(deployment),
    },
    {
      id: 'delete-deployment',
      label: 'Delete',
      cta: () => openDeleteDialog(deployment),
    },
  ];

  // Fleet-specific actions (only appear in fleet mode)
  const fleetActions: Action[] = isFleetMode ? [
    {
      id: 'fleet-separator',
      label: '──────────',
      disabled: true,
    },
    {
      id: 'compare-across-fleet',
      label: 'Compare across fleet',
      cta: () => openFleetComparison(deployment, currentPartition),
    },
    {
      id: 'apply-to-similar',
      label: 'Apply change to similar workloads',
      cta: () => openFleetApplyDialog(deployment),
    },
    {
      id: 'view-fleet-metrics',
      label: 'View fleet-wide resource usage',
      cta: () => openFleetMetrics(deployment.metadata.name),
    },
  ] : [];

  // AI-powered actions (only if agent enabled)
  const agentActions: Action[] = (isFleetMode && agentEnabled) ? [
    {
      id: 'agent-separator',
      label: '──────────',
      disabled: true,
    },
    {
      id: 'ask-agent-investigate',
      label: '🤖 Ask Agent: "Why is this failing?"',
      cta: () => startAgentSession({
        context: {
          cluster: deployment.metadata.clusterName,
          namespace: deployment.metadata.namespace,
          kind: deployment.kind,
          name: deployment.metadata.name,
        },
        prompt: 'Investigate why this deployment is failing',
      }),
    },
    {
      id: 'ask-agent-optimize',
      label: '🤖 Ask Agent: "Optimize resource requests"',
      cta: () => startAgentSession({
        context: { deployment },
        prompt: 'Analyze and propose optimized resource requests/limits',
      }),
    },
  ] : [];

  return [...baseActions, ...fleetActions, ...agentActions];
};
```

---

## 2. Plan Card Component

### Unified Plan Visualization

```tsx
// packages/console-fleet-plugin/src/components/PlanCard.tsx
import React from 'react';
import {
  Card,
  CardHeader,
  CardBody,
  CardFooter,
  Button,
  Badge,
  Alert,
} from '@patternfly/react-core';
import { ExclamationTriangleIcon } from '@patternfly/react-icons';

interface PlanCardProps {
  plan: {
    id: string;
    title: string;
    type: 'upgrade' | 'remediation' | 'drift-sync' | 'security' | 'manual';
    createdBy: 'agent' | 'user';
    createdAt: Date;
    status: 'draft' | 'pending-approval' | 'approved' | 'executing' | 'completed' | 'failed';
    steps: PlanStep[];
    blastRadius: BlastRadius;
    evidence?: Evidence[];
    requiredApprovals?: string[]; // Role names for SoD
  };
  onApprove?: () => void;
  onDeny?: () => void;
  onRequestChanges?: () => void;
  onExportYAML?: () => void;
}

export const PlanCard: React.FC<PlanCardProps> = ({
  plan,
  onApprove,
  onDeny,
  onRequestChanges,
  onExportYAML,
}) => {
  const getStatusBadge = () => {
    const statusMap = {
      'draft': { variant: 'outline', label: 'Draft' },
      'pending-approval': { variant: 'warning', label: 'Pending Approval' },
      'approved': { variant: 'success', label: 'Approved' },
      'executing': { variant: 'info', label: 'Executing' },
      'completed': { variant: 'success', label: 'Completed' },
      'failed': { variant: 'danger', label: 'Failed' },
    };
    
    const { variant, label } = statusMap[plan.status];
    return <Badge isRead={plan.status === 'completed'}>{label}</Badge>;
  };

  return (
    <Card>
      <CardHeader>
        <div style={{ display: 'flex', justifyContent: 'space-between' }}>
          <div>
            <h3>
              {plan.createdBy === 'agent' && '🤖 '}
              {plan.title}
            </h3>
            <code style={{ fontSize: '0.875rem', color: '#6a6e73' }}>
              Plan ID: {plan.id}
            </code>
          </div>
          <div>
            {getStatusBadge()}
          </div>
        </div>
      </CardHeader>

      <CardBody>
        {/* Plan Steps */}
        <div>
          <h4>Proposed Changes</h4>
          {plan.steps.map((step, idx) => (
            <div
              key={idx}
              style={{
                display: 'flex',
                padding: '0.75rem',
                margin: '0.5rem 0',
                background: 'white',
                borderLeft: '3px solid #0066cc',
                borderRadius: '3px',
              }}
            >
              <div
                style={{
                  background: '#0066cc',
                  color: 'white',
                  width: '24px',
                  height: '24px',
                  borderRadius: '50%',
                  display: 'flex',
                  alignItems: 'center',
                  justifyContent: 'center',
                  fontSize: '0.75rem',
                  fontWeight: 600,
                  marginRight: '0.75rem',
                  flexShrink: 0,
                }}
              >
                {idx + 1}
              </div>
              <div style={{ flex: 1 }}>
                <div style={{ fontWeight: 600 }}>{step.title}</div>
                <div style={{ fontSize: '0.875rem', color: '#6a6e73' }}>
                  {step.description}
                </div>
                {step.duration && (
                  <div style={{ fontSize: '0.75rem', marginTop: '0.25rem' }}>
                    <strong>Duration:</strong> {step.duration} • 
                    <strong> Rollback:</strong> {step.rollback ? 'Available' : 'Not available'}
                  </div>
                )}
              </div>
            </div>
          ))}
        </div>

        {/* Blast Radius */}
        <Alert
          variant="warning"
          isInline
          title="Blast Radius"
          style={{ marginTop: '1rem' }}
        >
          <div style={{ display: 'flex', alignItems: 'center' }}>
            <ExclamationTriangleIcon style={{ marginRight: '0.5rem' }} />
            <div>
              <strong>Affected:</strong> {plan.blastRadius.clusters} clusters, {plan.blastRadius.workloads} workloads
              <br />
              <strong>Est. Duration:</strong> {plan.blastRadius.estimatedDuration}
              {plan.blastRadius.tokenCost && (
                <>
                  <br />
                  <strong>Token Cost:</strong> {plan.blastRadius.tokenCost.toLocaleString()} tokens
                </>
              )}
            </div>
          </div>
        </Alert>

        {/* Evidence Attachments (if available) */}
        {plan.evidence && plan.evidence.length > 0 && (
          <div style={{ marginTop: '1rem' }}>
            <h4>📋 Supporting Evidence</h4>
            {plan.evidence.map((item, idx) => (
              <div
                key={idx}
                style={{
                  display: 'flex',
                  alignItems: 'center',
                  padding: '0.5rem',
                  background: '#f5f5f5',
                  borderRadius: '3px',
                  margin: '0.25rem 0',
                  fontSize: '0.875rem',
                }}
              >
                <span style={{ marginRight: '0.5rem' }}>{item.icon}</span>
                {item.description}
              </div>
            ))}
          </div>
        )}
      </CardBody>

      {/* Approval Actions */}
      {plan.status === 'pending-approval' && (
        <CardFooter>
          <div style={{ display: 'flex', gap: '0.5rem' }}>
            <Button variant="primary" onClick={onApprove}>
              ✅ Approve & Execute
            </Button>
            <Button variant="secondary" onClick={onRequestChanges}>
              💬 Request Changes
            </Button>
            <Button variant="danger" onClick={onDeny}>
              ❌ Deny
            </Button>
            <Button variant="link" onClick={onExportYAML}>
              📄 Export as YAML
            </Button>
          </div>
          
          {plan.requiredApprovals && (
            <div style={{ marginTop: '1rem', fontSize: '0.875rem', color: '#6a6e73' }}>
              <strong>Separation of Duties:</strong> Requires approval from: {plan.requiredApprovals.join(', ')}
            </div>
          )}
        </CardFooter>
      )}
    </Card>
  );
};
```

---

## 3. Agent Session Side Panel

### Context-Aware AI Chat

```tsx
// packages/console-fleet-plugin/src/components/AgentSessionPanel.tsx
import React, { useState, useEffect, useRef } from 'react';
import {
  Drawer,
  DrawerContent,
  DrawerContentBody,
  DrawerPanelContent,
  DrawerHead,
  DrawerActions,
  DrawerCloseButton,
  TextInput,
  Button,
} from '@patternfly/react-core';

interface AgentSessionPanelProps {
  isOpen: boolean;
  onClose: () => void;
  context: {
    cluster?: string;
    namespace?: string;
    kind?: string;
    name?: string;
    visibleLogs?: string[];
    metrics?: any;
  };
  initialPrompt?: string;
}

export const AgentSessionPanel: React.FC<AgentSessionPanelProps> = ({
  isOpen,
  onClose,
  context,
  initialPrompt,
}) => {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState('');
  const [sessionId, setSessionId] = useState<string | null>(null);
  const [isProcessing, setIsProcessing] = useState(false);
  const messagesEndRef = useRef<HTMLDivElement>(null);

  // Initialize session with context
  useEffect(() => {
    if (isOpen && !sessionId) {
      initializeSession();
    }
  }, [isOpen]);

  const initializeSession = async () => {
    const session = await fetch('/api/fleet/agent/sessions', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        context,
        mode: 'investigate', // or 'remediate', 'optimize', etc.
      }),
    }).then(res => res.json());

    setSessionId(session.id);

    // Add system message showing inherited context
    setMessages([
      {
        role: 'system',
        content: `Context loaded: ${context.kind}/${context.name} in ${context.namespace} on cluster ${context.cluster}`,
        timestamp: new Date(),
      },
    ]);

    // Send initial prompt if provided
    if (initialPrompt) {
      sendMessage(initialPrompt);
    }
  };

  const sendMessage = async (text: string) => {
    setIsProcessing(true);
    
    // Add user message
    const userMessage: Message = {
      role: 'user',
      content: text,
      timestamp: new Date(),
    };
    setMessages(prev => [...prev, userMessage]);

    try {
      // Stream agent response via WebSocket
      const ws = new WebSocket(`wss://${window.location.host}/api/fleet/agent/sessions/${sessionId}/stream`);
      
      let agentMessage: Message = {
        role: 'agent',
        content: '',
        timestamp: new Date(),
      };

      ws.onmessage = (event) => {
        const data = JSON.parse(event.data);
        
        if (data.type === 'token') {
          // Stream tokens as they arrive
          agentMessage.content += data.content;
          setMessages(prev => {
            const updated = [...prev];
            const lastIdx = updated.length - 1;
            if (updated[lastIdx]?.role === 'agent') {
              updated[lastIdx] = { ...agentMessage };
            } else {
              updated.push(agentMessage);
            }
            return updated;
          });
        } else if (data.type === 'tool_use') {
          // Show tool calls
          setMessages(prev => [
            ...prev,
            {
              role: 'system',
              content: `🔧 Tool: ${data.tool} - ${data.description}`,
              timestamp: new Date(),
            },
          ]);
        } else if (data.type === 'plan_generated') {
          // Link to generated plan
          setMessages(prev => [
            ...prev,
            {
              role: 'system',
              content: `✅ Plan generated: ${data.planId}`,
              action: {
                label: 'View Plan',
                onClick: () => window.location.href = `/fleet/plans/${data.planId}`,
              },
              timestamp: new Date(),
            },
          ]);
        }
      };

      ws.onclose = () => {
        setIsProcessing(false);
      };

      // Send user message to agent
      ws.send(JSON.stringify({
        type: 'user_message',
        content: text,
      }));

    } catch (error) {
      console.error('Agent session error:', error);
      setIsProcessing(false);
    }

    setInput('');
  };

  const panelContent = (
    <DrawerPanelContent>
      <DrawerHead>
        <h3>🤖 Agent Session</h3>
        {sessionId && (
          <code style={{ fontSize: '0.75rem', color: '#6a6e73' }}>
            Session: {sessionId}
          </code>
        )}
        <DrawerActions>
          <DrawerCloseButton onClick={onClose} />
        </DrawerActions>
      </DrawerHead>

      <DrawerContentBody>
        <div
          style={{
            height: '100%',
            display: 'flex',
            flexDirection: 'column',
          }}
        >
          {/* Messages */}
          <div
            style={{
              flex: 1,
              overflowY: 'auto',
              padding: '1rem',
              background: '#f5f5f5',
            }}
          >
            {messages.map((msg, idx) => (
              <div
                key={idx}
                style={{
                  padding: '0.75rem',
                  margin: '0.5rem 0',
                  borderRadius: '4px',
                  background: msg.role === 'user' ? '#e7f1fa' : 
                             msg.role === 'agent' ? 'white' : '#fdf7e7',
                  textAlign: msg.role === 'user' ? 'right' : 'left',
                }}
              >
                <div style={{ fontSize: '0.75rem', color: '#6a6e73', marginBottom: '0.25rem' }}>
                  {msg.role === 'user' ? 'You' : msg.role === 'agent' ? 'Agent' : 'System'} • 
                  {msg.timestamp.toLocaleTimeString()}
                </div>
                <div>{msg.content}</div>
                {msg.action && (
                  <Button
                    variant="link"
                    isSmall
                    onClick={msg.action.onClick}
                    style={{ marginTop: '0.5rem' }}
                  >
                    {msg.action.label}
                  </Button>
                )}
              </div>
            ))}
            <div ref={messagesEndRef} />
          </div>

          {/* Input */}
          <div style={{ padding: '1rem', borderTop: '1px solid #d2d2d2' }}>
            <div style={{ display: 'flex', gap: '0.5rem' }}>
              <TextInput
                value={input}
                onChange={(val) => setInput(val)}
                onKeyPress={(e) => {
                  if (e.key === 'Enter' && !isProcessing) {
                    sendMessage(input);
                  }
                }}
                placeholder="Ask the agent..."
                disabled={isProcessing}
                style={{ flex: 1 }}
              />
              <Button
                onClick={() => sendMessage(input)}
                isDisabled={!input.trim() || isProcessing}
              >
                {isProcessing ? 'Processing...' : 'Send'}
              </Button>
            </div>
          </div>
        </div>
      </DrawerContentBody>
    </DrawerPanelContent>
  );

  return (
    <Drawer isExpanded={isOpen} position="right">
      <DrawerContent panelContent={panelContent}>
        {/* Main content (deployment view, logs, etc.) */}
        <DrawerContentBody />
      </DrawerContent>
    </Drawer>
  );
};
```

---

## 4. Backend API Routes

### Fleet API Proxy Layer

```go
// pkg/server/server.go (Console backend)
package server

import (
    "net/http"
    "net/http/httputil"
    "net/url"
)

func (s *Server) setupFleetRoutes() {
    // Detect Fleet Intelligence operator
    s.Handle("/api/fleet/status", s.handleFleetStatus())
    
    // Proxy to Fleet Intelligence hub API
    fleetAPIURL, _ := url.Parse("https://fleet-intelligence-hub.openshift-fleet-intelligence.svc.cluster.local")
    fleetProxy := httputil.NewSingleHostReverseProxy(fleetAPIURL)
    
    s.Handle("/api/fleet/", http.StripPrefix("/api/fleet", fleetProxy))
    
    // Agent session WebSocket endpoint
    s.Handle("/api/fleet/agent/sessions/{sessionId}/stream", s.handleAgentSessionWebSocket())
}

func (s *Server) handleFleetStatus() http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        // Check if Fleet Intelligence CRDs exist
        hasACM := s.checkOperatorInstalled("advanced-cluster-management")
        hasFleetIntel := s.checkOperatorInstalled("fleet-intelligence-operator")
        
        status := map[string]interface{}{
            "acmInstalled": hasACM,
            "fleetIntelligenceInstalled": hasFleetIntel,
            "agentEnabled": hasFleetIntel,
        }
        
        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(status)
    }
}

func (s *Server) handleAgentSessionWebSocket() http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        // Upgrade to WebSocket
        conn, err := upgrader.Upgrade(w, r, nil)
        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }
        defer conn.Close()
        
        sessionId := mux.Vars(r)["sessionId"]
        
        // Stream agent responses via WebSocket
        for {
            var msg struct {
                Type    string `json:"type"`
                Content string `json:"content"`
            }
            
            err := conn.ReadJSON(&msg)
            if err != nil {
                break
            }
            
            // Forward to Fleet Intelligence agent orchestrator
            response := s.callFleetAgent(sessionId, msg.Content)
            
            // Stream back token by token
            for token := range response.Tokens {
                conn.WriteJSON(map[string]string{
                    "type": "token",
                    "content": token,
                })
            }
            
            // Send tool use notifications
            for _, tool := range response.ToolCalls {
                conn.WriteJSON(map[string]interface{}{
                    "type": "tool_use",
                    "tool": tool.Name,
                    "description": tool.Description,
                })
            }
            
            // If plan generated, send plan ID
            if response.PlanID != "" {
                conn.WriteJSON(map[string]string{
                    "type": "plan_generated",
                    "planId": response.PlanID,
                })
            }
        }
    }
}
```

---

## 5. CLI/API Parity Implementation

### Fleet CLI Commands

```bash
#!/bin/bash
# oc fleet plugin implementation

case "$1" in
  investigate)
    # POST /api/fleet/investigations
    curl -X POST "$FLEET_API/investigations" \
      -H "Authorization: Bearer $TOKEN" \
      -d "{
        \"partition\": \"$PARTITION\",
        \"symptoms\": \"$SYMPTOMS\",
        \"clusters\": $CLUSTERS
      }" | jq
    ;;
    
  plan)
    case "$2" in
      create)
        # POST /api/fleet/plans
        curl -X POST "$FLEET_API/plans" \
          -H "Authorization: Bearer $TOKEN" \
          -d "{
            \"type\": \"$TYPE\",
            \"partition\": \"$PARTITION\",
            \"spec\": $SPEC
          }" | jq
        ;;
        
      approve)
        # PUT /api/fleet/plans/{id}/approve
        PLAN_ID="$3"
        curl -X PUT "$FLEET_API/plans/$PLAN_ID/approve" \
          -H "Authorization: Bearer $TOKEN" \
          -d "{
            \"approver\": \"$USER\",
            \"wave\": $WAVE
          }" | jq
        ;;
        
      list)
        # GET /api/fleet/plans
        curl -X GET "$FLEET_API/plans?status=pending-approval" \
          -H "Authorization: Bearer $TOKEN" | jq
        ;;
    esac
    ;;
    
  audit)
    case "$2" in
      export)
        # GET /api/fleet/audit/export
        curl -X GET "$FLEET_API/audit/export?start=$START&end=$END&format=signed-bundle" \
          -H "Authorization: Bearer $TOKEN" \
          --output "audit-export-$START-$END.tar.gz"
        ;;
        
      search)
        # GET /api/fleet/audit/events
        curl -X GET "$FLEET_API/audit/events?user=$USER&planId=$PLAN_ID" \
          -H "Authorization: Bearer $TOKEN" | jq
        ;;
    esac
    ;;
esac
```

---

## 6. Dynamic Plugin Manifest

### Fleet Intelligence Console Plugin

```yaml
# manifests/fleet-intelligence-plugin.yaml
apiVersion: console.openshift.io/v1
kind: ConsolePlugin
metadata:
  name: fleet-intelligence
spec:
  displayName: 'Fleet Intelligence'
  backend:
    type: Service
    service:
      name: fleet-intelligence-plugin
      namespace: openshift-fleet-intelligence
      port: 9443
      basePath: '/'
  proxy:
    - type: Service
      alias: fleet-api
      authorize: true
      service:
        name: fleet-intelligence-hub
        namespace: openshift-fleet-intelligence
        port: 8443
```

### Plugin Entry Point

```typescript
// src/plugin.ts
import { Plugin, ResourceClusterNavItem } from '@openshift/console-dynamic-plugin-sdk';

const plugin: Plugin = [
  {
    type: 'console.flag/model',
    properties: {
      model: {
        group: 'fleet.openshift.io',
        version: 'v1alpha1',
        kind: 'FleetPartition',
      },
      flag: 'FLEET_INTELLIGENCE',
    },
  },
  {
    type: 'console.navigation/section',
    properties: {
      id: 'fleet',
      name: 'Fleet',
      insertAfter: 'workloads',
    },
    flags: {
      required: ['FLEET_INTELLIGENCE'],
    },
  },
  {
    type: 'console.navigation/href',
    properties: {
      id: 'fleet-overview',
      section: 'fleet',
      name: 'Overview',
      href: '/fleet',
    },
    flags: {
      required: ['FLEET_INTELLIGENCE'],
    },
  },
  {
    type: 'console.navigation/href',
    properties: {
      id: 'fleet-plans',
      section: 'fleet',
      name: 'Plans',
      href: '/fleet/plans',
    },
    flags: {
      required: ['FLEET_INTELLIGENCE'],
    },
  },
  {
    type: 'console.page/route',
    properties: {
      exact: true,
      path: '/fleet',
      component: { $codeRef: 'FleetOverviewPage' },
    },
    flags: {
      required: ['FLEET_INTELLIGENCE'],
    },
  },
  {
    type: 'console.action/provider',
    properties: {
      contextId: 'deployment',
      provider: { $codeRef: 'useDeploymentActions' },
    },
    flags: {
      required: ['FLEET_INTELLIGENCE'],
    },
  },
];

export default plugin;
```

---

## 7. Example API Responses

### Fleet Status API

```json
GET /api/fleet/status

{
  "acmInstalled": true,
  "fleetIntelligenceInstalled": true,
  "agentEnabled": true,
  "partitions": [
    {
      "name": "prod-us",
      "clusterCount": 127,
      "healthyClusters": 124,
      "warningClusters": 2,
      "criticalClusters": 1
    },
    {
      "name": "prod-eu",
      "clusterCount": 98,
      "healthyClusters": 95,
      "warningClusters": 3,
      "criticalClusters": 0
    }
  ],
  "capabilities": {
    "agenticInvestigation": true,
    "planApproval": true,
    "auditExport": true,
    "tokenMetering": true,
    "separationOfDuties": true
  }
}
```

### Plan Creation Response

```json
POST /api/fleet/plans

{
  "id": "fi-rem-20260521-0847",
  "type": "remediation",
  "title": "Fleet Health Remediation Plan",
  "createdBy": "agent",
  "createdAt": "2026-05-21T08:47:32Z",
  "status": "pending-approval",
  "partition": "prod-us",
  "steps": [
    {
      "id": "step-1",
      "title": "Migrate etcd volumes to premium SSD",
      "description": "Create PVs with premium storage class, drain nodes, migrate data",
      "duration": "45 minutes",
      "rollback": true,
      "affectedClusters": ["prod-us-east-042"],
      "estimatedRisk": "medium"
    }
  ],
  "blastRadius": {
    "clusters": 2,
    "workloads": 247,
    "estimatedDuration": "60 minutes",
    "tokenCost": 12400
  },
  "evidence": [
    {
      "type": "metrics",
      "source": "prometheus",
      "description": "etcd disk latency p99 = 480ms (threshold: 100ms)",
      "url": "https://prometheus.example.com/graph?..."
    }
  ],
  "requiredApprovals": ["platform-sre"],
  "approvals": []
}
```

---

## Summary

These technical examples demonstrate:

1. **React Context API** for fleet-aware state management
2. **Dynamic action extensions** that adapt to fleet context
3. **Unified Plan components** for both manual and AI operations
4. **WebSocket streaming** for real-time agent sessions
5. **Backend proxy layer** integrating K8s API + Fleet API
6. **Console plugin architecture** with feature flags
7. **API parity** between UI, CLI, and REST endpoints

The convergence is **technically feasible** using existing OpenShift Console architecture patterns, requiring only:
- Plugin SDK extensions
- New proxy routes
- Feature flag detection
- Progressive component enhancement

No breaking changes to existing Console workflows.
