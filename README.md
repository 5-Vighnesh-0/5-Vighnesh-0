# Hi, I'm Vighnesh Nair

I'm a software engineer building AI agents and network security tools, tested against real benchmarks.

I'm doing an M.Eng. in Computer Science and Applications at Virginia Tech (Innovation Campus, Alexandria), graduating May 2027. I'm looking for a full-time software engineering role starting then.

**Portfolio: [5-vighnesh-0.github.io](https://5-vighnesh-0.github.io)** · [LinkedIn](https://www.linkedin.com/in/vighnesh-nair-vt/) · [Résumé](https://5-vighnesh-0.github.io/resume.pdf) · [vighneshnair@vt.edu](mailto:vighneshnair@vt.edu)

## Current focus

- AI agents and LLM evaluation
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

A live GitHub App that reviews pull requests with an LLM agent and leaves at most five inline comments, only where it finds a likely bug or security problem. On 12 held-out PRs it scored 100% precision and 60% recall, and it resisted 8 of 8 planted prompt-injection attacks. [Live site](https://diffmate-kgzb.onrender.com)

### [SentinelStream](https://github.com/5-Vighnesh-0/sentinelstream)

Real-time network intrusion detection on a single laptop CPU. It groups live traffic or a PCAP into flows, scores each flow with a Random Forest and an Isolation Forest, and streams alerts to a React dashboard. F1 score of 0.96 on unseen CICIDS2017 traffic, with a median of 4 ms per flow.

### [MailGuard Pro](https://mailguardpro.site)

A live email security analyzer. Give it a domain and it checks SPF, DKIM, DMARC, MX and blocklists, then returns a 0 to 100 score, the exact records to publish and a DMARC rollout plan. Its results matched the independent checkdmarc reference on 100% of facts across 20 live domains.

### GNN intrusion detection

A four-person team research project that models network traffic as a graph, with hosts as nodes and flows as edges. We implemented E-GraphSAGE with an attention-based aggregation extension, evaluated it on two NetFlow intrusion datasets, and added an LLM layer that explains alerts in plain language.

## Skills

**Languages:** Python, TypeScript, JavaScript, SQL, Bash, Java, C, C++

**Machine learning:** LLM agents and tool calling, LLM evaluation, graph neural networks, Pandas, NumPy, Keras

**Security:** application security, network security, intrusion detection, DNS, DKIM, DMARC

**Tools:** FastAPI, React, Docker, GitHub Actions, PostgreSQL, Redis, pytest, Linux

**Certifications:** Google Cybersecurity, Meta Data Analyst, Google AI Essentials
