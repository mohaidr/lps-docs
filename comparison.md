# Choosing a Load-Testing Tool: LPS and Alternatives

Reviewed: December 21, 2026.

Choose a tool based on what you need to test, how your team wants to prepare
tests, and where you want to run them. There is no single winner for every
workload.

This comparison uses the current LPS source and guides, plus the official
documentation linked below. It is not a performance benchmark or a pricing
survey. Features can depend on the version, edition, or additional tools.
Check your installed version before relying on a feature, especially newer
distributed workflows.

## At a Glance

| Tool | How you prepare tests | A reason to consider it |
| --- | --- | --- |
| **LPS** | Browser Workspace, JSON/YAML plans, and command-line options | You want to prepare HTTP tests visually or through configuration, with ordered requests, workload settings, and test rules together. |
| **Apache JMeter** | Desktop test-plan editor, with command-line execution for load tests | You need a visual test-plan editor and support for systems beyond HTTP, such as databases or messaging. |
| **Gatling** | Code-based SDKs, including Java and JavaScript/TypeScript; Enterprise also offers a GUI builder | You want tests maintained as code, or want to evaluate Gatling's Enterprise authoring and execution options. |
| **Grafana k6** | JavaScript/TypeScript tests, with additional script-generation tools | You want code-based API and browser tests and integration with the Grafana ecosystem. |
| **Locust** | Python tests, run through a web interface or command line | Your team wants to use Python for request flows and custom behavior. |
| **Artillery** | YAML, TypeScript, or JavaScript; Playwright for browser scenarios | You want API or browser tests with configurable traffic phases and distributed cloud execution options. |

These are starting points, not exclusive strengths. For example, LPS is not
the only tool with a GUI, configuration-based tests, distributed execution,
or rules for stopping a test.

## What Each Tool Offers

### LPS

LPS focuses on HTTP/HTTPS load tests. Its Workspace lets you edit plans, try
requests, organize tests, run load tests, and review saved results.

- [Rounds and stages](concepts/1.Rounds.md) control client counts and arrivals.
- [Iteration modes](concepts/3.Iteration_Modes.md) cover request counts,
  durations, and batches separated by pauses.
- [Ordered pages](concepts/2.Iterations.md#ordered-pages) keep a user's requests
  in order. Captured response values can feed later requests.
- [Before/after actions](articles/Before&AfterExpressions.md),
  [skip rules](articles/16.SkipIf.md), and [retries](examples/18.Retry.md)
  control request flow.
- [Termination and failure rules](examples/17.ExecutionControl.md) stop an
  iteration or classify its final result.
- [Watchdog settings](articles/6.WatchDog.md) can delay new requests when the
  load generator reaches configured resource or connection limits.
- The [Workspace](articles/20.GUI.md), [metrics dashboard](articles/5.Dashboard.md),
  and [InfluxDB integration](articles/12.InfluxDBIntegration.md) provide
  different ways to inspect and retain results.

These features may fit teams that prefer configuration over writing a complete
test program. They do not prove that LPS is faster, easier, or cheaper for every
team.

### Apache JMeter

JMeter provides a desktop editor for building and debugging test plans, and a
command-line mode for generating load. Its documented protocols include HTTP,
JDBC database access, JMS messaging, FTP, LDAP, and mail protocols. It can
generate HTML reports.

JMeter's remote mode controls multiple load generators and collects their
results. It is not a real browser: recording browser traffic does not mean
it executes page JavaScript or measures rendering.

Sources: [JMeter features](https://jmeter.apache.org/) and
[remote testing](https://jmeter.apache.org/usermanual/remote-test.html).

### Gatling

Gatling supports code-based tests through its SDKs; it is not limited to Scala.
Its protocol documentation covers HTTP, WebSocket, gRPC, and other systems.
Check the requirements for the protocol and SDK you intend to use.

Gatling Enterprise documents a GUI test builder and execution on managed or
private infrastructure. Do not assume every Enterprise feature is included
in the Community edition.

Sources: [Gatling documentation](https://docs.gatling.io/) and
[protocol reference](https://docs.gatling.io/reference/script/).

### Grafana k6

k6 supports JavaScript and TypeScript tests, API load testing, and real-browser
performance testing. Grafana also provides script-generation tools and
Grafana Cloud k6.

k6 thresholds can determine pass/fail and can stop a test early with
`abortOnFail`. Its `delayAbortEval` delays the start of abort evaluation; it
should not be described as the same behavior as requiring a condition to stay
true for LPS's entire grace period.

Self-hosted distributed execution is available through the k6 Operator on
Kubernetes. Grafana Cloud is an option, not the only way to run k6.

Sources: [k6 overview](https://grafana.com/docs/k6/latest/),
[JavaScript and TypeScript support](https://grafana.com/docs/k6/latest/using-k6/javascript-typescript-compatibility-mode/),
[thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/), and
[distributed execution](https://grafana.com/docs/k6/latest/set-up/set-up-distributed-k6/).

### Locust

Locust defines tests in Python. Its web interface controls runs and displays
results; tests can also run without the interface.

Locust supports master/worker load generation across processes and machines.
HTTP clients are provided; testing other systems may require a suitable
client or custom Python code.

Sources: [Locust overview](https://docs.locust.io/en/stable/what-is-locust.html)
and [distributed execution](https://docs.locust.io/en/stable/running-distributed.html).

### Artillery

Artillery accepts YAML, TypeScript, and JavaScript test definitions. Its engines
include HTTP, WebSocket, and Playwright-based real-browser testing.

Its distributed execution documentation lists AWS Lambda, AWS Fargate, and
Azure ACI. Describing it as AWS-only is incorrect. Check the current
requirements and terms for the execution platform you choose.

Sources: [test definitions](https://www.artillery.io/docs/reference/test-script),
[engines](https://www.artillery.io/docs/reference/engines), and
[distributed execution](https://www.artillery.io/docs/load-testing-at-scale).

## Important LPS Boundaries

- **A browser recorder is not a browser load test.** LPS turns recorded traffic
  into HTTP requests. It does not measure page rendering or run a real browser
  for each simulated user.
- **Internal gRPC is not a load-test protocol.** LPS uses gRPC between its
  distributed components; that does not make it a gRPC service load tester.
- **Request checks are not load tests.** Workspace **Send request** and
  **Test sequence** send real requests but do not run the full workload.
  Use Test sequence when a page depends on an earlier page's captured values.
- **Check actual traffic, not only configured users.** Response time, pauses,
  retries, skips, and Watchdog limits affect the requests actually sent.
- **CI exit codes depend on the command.** Plain `lps run` does not reliably
  return a nonzero exit code for every failed test. The newer distributed
  master workflow has different result handling. See the
  [CI/CD guidance](articles/19.FAQs.md#31-how-can-lps-fit-into-cicd).
- **Live charts and saved results are different.** Workspace
  [History](articles/20.GUI.md#review-history) retains recorded run results;
  it does not replay the live chart timeline. InfluxDB is another option for
  retaining metrics.

For multi-machine tests, follow the
[distributed guide](articles/9.DistributedLoadTesting.md). Each LPS executor
runs the whole plan; configured client counts are not automatically split
between workers.

## Licensing and Total Cost

LPS's [repository license](https://github.com/mohaidr/LPS/blob/master/License.md)
includes additional non-commercial terms and requires a separate license for
commercial use. Do not describe it as unconditionally free for business use
or as unmodified AGPL. Review the terms applicable to your build before use.

Compare total cost rather than subscription prices alone:

- Applicable software licenses or service fees.
- Load-generator machines, network traffic, and storage.
- Setup, test maintenance, monitoring, and result retention.
- Support needs and the time spent operating the system.

Self-hosting gives you responsibility for operating the test environment.
It does not, by itself, prove lower cost. The same applies to self-hosted
options offered by other tools.

## How to Compare Tools Fairly

1. Use the same authorized target, request data, and expected results.
2. Match actual work: one journey may contain several requests, and tools
   can define users, arrivals, and iterations differently.
3. Use comparable durations, connection settings, pauses, and retry rules.
4. Record the tool version, extensions, hardware, network, and configuration.
5. Measure successful and failed requests, response times, and load-generator
   resource use. Do not rank tools by implementation language.
6. Check saved results, missing-worker behavior, stopping, and the exact CI
   command you intend to use.
7. Compare licensing and operating costs using the measured workload.

Start with a small representative test, then increase load on infrastructure
you control. This document makes no throughput, setup-time, cost-saving,
or market-leadership claims.
