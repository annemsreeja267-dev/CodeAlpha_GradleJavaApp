# CodeAlpha Project 3: Java Application with Gradle

A small Java command-line application built and packaged with Gradle. The project demonstrates a Gradle Wrapper, dependency management, and an automated GitHub Actions build.

## Overview

The application prints a greeting when run. Gradle compiles the Java source and packages the application as a runnable JAR.

## Project structure

```text
.
├── .github/workflows/gradle.yml     # CI build and JAR artifact upload
├── app/
│   ├── build.gradle                 # Application plugins and dependencies
│   └── src/
│       ├── main/java/com/codealpha/App.java
│       └── test/java/com/codealpha/AppTest.java
├── gradle/
│   ├── libs.versions.toml            # Central dependency versions
│   └── wrapper/                      # Pinned Gradle Wrapper
├── gradlew
├── gradlew.bat
├── settings.gradle
└── README.md
```

## Technology stack

- Java 21
- Gradle 9.9.3 with the Gradle Wrapper
- Guava dependency, version-managed in `gradle/libs.versions.toml`
- GitHub Actions for continuous integration and build artifact delivery

## Run locally

From the project root in PowerShell:

```powershell
.\gradlew.bat run
```

Expected output:

```text
Hello World!
```

## Build the application

```powershell
.\gradlew.bat assemble
```

The application JAR is created in `app/build/libs/`.

## Continuous integration

The workflow at `.github/workflows/gradle.yml` runs on pushes and pull requests to `main`. It sets up Java 21, builds the application with Gradle, and uploads the JAR as a workflow artifact. Check the **Actions** tab in GitHub to see each run.
