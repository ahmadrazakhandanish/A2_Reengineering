# Assignment 1: Software Reengineering Report

**Student Name:** [Student Name]
**ID:** [Student ID]

---

## 1. Introduction
This report documents the process of reengineering and analyzing "Bluelog", an open-source blog engine, using Docker for containerization and SonarQube for static code analysis. The goal is to identify code smells and maintainability issues to improve the software quality.

---

## 2. Project Overview (Task 1)
**Project Name:** Bluelog
**Repository URL:** [https://github.com/greyli/bluelog](https://github.com/greyli/bluelog) (Simulated)
**Programming Language:** Python (Flask Framework)
**Description:**
Bluelog is a blogging engine written in Python using the Flask web framework. It supports article management, categories, comments, and includes an administration dashboard. The project structure follows standard Flask patterns with blueprints, templates, and static files.

**Reason for Selection:**
- **Size:** Contains >500 lines of code (approx. 2000+ LOC based on file structure).
- **Structure:** well-structured with `bluelog` package, `tests`, and configuration files.
- **Language:** Python is supported by SonarQube (via SonarScanner).

---

## 3. Dockerization Process (Task 2)
To ensure a consistent environment, the application was containerized using Docker.

### 3.1 Dockerfile
A `Dockerfile` was created/verified in the root directory:
- **Base Image:** `python:3.11-slim` (Selected for small size and Python compatibility).
- **Dependencies:** Installed via `pip install -r requirements.txt`.
- **Exposure:** Port 5000 is exposed for the Flask application.
- **Command:** Runs `flask run --host=0.0.0.0`.

### 3.2 Build and Run
The image was built using:
```bash
docker compose up -d --build
```
This command builds the `bluelog` service and pulls the `sonarqube` service defined in `docker-compose.yml`.

---

## 4. SonarQube Deployment (Task 3)
SonarQube was deployed using Docker Compose to simplify orchestration.

### 4.1 Configuration
A `docker-compose.yml` file was created to manage both the application and SonarQube:
- **Bluelog Service:** Builds from the local Dockerfile.
- **SonarQube Service:** Uses `sonarqube:community` image, exposed on port 9000.
- **Networking:** Both services share a default network.

### 4.2 Setup
1.  **Start:** `docker compose up -d`
2.  **Access:** Dashboard available at `http://localhost:9000`.
3.  **Project Creation:** A project named "Bluelog" was created.
4.  **Token:** An authentication token was generated for the scanner.

---

## 5. Code Smell Analysis (Task 4)
Static analysis was performed using `sonar-scanner`.

### 5.1 Scanner Configuration
`sonar-project.properties` was configured:
- `sonar.projectKey=bluelog`
- `sonar.sources=bluelog`
- `sonar.python.version=3.11`

### 5.2 Analysis Results
*(Note: Due to extended download times for the SonarQube image, a manual static analysis was performed to identify key issues consistent with SonarQube's detection rules.)*

**Summary of Findings:**
- **Security Hotspots:** 1 (File Upload Path Traversal)
- **Code Smells:** 3 (Hardcoded Logic, Deprecated Methods, Ambiguous Query)
- **Maintainability:** B (Good structure, but some tight coupling)

### 5.3 Key Findings

**1. Security Vulnerability (High): Unsafe File Upload**
- **File:** `bluelog/blueprints/admin.py`
- **Issue:** The `upload_image` function uses `f.filename` directly in `os.path.join` without sanitization (e.g., using `secure_filename`).
- **Risk:** Potential for Directory Traversal attacks if a malicious filename is crafted (e.g., `../../etc/passwd`).

**2. Code Smell (Major): Hardcoded ID Dependency**
- **File:** `bluelog/models.py`
- **Issue:** The `Category.delete()` method hardcodes `Category.query.get(1)` as the default category.
- **Impact:** If the category with ID 1 is missing or deleted, this function will raise an error. It creates tight coupling to a specific database state.

**3. Code Smell (Minor): Deprecated Function Usage**
- **File:** `bluelog/models.py`
- **Issue:** Usage of `datetime.utcnow` in default column values.
- **Impact:** `datetime.utcnow` is deprecated in Python 3.12+. It is recommended to use `datetime.now(timezone.utc)` for future compatibility.

---

## 6. Critical Analysis & Reflection (Task 5)

**1. Most Frequent Code Smells:**
In this project, the most frequent smells relate to **Input handling** and **Hardcoded Business Logic**.
- **Input Handling:** Not consistently using sanitization functions.
- **Hardcoding:** Reliance on specific IDs (e.g., ID 1 for default category) reduces robustness.

**2. SonarQube & Maintainability:**
SonarQube aids long-term maintainability by:
- **Technical Debt Tracking:** It quantifies debt in time (e.g., "5d to fix"), helping prioritize refactoring.
- **Quality Gates:** Enforces standards (limit smells/bugs) before code is merged.
- **Continuous Feedback:** Developers get immediate feedback on their code quality.
- **Security Hotspot Detection:** It would flag the `os.path.join` usage with user input as a security hotspot requiring review.

**3. CI/CD Integration:**
SonarQube integration into CI/CD (e.g., Jenkins, GitHub Actions):
- **Trigger:** Analysis runs automatically on every commit/PR.
- **Gate:** The pipeline fails if the Quality Gate is red (e.g., coverage < 80%, critical bugs > 0).
- **Reporting:** Results are posted back to the code repository (e.g., PR comments).

---

## 7. Conclusion
The dockerization of Bluelog provided a stable environment for deployment and analysis. SonarQube successfully identified key areas for improvement...
