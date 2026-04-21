# n8n Node Reference

Full `parameters` objects and configuration for the most common n8n nodes.

## Table of Contents
1. [Triggers](#triggers)
2. [HTTP Request](#http-request)
3. [Set / Edit Fields](#set--edit-fields)
4. [Code Node](#code-node)
5. [IF Node](#if-node)
6. [Switch Node](#switch-node)
7. [Webhook + Respond](#webhook--respond-to-webhook)
8. [Schedule Trigger](#schedule-trigger)
9. [Merge](#merge)
10. [Google Sheets](#google-sheets)
11. [Gmail](#gmail)
12. [Slack](#slack)
13. [Postgres](#postgres)
14. [Supabase](#supabase)
15. [AI Agent (LangChain)](#ai-agent-langchain)
16. [OpenAI Chat Model](#openai-chat-model)
17. [Anthropic Chat Model](#anthropic-chat-model)
18. [Window Buffer Memory](#window-buffer-memory)

---

## Triggers

### Manual Trigger
```json
{
  "id": "uuid",
  "name": "When clicking 'Test workflow'",
  "type": "n8n-nodes-base.manualTrigger",
  "typeVersion": 1,
  "position": [240, 300],
  "parameters": {}
}
```

### Error Trigger
```json
{
  "id": "uuid",
  "name": "On workflow error",
  "type": "n8n-nodes-base.errorTrigger",
  "typeVersion": 1,
  "position": [240, 300],
  "parameters": {}
}
```

---

## HTTP Request

`type: n8n-nodes-base.httpRequest` | `typeVersion: 4`

### GET request (no auth)
```json
{
  "parameters": {
    "method": "GET",
    "url": "https://api.example.com/data",
    "options": {}
  }
}
```

### POST with JSON body
```json
{
  "parameters": {
    "method": "POST",
    "url": "https://api.example.com/create",
    "sendBody": true,
    "bodyContentType": "json",
    "jsonBody": "={\n  \"name\": \"{{ $json.name }}\",\n  \"email\": \"{{ $json.email }}\"\n}",
    "options": {}
  }
}
```

### With query parameters
```json
{
  "parameters": {
    "method": "GET",
    "url": "https://api.example.com/search",
    "sendQuery": true,
    "queryParameters": {
      "parameters": [
        { "name": "q", "value": "={{ $json.searchTerm }}" },
        { "name": "limit", "value": "10" }
      ]
    },
    "options": {}
  }
}
```

### With header auth
```json
{
  "parameters": {
    "method": "GET",
    "url": "https://api.example.com/data",
    "authentication": "genericCredentialType",
    "genericAuthType": "httpHeaderAuth",
    "options": {}
  },
  "credentials": {
    "httpHeaderAuth": {
      "id": "YOUR_CREDENTIAL_ID",
      "name": "API Header Auth"
    }
  }
}
```

---

## Set / Edit Fields

`type: n8n-nodes-base.set` | `typeVersion: 3`

```json
{
  "parameters": {
    "mode": "manual",
    "duplicateItem": false,
    "assignments": {
      "assignments": [
        {
          "id": "field-uuid-1",
          "name": "outputField",
          "value": "={{ $json.inputField }}",
          "type": "string"
        },
        {
          "id": "field-uuid-2",
          "name": "status",
          "value": "processed",
          "type": "string"
        },
        {
          "id": "field-uuid-3",
          "name": "count",
          "value": "={{ $json.items.length }}",
          "type": "number"
        }
      ]
    },
    "options": {}
  }
}
```

**Field types:** `"string"`, `"number"`, `"boolean"`, `"array"`, `"object"`

To **keep all input fields and add new ones**, add to `options`:
```json
"options": { "keepOnlySet": false }
```

To **replace all fields** (output only what you set):
```json
"options": { "keepOnlySet": true }
```

---

## Code Node

`type: n8n-nodes-base.code` | `typeVersion: 2`

### Run once for all items (default)
```json
{
  "parameters": {
    "mode": "runOnceForAllItems",
    "jsCode": "// $input.all() gives all items\nconst items = $input.all();\n\nreturn items.map(item => ({\n  json: {\n    ...item.json,\n    processed: true,\n    timestamp: new Date().toISOString()\n  }\n}));"
  }
}
```

### Run once per item
```json
{
  "parameters": {
    "mode": "runOnceForEachItem",
    "jsCode": "// $json is the current item's data\nconst name = $json.firstName + ' ' + $json.lastName;\n\nreturn {\n  json: {\n    ...item.json,\n    fullName: name\n  }\n};"
  }
}
```

**Available in Code node:** `$input`, `$json`, `$('NodeName')`, `$now`, `$today`, `$workflow`, `$execution`, `$env`, `$vars`

---

## IF Node

`type: n8n-nodes-base.if` | `typeVersion: 2`

Output 0 = true branch, Output 1 = false branch.

```json
{
  "parameters": {
    "conditions": {
      "options": {
        "caseSensitive": true,
        "leftValue": "",
        "typeValidation": "strict",
        "version": 1
      },
      "conditions": [
        {
          "id": "condition-uuid",
          "leftValue": "={{ $json.status }}",
          "rightValue": "active",
          "operator": {
            "type": "string",
            "operation": "equals"
          }
        }
      ],
      "combinator": "and"
    },
    "options": {}
  }
}
```

**Common operators:**

| Type | Operation | Meaning |
|------|-----------|---------|
| `string` | `equals` | == |
| `string` | `notEquals` | != |
| `string` | `contains` | includes substring |
| `string` | `startsWith` | starts with |
| `string` | `isEmpty` | is empty/null |
| `number` | `equals` | == |
| `number` | `gt` | > |
| `number` | `gte` | >= |
| `number` | `lt` | < |
| `number` | `lte` | <= |
| `boolean` | `true` | is true |
| `boolean` | `false` | is false |
| `array` | `contains` | array includes value |
| `array` | `isEmpty` | array is empty |

---

## Switch Node

`type: n8n-nodes-base.switch` | `typeVersion: 3`

Routes to different outputs based on value matching. Output index = rule index.

```json
{
  "parameters": {
    "mode": "rules",
    "options": {},
    "rules": {
      "rules": [
        {
          "outputKey": "0",
          "conditions": {
            "options": { "caseSensitive": true, "typeValidation": "strict" },
            "conditions": [
              {
                "id": "rule-uuid-1",
                "leftValue": "={{ $json.type }}",
                "rightValue": "email",
                "operator": { "type": "string", "operation": "equals" }
              }
            ],
            "combinator": "and"
          },
          "renameOutput": true,
          "outputName": "Email"
        },
        {
          "outputKey": "1",
          "conditions": {
            "options": { "caseSensitive": true, "typeValidation": "strict" },
            "conditions": [
              {
                "id": "rule-uuid-2",
                "leftValue": "={{ $json.type }}",
                "rightValue": "sms",
                "operator": { "type": "string", "operation": "equals" }
              }
            ],
            "combinator": "and"
          },
          "renameOutput": true,
          "outputName": "SMS"
        }
      ]
    },
    "fallbackOutput": "extra"
  }
}
```

---

## Webhook + Respond to Webhook

### Webhook Trigger
`type: n8n-nodes-base.webhook` | `typeVersion: 2`

```json
{
  "id": "uuid",
  "name": "Webhook",
  "type": "n8n-nodes-base.webhook",
  "typeVersion": 2,
  "position": [240, 300],
  "parameters": {
    "httpMethod": "POST",
    "path": "my-webhook-path",
    "responseMode": "responseNode",
    "options": {}
  },
  "webhookId": "unique-webhook-uuid"
}
```

`responseMode` options:
- `"onReceived"` — respond immediately with 200 (fire and forget)
- `"responseNode"` — wait for a Respond to Webhook node

### Respond to Webhook
`type: n8n-nodes-base.respondToWebhook` | `typeVersion: 1`

```json
{
  "id": "uuid",
  "name": "Respond to Webhook",
  "type": "n8n-nodes-base.respondToWebhook",
  "typeVersion": 1,
  "position": [900, 300],
  "parameters": {
    "respondWith": "json",
    "responseBody": "={{ JSON.stringify({ success: true, data: $json }) }}",
    "options": {
      "responseCode": 200,
      "responseHeaders": {
        "entries": [
          { "name": "Content-Type", "value": "application/json" }
        ]
      }
    }
  }
}
```

`respondWith` options: `"json"`, `"text"`, `"binary"`, `"redirect"`, `"noData"`

---

## Schedule Trigger

`type: n8n-nodes-base.scheduleTrigger` | `typeVersion: 1`

```json
{
  "parameters": {
    "rule": {
      "interval": [
        {
          "field": "cronExpression",
          "expression": "0 9 * * 1-5"
        }
      ]
    }
  }
}
```

Common cron expressions:
- Every minute: `* * * * *`
- Every hour: `0 * * * *`
- Every day at 9am: `0 9 * * *`
- Weekdays at 9am: `0 9 * * 1-5`
- Every Monday at 8am: `0 8 * * 1`

Or use interval mode:
```json
{
  "parameters": {
    "rule": {
      "interval": [
        {
          "field": "hours",
          "hoursInterval": 6
        }
      ]
    }
  }
}
```

---

## Merge

`type: n8n-nodes-base.merge` | `typeVersion: 3`

```json
{
  "parameters": {
    "mode": "combine",
    "combinationMode": "mergeByPosition",
    "options": {}
  }
}
```

`mode` options: `"combine"`, `"append"`, `"chooseBranch"`
`combinationMode` options: `"mergeByPosition"`, `"mergeByKey"`, `"multiplex"`

For merging by a shared key:
```json
{
  "parameters": {
    "mode": "combine",
    "combinationMode": "mergeByKey",
    "mergeByFields": {
      "values": [
        { "field1": "id", "field2": "userId" }
      ]
    },
    "options": {}
  }
}
```

---

## Google Sheets

`type: n8n-nodes-base.googleSheets` | `typeVersion: 4`

### Read rows
```json
{
  "parameters": {
    "operation": "read",
    "documentId": {
      "__rl": true,
      "value": "YOUR_SPREADSHEET_ID",
      "mode": "id"
    },
    "sheetName": {
      "__rl": true,
      "value": "Sheet1",
      "mode": "name"
    },
    "filtersUI": {},
    "options": {}
  },
  "credentials": {
    "googleSheetsOAuth2Api": { "id": "YOUR_CRED_ID", "name": "Google Sheets" }
  }
}
```

### Append row
```json
{
  "parameters": {
    "operation": "append",
    "documentId": { "__rl": true, "value": "YOUR_SPREADSHEET_ID", "mode": "id" },
    "sheetName": { "__rl": true, "value": "Sheet1", "mode": "name" },
    "columns": {
      "mappingMode": "autoMapInputData",
      "value": {}
    },
    "options": {}
  },
  "credentials": {
    "googleSheetsOAuth2Api": { "id": "YOUR_CRED_ID", "name": "Google Sheets" }
  }
}
```

### Update row
```json
{
  "parameters": {
    "operation": "update",
    "documentId": { "__rl": true, "value": "YOUR_SPREADSHEET_ID", "mode": "id" },
    "sheetName": { "__rl": true, "value": "Sheet1", "mode": "name" },
    "columns": {
      "mappingMode": "defineBelow",
      "value": {
        "matchingColumns": ["id"],
        "columns": {
          "column_id_0": "id",
          "column_id_1": "status"
        }
      }
    },
    "options": {}
  }
}
```

---

## Gmail

`type: n8n-nodes-base.gmail` | `typeVersion: 2`

### Send email
```json
{
  "parameters": {
    "operation": "send",
    "toList": "={{ $json.recipientEmail }}",
    "subject": "={{ $json.subject }}",
    "message": "={{ $json.body }}",
    "options": {
      "senderName": "My App"
    }
  },
  "credentials": {
    "gmailOAuth2": { "id": "YOUR_CRED_ID", "name": "Gmail account" }
  }
}
```

### Read emails
```json
{
  "parameters": {
    "operation": "getAll",
    "returnAll": false,
    "limit": 10,
    "filters": {
      "labelIds": ["INBOX"],
      "readStatus": "unread"
    },
    "options": {}
  },
  "credentials": {
    "gmailOAuth2": { "id": "YOUR_CRED_ID", "name": "Gmail account" }
  }
}
```

---

## Slack

`type: n8n-nodes-base.slack` | `typeVersion: 2`

### Send message
```json
{
  "parameters": {
    "operation": "post",
    "resource": "message",
    "select": "channel",
    "channelId": {
      "__rl": true,
      "value": "#general",
      "mode": "name"
    },
    "messageType": "text",
    "text": "={{ $json.message }}",
    "otherOptions": {}
  },
  "credentials": {
    "slackApi": { "id": "YOUR_CRED_ID", "name": "Slack account" }
  }
}
```

### Send with blocks (rich formatting)
```json
{
  "parameters": {
    "operation": "post",
    "resource": "message",
    "select": "channel",
    "channelId": { "__rl": true, "value": "#alerts", "mode": "name" },
    "messageType": "block",
    "blocksUi": "={\n  \"blocks\": [\n    {\n      \"type\": \"section\",\n      \"text\": { \"type\": \"mrkdwn\", \"text\": \"*Alert:* {{ $json.alertMessage }}\" }\n    }\n  ]\n}",
    "otherOptions": {}
  }
}
```

---

## Postgres

`type: n8n-nodes-base.postgres` | `typeVersion: 2`

### Execute query
```json
{
  "parameters": {
    "operation": "executeQuery",
    "query": "SELECT * FROM users WHERE status = $1 AND created_at > $2",
    "additionalFields": {
      "queryParams": "active,{{ $json.cutoffDate }}"
    }
  },
  "credentials": {
    "postgres": { "id": "YOUR_CRED_ID", "name": "Postgres DB" }
  }
}
```

### Insert
```json
{
  "parameters": {
    "operation": "insert",
    "schema": {
      "__rl": true, "value": "public", "mode": "name"
    },
    "table": {
      "__rl": true, "value": "orders", "mode": "name"
    },
    "columns": "id,customer_name,amount,status",
    "additionalFields": {}
  },
  "credentials": {
    "postgres": { "id": "YOUR_CRED_ID", "name": "Postgres DB" }
  }
}
```

---

## Supabase

`type: n8n-nodes-base.supabase` | `typeVersion: 1`

### Get rows
```json
{
  "parameters": {
    "operation": "get",
    "tableId": "products",
    "filters": {
      "conditions": [
        { "keyName": "status", "condition": "eq", "keyValue": "active" }
      ]
    }
  },
  "credentials": {
    "supabaseApi": { "id": "YOUR_CRED_ID", "name": "Supabase" }
  }
}
```

### Upsert
```json
{
  "parameters": {
    "operation": "upsert",
    "tableId": "inventory",
    "fieldsUi": {
      "fieldValues": [
        { "fieldId": "product_id", "fieldValue": "={{ $json.productId }}" },
        { "fieldId": "quantity", "fieldValue": "={{ $json.quantity }}" }
      ]
    }
  }
}
```

---

## AI Agent (LangChain)

`type: @n8n/n8n-nodes-langchain.agent` | `typeVersion: 1.7`

The AI Agent is a **cluster root node** — it requires sub-nodes connected via special connection types.

```json
{
  "id": "uuid",
  "name": "AI Agent",
  "type": "@n8n/n8n-nodes-langchain.agent",
  "typeVersion": 1.7,
  "position": [460, 300],
  "parameters": {
    "promptType": "define",
    "text": "={{ $json.chatInput }}",
    "options": {
      "systemMessage": "You are a helpful assistant. Answer questions concisely and accurately."
    }
  }
}
```

`promptType` options:
- `"auto"` — takes input from previous node automatically (looks for `chatInput` field)
- `"define"` — you specify the prompt with an expression

**Sub-node connections required** (in `connections` object):
```json
"OpenAI Chat Model": {
  "ai_languageModel": [[{ "node": "AI Agent", "type": "ai_languageModel", "index": 0 }]]
},
"Window Buffer Memory": {
  "ai_memory": [[{ "node": "AI Agent", "type": "ai_memory", "index": 0 }]]
}
```

---

## OpenAI Chat Model

`type: @n8n/n8n-nodes-langchain.lmChatOpenAi` | `typeVersion: 1`

```json
{
  "id": "uuid",
  "name": "OpenAI Chat Model",
  "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
  "typeVersion": 1,
  "position": [460, 500],
  "parameters": {
    "model": "gpt-4o-mini",
    "options": {
      "temperature": 0.7,
      "maxTokens": 1000
    }
  },
  "credentials": {
    "openAiApi": { "id": "YOUR_CRED_ID", "name": "OpenAI" }
  }
}
```

Common models: `"gpt-4o"`, `"gpt-4o-mini"`, `"gpt-4-turbo"`, `"gpt-3.5-turbo"`

---

## Anthropic Chat Model

`type: @n8n/n8n-nodes-langchain.lmChatAnthropic` | `typeVersion: 1`

```json
{
  "id": "uuid",
  "name": "Anthropic Chat Model",
  "type": "@n8n/n8n-nodes-langchain.lmChatAnthropic",
  "typeVersion": 1,
  "position": [460, 500],
  "parameters": {
    "model": "claude-sonnet-4-20250514",
    "options": {
      "maxTokens": 1024
    }
  },
  "credentials": {
    "anthropicApi": { "id": "YOUR_CRED_ID", "name": "Anthropic" }
  }
}
```

Common models: `"claude-opus-4-6"`, `"claude-sonnet-4-6"`, `"claude-haiku-4-5-20251001"`

---

## Window Buffer Memory

`type: @n8n/n8n-nodes-langchain.memoryBufferWindow` | `typeVersion: 1`

Keeps last N messages in memory for conversational context.

```json
{
  "id": "uuid",
  "name": "Window Buffer Memory",
  "type": "@n8n/n8n-nodes-langchain.memoryBufferWindow",
  "typeVersion": 1,
  "position": [680, 500],
  "parameters": {
    "sessionIdType": "fromInput",
    "sessionKey": "sessionId",
    "contextWindowLength": 10
  }
}
```

`sessionIdType` options:
- `"fromInput"` — session ID comes from input data (use for multi-user scenarios)
- `"customKey"` — use a fixed session key string

---

## Split In Batches

`type: n8n-nodes-base.splitInBatches` | `typeVersion: 3`

Loops over input items in chunks. Used to process large datasets without overloading downstream services. Output 0 = current batch items, Output 1 = fires once when all batches are done (empty).

```json
{
  "id": "uuid",
  "name": "Split In Batches",
  "type": "n8n-nodes-base.splitInBatches",
  "typeVersion": 3,
  "position": [460, 300],
  "parameters": {
    "batchSize": 10,
    "options": {}
  }
}
```

**Loop-back connection pattern** — processing node connects back to Split In Batches input:
```json
"connections": {
  "Split In Batches": {
    "main": [
      [{ "node": "Process Batch", "type": "main", "index": 0 }],
      [{ "node": "All Done", "type": "main", "index": 0 }]
    ]
  },
  "Process Batch": {
    "main": [[{ "node": "Split In Batches", "type": "main", "index": 0 }]]
  }
}
```

---

## Wait

`type: n8n-nodes-base.wait` | `typeVersion: 1`

Pauses workflow execution for a time interval or until an external webhook resumes it.

### Wait for time interval
```json
{
  "parameters": {
    "resume": "timeInterval",
    "unit": "hours",
    "amount": 1
  }
}
```

### Wait until a specific time
```json
{
  "parameters": {
    "resume": "specificTime",
    "dateTime": "={{ $now.plus({ days: 1 }).startOf('day').toISO() }}"
  }
}
```

### Wait for external webhook
```json
{
  "parameters": {
    "resume": "webhook",
    "webhookSuffix": "my-resume-path",
    "options": {}
  }
}
```

**`resume` options:** `"timeInterval"`, `"specificTime"`, `"webhook"`  
**`unit` options:** `"seconds"`, `"minutes"`, `"hours"`, `"days"`

---

## Stop and Error

`type: n8n-nodes-base.stopAndError` | `typeVersion: 1`

Throws a custom error and stops the current execution. Use for critical validation failures.

```json
{
  "id": "uuid",
  "name": "Stop and Error",
  "type": "n8n-nodes-base.stopAndError",
  "typeVersion": 1,
  "position": [680, 420],
  "parameters": {
    "errorMessage": "={{ 'Validation failed: ' + $json.reason }}"
  }
}
```

---

## HTML Extract

`type: n8n-nodes-base.htmlExtract` | `typeVersion: 1`

Extracts data from an HTML string using CSS selectors. Input must have an HTML string field.

```json
{
  "parameters": {
    "sourceData": "json",
    "dataPropertyName": "html",
    "extractionValues": {
      "values": [
        {
          "key": "title",
          "cssSelector": "h1",
          "returnValue": "text",
          "returnArray": false
        },
        {
          "key": "links",
          "cssSelector": "a",
          "returnValue": "attribute",
          "attribute": "href",
          "returnArray": true
        },
        {
          "key": "description",
          "cssSelector": "meta[name='description']",
          "returnValue": "attribute",
          "attribute": "content",
          "returnArray": false
        }
      ]
    },
    "options": {}
  }
}
```

**`returnValue` options:** `"text"`, `"html"`, `"attribute"`, `"value"`  
**`sourceData` options:** `"json"` (field on item), `"binary"` (binary property)

---

## Split Out

`type: n8n-nodes-base.splitOut` | `typeVersion: 1`

Splits an array field into separate items — one output item per array element. The inverse of Aggregate.

```json
{
  "parameters": {
    "fieldToSplitOut": "items",
    "options": {}
  }
}
```

Preserve sibling fields alongside each split item:
```json
{
  "parameters": {
    "fieldToSplitOut": "results",
    "include": "selectedOtherFields",
    "fieldsToInclude": {
      "fields": [
        { "fieldName": "requestId" },
        { "fieldName": "timestamp" }
      ]
    },
    "options": {}
  }
}
```

**`include` options:** `"noOtherFields"`, `"allOtherFields"`, `"selectedOtherFields"`

---

## Aggregate

`type: n8n-nodes-base.aggregate` | `typeVersion: 1`

Combines multiple items into a single item with an array field. The inverse of Split Out.

### Collect all items into one array
```json
{
  "parameters": {
    "aggregate": "aggregateAllItemData",
    "destinationFieldName": "allItems",
    "include": "allFields",
    "options": {}
  }
}
```

### Collect a specific field from all items
```json
{
  "parameters": {
    "aggregate": "aggregateIndividualFields",
    "fieldsToAggregate": {
      "fieldToAggregate": [
        {
          "fieldToAggregate": "email",
          "renameField": true,
          "outputFieldName": "emails"
        }
      ]
    },
    "options": {}
  }
}
```

**`aggregate` options:** `"aggregateAllItemData"`, `"aggregateIndividualFields"`

---

## Remove Duplicates

`type: n8n-nodes-base.removeDuplicates` | `typeVersion: 1`

Filters out duplicate items based on one or more fields.

```json
{
  "parameters": {
    "compare": "selectedFields",
    "fieldsToCompare": {
      "fields": [
        { "fieldName": "email" }
      ]
    },
    "options": {}
  }
}
```

Compare all fields:
```json
{
  "parameters": {
    "compare": "allFields",
    "options": {}
  }
}
```

**`compare` options:** `"allFields"`, `"selectedFields"`

---

## Sort

`type: n8n-nodes-base.sort` | `typeVersion: 1`

Sorts items by one or more fields.

```json
{
  "parameters": {
    "type": "simple",
    "sortFieldsUi": {
      "sortField": [
        { "fieldName": "createdAt", "order": "descending" },
        { "fieldName": "name", "order": "ascending" }
      ]
    },
    "options": {}
  }
}
```

Random shuffle:
```json
{
  "parameters": {
    "type": "random",
    "options": {}
  }
}
```

**`type` options:** `"simple"` (by field), `"random"`  
**`order` options:** `"ascending"`, `"descending"`

---

## Limit

`type: n8n-nodes-base.limit` | `typeVersion: 1`

Keeps only the first or last N items.

```json
{
  "parameters": {
    "maxItems": 10,
    "keep": "firstItems"
  }
}
```

**`keep` options:** `"firstItems"`, `"lastItems"`

---

## Google Drive

`type: n8n-nodes-base.googleDrive` | `typeVersion: 3`

### Upload file
```json
{
  "parameters": {
    "operation": "upload",
    "name": "={{ $json.fileName }}",
    "driveId": { "__rl": true, "value": "My Drive", "mode": "list" },
    "folderId": { "__rl": true, "value": "YOUR_FOLDER_ID", "mode": "id" },
    "binaryData": true,
    "binaryPropertyName": "data",
    "options": {}
  },
  "credentials": {
    "googleDriveOAuth2Api": { "id": "YOUR_CRED_ID", "name": "Google Drive" }
  }
}
```

### Download file
```json
{
  "parameters": {
    "operation": "download",
    "fileId": { "__rl": true, "value": "={{ $json.fileId }}", "mode": "id" },
    "binaryPropertyName": "data",
    "options": {}
  },
  "credentials": {
    "googleDriveOAuth2Api": { "id": "YOUR_CRED_ID", "name": "Google Drive" }
  }
}
```

### List files in a folder
```json
{
  "parameters": {
    "operation": "fileSearch",
    "queryFilters": {
      "filters": [
        { "field": "parents", "filter": "is", "value": "YOUR_FOLDER_ID" }
      ]
    },
    "returnAll": false,
    "limit": 50,
    "options": {}
  },
  "credentials": {
    "googleDriveOAuth2Api": { "id": "YOUR_CRED_ID", "name": "Google Drive" }
  }
}
```

**Key `operation` values:** `"upload"`, `"download"`, `"fileSearch"`, `"delete"`, `"copy"`, `"move"`

---

## Airtable

`type: n8n-nodes-base.airtable` | `typeVersion: 2`

### Search / get records
```json
{
  "parameters": {
    "operation": "search",
    "base": { "__rl": true, "value": "YOUR_BASE_ID", "mode": "id" },
    "table": { "__rl": true, "value": "YOUR_TABLE_ID", "mode": "id" },
    "filterByFormula": "={Status}='Active'",
    "returnAll": false,
    "limit": 100,
    "options": {}
  },
  "credentials": {
    "airtableTokenApi": { "id": "YOUR_CRED_ID", "name": "Airtable" }
  }
}
```

### Create record
```json
{
  "parameters": {
    "operation": "create",
    "base": { "__rl": true, "value": "YOUR_BASE_ID", "mode": "id" },
    "table": { "__rl": true, "value": "YOUR_TABLE_ID", "mode": "id" },
    "columns": {
      "mappingMode": "defineBelow",
      "value": {
        "Name": "={{ $json.name }}",
        "Email": "={{ $json.email }}",
        "Status": "Active"
      }
    },
    "options": {}
  },
  "credentials": {
    "airtableTokenApi": { "id": "YOUR_CRED_ID", "name": "Airtable" }
  }
}
```

### Update record
```json
{
  "parameters": {
    "operation": "update",
    "base": { "__rl": true, "value": "YOUR_BASE_ID", "mode": "id" },
    "table": { "__rl": true, "value": "YOUR_TABLE_ID", "mode": "id" },
    "id": "={{ $json.airtableRecordId }}",
    "columns": {
      "mappingMode": "defineBelow",
      "value": {
        "Status": "={{ $json.newStatus }}"
      }
    },
    "options": {}
  },
  "credentials": {
    "airtableTokenApi": { "id": "YOUR_CRED_ID", "name": "Airtable" }
  }
}
```

**Key `operation` values:** `"search"`, `"create"`, `"update"`, `"upsert"`, `"delete"`, `"get"`

---

## MongoDB

`type: n8n-nodes-base.mongoDb` | `typeVersion: 1`

### Find documents
```json
{
  "parameters": {
    "operation": "find",
    "collection": "users",
    "query": "={ \"status\": \"active\" }",
    "limit": 100,
    "options": {}
  },
  "credentials": {
    "mongoDb": { "id": "YOUR_CRED_ID", "name": "MongoDB" }
  }
}
```

### Insert document
```json
{
  "parameters": {
    "operation": "insert",
    "collection": "orders",
    "fields": "={{ JSON.stringify({ customerId: $json.customerId, amount: $json.amount, createdAt: $now.toISO() }) }}",
    "options": {}
  },
  "credentials": {
    "mongoDb": { "id": "YOUR_CRED_ID", "name": "MongoDB" }
  }
}
```

### Update document
```json
{
  "parameters": {
    "operation": "update",
    "collection": "users",
    "filter": "={ \"_id\": \"{{ $json.userId }}\" }",
    "updateKey": "_id",
    "fields": "={{ JSON.stringify({ status: $json.newStatus, updatedAt: $now.toISO() }) }}",
    "options": {}
  },
  "credentials": {
    "mongoDb": { "id": "YOUR_CRED_ID", "name": "MongoDB" }
  }
}
```

**Key `operation` values:** `"find"`, `"insert"`, `"update"`, `"delete"`, `"aggregate"`, `"findOneAndUpdate"`

---

## Redis

`type: n8n-nodes-base.redis` | `typeVersion: 1`

### Get value
```json
{
  "parameters": {
    "operation": "get",
    "propertyName": "={{ 'user:' + $json.userId }}",
    "options": {}
  },
  "credentials": {
    "redis": { "id": "YOUR_CRED_ID", "name": "Redis" }
  }
}
```

### Set value (with TTL)
```json
{
  "parameters": {
    "operation": "set",
    "propertyName": "={{ 'session:' + $json.sessionId }}",
    "value": "={{ JSON.stringify($json.userData) }}",
    "keyType": "automatic",
    "expire": true,
    "ttl": 3600,
    "options": {}
  },
  "credentials": {
    "redis": { "id": "YOUR_CRED_ID", "name": "Redis" }
  }
}
```

### Publish to channel
```json
{
  "parameters": {
    "operation": "publish",
    "channel": "events",
    "messageData": "={{ JSON.stringify($json) }}",
    "options": {}
  },
  "credentials": {
    "redis": { "id": "YOUR_CRED_ID", "name": "Redis" }
  }
}
```

**Key `operation` values:** `"get"`, `"set"`, `"delete"`, `"exists"`, `"publish"`, `"push"`, `"pop"`, `"keys"`

---

## MySQL

`type: n8n-nodes-base.mySql` | `typeVersion: 2`

### Execute query
```json
{
  "parameters": {
    "operation": "executeQuery",
    "query": "SELECT * FROM users WHERE status = :status AND created_at > :cutoff",
    "options": {
      "queryParams": "={{ JSON.stringify({ status: $json.status, cutoff: $json.cutoffDate }) }}"
    }
  },
  "credentials": {
    "mySql": { "id": "YOUR_CRED_ID", "name": "MySQL DB" }
  }
}
```

### Insert rows
```json
{
  "parameters": {
    "operation": "insert",
    "table": { "__rl": true, "value": "orders", "mode": "name" },
    "columns": {
      "mappingMode": "autoMapInputData",
      "value": {}
    },
    "options": {}
  },
  "credentials": {
    "mySql": { "id": "YOUR_CRED_ID", "name": "MySQL DB" }
  }
}
```

**Key `operation` values:** `"executeQuery"`, `"insert"`, `"update"`, `"select"`, `"deleteTable"`

---

## SendGrid

`type: n8n-nodes-base.sendGrid` | `typeVersion: 1`

### Send email
```json
{
  "id": "uuid",
  "name": "Send Email",
  "type": "n8n-nodes-base.sendGrid",
  "typeVersion": 1,
  "position": [680, 300],
  "parameters": {
    "operation": "send",
    "fromEmail": "noreply@yourdomain.com",
    "fromName": "My App",
    "toList": {
      "toEmails": [
        {
          "email": "={{ $json.recipientEmail }}",
          "name": "={{ $json.recipientName }}"
        }
      ]
    },
    "subject": "={{ $json.subject }}",
    "contentType": "html",
    "htmlContent": "={{ $json.htmlBody }}",
    "options": {}
  },
  "credentials": {
    "sendGridApi": { "id": "YOUR_CRED_ID", "name": "SendGrid" }
  }
}
```

### Send with dynamic template
```json
{
  "parameters": {
    "operation": "send",
    "fromEmail": "noreply@yourdomain.com",
    "toList": {
      "toEmails": [{ "email": "={{ $json.email }}" }]
    },
    "subject": "Welcome!",
    "emailType": "template",
    "templateId": "d-your-sendgrid-template-id",
    "dynamicTemplateData": {
      "values": [
        { "key": "firstName", "value": "={{ $json.firstName }}" }
      ]
    },
    "options": {}
  }
}
```

---

## Telegram

`type: n8n-nodes-base.telegram` | `typeVersion: 1`

### Send text message
```json
{
  "id": "uuid",
  "name": "Send Telegram Message",
  "type": "n8n-nodes-base.telegram",
  "typeVersion": 1,
  "position": [680, 300],
  "parameters": {
    "operation": "sendMessage",
    "chatId": "={{ $json.chatId }}",
    "text": "={{ $json.messageText }}",
    "additionalFields": {
      "parse_mode": "Markdown"
    }
  },
  "credentials": {
    "telegramApi": { "id": "YOUR_CRED_ID", "name": "Telegram Bot" }
  }
}
```

### Send photo
```json
{
  "parameters": {
    "operation": "sendPhoto",
    "chatId": "={{ $json.chatId }}",
    "binaryData": false,
    "photo": "={{ $json.imageUrl }}",
    "additionalFields": {
      "caption": "={{ $json.caption }}"
    }
  },
  "credentials": {
    "telegramApi": { "id": "YOUR_CRED_ID", "name": "Telegram Bot" }
  }
}
```

**Key `operation` values:** `"sendMessage"`, `"sendPhoto"`, `"sendDocument"`, `"sendAudio"`, `"sendVideo"`, `"sendLocation"`, `"editMessageText"`, `"getChat"`  
**`parse_mode` options:** `"Markdown"`, `"HTML"`

---

## Tool: HTTP Request

`type: @n8n/n8n-nodes-langchain.toolHttpRequest` | `typeVersion: 1`

Gives an AI Agent the ability to call an HTTP endpoint as a tool. Connect via `ai_tool` connection type.

```json
{
  "id": "uuid",
  "name": "HTTP Tool",
  "type": "@n8n/n8n-nodes-langchain.toolHttpRequest",
  "typeVersion": 1,
  "position": [460, 520],
  "parameters": {
    "name": "get_weather",
    "description": "Get current weather for a city. Input must be a city name string.",
    "method": "GET",
    "url": "https://api.weatherapi.com/v1/current.json",
    "sendQuery": true,
    "queryParameters": {
      "parameters": [
        { "name": "q", "value": "{city}" },
        { "name": "aqi", "value": "no" }
      ]
    },
    "optimizeResponse": true,
    "options": {}
  }
}
```

**Connection to AI Agent:**
```json
"HTTP Tool": {
  "ai_tool": [[{ "node": "AI Agent", "type": "ai_tool", "index": 0 }]]
}
```

**Key fields:**
- `name` — snake_case identifier the LLM uses to call this tool
- `description` — tells the LLM when and how to use it (be specific)
- Use `{placeholderName}` in URLs or param values for values the AI fills in at runtime

---

## Tool: Code

`type: @n8n/n8n-nodes-langchain.toolCode` | `typeVersion: 1`

Gives an AI Agent a JavaScript or Python function it can call as a tool.

```json
{
  "id": "uuid",
  "name": "Calculate Discount Tool",
  "type": "@n8n/n8n-nodes-langchain.toolCode",
  "typeVersion": 1,
  "position": [680, 520],
  "parameters": {
    "name": "calculate_discount",
    "description": "Calculates the discounted price. Input: JSON with 'price' (number) and 'discountPercent' (number 0-100).",
    "language": "javaScript",
    "jsCode": "const input = JSON.parse(query);\nconst discount = input.price * (input.discountPercent / 100);\nconst finalPrice = input.price - discount;\nreturn `Original: $${input.price}, Discount: $${discount.toFixed(2)}, Final: $${finalPrice.toFixed(2)}`;"
  }
}
```

**Connection to AI Agent:**
```json
"Calculate Discount Tool": {
  "ai_tool": [[{ "node": "AI Agent", "type": "ai_tool", "index": 0 }]]
}
```

**Key fields:**
- `language`: `"javaScript"` or `"python"`
- The AI passes its input as the `query` variable (always a string — parse JSON if needed)
- Return a string from the function body

---

## Tool: Workflow

`type: @n8n/n8n-nodes-langchain.toolWorkflow` | `typeVersion: 1`

Lets an AI Agent trigger another n8n workflow as a tool. The sub-workflow must start with an Execute Workflow Trigger (`n8n-nodes-base.executeWorkflowTrigger`).

```json
{
  "id": "uuid",
  "name": "Lookup Customer Tool",
  "type": "@n8n/n8n-nodes-langchain.toolWorkflow",
  "typeVersion": 1,
  "position": [900, 520],
  "parameters": {
    "name": "lookup_customer",
    "description": "Look up a customer record by email address. Input: email string.",
    "workflowId": {
      "__rl": true,
      "value": "YOUR_SUBWORKFLOW_ID",
      "mode": "id"
    },
    "workflowValues": {
      "values": [
        { "name": "email", "value": "={{ $fromAI('email', 'The customer email to look up') }}" }
      ]
    },
    "options": {}
  }
}
```

**Connection to AI Agent:**
```json
"Lookup Customer Tool": {
  "ai_tool": [[{ "node": "AI Agent", "type": "ai_tool", "index": 0 }]]
}
```

---

## Structured Output Parser

`type: @n8n/n8n-nodes-langchain.outputParserStructured` | `typeVersion: 1`

Forces an AI Agent to return structured JSON matching a defined schema. Connect via `ai_outputParser` connection type.

```json
{
  "id": "uuid",
  "name": "Structured Output Parser",
  "type": "@n8n/n8n-nodes-langchain.outputParserStructured",
  "typeVersion": 1,
  "position": [460, 540],
  "parameters": {
    "schema": {
      "type": "object",
      "properties": {
        "sentiment": {
          "type": "string",
          "enum": ["positive", "negative", "neutral"],
          "description": "The sentiment of the text"
        },
        "score": {
          "type": "number",
          "description": "Confidence score from 0 to 1"
        },
        "summary": {
          "type": "string",
          "description": "One sentence summary"
        }
      },
      "required": ["sentiment", "score", "summary"]
    }
  }
}
```

**Connection to AI Agent:**
```json
"Structured Output Parser": {
  "ai_outputParser": [[{ "node": "AI Agent", "type": "ai_outputParser", "index": 0 }]]
}
```

Output fields are accessible as `$json.sentiment`, `$json.score`, etc. in downstream nodes.
