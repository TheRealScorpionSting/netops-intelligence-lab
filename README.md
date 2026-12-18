# NetOps Intelligence Lab

A browser-first network and cloud security engineering suite containing three products:

- **CloudPath IQ** — network topology, route and NSG evaluation, connectivity investigation and safe what-if simulation.
- **AttackRoute** — explainable identity and cloud-resource attack-path analysis.
- **NetPolicy Doctor** — Kubernetes NetworkPolicy and traffic-flow analysis.

## Add the starter source

The starter source bundle is available from the ChatGPT conversation as `netops-intelligence-lab.zip`.

1. Download and extract the ZIP.
2. Clone this repository:
   ```powershell
   git clone https://github.com/TheRealScorpionSting/netops-intelligence-lab.git
   ```
3. Copy the **contents inside** the extracted `netops-intelligence-lab` folder into the cloned repository folder. Include hidden project files and the `.github` directory.
4. From the cloned repository folder, run:
   ```powershell
   git add .
   git commit -m "Add NetOps Intelligence Lab starter source"
   git push origin main
   ```

Then follow the project's own `README.md` for local setup and run instructions.

## Important scope note

The Sprint 1 starter uses synthetic demo data and local SQLite. It does not connect to a live Azure tenant or Kubernetes cluster, and it does not make infrastructure changes. Azure and live-cluster integrations are future development work. Do not use the demo authentication or configuration as a production security boundary.
