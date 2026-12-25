# **Program 1 – Basic Git operations**

**Aim:** Create a local and remote Git repository and perform commit, push, fetch, pull, branching and merging.

## **A. Configure Git**

Open Git Bash or Command Prompt and execute:

```bash
git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"
```

Verify:

```bash
git config --list
```

Replace the name and email with your own details.

## **B. Create a local repository**

Execute these commands one by one:

```bash
mkdir git-operations-demo
cd git-operations-demo
git init
```

Create a sample file:

```bash
echo "Hello Git World!" > hello.txt
```

Stage and commit it:

```bash
git add hello.txt
git commit -m "Initial commit: Added hello.txt"
```

## **C. Create a GitHub repository**

1. Create a new repository.
2. Repository name: `git-operations-demo`.
3. Select **Public**.
4. GitHub repository should be created empty, without a README, .gitignore, or licence.
5. Create the repository.
6. Copy its HTTPS URL.
   

Connect your local repository to GitHub:

```bash
git remote add origin https://github.com/YOUR-USERNAME/git-operations-demo.git
```

```bash
git branch -M master
```

Push the initial commit:

```bash
git push -u origin master
```

## **D. Perform fetch operation**

First, make a change to `hello.txt` directly on GitHub:

1. Open the repository.
2. Open `hello.txt`.
3. Click the edit icon.
4. Add a line, for example:

```plaintext
This line was added on GitHub.
```

5\. Commit the change.

Now return to your local terminal:

```bash
git fetch origin
```

View the remote commit history:

```bash
git log origin/master
```

**Meaning:** `git fetch` downloads remote changes but does not merge them into your current local branch.

## **E. Perform pull operation**

Execute:

```bash
git pull origin master
```

Check the file:

```bash
cat hello.txt
```

You should now see the line you added on GitHub.

**Meaning:** `git pull` fetches remote changes and integrates them into your current branch.

## **F. Perform branching and merging**

Create a new branch and switch to it:

```bash
git checkout -b feature-update
```

Add a line to the file:

```bash
echo "This line is from feature branch." >> hello.txt
```

Stage and commit:

```bash
git add hello.txt
git commit -m "Updated hello.txt in feature branch"
```

Switch back to `master`:

```bash
git checkout master
```

Merge the feature branch:

```bash
git merge feature-update
```

Push the merged changes:

```bash
git push origin master
```

## **G. Final verification**

Your repository should contain `hello.txt` with all the added lines.

Program 1 complete

# **Program 2 – Spring Boot application using Maven**

**Aim:** Create a Spring Boot web application using Maven, build it, run it locally and verify the `/hello` endpoint.

## **A. Check Java and Maven**

Open Command Prompt or Terminal:

```bash
java -version
mvn -version
```

Make sure Java and Maven are installed and available in the system PATH.

Spring Boot 3 requires Java 17 or later.

## **B. Create a Maven project**

Execute the following command:

```bash
mvn archetype:generate -DgroupId=com.example -DartifactId=helloworld -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```

Move into the project:

```bash
cd helloworld
```

The initial project structure should look like:

```plaintext
helloworld/
│
├── pom.xml
│
└── src/
    ├── main/
    │   └── java/
    │       └── com/
    │           └── example/
    │               └── App.java
    │
    └── test/
        └── java/
            └── com/
                └── example/
                    └── AppTest.java
```

## **C. Update&#x20;**`pom.xml`

Open `pom.xml`, delete its existing contents and replace them with:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.0.0</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>helloworld</artifactId>
    <packaging>jar</packaging>
    <version>1.0-SNAPSHOT</version>
    <name>helloworld</name>
    <url>http://maven.apache.org</url>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>3.8.1</version>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

## **D. Create the Spring Boot application**

Create this directory if it does not already exist:

```plaintext
cd src/main/java/com/example
```

Inside it, create:

**Filename: ;**`HelloworldApplication.java`

```java
package com.example;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
public class HelloworldApplication {

    public static void main(String[] args) {
        SpringApplication.run(HelloworldApplication.class, args);
    }

    @RestController
    static class HelloWorldController {

        @GetMapping("/hello")
        public String hello() {
            return "Hello World!";
        }
    }
}
```

Return back to helloworld folder

```plaintext
cd ../../../../..
```

## **E. Build the project**

Open the terminal in the project root — the directory containing `pom.xml`.

Execute:

```bash
mvn clean install
```

Wait for Maven to download the required dependencies and build the application.

Expected result:

```plaintext
BUILD SUCCESS
```

## **F. Run the Spring Boot application**

Execute:

```bash
mvn spring-boot:run
```

You should see output indicating that the embedded Tomcat server has started on port `8080`.

Keep this terminal running.

## **G. Verify in the browser**

Open:

[http://localhost:8080/hello](http://localhost:8080/hello)

Expected output:

```plaintext
Hello World!
```

Program 2 complete

# **Program 3 – Automated website deployment using GitHub Actions and GitHub Pages**

**Aim:** Automatically deploy a static website using GitHub Actions and GitHub Pages whenever changes are pushed to the `main` branch.

## **A. Create a GitHub repository**

1. Create a new repository.
2. Repository name: `project` (as in the lab manual).
3. Select **Public**.
4. Create the repository.
5. Ensure the default branch is named `main`.

## **B. Create&#x20;**`index.html`

Inside your repository:

1. Click **Add file → Create new file**.
2. Enter the filename:

```plaintext
index.html
```

3\. Paste the following code:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My GitHub Pages Website</title>
</head>
<body>
    <h1>Hello, GitHub Actions!</h1>
    <p>This website is deployed automatically using GitHub Actions.</p>
</body>
</html>
```

4\. Click **Commit changes**.

## **C. Enable GitHub Pages**

1. Open the repository.
2. Go to **Settings**.
3. Select **Pages** from the sidebar.
4. Under the build and deployment settings, select **GitHub Actions** as the source if that option is shown.
5. Save the settings if required.

GitHub Pages provides hosting for static websites stored in a GitHub repository.

## **D. Create the workflow file**

This is the most important part of the program.

1. Go to your repository.
2. Click **Add file → Create new file**.
3. Enter the complete filename:

```plaintext
.github/workflows/deploy.yml
```

4\. Paste this entire YAML code:

**Filename:&#x20;**`.github/workflows/deploy.yml`

```yaml
name: Deploy static content to Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Pages
        uses: actions/configure-pages@v5

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v4
        with:
          path: '.'

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

5\. Click **Commit changes**.

## **E. Understand the important workflow lines**

| Line                               | Meaning                                |
| ---------------------------------- | -------------------------------------- |
| `name:`                            | Name of the workflow                   |
| `on: push`                         | Starts workflow when code is pushed    |
| `branches: ["main"]`               | Runs for pushes to the main branch     |
| `workflow_dispatch`                | Allows manual execution                |
| `permissions`                      | Grants required deployment permissions |
| `runs-on: ubuntu-latest`           | Uses a GitHub-hosted Ubuntu runner     |
| `actions/checkout@v4`              | Retrieves repository files             |
| `actions/configure-pages@v5`       | Prepares GitHub Pages                  |
| `actions/upload-pages-artifact@v3` | Packages website files                 |
| `actions/deploy-pages@v4`          | Publishes the website                  |

## **F. Verify the workflow**

1. Open your repository.
2. Click the **Actions** tab.
3. Select **Deploy static content to Pages**.
4. Open the latest workflow run.
5. Check whether the deployment job and its steps have completed successfully.

## **G. Access the deployed website**

1. Open **Settings → Pages**.
2. Locate the published website URL.
3. Open it in your browser.

The URL generally follows this format:

```plaintext
https://YOUR-USERNAME.github.io/project/
```

You should see:

```plaintext
Hello, GitHub Actions!

This website is deployed automatically using GitHub Actions.
```

## **H. Test automatic deployment**

1. Open `index.html` in GitHub.
2. Edit the paragraph, for example:

```html
<p>My website was updated automatically!</p>
```

3. Commit the change to `main`.
4. Open the **Actions** tab.
5. Verify that a new workflow run starts.
6. Wait for deployment to finish.
7. Refresh your website.

Program 3 complete

# **Program 4 – Security scanning using Trivy and GitHub Actions**

**Aim:** Create a simple web application and perform automated security scanning and security report generation using Trivy and GitHub Actions.

## **A. Create a GitHub repository**

1. Create a new repository.
2. Repository name:

```plaintext
trivy-demo
```

3. Select **Public**.
4. Enable **Add a README file**.
5. Click **Create repository**.

You can retain the default branch.

## **B. Create&#x20;**`index.html`

1. Click **Add file → Create new file**.
2. Enter:

```plaintext
index.html
```

3\. Paste:

```html
<html>
<body>
    <h1>Hello DevOps!</h1>
    <p>Trivy Security Testing</p>
</body>
</html>
```

4\. Click **Commit changes**.

## **C. Create the Trivy workflow**

1. Click **Add file → Create new file**.
2. Enter the complete filename:

```plaintext
.github/workflows/trivy.yml
```

3\. Paste the following code:

**Filename:&#x20;**`.github/workflows/trivy.yml`

```yaml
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

## **D. Understand the three jobs**

The workflow has three jobs:

| Job        | Purpose                                          |
| ---------- | ------------------------------------------------ |
| `checkout` | Checks out the repository                        |
| `scan`     | Performs Trivy scanning and uploads the report   |
| `report`   | Downloads, displays and uploads the report again |

The execution order is:

**checkout**

**scan**

**report**

**Important lines:**

- `on: [push, pull_request]` – Triggers the workflow when code is pushed or a pull request is made.
- `runs-on: ubuntu-latest` – Runs the job on Ubuntu.
- `needs: checkout` – Makes the scan job wait for checkout.
- `scan-type: fs` – Specifies filesystem scanning.
- `scan-ref: .` – Scans the current project directory.
- `format: json` – Generates the report in JSON format.
- `output: trivy-report.json` – Saves the report to this file.
- `exit-code: '0'` – Does not fail the scan command solely because findings are detected.
- `actions/upload-artifact@v4` – Uploads the report.
- `actions/download-artifact@v4` – Downloads the report in the next job.

## **E. Verify the repository structure**

Your repository should contain:

```plaintext
trivy-demo/
│
├── README.md
├── index.html
│
└── .github/
    └── workflows/
        └── trivy.yml
```

## **F. Execute the workflow**

1. Open your repository.
2. Click **Actions**.
3. Select **Trivy Security Scan**.
4. Open the latest workflow execution.
5. Select the `scan` job.
6. Observe the Trivy scanning and report upload steps.

## **G. Download the security report**

This is the final and important step.

1. Open the workflow execution's **Summary** page.
2. Scroll down to the **Artifacts** section.
3. Find the artifact named:

```plaintext
Security-Report
```

4. Click it to download the ZIP file.
5. Extract the ZIP file.
6. Open:

```plaintext
trivy-report.json
```

This file contains the Trivy security scan results.

Program 4 complete

# **Program 5 – Build a Docker image and deploy a web application**

**Aim:** Create a simple web application, build a Docker image and deploy it inside a Docker container using Docker Desktop.

## **A. Start Docker Desktop**

1. Open Docker Desktop.
2. Wait until the Docker Engine is running.
3. Keep Docker Desktop open while performing the practical.

## **B. Create the project folder**

Create a folder named:

```plaintext
docker-demo
```

Inside it, create two files.

## **C. Create&#x20;**`index.html`

**Filename:&#x20;**`index.html`

```html
<html>
<body>
    <h1>Hello From DSCE</h1>
    <p>Welcome to Docker Deployment</p>
</body>
</html>
```

## **D. Create the Dockerfile**

Inside the same folder, create a file named:

```plaintext
Dockerfile
```

Paste:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

Your folder structure should look like:

```plaintext
docker-demo/
│
├── index.html
└── Dockerfile
```

## **E. Open Command Prompt**

1. Open the `docker-demo` folder in File Explorer.
2. Click the address bar.
3. Type:

```plaintext
cmd
```

4\. Press Enter.

Command Prompt will open directly inside your project folder.

## **F. Execute the Docker commands**

Execute these commands in the given order.

**1. Check Docker installation**

```bash
docker --version
```

**2. Build the Docker image**

```bash
docker build -t dsce-app .
```

Here:

- `docker build` builds an image.
- `-t dsce-app` gives the image a name.
- `.` specifies the current directory as the build context.

**3. Verify the image**

```bash
docker images
```

You should find an image named `dsce-app` with the `latest` tag.

**4. Run the container**

```bash
docker run -d -p 8080:80 --name dsce-container dsce-app
```

Meaning:

- `-d` – Runs in the background.
- `-p 8080:80` – Maps host port 8080 to container port 80.
- `--name dsce-container` – Assigns a name to the container.
- `dsce-app` – Specifies the image to run.

**5. Verify the running container**

```bash
docker ps
```

You should see `dsce-container` in the running containers list.

The port mapping should show `8080:80`.

## **G. View the web application**

Open your browser and visit:

[http://localhost:8080](http://localhost:8080)

Expected output:

# **Hello From DSCE**

Welcome to Docker Deployment

## **H. Stop and remove the container**

After verifying the application, execute:

```bash
docker stop dsce-container
```

Then:

```bash
docker rm dsce-container
```

This stops and removes the container.

Program 5 complete

# **Program 6 – Build and publish Docker images using Docker Hub**

**Aim:** Create a simple web application, build a Docker image using Docker Desktop and publish the image to Docker Hub.

## **A. Start Docker Desktop**

1. Open Docker Desktop.
2. Ensure the Docker Engine is running.
3. Keep it open.

## **B. Create the project folder**

Create a folder named:

```plaintext
docker-publish-demo
```

Inside it, create the following two files.

## **C. Create&#x20;**`index.html`

**Filename:&#x20;**`index.html`

```html
<html>
<body>
    <h1>Hello From DSCE</h1>
    <p>Docker Image Published Successfully!</p>
</body>
</html>
```

## **D. Create the Dockerfile**

**Filename:&#x20;**`Dockerfile`

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

Your project structure:

```plaintext
docker-publish-demo/
│
├── index.html
└── Dockerfile
```

## **E. Create a Docker Hub repository**

1. Open [Docker Hub](https://hub.docker.com).
2. Log in or create an account.
3. Click **Create repository**.
4. Repository name:

```plaintext
dsce-app
```

5. Select **Public**.
6. Click **Create**.

Keep your Docker Hub username ready.

## **F. Open Command Prompt**

1. Open the `docker-publish-demo` folder in File Explorer.
2. Click the address bar.
3. Type `cmd`.
4. Press Enter.

## **G. Execute the Docker commands**

**1. Check Docker installation**

```bash
docker --version
```

**2. Login to Docker Hub**

```bash
docker login
```

Complete the authentication.

Expected output:

```plaintext
Login Succeeded
```

**3. Build the Docker image**

```bash
docker build -t USERNAME/dsce-app:latest .
```

**4. Verify the image**

```bash
docker images
```

You should see your image with the name:

```plaintext
USERNAME/dsce-app
```

**5. Push the image to Docker Hub**

```bash
docker push USERNAME/dsce-app:latest
```

This uploads your local Docker image to your Docker Hub repository.

**6. Verify the published image**

1. Open Docker Hub.
2. Go to **Repositories**.
3. Open `dsce-app`.
4. Select **Tags**.
5. Verify that the `latest` tag is available.

## **H. Pull the image from Docker Hub**

Execute:

```bash
docker pull USERNAME/dsce-app:latest
```

This downloads the image from Docker Hub to your local system.

## **I. Deploy the application**

Run:

```bash
docker run -d -p 8081:80 USERNAME/dsce-app:latest
```

Here:

- `-d` runs the container in the background.
- `-p 8081:80` maps host port 8081 to container port 80.
- `USERNAME/dsce-app:latest` specifies the image.

Verify the running container:

```bash
docker ps
```

## **J. View the application output**

Open your browser:

[http://localhost:8081](http://localhost:8081)

Expected output:

# **Hello From DSCE**

Docker Image Published Successfully!

Program 6 complete
