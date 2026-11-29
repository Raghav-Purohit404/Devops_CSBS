# Devops_CSBS
Program 1 
git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"
git config --list

mkdir git-operations-demo
cd git-operations-demo
git init

echo "Hello Git World!" > hello.txt
git add hello.txt
git commit -m "Initial commit: Added hello.txt"

git remote add origin https://github.com/your-username/git-operations-demo.git
git remote -v
git push -u origin master

git fetch origin
git log origin/master

git pull origin master
cat hello.txt

git checkout -b feature-update

echo "This line is from feature branch." >> hello.txt

git add hello.txt
git commit -m "Updated hello.txt in feature branch"

git checkout master

git merge feature-update

git push origin master

Program 2
step 1 : mvn archetype:generate -DgroupId=com.example -DartifactId=helloworld -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

type tree to check the hierarchy

cd helloworld

nano pom.xml

step 2 : replace the pom.xml content with 
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/maven-v4_0_0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>helloworld</artifactId>
    <packaging>jar</packaging>
    <version>1.0-SNAPSHOT</version>

    <name>helloworld</name>
    <url>http://maven.apache.org</url>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.0.0</version>
        <relativePath/>
    </parent>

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

Step 3 : Create the java file 

cd src/main/java/com/example

nano HelloworldApplication.java

enter below content
package com.example.helloworld;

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
    class HelloWorldController {

        @GetMapping("/hello")
        public String hello() {
            return "Hello World!";
        }
    }
}

Step 4: return back and compile

cd ../../../../..

mvn clean install

mvn spring-boot:run

Open the browser link

http://localhost:8080/hello

Program 3 :
 Create a new gitub repo

Create index.html and add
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

Commit it

Go to Settings, Pages, Change source to Github Actions, create a new workflow .github/workflows/deploy.yml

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
        uses: actions/upload-pages-artifact@v3
        with:
          path: '.'

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4

commit the changes

Open Actions.
Open the latest workflow run.
Verify all four steps.
Go to Settings → Pages.
Open the published URL.
Verify the website.

Modify the index.html and commit, automatically deployed
