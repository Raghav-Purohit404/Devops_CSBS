# **PROGRAM 5 – Build Docker Image and Deploy Web Application**

Docker Desktop

## **A. Files to create**

Create a folder named `docker-demo`.

Inside it, create these two files.

`index.html`

```
<html>
<body>
    <h1>Hello From DSCE</h1>
    <p>Welcome to Docker Deployment</p>
</body>
</html>
```

`Dockerfile`

Remember: no `.txt` extension.

```
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

Your folder structure:

```
docker-demo/
    index.html
    Dockerfile
```

## **B. Commands to execute**

First, open Docker Desktop and wait for Docker Engine to start.

Open the `docker-demo` folder in File Explorer, type `cmd` in the address bar and press Enter.

Execute these commands in the exact order:

**1. Check Docker installation**

```
docker --version
```

**2. Build the Docker image**

```
docker build -t dsce-app .
```

**3. Verify the image**

```
docker images
```

Expected: `dsce-app` with tag `latest`.

**4. Run the container**

```
docker run -d -p 8080:80 --name dsce-container dsce-app
```

**5. Verify the running container**

```
docker ps
```

Expected: `dsce-container` with port mapping `8080:80`.

**6. Open the browser**

```
http://localhost:8080
```

Expected webpage:

# **Hello From DSCE**

Welcome to Docker Deployment

**7. Stop the container**

```
docker stop dsce-container
```

**8. Remove the container**

```
docker rm dsce-container
```

PROGRAM 5 COMPLETE


# **PROGRAM 6 – Build and Publish Docker Images Using Docker Hub**

Docker Desktop + Docker Hub

## **A. Files to create**

Create a folder named:

```
docker-publish-demo
```

`index.html`

```
<html>
<body>
    <h1>Hello From DSCE</h1>
    <p>Docker Image Published Successfully!</p>
</body>
</html>
```

`Dockerfile`

```
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

Folder structure:

```
docker-publish-demo/
    index.html
    Dockerfile
```

## **B. Docker Hub preparation**

Before executing the commands:

1. Open [https://hub.docker.com](https://hub.docker.com?utm_source=chatgpt.com)
2. Log in or create an account.
3. Click **Create repository**.
4. Repository name: `dsce-app`.
5. Visibility: `Public`.
6. Click **Create**.

Replace USERNAME in the commands below with your actual Docker Hub username.

## **C. Commands to execute**

Open Command Prompt inside `docker-publish-demo`.

**1. Check Docker installation**

```
docker --version
```

**2. Login to Docker Hub**

```
docker login
```

Complete authentication.

Expected:

```
Login Succeeded
```

**3. Build the Docker image**

```
docker build -t USRNAME/dsce-app:latest .
```

**4. Verify the image**

```
docker images
```

**5. Push the image to Docker Hub**

```
docker push USRNAME/dsce-app:latest
```

Wait until the image upload finishes.

**6. Verify the published image**

Open Docker Hub → Repositories → `dsce-app` → Tags.

You should see the `latest` tag.

**7. Pull the image from Docker Hub**

```
docker pull USRNAME/dsce-app:latest
```

**8. Run the application**

```
docker run -d -p 8081:80 USRNAME/dsce-app:latest
```

**9. Verify the container**

```
docker ps
```

**10. Open the browser**

```
http://localhost:8081
```

Expected webpage:

# **Hello From DSCE**

Docker Image Published Successfully!

PROGRAM 6 COMPLETE


# **PROGRAM 4 – CI, Automated Testing and Security Scanning Using GitHub Actions**

Most lengthy program

**Important:** This program is performed on GitHub. You don't need Docker Desktop or Command Prompt.

## **A. Create GitHub repository**

1. Open [https://github.com](https://github.com?utm_source=chatgpt.com).
2. Click `+` → New repository.
3. Repository name:

```
web-helloworld-ci
```

4. Select Public.
5. Enable Add a README file.
6. Click Create repository.

Ensure the default branch is named:

```
master
```

If it is `main`, rename it to `master` before proceeding.

## **B. Files to create**

You already have `README.md` from repository creation.

Create the following eight additional files, in this order:

```
index.html
style.css
script.js
script.test.js
.htmlhintrc
.stylelintrc.json
eslint.config.mjs
.github/workflows/web-ci.yml
```

For every file:

1. Click Add file.
2. Select Create new file.
3. Enter the filename.
4. Paste the corresponding code.
5. Click Commit changes.
6. Commit directly to `master`.

## **C. Exact code for each file**

### **1. index.html**

Filename:

```
index.html
```

Code:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DevOps CI Demo</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="container">

        <h1>Hello, DevOps!</h1>

        <p>Continuous Integration using GitHub Actions</p>

        <button onclick="showMessage()">Click Me</button>

        <p id="message"></p>

    </div>

    <script src="script.js"></script>

</body>
</html>
```

Commit message:

```
Created HTML file
```

### **2. style.css**

Filename:

```
style.css
```

Code:

```
body {
    background-color: lightblue;
    font-family: Arial, sans-serif;
    text-align: center;
    padding: 50px;
}

.container {
    background-color: white;
    max-width: 500px;
    margin: auto;
    padding: 30px;
    border-radius: 10px;
}

h1 {
    color: darkblue;
}

button {
    background-color: blue;
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background-color: darkblue;
}

#message {
    color: green;
    font-weight: bold;
}
```

Commit message:

```
Created CSS file
```

### **3. script.js**

Filename:

```
script.js
```

Code:

```
function getMessage() {
    return "Welcome to DevOps CI!";
}

function showMessage() {
    document.getElementById("message").textContent =
        getMessage();
}

function add(a, b) {
    return a + b;
}

if (typeof module !== "undefined") {
    module.exports = {
        getMessage,
        showMessage,
        add
    };
}
```

Commit message:

```
Created JavaScript file
```

### **4. script.test.js**

Filename:

```
script.test.js
```

Code:

```
const test = require("node:test");
const assert = require("node:assert/strict");

const {
    getMessage,
    showMessage,
    add
} = require("./script.js");

test("Test 1: Verify welcome message", () => {
    assert.equal(
        getMessage(),
        "Welcome to DevOps CI!"
    );
});

test("Test 2: Verify message is not empty", () => {
    assert.ok(getMessage().length > 0);
});

test("Test 3: Verify addition operation", () => {
    assert.equal(add(10, 20), 30);
});

test("Test 4: Verify addition with negative number", () => {
    assert.equal(add(10, -5), 5);
});

test("Test 5: Verify button functionality", () => {

    const element = {
        textContent: ""
    };

    global.document = {
        getElementById: () => element
    };

    try {
        showMessage();
        assert.equal(element.textContent, getMessage());
    } finally {
        delete global.document;
    }
});
```

Commit message:

```
Added automated functional tests
```

### **5. .htmlhintrc**

Filename:

```
.htmlhintrc
```

Code:

```
{
    "tagname-lowercase": true,
    "attr-lowercase": true,
    "attr-value-double-quotes": true,
    "tag-pair": true,
    "id-unique": true,
    "doctype-first": true,
    "title-require": true
}
```

Commit message:

```
Added HTML validation configuration
```

### **6. .stylelintrc.json**

Filename:

```
.stylelintrc.json
```

Code:

```
{
    "rules": {
        "block-no-empty": true,
        "color-no-invalid-hex": true,
        "property-no-unknown": true,
        "declaration-block-no-duplicate-properties": true
    }
}
```

Commit message:

```
Added CSS validation configuration
```

### **7. eslint.config.mjs**

Filename:

```
eslint.config.mjs
```

Code:

```
export default [
    {
        files: ["script.js"],

        languageOptions: {
            sourceType: "script",

            globals: {
                document: "readonly",
                module: "readonly"
            }
        },

        rules: {
            "no-unused-vars": "error",
            "no-undef": "error",
            "eqeqeq": "error",
            "no-debugger": "error",
            "no-unreachable": "error"
        }
    }
];
```

Commit message:

```
Added JavaScript code quality configuration
```

### **8. .github/workflows/web-ci.yml**

Most important file

Filename:

```
.github/workflows/web-ci.yml
```

Make sure you enter the entire path, not just `web-ci.yml`.

Code:

```
name: Web CI and Security Pipeline

on:
  push:
    branches: ["master"]

  pull_request:
    branches: ["master"]

  workflow_dispatch:

permissions:
  contents: read

jobs:

  code-quality:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: HTML Validation
        run: npx --yes htmlhint@1.1.4 index.html

      - name: CSS Validation
        run: npx --yes stylelint@16 style.css

      - name: JavaScript Syntax Validation
        run: node --check script.js

      - name: JavaScript Code Quality
        run: npx --yes eslint@9 script.js

  testing:
    runs-on: ubuntu-latest
    needs: code-quality

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Run Functional Tests
        run: node --test script.test.js

      - name: Build Status
        run: echo "BUILD AND TEST SUCCESS"

  security-check:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
          persist-credentials: false

      - name: Trivy Filesystem Scan
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'json'
          output: 'trivy-report.json'
          severity: 'HIGH,CRITICAL'
          scanners: 'vuln,misconfig,secret'
          exit-code: '1'

      - name: Upload Trivy Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: trivy-security-report
          path: trivy-report.json

      - name: Gitleaks Code Scan
        if: always()
        uses: gitleaks/gitleaks-action@v3
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GITLEAKS_ENABLE_COMMENTS: "false"
          GITLEAKS_ENABLE_UPLOAD_ARTIFACT: "true"

  pipeline-summary:
    runs-on: ubuntu-latest
    needs: [code-quality, testing, security-check]
    if: always()

    steps:
      - name: Generate Execution Summary
        run: |
          echo "## CI Pipeline Summary" >> $GITHUB_STEP_SUMMARY
          echo "| Stage | Status |" >> $GITHUB_STEP_SUMMARY
          echo "|---|---|" >> $GITHUB_STEP_SUMMARY
          echo "| Code Quality | ${{ needs.code-quality.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Functional Testing | ${{ needs.testing.result }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Security Checks | ${{ needs.security-check.result }} |" >> $GITHUB_STEP_SUMMARY
```

Commit message:

```
Created DevSecOps CI pipeline
```

## **D. Final verification**

After committing the workflow:

1. Open your GitHub repository.
2. Click **Actions**.
3. Select **Web CI and Security Pipeline**.
4. Open the latest workflow execution.
5. Check all four jobs.

Expected jobs:

```
1. code-quality
2. testing
3. security-check
4. pipeline-summary
```

Expected successful results:

- HTML Validation – Passed.
- CSS Validation – Passed.
- JavaScript Syntax Validation – Passed.
- JavaScript Code Quality – Passed.
- Five Functional Tests – Passed.
- Trivy Security Scan – Completed.
- Gitleaks Scan – Completed.
- Pipeline Summary – Generated.

Note: Trivy can intentionally fail the security job if it detects HIGH or CRITICAL findings. Check its logs rather than assuming every red mark means a coding mistake.

PROGRAM 4 COMPLETE


# **PROGRAM 4 – Security Scanning Using Trivy and GitHub Actions**

Easy – GitHub only

## **1. Create GitHub repository**

1. Open [GitHub](https://github.com?utm_source=chatgpt.com).
2. Log in to your account.
3. Click the `+` icon in the top-right corner.
4. Select **New repository**.
5. Repository name:

```
trivy-demo
```

6. Select **Public**.
7. Enable **Add a README file**.
8. Click **Create repository**.

Unlike the previous DevSecOps program, this document does not specify renaming the branch to `master`. You can retain the default branch.

## **3. Create index.html**

Inside your repository:

1. Click **Add file**.
2. Select **Create new file**.
3. Enter the filename:

```
index.html
```

4\. Paste this code:

```

<html>
<body>
    <h1>Hello DevOps!</h1>
    <p>Trivy Security Testing</p>
</body>
</html>

```

5\. Click **Commit changes** to save the file.

## **4. Create GitHub Actions workflow**

This is the most important step.

1. Click **Add file → Create new file**.
2. Enter the exact filename:

```
.github/workflows/trivy.yml
```

GitHub automatically creates the required folders.

3\. Paste the following YAML code:

```

name: Trivy Security Scan

on: [push, pull_request]

jobs:

  checkout:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

  scan:
    needs: checkout
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Trivy Scan
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          scan-type: fs
          scan-ref: .
          format: json
          output: trivy-report.json
          exit-code: '0'

      - uses: actions/upload-artifact@v4
        with:
          name: trivy-report
          path: trivy-report.json

  report:
    needs: scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: trivy-report

      - name: Display Report
        run: cat trivy-report.json

      - uses: actions/upload-artifact@v4
        with:
          name: Security-Report
          path: trivy-report.json

```

4\. Click **Commit changes**.

The workflow name is:

```
Trivy Security Scan
```

## **5. Verify repository structure**

Your final repository should look like this:

```
trivy-demo/
│
├── README.md
│
├── index.html
│
└── .github/
    │
    └── workflows/
        │
        └── trivy.yml
```

Make sure both files are committed.

## **6. Execute GitHub Actions workflow**

Now execute and verify your workflow.

1. Open your repository.
2. Click the **Actions** tab.
3. Select **Trivy Security Scan**.
4. Click the latest workflow execution.
5. Open the `scan` job.
6. Observe the Trivy scanning and report generation steps.


## **7. Verify expected output**

Your document specifies the following successful execution:

**Trivy Security Scan**

Success

1. Set up job
2. Run actions/checkout\@v4
3. Trivy Scan
4. Upload Report
5. Post Run actions/checkout\@v4
6. Complete job

Your workflow has three jobs:

| Job        | Purpose                                                  |
| ---------- | -------------------------------------------------------- |
| `checkout` | Checks out the repository code.                          |
| `scan`     | Performs Trivy security scanning and uploads the report. |
| `report`   | Downloads, displays and uploads the security report.     |

Notice the dependencies:

```
checkout → scan → report
```

## **8. Download the security report**

This is the final step of your practical.

1. Open the workflow execution's **Summary** page.
2. Scroll down to the **Artifacts** section.
3. Find `Security-Report`.
4. Click it to download the ZIP file.
5. Extract the ZIP file.
6. Open:

```
trivy-report.json
```

This JSON file contains the security scanning results.


PROGRAM COMPLETE

