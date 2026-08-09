# FlowHopper

### Stateful API mocking for realistic workflow and frontend testing.

Simulate authentication, payments, retries, failures, and multi-step API workflows without building a backend.

[![Website](https://img.shields.io/badge/Website-flowhopper.com-blue)](https://flowhopper.com)

---

## 🚀 Try FlowHopper

Build and test realistic API workflows without waiting for a backend.

**[Try FlowHopper →](https://flowhopper.com)**


---

## What is FlowHopper?

FlowHopper lets developers simulate **stateful API behavior** using scenario-driven APIs.

Instead of returning the same response every time an endpoint is called, FlowHopper can change its response based on the current session state and previous requests.

For example:

```text
Login
  ↓
200 OK
  ↓
Checkout
  ↓
500 Payment Gateway Timeout
  ↓
Retry Checkout
  ↓
200 Payment Successful


### Step 2 — Commit it

At the bottom of GitHub's editor:

**Commit changes**

Use:

```text
docs: create FlowHopper README
