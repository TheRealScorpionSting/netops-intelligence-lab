# NetOps Intelligence Lab

A browser-first network and cloud security engineering suite containing three products:

- **CloudPath IQ** — network topology, route and NSG evaluation, connectivity investigation and safe what-if simulation.
- **AttackRoute** — explainable identity and cloud-resource attack-path analysis.
- **NetPolicy Doctor** — Kubernetes NetworkPolicy and traffic-flow analysis.

## Source bundle

The complete Sprint 1 starter source is provided in `netops-intelligence-lab-source.tar.xz`. Extract it to obtain the full project directory, including the React/Vite frontend, FastAPI backend, analysis engines, demo data, tests, Docker Compose configuration and documentation.

### Extract

**Windows 11:** Use 7-Zip to extract `netops-intelligence-lab-source.tar.xz`, then extract the resulting `.tar` file. Alternatively, use a recent Windows Terminal:

```powershell
tar -xf .\netops-intelligence-lab-source.tar.xz
```

**Linux/macOS:**

```bash
tar -xJf netops-intelligence-lab-source.tar.xz
```

Then follow `netops-intelligence-lab/README.md` for setup and run instructions.

## Important scope note

This starter uses synthetic demo data and local SQLite. It does not connect to a live Azure tenant or Kubernetes cluster, and it does not make infrastructure changes. Azure and live-cluster integrations are future development work. Do not use the demo authentication or configuration as a production security boundary.
