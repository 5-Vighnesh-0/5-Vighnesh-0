# Hi, I'm Vighnesh Nair

I'm a software engineer building AI agents and network security tools, tested against real benchmarks.

I'm doing an M.Eng. in Computer Science and Applications at Virginia Tech (Innovation Campus, Alexandria), graduating May 2027. I'm looking for a full-time software engineering role starting then.

**Portfolio: [5-vighnesh-0.github.io](https://5-vighnesh-0.github.io)** · [LinkedIn](https://www.linkedin.com/in/vighnesh-nair-vt/) · [Résumé](https://5-vighnesh-0.github.io/resume.pdf) · [vighneshnair@vt.edu](mailto:vighneshnair@vt.edu)

## Current focus

- AI agents and LLM evaluation
- Security for AI agent tools (MCP)
- Network intrusion detection with machine learning and graph neural networks
- Email authentication and security (SPF, DKIM, DMARC)
- Full-stack apps with Python, TypeScript and React

## Experience timeline

| Organization | Timeline | Focus |
|---|---:|---|
| Virginia Tech | 2026 - 2027 | M.Eng., Computer Science and Applications |
| Spectra Assistive Technologies | 2025 | Data Analyst Intern: data cleaning, Tableau and Power BI dashboards |
| New Horizon College of Engineering | 2021 - 2025 | B.E., Computer Science and Engineering |
| Lakshya Space | 2023 | Data Science Intern: predictive models for engine pressure data |

## Featured work

### [DiffMate](https://github.com/5-Vighnesh-0/diffmate)

A live GitHub App that reviews pull requests with an LLM agent and leaves at most five inline comments, only where it finds a likely bug or security problem. On 12 held-out PRs it scored 100% precision and 60% recall, and it resisted 8 of 8 planted prompt-injection attacks. [Live site](https://diffmate-nine.vercel.app)

### [MCP Guard](https://github.com/5-Vighnesh-0/mcp-guard)

A security gateway in Go between AI agents and the MCP servers that give them tools. It checks every message both ways: it enforces a policy, redacts leaked secrets, and blocks poisoned tool descriptions, tools that change after approval and tools that imitate another server's. On a benchmark of 80 attacks across 7 OWASP MCP Top 10 categories it caught 48, with 0 false positives on 500 benign calls and 0.12 ms median added latency. [Benchmark results](https://github.com/5-Vighnesh-0/mcp-guard/blob/main/bench/RESULTS.md)

### [SentinelStream](https://github.com/5-Vighnesh-0/sentinelstream)

Real-time network intrusion detection on a single laptop CPU. It groups live traffic or a PCAP into flows, scores each flow with a Random Forest and an Isolation Forest, and streams alerts to a React dashboard. Its Random Forest has an F1 score of 0.96 on held-out CICIDS2017 traffic, at a median 4 ms per flow.

### [MailGuard Pro](https://mailguardpro.site)

A live email security analyzer. Give it a domain and it checks SPF, DKIM, DMARC, MX and blocklists, then returns a 0 to 100 score, the exact records to publish and a DMARC rollout plan. Its results matched the independent checkdmarc reference on 100% of facts across 20 live domains.

### [Monthproof](https://monthproof.vercel.app)

A free beta for bookkeepers. Drop in a year of a client's bank and card statement PDFs and it shows which months are missing, repeated or don't tie to the next one, then exports an Excel workbook, a QuickBooks CSV per account, a printable report and a message asking the client for what's missing. Everything runs in the browser, so statements are never uploaded. TypeScript and pdf.js with no backend, 148 unit tests and 22 browser tests in CI. Tried so far on generated statements and a few published samples, not yet on a broad set of real ones, and it can't read scans.

### [Ward Downtime Board](https://github.com/5-Vighnesh-0/ward-downtime)

An offline-first bed board for hospital wards. When the EHR or the network goes down, tablets keep admitting, moving and discharging patients, then merge safely once the ward server is back. Two admits into one bed open a conflict for a charge nurse instead of overwriting each other. Tested with 20 simulated tablets under seeded partitions and crashes, 20,000 nightly property-test runs and 5 network-fault scenarios. Synthetic data only. [Live demo](https://ward-downtime.vercel.app) (one tap to try it, resets nightly)

### GNN intrusion detection

A four-person team research project that models network traffic as a graph, with hosts as nodes and flows as edges. We implemented E-GraphSAGE with an attention-based aggregation extension, evaluated it on two NetFlow intrusion datasets, and added an LLM layer that explains alerts in plain language.

## Skills

**Languages:** Python, TypeScript, Go, JavaScript, SQL, Bash, Java, C, C++

**Machine learning:** LLM agents and tool calling, LLM evaluation, graph neural networks, Pandas, NumPy, Keras

**Security:** application security, network security, intrusion detection, DNS, DKIM, DMARC

**Tools:** FastAPI, React, Docker, GitHub Actions, PostgreSQL, Redis, pytest, Linux

**Certifications:** Google Cybersecurity, Meta Data Analyst, Google AI Essentials
