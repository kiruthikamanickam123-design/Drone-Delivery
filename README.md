# Drone Medicine Delivery Agent (n8n)

An AI agent workflow built in n8n. It plans, checks and approves medicine delivery by drone to villages.

## Real-World Idea

A village needs medicine. You are the manager of a drone delivery company. Before sending a drone, the workflow follows these steps.

## Workflow Steps

| Step | Node | What it does |
|---|---|---|
| 1. Webhook | Webhook | Receives the medicine delivery request |
| 2. Guardrail | If | Checks if the delivery location is allowed. Stops if not allowed |
| 3. Memory (read) | Get Past Deliveries + Build History | Reads past deliveries to the same village |
| 4. Planner | Planner AI (Gemini) | Checks distance, weather and drones, then selects the best drone |
| 5. Critic | Critic AI (Gemini) + IF1 | Checks if the plan is safe |
| 6. Human Approval | Manager Approval | Manager approves or rejects high risk deliveries |
| 7. Memory (write) | Data Table | Saves every delivery result |

## Files in this Repository

| File | Description |
|---|---|
| `Drone_Medicine_Delivery_Agent.json` | The n8n workflow. Import it into n8n |
| `test-cases.txt` | Sample JSON requests to test the workflow in Postman |
| `workflow.png` | Screenshot of the workflow (optional) |

## Setup

1. Open n8n.
2. Click the three dots (...) at the top right, then **Import from file**.
3. Select `Drone_Medicine_Delivery_Agent.json`.
4. Add your own **Gemini API key** in the **Planner AI** and **Critic AI** nodes.
5. Create a **Data Table** named `delivery_history` with these String columns:
   - `village`
   - `customer_name`
   - `medicine`
   - `risk_level`
   - `result`
6. Select this table in the Data Table nodes (Get Past Deliveries and the three Save nodes).
7. Click **Save**.

## How to Test (Postman)

1. In n8n, click **Execute workflow**.
2. Open the **Webhook** node and copy the **Test URL** (it has `webhook-test`).
3. In Postman, choose **POST** and paste the URL.
4. Click **Body**, select **raw**, and change **Text** to **JSON**.
5. Paste one of the test requests below and click **Send**.

Click **Execute workflow** again before every new request. The Test URL works only once.

### Test 1: Low risk (result: AUTO APPROVED)

```json
{
  "customer_name": "Arun",
  "village": "Green Village",
  "medicine": "First Aid Kit",
  "distance_km": 5,
  "weather": "Clear",
  "available_drones": 2,
  "risk_level": "low"
}
```

The workflow ends at **Edit Fields2**, then **Save Auto Approved**.

### Test 2: High risk, manager APPROVES (result: MANAGER APPROVED)

```json
{
  "customer_name": "Arun",
  "village": "Green Village",
  "medicine": "First Aid Kit",
  "distance_km": 5,
  "weather": "Clear",
  "available_drones": 2,
  "risk_level": "high"
}
```

1. **Manager Approval** shows **Waiting**.
2. Open the **Medicine Delivery Approval** form from the Manager Approval node.
3. Choose **APPROVE** and click **Submit**.

The workflow ends at **Edit Fields**, then **Save Manager Approved**.

### Test 3: High risk, manager REJECTS (result: MANAGER REJECTED)

Use the same JSON as Test 2. Open the form and choose **REJECT**.

The workflow ends at **Edit Fields1**, then **Save Manager Rejected**.

### Unsafe plan

Send a request with `"distance_km": 50` and `"weather": "Storm"`. The Critic AI rejects the plan and the workflow ends at **Edit Fields3**.

## Results Summary

| Case | Final result |
|---|---|
| Low risk | AUTO APPROVED |
| High risk + manager approves | MANAGER APPROVED |
| High risk + manager rejects | MANAGER REJECTED |
| Unsafe plan | Rejected by Critic AI |

## Tools Used

- n8n (workflow automation)
- Google Gemini API (Planner AI and Critic AI)
- n8n Data Tables (memory)
- Postman (testing)

## Note

The Critic AI is an AI model, so its answer can change between runs. If a safe request is rejected, send it again.
