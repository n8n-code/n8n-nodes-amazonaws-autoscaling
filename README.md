# @n8n-dev/n8n-nodes-amazonaws-autoscaling

![amazonaws-autoscaling Banner](banner.svg)

[![npm version](https://img.shields.io/npm/v/@n8n-dev/n8n-nodes-amazonaws-autoscaling.svg)](https://www.npmjs.com/package/@n8n-dev/n8n-nodes-amazonaws-autoscaling)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

**Stop writing amazonaws-autoscaling API integrations by hand.**

Every time you connect n8n to amazonaws-autoscaling, you waste hours mapping endpoints, defining parameters, and debugging schemas. You copy-paste from docs, fix edge cases, and pray nothing breaks.

**What if connecting n8n to amazonaws-autoscaling took 5 minutes, not half a day?**

This node gives you **1+ resources** out of the box: **Default**: with full CRUD operations, typed parameters, and zero manual configuration.

---

## What You Get

- **Zero boilerplate**: Resources, operations, and fields are pre-configured and ready to use
- **Full CRUD**: Create, read, update, and delete support where the API allows it
- **Typed parameters**: No more guessing field types
- **Built-in auth**: API key authentication, ready to go
- **Declarative**: Native n8n performance, no custom execute() overhead

---

## Install

```bash
npm install @n8n-dev/n8n-nodes-amazonaws-autoscaling
```

**Or in n8n:**
1. **Settings → Community Nodes → Install**
2. Search: `@n8n-dev/n8n-nodes-amazonaws-autoscaling`
3. Click **Install**

---

## Quick Start

1. Install the node (above)
2. Add credentials: **amazonaws-autoscaling API** → paste your API key
3. Drag the **amazonaws-autoscaling** node into your workflow
4. Pick a resource → pick an operation → done.

That's it. No configuration files. No code. It just works.

---

## Resources

<details>
<summary><b>Default</b> (130 operations)</summary>

- Get Attach Instances
- Post Attach Instances
- Get Attach Load Balancer Target Groups
- Post Attach Load Balancer Target Groups
- Get Attach Load Balancers
- Post Attach Load Balancers
- Get Attach Traffic Sources
- Post Attach Traffic Sources
- Get Batch Delete Scheduled Action
- Post Batch Delete Scheduled Action
- Get Batch Put Scheduled Update Group Action
- Post Batch Put Scheduled Update Group Action
- Get Cancel Instance Refresh
- Post Cancel Instance Refresh
- Get Complete Lifecycle Action
- Post Complete Lifecycle Action
- Get Create Auto Scaling Group
- Post Create Auto Scaling Group
- Get Create Launch Configuration
- Post Create Launch Configuration
- Get Create Or Update Tags
- Post Create Or Update Tags
- Get Delete Auto Scaling Group
- Post Delete Auto Scaling Group
- Get Delete Launch Configuration
- Post Delete Launch Configuration
- Get Delete Lifecycle Hook
- Post Delete Lifecycle Hook
- Get Delete Notification Configuration
- Post Delete Notification Configuration
- Get Delete Policy
- Post Delete Policy
- Get Delete Scheduled Action
- Post Delete Scheduled Action
- Get Delete Tags
- Post Delete Tags
- Get Delete Warm Pool
- Post Delete Warm Pool
- Get Describe Account Limits
- Post Describe Account Limits
- Get Describe Adjustment Types
- Post Describe Adjustment Types
- Get Describe Auto Scaling Groups
- Post Describe Auto Scaling Groups
- Get Describe Auto Scaling Instances
- Post Describe Auto Scaling Instances
- Get Describe Auto Scaling Notification Types
- Post Describe Auto Scaling Notification Types
- Get Describe Instance Refreshes
- Post Describe Instance Refreshes
- Get Describe Launch Configurations
- Post Describe Launch Configurations
- Get Describe Lifecycle Hook Types
- Post Describe Lifecycle Hook Types
- Get Describe Lifecycle Hooks
- Post Describe Lifecycle Hooks
- Get Describe Load Balancer Target Groups
- Post Describe Load Balancer Target Groups
- Get Describe Load Balancers
- Post Describe Load Balancers
- Get Describe Metric Collection Types
- Post Describe Metric Collection Types
- Get Describe Notification Configurations
- Post Describe Notification Configurations
- Get Describe Policies
- Post Describe Policies
- Get Describe Scaling Activities
- Post Describe Scaling Activities
- Get Describe Scaling Process Types
- Post Describe Scaling Process Types
- Get Describe Scheduled Actions
- Post Describe Scheduled Actions
- Get Describe Tags
- Post Describe Tags
- Get Describe Termination Policy Types
- Post Describe Termination Policy Types
- Get Describe Traffic Sources
- Post Describe Traffic Sources
- Get Describe Warm Pool
- Post Describe Warm Pool
- Get Detach Instances
- Post Detach Instances
- Get Detach Load Balancer Target Groups
- Post Detach Load Balancer Target Groups
- Get Detach Load Balancers
- Post Detach Load Balancers
- Get Detach Traffic Sources
- Post Detach Traffic Sources
- Get Disable Metrics Collection
- Post Disable Metrics Collection
- Get Enable Metrics Collection
- Post Enable Metrics Collection
- Get Enter Standby
- Post Enter Standby
- Get Execute Policy
- Post Execute Policy
- Get Exit Standby
- Post Exit Standby
- Get Get Predictive Scaling Forecast
- Post Get Predictive Scaling Forecast
- Get Put Lifecycle Hook
- Post Put Lifecycle Hook
- Get Put Notification Configuration
- Post Put Notification Configuration
- Get Put Scaling Policy
- Post Put Scaling Policy
- Get Put Scheduled Update Group Action
- Post Put Scheduled Update Group Action
- Get Put Warm Pool
- Post Put Warm Pool
- Get Record Lifecycle Action Heartbeat
- Post Record Lifecycle Action Heartbeat
- Get Resume Processes
- Post Resume Processes
- Get Rollback Instance Refresh
- Post Rollback Instance Refresh
- Get Set Desired Capacity
- Post Set Desired Capacity
- Get Set Instance Health
- Post Set Instance Health
- Get Set Instance Protection
- Post Set Instance Protection
- Get Start Instance Refresh
- Post Start Instance Refresh
- Get Suspend Processes
- Post Suspend Processes
- Get Terminate Instance In Auto Scaling Group
- Post Terminate Instance In Auto Scaling Group
- Get Update Auto Scaling Group
- Post Update Auto Scaling Group

</details>

---

## Why This Node?

**Without this node:**
- Hours of manual API integration
- Copy-pasting from amazonaws-autoscaling docs
- Debugging auth, pagination, error handling
- Maintaining your own client code

**With this node:**
- Install → configure → use. 5 minutes.
- Auto-generated from the official amazonaws-autoscaling OpenAPI spec
- Always up to date when the API changes
- Native n8n performance

---

## Auto-Generated
This node was auto-generated from the official **amazonaws-autoscaling** OpenAPI specification using
[@n8n-dev/n8n-openapi-node-ultimate](https://github.com/kelvinzer0/n8n-openapi-node-ultimate),
then validated against the live API so you get accurate types and real parameters, not guesswork.

When the amazonaws-autoscaling API updates, this node updates too.

---

## Support This Project

If this node saved you hours of work, consider supporting continued development, new APIs, better error handling, and faster updates.

[![Keep It Moving.](https://crypto-donate.insidexofficial.workers.dev/eyJ0aXRsZSI6IktlZXAgSXQgTW92aW5nIiwiZGVzYyI6Ik9uZSBkZXZlbG9wZXIgYnVpbHQgYSB0b29sIHRoYXQgYXV0by1nZW5lcmF0ZXNcbm44biBub2RlcyBmcm9tIGFueSBPcGVuQVBJIHNwZWMuXG5cbllvdXIgZG9uYXRpb24gZnVuZHMgbmV3IGZlYXR1cmVzLCBtb3JlIEFQSSBzdXBwb3J0LFxuYW5kIGJldHRlciB0b29saW5nIGZvciBldmVyeSBkZXZlbG9wZXIgYWZ0ZXIgeW91LiIsInRhcmdldCI6NTAwMCwiYWRkcmVzc2VzIjp7ImV0aGVyZXVtIjoiMHhmMDU1NWQ0MGRiRkI0ZTNCZjA3MDQ0MjgyQjc4RjJmRTFmNTFFZjcyIiwic29sYW5hIjoiNlpEVk5BYmpZZExEcXo4cGt3VUNHYllaNVV3QlFranB0QzU1Wk5vTFcybVUifSwiZGlzY29yZCI6Imh0dHBzOi8vZGlzY29yZC5nZy9wdERaOGU0aDkzIn0/badge)](https://n8n-code.github.io/membership/#/eyJ0aXRsZSI6IktlZXAgSXQgTW92aW5nIiwiZGVzYyI6Ik9uZSBkZXZlbG9wZXIgYnVpbHQgYSB0b29sIHRoYXQgYXV0by1nZW5lcmF0ZXNcbm44biBub2RlcyBmcm9tIGFueSBPcGVuQVBJIHNwZWMuXG5cbllvdXIgZG9uYXRpb24gZnVuZHMgbmV3IGZlYXR1cmVzLCBtb3JlIEFQSSBzdXBwb3J0LFxuYW5kIGJldHRlciB0b29saW5nIGZvciBldmVyeSBkZXZlbG9wZXIgYWZ0ZXIgeW91LiIsInRhcmdldCI6NTAwMCwiYWRkcmVzc2VzIjp7ImV0aGVyZXVtIjoiMHhmMDU1NWQ0MGRiRkI0ZTNCZjA3MDQ0MjgyQjc4RjJmRTFmNTFFZjcyIiwic29sYW5hIjoiNlpEVk5BYmpZZExEcXo4cGt3VUNHYllaNVV3QlFranB0QzU1Wk5vTFcybVUifSwiZGlzY29yZCI6Imh0dHBzOi8vZGlzY29yZC5nZy9wdERaOGU0aDkzIn0)

---

## License

MIT © [kelvinzer0](https://github.com/n8n-code)
