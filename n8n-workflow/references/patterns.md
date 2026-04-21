# n8n Workflow Patterns

Complete, importable workflow JSON for common automation patterns.
Copy and adapt these as starting points.

## Table of Contents
1. [Webhook → Process → Respond](#1-webhook--process--respond)
2. [Scheduled ETL → Google Sheets](#2-scheduled-etl--google-sheets)
3. [AI Chat Agent with Memory](#3-ai-chat-agent-with-memory)
4. [HTTP Polling with Error Handling](#4-http-polling-with-error-handling)
5. [Multi-branch IF / Switch Router](#5-multi-branch-switch-router)
6. [Error Handler Workflow](#6-error-handler-workflow)

---

## 1. Webhook → Process → Respond

Receives a POST, transforms data, returns JSON response.

```json
{
  "name": "Webhook Process Respond",
  "nodes": [
    {
      "id": "node-001",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [240, 300],
      "parameters": {
        "httpMethod": "POST",
        "path": "process-data",
        "responseMode": "responseNode",
        "options": {}
      },
      "webhookId": "webhook-uuid-001"
    },
    {
      "id": "node-002",
      "name": "Validate Input",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [460, 300],
      "parameters": {
        "conditions": {
          "options": { "caseSensitive": true, "typeValidation": "strict", "version": 1 },
          "conditions": [
            {
              "id": "cond-001",
              "leftValue": "={{ $json.body.email }}",
              "rightValue": "",
              "operator": { "type": "string", "operation": "notEmpty" }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      }
    },
    {
      "id": "node-003",
      "name": "Transform Data",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3,
      "position": [680, 200],
      "parameters": {
        "mode": "manual",
        "assignments": {
          "assignments": [
            { "id": "f1", "name": "email", "value": "={{ $('Webhook').item.json.body.email.toLowerCase() }}", "type": "string" },
            { "id": "f2", "name": "processedAt", "value": "={{ $now.toISO() }}", "type": "string" },
            { "id": "f3", "name": "status", "value": "success", "type": "string" }
          ]
        },
        "options": {}
      }
    },
    {
      "id": "node-004",
      "name": "Respond Success",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1,
      "position": [900, 200],
      "parameters": {
        "respondWith": "json",
        "responseBody": "={{ JSON.stringify({ success: true, email: $json.email, processedAt: $json.processedAt }) }}",
        "options": { "responseCode": 200 }
      }
    },
    {
      "id": "node-005",
      "name": "Respond Error",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1,
      "position": [680, 420],
      "parameters": {
        "respondWith": "json",
        "responseBody": "{\"success\": false, \"error\": \"Email is required\"}",
        "options": { "responseCode": 400 }
      }
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[{ "node": "Validate Input", "type": "main", "index": 0 }]]
    },
    "Validate Input": {
      "main": [
        [{ "node": "Transform Data", "type": "main", "index": 0 }],
        [{ "node": "Respond Error", "type": "main", "index": 0 }]
      ]
    },
    "Transform Data": {
      "main": [[{ "node": "Respond Success", "type": "main", "index": 0 }]]
    }
  },
  "active": false,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```

---

## 2. Scheduled ETL → Google Sheets

Fetches data from an API on a schedule and appends to Google Sheets.

```json
{
  "name": "Scheduled ETL to Google Sheets",
  "nodes": [
    {
      "id": "node-001",
      "name": "Every Day at 9AM",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1,
      "position": [240, 300],
      "parameters": {
        "rule": { "interval": [{ "field": "cronExpression", "expression": "0 9 * * *" }] }
      }
    },
    {
      "id": "node-002",
      "name": "Fetch API Data",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4,
      "position": [460, 300],
      "parameters": {
        "method": "GET",
        "url": "https://api.example.com/records",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [{ "name": "date", "value": "={{ $today.toFormat('yyyy-MM-dd') }}" }]
        },
        "options": {}
      }
    },
    {
      "id": "node-003",
      "name": "Split Records",
      "type": "n8n-nodes-base.splitOut",
      "typeVersion": 1,
      "position": [680, 300],
      "parameters": {
        "fieldToSplitOut": "data",
        "options": {}
      }
    },
    {
      "id": "node-004",
      "name": "Format for Sheet",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3,
      "position": [900, 300],
      "parameters": {
        "mode": "manual",
        "assignments": {
          "assignments": [
            { "id": "f1", "name": "Date", "value": "={{ $today.toFormat('yyyy-MM-dd') }}", "type": "string" },
            { "id": "f2", "name": "ID", "value": "={{ $json.id }}", "type": "string" },
            { "id": "f3", "name": "Value", "value": "={{ $json.amount }}", "type": "number" },
            { "id": "f4", "name": "Status", "value": "={{ $json.status }}", "type": "string" }
          ]
        },
        "options": { "keepOnlySet": true }
      }
    },
    {
      "id": "node-005",
      "name": "Append to Sheet",
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4,
      "position": [1120, 300],
      "parameters": {
        "operation": "append",
        "documentId": { "__rl": true, "value": "YOUR_SPREADSHEET_ID", "mode": "id" },
        "sheetName": { "__rl": true, "value": "Sheet1", "mode": "name" },
        "columns": { "mappingMode": "autoMapInputData", "value": {} },
        "options": {}
      },
      "credentials": {
        "googleSheetsOAuth2Api": { "id": "YOUR_CRED_ID", "name": "Google Sheets" }
      }
    }
  ],
  "connections": {
    "Every Day at 9AM": { "main": [[{ "node": "Fetch API Data", "type": "main", "index": 0 }]] },
    "Fetch API Data": { "main": [[{ "node": "Split Records", "type": "main", "index": 0 }]] },
    "Split Records": { "main": [[{ "node": "Format for Sheet", "type": "main", "index": 0 }]] },
    "Format for Sheet": { "main": [[{ "node": "Append to Sheet", "type": "main", "index": 0 }]] }
  },
  "active": false,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```

---

## 3. AI Chat Agent with Memory

A conversational AI agent triggered by n8n's chat interface, with window memory and OpenAI.

```json
{
  "name": "AI Chat Agent with Memory",
  "nodes": [
    {
      "id": "node-001",
      "name": "Chat Trigger",
      "type": "@n8n/n8n-nodes-langchain.chatTrigger",
      "typeVersion": 1,
      "position": [240, 300],
      "parameters": {
        "options": {}
      },
      "webhookId": "chat-webhook-uuid"
    },
    {
      "id": "node-002",
      "name": "AI Agent",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 1.7,
      "position": [460, 300],
      "parameters": {
        "promptType": "auto",
        "options": {
          "systemMessage": "You are a helpful assistant. Be concise and friendly."
        }
      }
    },
    {
      "id": "node-003",
      "name": "OpenAI Chat Model",
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1,
      "position": [460, 500],
      "parameters": {
        "model": "gpt-4o-mini",
        "options": { "temperature": 0.7 }
      },
      "credentials": {
        "openAiApi": { "id": "YOUR_CRED_ID", "name": "OpenAI" }
      }
    },
    {
      "id": "node-004",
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
  ],
  "connections": {
    "Chat Trigger": {
      "main": [[{ "node": "AI Agent", "type": "main", "index": 0 }]]
    },
    "OpenAI Chat Model": {
      "ai_languageModel": [[{ "node": "AI Agent", "type": "ai_languageModel", "index": 0 }]]
    },
    "Window Buffer Memory": {
      "ai_memory": [[{ "node": "AI Agent", "type": "ai_memory", "index": 0 }]]
    }
  },
  "active": false,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```

---

## 4. HTTP Polling with Error Handling

Polls an API, handles failures gracefully, sends Slack alert on error.

```json
{
  "name": "HTTP Polling with Error Handling",
  "nodes": [
    {
      "id": "node-001",
      "name": "Every 15 Minutes",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1,
      "position": [240, 300],
      "parameters": {
        "rule": { "interval": [{ "field": "minutes", "minutesInterval": 15 }] }
      }
    },
    {
      "id": "node-002",
      "name": "Call API",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4,
      "position": [460, 300],
      "parameters": {
        "method": "GET",
        "url": "https://api.example.com/status",
        "options": {
          "response": { "response": { "fullResponse": false } }
        },
        "onError": "continueErrorOutput"
      }
    },
    {
      "id": "node-003",
      "name": "Check Status",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [680, 300],
      "parameters": {
        "conditions": {
          "options": { "caseSensitive": true, "typeValidation": "strict", "version": 1 },
          "conditions": [
            {
              "id": "cond-001",
              "leftValue": "={{ $json.status }}",
              "rightValue": "ok",
              "operator": { "type": "string", "operation": "equals" }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      }
    },
    {
      "id": "node-004",
      "name": "Process Success",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3,
      "position": [900, 200],
      "parameters": {
        "mode": "manual",
        "assignments": {
          "assignments": [
            { "id": "f1", "name": "result", "value": "={{ $json.data }}", "type": "string" },
            { "id": "f2", "name": "checkedAt", "value": "={{ $now.toISO() }}", "type": "string" }
          ]
        },
        "options": {}
      }
    },
    {
      "id": "node-005",
      "name": "Alert Slack",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 2,
      "position": [900, 420],
      "parameters": {
        "operation": "post",
        "resource": "message",
        "select": "channel",
        "channelId": { "__rl": true, "value": "#alerts", "mode": "name" },
        "messageType": "text",
        "text": "=⚠️ API check failed at {{ $now.toFormat('HH:mm') }}. Status: {{ $json.status }}",
        "otherOptions": {}
      },
      "credentials": {
        "slackApi": { "id": "YOUR_CRED_ID", "name": "Slack" }
      }
    }
  ],
  "connections": {
    "Every 15 Minutes": { "main": [[{ "node": "Call API", "type": "main", "index": 0 }]] },
    "Call API": { "main": [[{ "node": "Check Status", "type": "main", "index": 0 }]] },
    "Check Status": {
      "main": [
        [{ "node": "Process Success", "type": "main", "index": 0 }],
        [{ "node": "Alert Slack", "type": "main", "index": 0 }]
      ]
    }
  },
  "active": false,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```

---

## 5. Multi-branch Switch Router

Routes incoming data to different handlers based on a type field.

```json
{
  "name": "Multi-branch Router",
  "nodes": [
    {
      "id": "node-001",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [240, 300],
      "parameters": {
        "httpMethod": "POST",
        "path": "router",
        "responseMode": "onReceived",
        "options": {}
      },
      "webhookId": "router-webhook-uuid"
    },
    {
      "id": "node-002",
      "name": "Route by Type",
      "type": "n8n-nodes-base.switch",
      "typeVersion": 3,
      "position": [460, 300],
      "parameters": {
        "mode": "rules",
        "options": {},
        "rules": {
          "rules": [
            {
              "outputKey": "0",
              "conditions": {
                "options": { "caseSensitive": true, "typeValidation": "strict" },
                "conditions": [{ "id": "r1", "leftValue": "={{ $json.body.type }}", "rightValue": "order", "operator": { "type": "string", "operation": "equals" } }],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputName": "Order"
            },
            {
              "outputKey": "1",
              "conditions": {
                "options": { "caseSensitive": true, "typeValidation": "strict" },
                "conditions": [{ "id": "r2", "leftValue": "={{ $json.body.type }}", "rightValue": "refund", "operator": { "type": "string", "operation": "equals" } }],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputName": "Refund"
            },
            {
              "outputKey": "2",
              "conditions": {
                "options": { "caseSensitive": true, "typeValidation": "strict" },
                "conditions": [{ "id": "r3", "leftValue": "={{ $json.body.type }}", "rightValue": "support", "operator": { "type": "string", "operation": "equals" } }],
                "combinator": "and"
              },
              "renameOutput": true,
              "outputName": "Support"
            }
          ]
        },
        "fallbackOutput": "extra"
      }
    },
    {
      "id": "node-003",
      "name": "Handle Order",
      "type": "n8n-nodes-base.noOp",
      "typeVersion": 1,
      "position": [680, 160],
      "parameters": {}
    },
    {
      "id": "node-004",
      "name": "Handle Refund",
      "type": "n8n-nodes-base.noOp",
      "typeVersion": 1,
      "position": [680, 300],
      "parameters": {}
    },
    {
      "id": "node-005",
      "name": "Handle Support",
      "type": "n8n-nodes-base.noOp",
      "typeVersion": 1,
      "position": [680, 440],
      "parameters": {}
    }
  ],
  "connections": {
    "Webhook": { "main": [[{ "node": "Route by Type", "type": "main", "index": 0 }]] },
    "Route by Type": {
      "main": [
        [{ "node": "Handle Order", "type": "main", "index": 0 }],
        [{ "node": "Handle Refund", "type": "main", "index": 0 }],
        [{ "node": "Handle Support", "type": "main", "index": 0 }]
      ]
    }
  },
  "active": false,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```

---

## 6. Error Handler Workflow

A dedicated error-catching workflow. Set this as the `errorWorkflow` in other workflows' settings.

```json
{
  "name": "Error Handler",
  "nodes": [
    {
      "id": "node-001",
      "name": "On Workflow Error",
      "type": "n8n-nodes-base.errorTrigger",
      "typeVersion": 1,
      "position": [240, 300],
      "parameters": {}
    },
    {
      "id": "node-002",
      "name": "Format Error Message",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3,
      "position": [460, 300],
      "parameters": {
        "mode": "manual",
        "assignments": {
          "assignments": [
            { "id": "f1", "name": "workflowName", "value": "={{ $json.workflow.name }}", "type": "string" },
            { "id": "f2", "name": "errorMessage", "value": "={{ $json.execution.error.message }}", "type": "string" },
            { "id": "f3", "name": "executionId", "value": "={{ $json.execution.id }}", "type": "string" },
            { "id": "f4", "name": "timestamp", "value": "={{ $now.toISO() }}", "type": "string" }
          ]
        },
        "options": { "keepOnlySet": true }
      }
    },
    {
      "id": "node-003",
      "name": "Notify Slack",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 2,
      "position": [680, 300],
      "parameters": {
        "operation": "post",
        "resource": "message",
        "select": "channel",
        "channelId": { "__rl": true, "value": "#errors", "mode": "name" },
        "messageType": "text",
        "text": "=🔴 *Workflow Error*\n*Workflow:* {{ $json.workflowName }}\n*Error:* {{ $json.errorMessage }}\n*Execution ID:* {{ $json.executionId }}\n*Time:* {{ $json.timestamp }}",
        "otherOptions": {}
      },
      "credentials": {
        "slackApi": { "id": "YOUR_CRED_ID", "name": "Slack" }
      }
    }
  ],
  "connections": {
    "On Workflow Error": { "main": [[{ "node": "Format Error Message", "type": "main", "index": 0 }]] },
    "Format Error Message": { "main": [[{ "node": "Notify Slack", "type": "main", "index": 0 }]] }
  },
  "active": true,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```

To use this as the error handler for another workflow, add to that workflow's settings:
```json
"settings": {
  "executionOrder": "v1",
  "errorWorkflow": "ID_OF_THIS_ERROR_HANDLER_WORKFLOW"
}
```

---

## 7. AI Agent with Tool Calling

An AI Agent with two tools: an HTTP tool for live data and a Code tool for calculation. Triggered by webhook.

```json
{
  "name": "AI Agent with Tools",
  "nodes": [
    {
      "id": "node-001",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [240, 300],
      "parameters": {
        "httpMethod": "POST",
        "path": "ai-agent",
        "responseMode": "responseNode",
        "options": {}
      },
      "webhookId": "agent-webhook-uuid"
    },
    {
      "id": "node-002",
      "name": "AI Agent",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 1.7,
      "position": [460, 300],
      "parameters": {
        "promptType": "define",
        "text": "={{ $json.body.question }}",
        "options": {
          "systemMessage": "You are a helpful assistant with access to weather data and a calculator. Use the tools when needed to answer the user's question accurately."
        }
      }
    },
    {
      "id": "node-003",
      "name": "OpenAI Chat Model",
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1,
      "position": [340, 500],
      "parameters": {
        "model": "gpt-4o",
        "options": { "temperature": 0 }
      },
      "credentials": {
        "openAiApi": { "id": "YOUR_CRED_ID", "name": "OpenAI" }
      }
    },
    {
      "id": "node-004",
      "name": "Get Weather Tool",
      "type": "@n8n/n8n-nodes-langchain.toolHttpRequest",
      "typeVersion": 1,
      "position": [560, 500],
      "parameters": {
        "name": "get_weather",
        "description": "Get current weather for a location. Input: city name (string).",
        "method": "GET",
        "url": "https://wttr.in/{city}?format=j1",
        "optimizeResponse": true,
        "options": {}
      }
    },
    {
      "id": "node-005",
      "name": "Calculator Tool",
      "type": "@n8n/n8n-nodes-langchain.toolCode",
      "typeVersion": 1,
      "position": [780, 500],
      "parameters": {
        "name": "calculator",
        "description": "Evaluate a mathematical expression. Input: a valid JavaScript math expression as a string (e.g. '(10 + 5) * 2').",
        "language": "javaScript",
        "jsCode": "try {\n  const result = eval(query);\n  return String(result);\n} catch (e) {\n  return 'Error: ' + e.message;\n}"
      }
    },
    {
      "id": "node-006",
      "name": "Respond to Webhook",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1,
      "position": [680, 300],
      "parameters": {
        "respondWith": "json",
        "responseBody": "={{ JSON.stringify({ answer: $json.output }) }}",
        "options": { "responseCode": 200 }
      }
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[{ "node": "AI Agent", "type": "main", "index": 0 }]]
    },
    "AI Agent": {
      "main": [[{ "node": "Respond to Webhook", "type": "main", "index": 0 }]]
    },
    "OpenAI Chat Model": {
      "ai_languageModel": [[{ "node": "AI Agent", "type": "ai_languageModel", "index": 0 }]]
    },
    "Get Weather Tool": {
      "ai_tool": [[{ "node": "AI Agent", "type": "ai_tool", "index": 0 }]]
    },
    "Calculator Tool": {
      "ai_tool": [[{ "node": "AI Agent", "type": "ai_tool", "index": 0 }]]
    }
  },
  "active": false,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```

---

## 8. Webhook with Bearer Token Auth

Webhook that validates a Bearer token before processing. Returns 401 if the token is missing or wrong.

```json
{
  "name": "Webhook with Auth",
  "nodes": [
    {
      "id": "node-001",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [240, 300],
      "parameters": {
        "httpMethod": "POST",
        "path": "secure-endpoint",
        "responseMode": "responseNode",
        "options": {}
      },
      "webhookId": "auth-webhook-uuid"
    },
    {
      "id": "node-002",
      "name": "Validate Token",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [460, 300],
      "parameters": {
        "conditions": {
          "options": { "caseSensitive": true, "typeValidation": "strict", "version": 1 },
          "conditions": [
            {
              "id": "cond-001",
              "leftValue": "={{ $json.headers.authorization }}",
              "rightValue": "Bearer YOUR_SECRET_TOKEN",
              "operator": { "type": "string", "operation": "equals" }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      }
    },
    {
      "id": "node-003",
      "name": "Process Request",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3,
      "position": [680, 200],
      "parameters": {
        "mode": "manual",
        "assignments": {
          "assignments": [
            { "id": "f1", "name": "result", "value": "={{ $('Webhook').item.json.body.data }}", "type": "string" },
            { "id": "f2", "name": "processedAt", "value": "={{ $now.toISO() }}", "type": "string" }
          ]
        },
        "options": {}
      }
    },
    {
      "id": "node-004",
      "name": "Respond Success",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1,
      "position": [900, 200],
      "parameters": {
        "respondWith": "json",
        "responseBody": "={{ JSON.stringify({ success: true, result: $json.result }) }}",
        "options": { "responseCode": 200 }
      }
    },
    {
      "id": "node-005",
      "name": "Respond Unauthorized",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1,
      "position": [680, 420],
      "parameters": {
        "respondWith": "json",
        "responseBody": "{\"error\": \"Unauthorized\", \"message\": \"Invalid or missing Bearer token\"}",
        "options": { "responseCode": 401 }
      }
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[{ "node": "Validate Token", "type": "main", "index": 0 }]]
    },
    "Validate Token": {
      "main": [
        [{ "node": "Process Request", "type": "main", "index": 0 }],
        [{ "node": "Respond Unauthorized", "type": "main", "index": 0 }]
      ]
    },
    "Process Request": {
      "main": [[{ "node": "Respond Success", "type": "main", "index": 0 }]]
    }
  },
  "active": false,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```

---

## 9. Batch Processing Loop

Processes a large list of items in chunks of 10 using Split In Batches. Sends each batch to an API, then aggregates results when done.

```json
{
  "name": "Batch Processing Loop",
  "nodes": [
    {
      "id": "node-001",
      "name": "When clicking 'Test workflow'",
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [240, 300],
      "parameters": {}
    },
    {
      "id": "node-002",
      "name": "Get All Records",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4,
      "position": [460, 300],
      "parameters": {
        "method": "GET",
        "url": "https://api.example.com/records",
        "options": {}
      }
    },
    {
      "id": "node-003",
      "name": "Split Records",
      "type": "n8n-nodes-base.splitOut",
      "typeVersion": 1,
      "position": [680, 300],
      "parameters": {
        "fieldToSplitOut": "data",
        "options": {}
      }
    },
    {
      "id": "node-004",
      "name": "Split In Batches",
      "type": "n8n-nodes-base.splitInBatches",
      "typeVersion": 3,
      "position": [900, 300],
      "parameters": {
        "batchSize": 10,
        "options": {}
      }
    },
    {
      "id": "node-005",
      "name": "Process Batch",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4,
      "position": [1120, 200],
      "parameters": {
        "method": "POST",
        "url": "https://api.example.com/process",
        "sendBody": true,
        "bodyContentType": "json",
        "jsonBody": "={{ JSON.stringify({ id: $json.id, value: $json.value }) }}",
        "options": {}
      }
    },
    {
      "id": "node-006",
      "name": "All Batches Done",
      "type": "n8n-nodes-base.noOp",
      "typeVersion": 1,
      "position": [1120, 420],
      "parameters": {}
    }
  ],
  "connections": {
    "When clicking 'Test workflow'": {
      "main": [[{ "node": "Get All Records", "type": "main", "index": 0 }]]
    },
    "Get All Records": {
      "main": [[{ "node": "Split Records", "type": "main", "index": 0 }]]
    },
    "Split Records": {
      "main": [[{ "node": "Split In Batches", "type": "main", "index": 0 }]]
    },
    "Split In Batches": {
      "main": [
        [{ "node": "Process Batch", "type": "main", "index": 0 }],
        [{ "node": "All Batches Done", "type": "main", "index": 0 }]
      ]
    },
    "Process Batch": {
      "main": [[{ "node": "Split In Batches", "type": "main", "index": 0 }]]
    }
  },
  "active": false,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```

---

## 10. Database Sync — Postgres to Supabase

Reads rows from Postgres, filters new records, and upserts them to Supabase. Runs on a schedule.

```json
{
  "name": "Database Sync Postgres to Supabase",
  "nodes": [
    {
      "id": "node-001",
      "name": "Every Hour",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1,
      "position": [240, 300],
      "parameters": {
        "rule": { "interval": [{ "field": "hours", "hoursInterval": 1 }] }
      }
    },
    {
      "id": "node-002",
      "name": "Read from Postgres",
      "type": "n8n-nodes-base.postgres",
      "typeVersion": 2,
      "position": [460, 300],
      "parameters": {
        "operation": "executeQuery",
        "query": "SELECT * FROM orders WHERE synced_at IS NULL OR synced_at < NOW() - INTERVAL '1 hour' LIMIT 500",
        "additionalFields": {}
      },
      "credentials": {
        "postgres": { "id": "YOUR_CRED_ID", "name": "Postgres DB" }
      }
    },
    {
      "id": "node-003",
      "name": "Check Has Rows",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [680, 300],
      "parameters": {
        "conditions": {
          "options": { "caseSensitive": true, "typeValidation": "strict", "version": 1 },
          "conditions": [
            {
              "id": "cond-001",
              "leftValue": "={{ $input.all().length }}",
              "rightValue": 0,
              "operator": { "type": "number", "operation": "gt" }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      }
    },
    {
      "id": "node-004",
      "name": "Format for Supabase",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3,
      "position": [900, 200],
      "parameters": {
        "mode": "manual",
        "assignments": {
          "assignments": [
            { "id": "f1", "name": "order_id", "value": "={{ $json.id }}", "type": "string" },
            { "id": "f2", "name": "customer_email", "value": "={{ $json.customer_email }}", "type": "string" },
            { "id": "f3", "name": "amount", "value": "={{ $json.amount }}", "type": "number" },
            { "id": "f4", "name": "status", "value": "={{ $json.status }}", "type": "string" },
            { "id": "f5", "name": "synced_at", "value": "={{ $now.toISO() }}", "type": "string" }
          ]
        },
        "options": { "keepOnlySet": true }
      }
    },
    {
      "id": "node-005",
      "name": "Upsert to Supabase",
      "type": "n8n-nodes-base.supabase",
      "typeVersion": 1,
      "position": [1120, 200],
      "parameters": {
        "operation": "upsert",
        "tableId": "orders",
        "fieldsUi": {
          "fieldValues": [
            { "fieldId": "order_id", "fieldValue": "={{ $json.order_id }}" },
            { "fieldId": "customer_email", "fieldValue": "={{ $json.customer_email }}" },
            { "fieldId": "amount", "fieldValue": "={{ $json.amount }}" },
            { "fieldId": "status", "fieldValue": "={{ $json.status }}" },
            { "fieldId": "synced_at", "fieldValue": "={{ $json.synced_at }}" }
          ]
        }
      },
      "credentials": {
        "supabaseApi": { "id": "YOUR_CRED_ID", "name": "Supabase" }
      }
    },
    {
      "id": "node-006",
      "name": "No New Records",
      "type": "n8n-nodes-base.noOp",
      "typeVersion": 1,
      "position": [900, 420],
      "parameters": {}
    }
  ],
  "connections": {
    "Every Hour": {
      "main": [[{ "node": "Read from Postgres", "type": "main", "index": 0 }]]
    },
    "Read from Postgres": {
      "main": [[{ "node": "Check Has Rows", "type": "main", "index": 0 }]]
    },
    "Check Has Rows": {
      "main": [
        [{ "node": "Format for Supabase", "type": "main", "index": 0 }],
        [{ "node": "No New Records", "type": "main", "index": 0 }]
      ]
    },
    "Format for Supabase": {
      "main": [[{ "node": "Upsert to Supabase", "type": "main", "index": 0 }]]
    }
  },
  "active": false,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```

---

## 11. Notification Fanout

Single trigger sends a notification in parallel to Slack, Gmail, and Telegram.

```json
{
  "name": "Notification Fanout",
  "nodes": [
    {
      "id": "node-001",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [240, 300],
      "parameters": {
        "httpMethod": "POST",
        "path": "notify",
        "responseMode": "onReceived",
        "options": {}
      },
      "webhookId": "fanout-webhook-uuid"
    },
    {
      "id": "node-002",
      "name": "Prepare Message",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3,
      "position": [460, 300],
      "parameters": {
        "mode": "manual",
        "assignments": {
          "assignments": [
            { "id": "f1", "name": "title", "value": "={{ $json.body.title }}", "type": "string" },
            { "id": "f2", "name": "body", "value": "={{ $json.body.message }}", "type": "string" },
            { "id": "f3", "name": "severity", "value": "={{ $json.body.severity ?? 'info' }}", "type": "string" },
            { "id": "f4", "name": "timestamp", "value": "={{ $now.toFormat('yyyy-MM-dd HH:mm') }}", "type": "string" }
          ]
        },
        "options": {}
      }
    },
    {
      "id": "node-003",
      "name": "Send Slack",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 2,
      "position": [680, 160],
      "parameters": {
        "operation": "post",
        "resource": "message",
        "select": "channel",
        "channelId": { "__rl": true, "value": "#notifications", "mode": "name" },
        "messageType": "text",
        "text": "=*{{ $json.title }}* ({{ $json.severity }})\n{{ $json.body }}\n_{{ $json.timestamp }}_",
        "otherOptions": {}
      },
      "credentials": {
        "slackApi": { "id": "YOUR_CRED_ID", "name": "Slack" }
      }
    },
    {
      "id": "node-004",
      "name": "Send Gmail",
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2,
      "position": [680, 300],
      "parameters": {
        "operation": "send",
        "toList": "alerts@yourdomain.com",
        "subject": "=[{{ $json.severity.toUpperCase() }}] {{ $json.title }}",
        "message": "={{ $json.body }}\n\nSent at: {{ $json.timestamp }}",
        "options": {}
      },
      "credentials": {
        "gmailOAuth2": { "id": "YOUR_CRED_ID", "name": "Gmail account" }
      }
    },
    {
      "id": "node-005",
      "name": "Send Telegram",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1,
      "position": [680, 440],
      "parameters": {
        "operation": "sendMessage",
        "chatId": "YOUR_TELEGRAM_CHAT_ID",
        "text": "=*{{ $json.title }}*\n{{ $json.body }}\n_{{ $json.timestamp }}_",
        "additionalFields": { "parse_mode": "Markdown" }
      },
      "credentials": {
        "telegramApi": { "id": "YOUR_CRED_ID", "name": "Telegram Bot" }
      }
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[{ "node": "Prepare Message", "type": "main", "index": 0 }]]
    },
    "Prepare Message": {
      "main": [
        [
          { "node": "Send Slack", "type": "main", "index": 0 },
          { "node": "Send Gmail", "type": "main", "index": 0 },
          { "node": "Send Telegram", "type": "main", "index": 0 }
        ]
      ]
    }
  },
  "active": false,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```
