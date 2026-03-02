# Bluelog

*A blue blog.*

> Example application for *[Python Web Development with Flask](https://helloflask.com/en/book/1)* (《[Flask Web 开发实战](https://helloflask.com/book/1)》).

Demo: http://bluelog.helloflask.com

![Screenshot](https://helloflask.com/screenshots/bluelog.png)

## 🐳 Dockerization

You can run the entire application using Docker for a quick setup.

### 1. Build the Image
```bash
docker build -t bluelog-app .
```

### 2. Run the Container
```bash
docker run -d -p 5000:5000 --name bluelog-container bluelog-app
```
Then visit: `http://localhost:5000`

---

## 🔍 SonarQube Static Analysis

For quality assurance and code smell detection.

### 1. Deploy SonarQube
Run SonarQube using Docker:
```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:lts-community
```

### 2. Run Analysis
Once SonarQube is ready at `http://localhost:9000`, run the scanner (ensure you have `sonar-scanner` installed locally or use the project binary):
```bash
./.sonar-scanner/bin/sonar-scanner \
  -Dsonar.projectKey=bluelog \
  -Dsonar.sources=bluelog \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=YOUR_SONAR_TOKEN
```

---

## 🛠️ Manual Installation

If you prefer to run the application locally without Docker:

### 1. Clone & Setup
```bash
git clone https://github.com/greyli/bluelog.git
cd bluelog
```

### 2. Virtual Environment & Dependencies
```bash
python -m venv env
source env/bin/activate  # Windows: env\Scripts\activate
pip install -r requirements.txt
```

### 3. Initialize & Run
```bash
flask forge
flask run
```
Test account: `admin` / `helloflask`

---

## 📝 License

This project is licensed under the MIT License (see the [LICENSE](LICENSE) file for details).
