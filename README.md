### Hi, I'm Tadtapong 👋

Second-year Computer Engineering student at **Chulalongkorn University** (Bangkok), focused on workflow automation and building internal tools for real teams.

I'm on the aero team of **Rapidamente Formula Student**, where I replaced manual simulation setup with an automated pipeline and browser UI used for about 40 runs, built an optimizer that automatically designs race-car wings, and led in-house composites fabrication.

---

#### 🔧 What I'm building

**[RapidFOAM](https://github.com/tadtapongc/RapidFOAM)**: turns a 3D car model and a short config into an OpenFOAM simulation ready to run locally or on an HPC cluster. A browser-based Web Studio lets teammates upload a model, inspect SLURM queue and per-node capacity, submit jobs and watch progress, 2D/3D loads and a single usability verdict live, without writing scripts. It stops each run once the result settles (or early if it's going wrong), checks the 3D model and simulation grid for errors, is validated against published wind-tunnel and textbook data, and runs 840+ automated CI tests (Python + JS) on Windows and Linux. A teammate used it for about 40 runs to map our car's downforce and drag across car setups.

**[RapidWing](https://github.com/tadtapongc/RapidWing)**: searches automatically for race-car wings with the most downforce for the least drag, using multi-objective Bayesian optimization on top of RapidFOAM. Filters out invalid or rule-breaking designs in about 15 ms, stores trials in SQLite for resumable searches, and is packaged in Docker / Apptainer to run reproducibly on an older HPC cluster OS.

---

#### 🧰 Tools I work with

Python · C++ · SQL · FastAPI (REST APIs) · pytest · GitHub Actions · Git · Linux · Docker / Apptainer · SSH / SLURM · SQLite · NumPy / SciPy · BoTorch · Optuna · OpenFOAM · Ansys Fluent · ParaView · SolidWorks · composites (resin infusion, vacuum bagging)

---

#### 🏅 Also

- 🥉 Bronze Medal, 20th Thailand Olympiad in Informatics (TOI20)

---

📫 [tadtapongc.github.io](https://tadtapongc.github.io) · [LinkedIn](https://linkedin.com/in/tadtapongc) · [Resume (PDF)](https://tadtapongc.github.io/resume/resume-automation.pdf)
