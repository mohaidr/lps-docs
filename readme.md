# 🚀 Introduction

Welcome to the **LPS Tool** – your ultimate companion for **Load**, **Performance**, and **Stress** testing!

🛠️ The **LPS Tool** (Load, Performance, and Stress Testing Command Tool) is a flexible framework for testing your web application's performance under simulated load.

### 🌟 Key Highlights
- 🔁 Built on [**Rounds**](https://github.com/mohaidr/lps-docs/blob/main/concepts/1.Rounds.md) and [**Iterations**](https://github.com/mohaidr/lps-docs/blob/main/concepts/2.Iterations.md) for structured testing
- 🎛️ Offers flexible [**Iteration Modes**](https://github.com/mohaidr/lps-docs/blob/main/concepts/3.Iteration_Modes.md) to simulate real-world traffic
- 📊 Helps evaluate system **scalability**, **endurance**, and **resilience**
- ⚙️ Empowers developers and QA engineers with powerful testing scenarios

### New in LPS 3.0.7.3

Build multi-request user journeys with ordered pages, edit and test them in the
updated Workspace, and inspect what each request sends and receives.
See the [v3.0.7.3 release notes](https://github.com/mohaidr/LPS/releases/tag/v3.0.7.3) for highlights and upgrade notes.

---

# 💻 Installation Guide

🧭 **LPS Tool is cross-platform** – it works on **Windows**, **Linux**, and **macOS**!

## 🛠️ Quick Install (Recommended)

**Starting with LPS v3.0.7.8, install the [.NET 11 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/11.0) before installing or updating LPS.**
If you are staying on LPS v3.0.7.7, use the [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).

You can now install the **LPS Tool** directly from **NuGet** as a global .NET CLI tool:

```bash
dotnet tool install --global lps
```

After installation, you can run LPS from anywhere using:

```bash
lps --version
```

---

✨ **That’s it!** You’re ready to start load testing with **LPS Tool**.

---

# ⚡ Quick Test Examples

### 1️⃣ Ramp up 1000 clients gradually
```bash
lps --url https://www.example.com --numberofclients 1000 --arrivaldelay 100
```
📎 **Starts 1000 clients gradually** with a 100 ms delay between client arrivals

---

### 2️⃣ Simple GET Request
```bash
lps --url https://www.example.com -rc 1000
```
📎 **Sends 1000 GET requests** to the specified URL

---

### 3️⃣ POST Request with Inline Payload
```bash
lps --url https://www.example.com -rc 1000 --httpmethod "POST" --payload "Inline Payload"
```
📎 **Sends 1000 POST requests** with a plain text payload

---

### 4️⃣ POST Request with File Payload
```bash
lps --url https://www.example.com -rc 1000 --httpmethod "POST" --payload "Path:C:\Users\User\Desktop\LPS\urnice.json"
```
📎 **Sends 1000 POST requests** using a JSON file as payload

---

### 5️⃣ POST Request with Payload URL
```bash
lps --url https://www.example.com -rc 1000 --httpmethod "POST" --payload "URL:https://www.example.com/payload"
```
📎 **Sends 1000 POST requests** where the payload is fetched from a URL

---

# 🌐 Distributed Load Testing

🌍 Distributed testing is supported starting from **v2.0.2_preview**.

📖 Learn more in the [Distributed Load Testing Article](https://github.com/mohaidr/lps-docs/blob/main/articles/9.DistributedLoadTesting.md)

---

# 📚 LPS Documentation

Explore full docs in the [📖 LPS Docs Repo](https://github.com/mohaidr/lps-docs/tree/main)

### Key Sections:
- [GUI Workspace](https://github.com/mohaidr/lps-docs/blob/main/articles/20.GUI.md) - Edit plans, test ordered page sequences, inspect resolved requests and responses, configure workloads, and review runs in the browser
- [Multiple Requests in One Iteration](https://github.com/mohaidr/lps-docs/blob/main/concepts/2.Iterations.md#ordered-pages) - Build an ordered sequence of HTTP requests (LPS 3.0.7.3 or later)
- [Capture and Reuse Responses](https://github.com/mohaidr/lps-docs/blob/main/articles/15.Capture.md#example-chain-three-pages-in-one-iteration) - A runnable JSONPlaceholder and HTTPBin example passing captured data through headers, a JSON body, and a query string
- [Ordered Pages Smoke Test](https://github.com/mohaidr/lps-docs/blob/main/examples/23.OrderedPagesSmoke.md) - Validate journey repetitions, page pacing, request expressions, and session-scoped captures before increasing load
- [Distributed Worker Testing](https://github.com/mohaidr/lps-docs/blob/main/articles/9.DistributedLoadTesting.md) - New and legacy workflows, multi-machine commands, master port compatibility, and worker endpoint setup
- [Grafana Integration](https://github.com/mohaidr/lps-docs/blob/main/grafana-integration.md) - Dashboard templates, InfluxDB configuration, and access from other devices
- 🧾 [Commands](https://github.com/mohaidr/lps-docs/blob/main/articles/1.Commands.md)
- 📄 [Articles](https://github.com/mohaidr/lps-docs/tree/main/articles)
- 🧠 [Concepts](https://github.com/mohaidr/lps-docs/tree/main/concepts)
- 💡 [Examples](https://github.com/mohaidr/lps-docs/tree/main/examples)
- 🔄 [Migration Guide](https://github.com/mohaidr/lps-docs/blob/main/articles/10.MigrationGuide.md) - Upgrading from v3.0.2.5 to v3.0.2.6+


## Version compatibility

These guides cover LPS 2.0_Preview and later. LPS 2.x is not backward compatible with 1.x.

When upgrading plans from 3.0.2.5 or earlier, use the [Migration Guide](https://github.com/mohaidr/lps-docs/blob/main/articles/10.MigrationGuide.md)
to replace `failureCriteria` and the old `terminationRules` format with inline metric expressions.

---

