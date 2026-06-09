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

| Resource | Operations |
|----------|------------|
| Default | Get attach instances, Post attach instances, Get attach load balancer target groups, Post attach load balancer target groups, Get attach load balancers, Post attach load balancers, Get attach traffic sources, Post attach traffic sources, Get batch delete scheduled action, Post batch delete scheduled action, Get batch put scheduled update group action, Post batch put scheduled update group action, Get cancel instance refresh, Post cancel instance refresh, Get complete lifecycle action, Post complete lifecycle action, Get create auto scaling group, Post create auto scaling group, Get create launch configuration, Post create launch configuration, Get create or update tags, Post create or update tags, Get delete auto scaling group, Post delete auto scaling group, Get delete launch configuration, Post delete launch configuration, Get delete lifecycle hook, Post delete lifecycle hook, Get delete notification configuration, Post delete notification configuration, Get delete policy, Post delete policy, Get delete scheduled action, Post delete scheduled action, Get delete tags, Post delete tags, Get delete warm pool, Post delete warm pool, Get describe account limits, Post describe account limits, Get describe adjustment types, Post describe adjustment types, Get describe auto scaling groups, Post describe auto scaling groups, Get describe auto scaling instances, Post describe auto scaling instances, Get describe auto scaling notification types, Post describe auto scaling notification types, Get describe instance refreshes, Post describe instance refreshes, Get describe launch configurations, Post describe launch configurations, Get describe lifecycle hook types, Post describe lifecycle hook types, Get describe lifecycle hooks, Post describe lifecycle hooks, Get describe load balancer target groups, Post describe load balancer target groups, Get describe load balancers, Post describe load balancers, Get describe metric collection types, Post describe metric collection types, Get describe notification configurations, Post describe notification configurations, Get describe policies, Post describe policies, Get describe scaling activities, Post describe scaling activities, Get describe scaling process types, Post describe scaling process types, Get describe scheduled actions, Post describe scheduled actions, Get describe tags, Post describe tags, Get describe termination policy types, Post describe termination policy types, Get describe traffic sources, Post describe traffic sources, Get describe warm pool, Post describe warm pool, Get detach instances, Post detach instances, Get detach load balancer target groups, Post detach load balancer target groups, Get detach load balancers, Post detach load balancers, Get detach traffic sources, Post detach traffic sources, Get disable metrics collection, Post disable metrics collection, Get enable metrics collection, Post enable metrics collection, Get enter standby, Post enter standby, Get execute policy, Post execute policy, Get exit standby, Post exit standby, Get get predictive scaling forecast, Post get predictive scaling forecast, Get put lifecycle hook, Post put lifecycle hook, Get put notification configuration, Post put notification configuration, Get put scaling policy, Post put scaling policy, Get put scheduled update group action, Post put scheduled update group action, Get put warm pool, Post put warm pool, Get record lifecycle action heartbeat, Post record lifecycle action heartbeat, Get resume processes, Post resume processes, Get rollback instance refresh, Post rollback instance refresh, Get set desired capacity, Post set desired capacity, Get set instance health, Post set instance health, Get set instance protection, Post set instance protection, Get start instance refresh, Post start instance refresh, Get suspend processes, Post suspend processes, Get terminate instance in auto scaling group, Post terminate instance in auto scaling group, Get update auto scaling group, Post update auto scaling group |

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
