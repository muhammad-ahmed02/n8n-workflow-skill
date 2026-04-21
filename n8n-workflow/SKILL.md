---
name: n8n-workflow
description: >
  Generate, read, debug, and modify n8n workflow JSON. Use this skill any time
  the user wants to: build an n8n workflow from scratch, convert a description into
  importable n8n JSON, add or modify nodes in an existing workflow, debug a broken
  workflow, explain what a workflow JSON does, or ask about n8n node types,
  expressions, or connections. Trigger even for casual requests like "make me an
  n8n automation that...", "how do I connect X to Y in n8n", or "write me a workflow
  for...". This skill provides exact node type strings, correct JSON schema, valid
  expression syntax, and proven workflow patterns that Claude would otherwise get
  wrong without this reference.
---

# n8n Workflow Skill

## Overview

This skill enables Claude to produce **valid, importable n8n workflow JSON** and give accurate advice about n8n node configuration, expressions, and workflow design.

**Without this skill**, Claude commonly makes these mistakes:
- Wrong node `type` strings (e.g. `n8n-nodes-base.openai` — which is invalid)
- Malformed `connections` structure
- Wrong expression syntax for current n8n versions
- Missing required fields on nodes
- Using old/deprecated node types

**Always read this SKILL.md fully before generating any workflow JSON.**  
For deep node reference, read `references/nodes.md`.  
For workflow patterns (AI agent, ETL, webhook-respond, etc.), read `references/patterns.md`.

---

## Workflow JSON — Root Schema

Every exportable/importable n8n workflow JSON has this shape:

```json
{
  "name": "My Workflow",
  "nodes": [ ...node objects... ],
  "connections": { ...connection map... },
  "active": false,
  "settings": {
    "executionOrder": "v1"
  },
  "versionId": "uuid-here",
  "meta": {
    "templateCredsSetupCompleted": true
  },
  "pinData": {},
  "staticData": null,
  "tags": []
}
```

**Required root fields:** `name`, `nodes`, `connections`, `active`, `settings`  
**Always include:** `"executionOrder": "v1"` in settings (modern n8n default)  
**Omit `id`** when generating for import — n8n assigns it on creation.

---

## Node Object Schema

Every node in the `nodes` array:

```json
{
  "id": "unique-uuid-v4",
  "name": "Human Readable Node Name",
  "type": "n8n-nodes-base.httpRequest",
  "typeVersion": 4,
  "position": [240, 300],
  "parameters": { ...node-specific config... },
  "credentials": {
    "credentialTypeName": {
      "id": "credential-id",
      "name": "My Credential Name"
    }
  },
  "disabled": false,
  "notes": "Optional sticky annotation",
  "notesInFlow": false
}
```

**Rules:**
- `id` must be unique UUIDs (generate random v4 UUIDs like `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`)
- `name` is the label shown on canvas — used in connections and expressions
- `type` must be an exact string — see Node Reference below
- `typeVersion` must match valid version for that node type
- `position` is `[x, y]` — space nodes 220px apart horizontally for readability
- `credentials` only needed when node requires auth — omit entirely if not needed
- `parameters` keys are node-specific — see `references/nodes.md`

---

## Connections Schema

The `connections` object maps **source node name → output type → output index → array of targets**.

```json
"connections": {
  "Source Node Name": {
    "main": [
      [
        { "node": "Target Node Name", "type": "main", "index": 0 }
      ]
    ]
  }
}
```

**Structure breakdown:**
- Top key = **source node's `name`** (exact match, case-sensitive)
- `"main"` = the connection type (almost always `"main"`; AI sub-nodes use `"ai_languageModel"`, `"ai_memory"`, `"ai_tool"`)
- Outer array = **output ports** (index 0 = first output, index 1 = second output for IF/Switch true/false)
- Inner array = **list of targets connected to that output port**
- Each target: `{ "node": "Name", "type": "main", "index": 0 }`

**IF node example** (two output branches):
```json
"connections": {
  "IF": {
    "main": [
      [{ "node": "True Branch", "type": "main", "index": 0 }],
      [{ "node": "False Branch", "type": "main", "index": 0 }]
    ]
  }
}
```

**AI cluster node example** (sub-nodes use special connection types):
```json
"connections": {
  "OpenAI Chat Model": {
    "ai_languageModel": [
      [{ "node": "AI Agent", "type": "ai_languageModel", "index": 0 }]
    ]
  },
  "Window Buffer Memory": {
    "ai_memory": [
      [{ "node": "AI Agent", "type": "ai_memory", "index": 0 }]
    ]
  }
}
```

**Critical rules:**
- Only nodes that have **outgoing** connections appear as keys — nodes with no outputs (final nodes) are NOT listed
- Node names in connections must **exactly match** the `name` field on the node object
- Never reference a node name that doesn't exist in the `nodes` array

---

## Expression Syntax

n8n uses `{{ expression }}` syntax in parameter string values. The expression is JavaScript with n8n built-in variables.

### Current Built-in Variables (n8n v1.x)

| Variable | Description |
|---|---|
| `$json` | JSON data of current input item (shorthand for `$input.item.json`) |
| `$input.item.json` | Same as above, explicit form |
| `$input.all()` | All input items as array |
| `$input.first().json` | First input item's JSON |
| `$input.last().json` | Last input item's JSON |
| `$('Node Name').item.json` | Data from a specific previous node (preferred modern syntax) |
| `$('Node Name').all()` | All items from a named previous node |
| `$('Node Name').first().json` | First item from a named node |
| `$node["Node Name"].json` | Legacy syntax — still works but prefer `$()` above |
| `$now` | Current DateTime (Luxon object) |
| `$today` | Today's date (Luxon) |
| `$workflow.id` | Current workflow ID |
| `$workflow.name` | Current workflow name |
| `$execution.id` | Current execution ID |
| `$runIndex` | 0-based index of current node run |
| `$itemIndex` | 0-based index of current item being processed |
| `$env.VAR_NAME` | Environment variable |
| `$vars.varName` | Workflow-level variable (set in n8n Variables) |

### Expression Examples

```
// Simple field access
{{ $json.email }}
{{ $json.user.name }}
{{ $json.items[0].id }}

// From a specific node
{{ $('HTTP Request').item.json.data.userId }}
{{ $('Webhook').first().json.body.email }}

// String manipulation
{{ $json.name.toLowerCase() }}
{{ $json.firstName + ' ' + $json.lastName }}
{{ $json.amount.toFixed(2) }}

// Conditional
{{ $json.status === 'active' ? 'Yes' : 'No' }}

// Date
{{ $now.toISO() }}
{{ $now.toFormat('yyyy-MM-dd') }}
{{ DateTime.fromISO($json.date).plus({ days: 7 }).toISO() }}

// Array
{{ $json.tags.join(', ') }}
{{ $json.items.length }}
{{ $json.scores.filter(n => n > 50).length }}
```

**In JSON parameter values**, expressions go inside the string value:
```json
{ "url": "={{ 'https://api.example.com/users/' + $json.userId }}" }
```
Note the `=` prefix before `{{` — this tells n8n the whole value is an expression.

---

## Core Node Type Reference (Quick List)

Full parameter details are in `references/nodes.md`. This is the **correct type string and current typeVersion** for the most common nodes:

### Triggers
| Node | Type String | typeVersion |
|---|---|---|
| Manual Trigger | `n8n-nodes-base.manualTrigger` | 1 |
| Webhook | `n8n-nodes-base.webhook` | 2 |
| Schedule Trigger | `n8n-nodes-base.scheduleTrigger` | 1 |
| Chat Trigger (AI) | `@n8n/n8n-nodes-langchain.chatTrigger` | 1 |
| Error Trigger | `n8n-nodes-base.errorTrigger` | 1 |

### Core Logic
| Node | Type String | typeVersion |
|---|---|---|
| IF | `n8n-nodes-base.if` | 2 |
| Switch | `n8n-nodes-base.switch` | 3 |
| Merge | `n8n-nodes-base.merge` | 3 |
| Split In Batches | `n8n-nodes-base.splitInBatches` | 3 |
| Wait | `n8n-nodes-base.wait` | 1 |
| Stop and Error | `n8n-nodes-base.stopAndError` | 1 |
| No Operation | `n8n-nodes-base.noOp` | 1 |

### Data
| Node | Type String | typeVersion |
|---|---|---|
| Set | `n8n-nodes-base.set` | 3 |
| Code | `n8n-nodes-base.code` | 2 |
| HTTP Request | `n8n-nodes-base.httpRequest` | 4 |
| Respond to Webhook | `n8n-nodes-base.respondToWebhook` | 1 |
| Edit Fields (Set) | `n8n-nodes-base.set` | 3 |
| Split Out | `n8n-nodes-base.splitOut` | 1 |
| Aggregate | `n8n-nodes-base.aggregate` | 1 |
| Sort | `n8n-nodes-base.sort` | 1 |
| Remove Duplicates | `n8n-nodes-base.removeDuplicates` | 1 |
| Limit | `n8n-nodes-base.limit` | 1 |
| HTML Extract | `n8n-nodes-base.htmlExtract` | 1 |

### Integrations
| Node | Type String | typeVersion |
|---|---|---|
| Gmail | `n8n-nodes-base.gmail` | 2 |
| Google Sheets | `n8n-nodes-base.googleSheets` | 4 |
| Google Drive | `n8n-nodes-base.googleDrive` | 3 |
| Slack | `n8n-nodes-base.slack` | 2 |
| Airtable | `n8n-nodes-base.airtable` | 2 |
| Postgres | `n8n-nodes-base.postgres` | 2 |
| MySQL | `n8n-nodes-base.mySql` | 2 |
| MongoDB | `n8n-nodes-base.mongoDb` | 1 |
| Redis | `n8n-nodes-base.redis` | 1 |
| Supabase | `n8n-nodes-base.supabase` | 1 |
| SendGrid | `n8n-nodes-base.sendGrid` | 1 |
| Telegram | `n8n-nodes-base.telegram` | 1 |

### AI / LangChain (use `@n8n/n8n-nodes-langchain.*` prefix)
| Node | Type String | typeVersion |
|---|---|---|
| AI Agent | `@n8n/n8n-nodes-langchain.agent` | 1.7 |
| OpenAI Chat Model | `@n8n/n8n-nodes-langchain.lmChatOpenAi` | 1 |
| Anthropic Chat Model | `@n8n/n8n-nodes-langchain.lmChatAnthropic` | 1 |
| Window Buffer Memory | `@n8n/n8n-nodes-langchain.memoryBufferWindow` | 1 |
| Simple Memory | `@n8n/n8n-nodes-langchain.memoryBufferWindow` | 1 |
| Tool: HTTP Request | `@n8n/n8n-nodes-langchain.toolHttpRequest` | 1 |
| Tool: Code | `@n8n/n8n-nodes-langchain.toolCode` | 1 |
| Tool: Workflow | `@n8n/n8n-nodes-langchain.toolWorkflow` | 1 |
| Structured Output Parser | `@n8n/n8n-nodes-langchain.outputParserStructured` | 1 |

> ⚠️ **Common mistake:** `n8n-nodes-base.openai` does NOT exist. OpenAI nodes are under `@n8n/n8n-nodes-langchain.*`

---

## Credentials Format

When a node needs credentials, add a `credentials` key to the node object:

```json
"credentials": {
  "googleSheetsOAuth2Api": {
    "id": "1",
    "name": "Google Sheets account"
  }
}
```

**Credential type names for common services:**

| Service | Credential Type |
|---|---|
| Google Sheets | `googleSheetsOAuth2Api` |
| Gmail | `gmailOAuth2` |
| Google Drive | `googleDriveOAuth2Api` |
| Slack | `slackApi` |
| OpenAI | `openAiApi` |
| Anthropic | `anthropicApi` |
| Postgres | `postgres` |
| MySQL | `mySql` |
| Airtable | `airtableTokenApi` |
| Supabase | `supabaseApi` |
| SendGrid | `sendGridApi` |
| Telegram | `telegramApi` |
| HTTP Request (Header Auth) | `httpHeaderAuth` |
| HTTP Request (Bearer) | `httpBearerAuth` |

> When generating templates for others, use placeholder IDs like `"id": "YOUR_CREDENTIAL_ID"` and document which credentials need to be set up.

---

## Best Practices

### Naming
- Use descriptive names: `"Get User from DB"` not `"Postgres"` or `"Postgres1"`
- Trigger nodes: `"Webhook Trigger"`, `"Every Day at 9AM"`
- Processing nodes: verb + subject — `"Format Response"`, `"Filter Active Users"`
- Final nodes: `"Send Slack Alert"`, `"Update Google Sheet"`

### Error Handling
Always add an error workflow for production flows:
```json
"settings": {
  "executionOrder": "v1",
  "errorWorkflow": "error-handler-workflow-id"
}
```
Or use a **Stop and Error** node (`n8n-nodes-base.stopAndError`) inline for critical validations.

### Sticky Notes
Use the Sticky Note node to document workflows:
```json
{
  "id": "sticky-uuid",
  "name": "Sticky Note",
  "type": "n8n-nodes-base.stickyNote",
  "typeVersion": 1,
  "position": [0, 0],
  "parameters": {
    "content": "## Workflow Purpose\nThis workflow does X when Y happens.",
    "height": 200,
    "width": 300
  }
}
```

### Position Layout
- Triggers start at `[240, 300]`
- Space nodes `220px` apart horizontally: `[240,300]`, `[460,300]`, `[680,300]`...
- Branch paths offset vertically: true branch `y=200`, false branch `y=400`
- Keep AI sub-nodes below their parent: agent at `[460,300]`, model at `[460,500]`

---

## Workflow Generation Checklist

Before outputting any workflow JSON, verify:

- [ ] All node `type` strings match exact values from the table above
- [ ] All `typeVersion` values are correct for the node type
- [ ] Every node has a unique `id` (UUID format)
- [ ] All node `name` values in `connections` exactly match `name` in `nodes` array
- [ ] Connections outer array length matches number of output ports (IF = 2, Switch = N outputs)
- [ ] AI sub-nodes use `ai_languageModel` / `ai_memory` / `ai_tool` connection types
- [ ] Expression strings prefixed with `=` when the whole value is an expression
- [ ] Credentials included for nodes that require auth
- [ ] `settings.executionOrder` is `"v1"`
- [ ] Workflow is complete end-to-end (no dangling unconnected nodes unless intentional)

---

## When to Read Reference Files

Read `references/nodes.md` when you need:
- Full `parameters` object for a specific node
- Node-specific configuration options (methods, operations, fields)
- Complete working example of a node

Read `references/patterns.md` when you need:
- A complete multi-node workflow pattern to use as a base
- Webhook → process → respond pattern
- Scheduled ETL pattern
- AI agent with memory and tools pattern
- Error handling pattern
