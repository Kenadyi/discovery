# Nitro License Intelligence

Nitro License Intelligence is a prompt-only EDA software-license analysis agent for Microsoft Discovery.

It helps engineering, IT, infrastructure, and license-management teams understand Nitro License Monitor and FlexNet license availability, consumption, utilization, denials, capacity risks, and optimization opportunities from supplied data.

## Overview

Nitro License Intelligence is designed for teams responsible for EDA software licensing in FlexNet license environments.

This catalog version is a prompt-only agent. It does not automatically access the Nitro backend,
FlexNet license servers, databases, or live telemetry. Users must supply relevant license data in
the conversation or through supported Microsoft Discovery context.

The agent helps users interpret license data and answer operational questions such as:

- Which license features are close to capacity?
- Which features have the highest utilization?
- Are there recurring license denials?
- Which users or hosts are consuming the most licenses?
- Are there potentially underutilized license pools?
- Where could future capacity risks occur?
- How has license utilization changed over time?

The agent supports analysis and decision-making. It does not directly change license-server configuration or licensing entitlements.

## Architecture

Nitro License Intelligence is implemented as a Microsoft Discovery `kind: prompt` agent.

The agent uses the Azure AI Foundry chat model selected during deployment.

Data flow:

User question
→ Microsoft Discovery
→ Nitro License Intelligence prompt agent
→ Available license data and user-provided context
→ License analysis and recommendations

This catalog version does not include a custom containerized tool.

The agent analyzes only data explicitly supplied by the user in the conversation or supplied through supported Microsoft Discovery context. It does not independently connect to Nitro services, FlexNet license servers, databases, or live telemetry, and it does not modify license servers.

## Prerequisites

Before deploying the agent, users need:

- An Azure subscription
- Access to Microsoft Discovery / Discovery Studio
- An Azure AI Foundry project
- A supported chat-model deployment
- Access to the license data required for the intended analysis

No custom container, Docker image, or additional tool deployment is required for this version.

## Configuration

The deployment parameter is:

`{{CHAT-MODEL}}` — Azure AI Foundry chat-model deployment used by the agent.

The agent currently has no additional environment variables, API credentials, or custom-tool configuration.

## Usage

Deploy Nitro License Intelligence from Microsoft Discovery, select the Azure AI Foundry chat-model deployment, supply the relevant license information in the conversation or through supported Discovery context, and ask an EDA license-management question. This prompt-only agent does not automatically retrieve data from the Nitro backend or a FlexNet license server.

Useful input fields, when available, include:

- Timestamp
- Vendor daemon
- License feature
- Entitlement or capacity
- Checked-out or used count
- Denial event
- Username
- Hostname

Questions about periods such as "last week," utilization trends, peaks, or recurring denials require supplied timestamped historical data covering the relevant period.

Example questions:

- Which license features are currently running close to capacity?
- Show me the license features with the highest utilization.
- Based on the supplied timestamped data, were there recurring license denials during the last week?
- Which users or hosts consumed the most licenses during this period?
- Are there any license pools that should be reviewed for optimization?

The agent distinguishes between observed data and inferred conclusions and identifies when available data is insufficient to answer a question.

## Key Capabilities

- Analyze license availability and consumption
- Review utilization and peak-demand trends
- Investigate license denials
- Identify high-utilization license features
- Identify potentially underutilized license pools
- Analyze user and host consumption
- Highlight capacity risks
- Provide evidence-based license optimization recommendations
- Assist with software-license troubleshooting

## Data Handling

The agent must not invent license usage, entitlement, denial, user, host, vendor, or feature data.

When available information is insufficient, the agent identifies the missing information rather than fabricating a result.

## Known Limitations

- Results depend on the license data available to the agent.
- This prompt-only catalog version does not independently connect to Nitro services or license servers.
- Missing historical data can limit trend and peak-utilization analysis.
- Optimization recommendations should be reviewed against contractual and operational requirements.
- The agent does not modify license-server configuration or software-license entitlements.
- Analysis accuracy depends on the completeness and quality of supplied license data.

## Support

For support, contact `support@tupletechnologies.net` or visit
[Nitro License Monitor](https://www.tupletechnologies.net/products/nitro/).

## Contributing

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for the Microsoft Discovery catalog contribution workflow.
