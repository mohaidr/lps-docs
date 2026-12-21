# LPS: Product and Investor Overview

Reviewed: December 21, 2026.

This is a product overview for evaluating LPS as a business opportunity.
It separates implemented capabilities from business ideas that still need
evidence. It is not a valuation, a financial forecast, or proof of customer
demand.

Product statements below refer to the current source and linked guides.
Check the installed release before promising a feature to a customer; current
repository work may be newer than a published package.

## The Product in Plain Language

LPS helps teams check how their HTTP APIs behave under load. A team prepares
requests, chooses how many simulated users run them, and reviews response
times, errors, and other measurements.

Tests can be prepared in the browser Workspace or as JSON/YAML plans and run
from the command line. The same plan can describe several steps, such as
signing in, reading products, and submitting an order.

The potential value is a connected workflow: prepare a request, check its
data, run a workload, and review the result. Whether that saves time or money
for a particular team must be measured, not assumed.

## What Exists Today

| Capability | What it provides | Evidence and details |
| --- | --- | --- |
| Browser Workspace | Plan editing, collections, environments, individual request checks, and sequence checks | [Workspace guide](articles/20.GUI.md) |
| Recordings and HAR import | Recorded browser traffic becomes an editable HTTP test plan | [Recording guide](articles/18.Record.md) |
| Ordered requests | A simulated user completes request pages in order and can reuse values from earlier responses | [Iterations and pages](concepts/2.Iterations.md#ordered-pages) |
| Workload settings | Client arrivals, stages, request counts, durations, batches, and pauses | [Rounds](concepts/1.Rounds.md) and [iteration modes](concepts/3.Iteration_Modes.md) |
| Request flow | Before/after actions, skips, captures, variables, and retries | [Actions](articles/Before&AfterExpressions.md), [captures](articles/15.Capture.md), and [retries](examples/18.Retry.md) |
| Test rules | Stop an iteration when a termination condition holds, or classify its result with failure rules | [Execution control](examples/17.ExecutionControl.md) |
| Load-generator limits | Watchdog can delay new requests when configured resource or connection limits are reached | [Watchdog guide](articles/6.WatchDog.md) |
| Results and monitoring | Live metrics, saved Workspace run results, and optional InfluxDB export | [Saved history](articles/20.GUI.md#review-history), [dashboard](articles/5.Dashboard.md), and [InfluxDB](articles/12.InfluxDBIntegration.md) |
| Distributed execution | Master/worker operation on machines managed by the operator | [Distributed guide](articles/9.DistributedLoadTesting.md) |

This list describes capabilities, not measured advantages over competitors.
For example, the presence of a recorder does not prove that recorded plans
need no editing.

## Who Might Benefit

These are candidate customer groups to investigate, not verified market
segments or existing customers:

- API teams that want editable test plans without maintaining a separate
  program for every scenario.
- QA teams that want to inspect a request or a short sequence before running
  the full workload.
- Teams that need to run load generators on infrastructure they control.
- Teams already using InfluxDB or Grafana that want to retain load-test
  measurements alongside other operational data.

Interviews and pilots should establish whether these teams have a significant
problem, whether LPS solves it, and whether they will pay for that solution.

## Reasons a Team Might Choose LPS

### A connected preparation and review workflow

The Workspace brings editing, request checks, load execution, and saved results
into one interface. A useful pilot should measure how long a team takes to
build, debug, and maintain a representative plan, including any manual work
needed after recording.

### Configurable behavior without a full test program

Plans can express ordered requests, pauses, retries, and test rules through
settings and expressions. This may suit teams that prefer configuration.
Complex scenarios still need test-design skills; "no code" does not mean
"no technical work."

### Control over execution and data handling

Self-hosted load generators let an operator choose the machines and network
used for tests. This is not a guarantee of data residency or compliance:
target APIs, exporters, logs, backups, and hosting choices still determine
where data goes.

These are reasons to evaluate LPS, not claims that no alternative provides
similar capabilities.

## Competition

LPS competes with established tools as well as a team's existing scripts and
processes. JMeter, Gatling, k6, Locust, and Artillery offer different combinations
of visual tools, test code, protocols, reporting, and distributed execution.

The [tool comparison](comparison.md) links to official sources and explains
the differences without numerical ratings. Competitors should not be described
as unable to stop tests early, collect distributed results, or provide visual
tools unless a specific, current limitation has been verified.

A credible sales comparison should demonstrate an advantage for the buyer's
actual workflow rather than claim that LPS is the only tool with a feature.

## Licensing and Commercial Position

The [repository license](https://github.com/mohaidr/LPS/blob/master/License.md)
describes additional non-commercial terms and a separate commercial license.
The packaged [license file](https://github.com/mohaidr/LPS/blob/master/LPS/LICENSE.txt)
also includes those restrictions.

Consequently:

- Do not market LPS as unconditionally free for commercial use.
- Do not describe these terms as standard, unmodified AGPL.
- Commercial pricing, permissions, support, and obligations must come from
  the applicable license and agreed terms, not this overview.
- Have the licensing position reviewed before relying on it in customer
  contracts or an investment decision.

The availability of commercial licensing is not evidence of paying customers,
revenue, or a particular conversion rate.

## Business Ideas to Validate

| Idea | What would need to be established |
| --- | --- |
| Commercial licensing | Clear terms, a defined buyer, willingness to pay, and a repeatable buying process |
| Paid onboarding or test-design help | Customer demand, delivery effort, pricing, and the ability to provide the service |
| Support agreements | Support scope, staffing, response commitments, and cost |
| An optional managed service | Demand, operating cost, security requirements, and a funded delivery plan |

These are possible business directions, not announcements of existing
services, customer agreements, or a committed roadmap.

## Costs to Measure

There is no supported basis here for a fixed saving such as "60-80% cheaper."
The relevant comparison is the total cost of running an equivalent workload.

Measure:

- Applicable licensing or service fees.
- Load-generator compute, network traffic, and storage.
- Test creation, data preparation, maintenance, and troubleshooting.
- Monitoring, result retention, and backups.
- Support and operational work.

Compare both self-hosted and managed alternatives. Do not assume all
competitors require subscriptions or that self-hosting has no ongoing cost.

## Limits and Risks to Evaluate

- **Test coverage:** LPS generates HTTP/HTTPS requests. Browser recording does
  not make it a real-browser performance engine. Internal cluster gRPC does
  not mean it can load test a gRPC service.
- **Capacity:** No requests-per-second or concurrent-user claim is made here.
  Capacity depends on the plan, payloads, network, machine, and enabled options.
- **Delivery of planned load:** Watchdog limits, response times, retries, and
  pauses can change the traffic actually generated.
- **Automation:** Plain `lps run` does not reliably return a nonzero exit code
  for every failed test. Buyers need a verified way to make their pipeline
  fail. See the [CI/CD guidance](articles/19.FAQs.md#31-how-can-lps-fit-into-cicd).
- **Operations:** Distributed tests require compatible builds, network access,
  credentials, and correct interpretation of each executor's workload.
- **Maintenance and support:** Contributor coverage, release processes, support
  capacity, and long-term maintenance need assessment; this document does not
  establish them.
- **Adoption and competition:** Product capability alone does not establish
  customer demand or a defensible business advantage.

## Evidence Needed Before an Investment Decision

| Question | Useful evidence |
| --- | --- |
| Who has the problem? | Interviews with a defined buyer and user group |
| Does LPS improve their work? | Observed pilots with a baseline for time, effort, and result quality |
| Does it perform reliably? | Reproducible tests with recorded versions, hardware, workloads, errors, and resource use |
| Will customers pay? | Actual purchase decisions or clearly documented commercial interest, with permission to share |
| Can the product be supported? | A maintenance plan, release process, and realistic support costs |
| Can it make money? | Verified revenue and cost records, or clearly labelled assumptions for a financial model |
| Is the market large enough? | Cited research with a clear market definition, date, and method |

No market-size estimate, revenue, customer count, savings percentage, or
investment return is asserted here. Future product directions need their own
approved plan rather than an invented delivery date.

## Summary

LPS has a concrete HTTP-testing workflow to evaluate: configurable plans,
Workspace checks, load execution, and recorded results. The business case
depends on showing that a defined customer group prefers that workflow and
will pay enough to support its delivery and maintenance.
