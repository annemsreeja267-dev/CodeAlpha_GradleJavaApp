# CodeAlpha Project 3: Java CLI with Gradle

A small Java command-line application built with Gradle. This learning project demonstrates the Gradle Wrapper, Java toolchains, dependency configuration, JUnit tests, and a GitHub Actions build.

## Overview

The application prints **Hello World!**. It is intentionally small and serves as a foundation for practicing Java project structure and Gradle build workflows.

## Architecture

~~~text
Gradle Wrapper
    |
    +--> compile Java 21 sources
    +--> run com.codealpha.App
    +--> run JUnit tests
    +--> package application JAR
~~~

GitHub Actions runs the build for pushes and pull requests targeting main, then publishes the JAR as a workflow artifact.

## Project structure

~~~text
.
├── .github/workflows/gradle.yml   # CI build and JAR artifact upload
├── app/
│   ├── build.gradle               # Java application and test configuration
│   └── src/
│       ├── main/java/com/codealpha/App.java
│       └── test/java/com/codealpha/AppTest.java
├── gradle/
│   ├── libs.versions.toml         # Central dependency versions
│   └── wrapper/                   # Gradle Wrapper files
├── gradlew
├── gradlew.bat
├── settings.gradle
└── README.md
~~~

## Technical stack

- Java 21
- Gradle 9.9.3 through the checked-in Gradle Wrapper
- JUnit Jupiter for tests
- Guava is configured as a dependency, though the sample greeting currently does not use it
- GitHub Actions for CI and build artifact upload

## Setup and execution

Install a Java 21 JDK. From the repository root, use the wrapper so the Gradle version is consistent.

Run the application on Windows:

~~~powershell
.\gradlew.bat run
~~~

Run it on macOS or Linux:

~~~sh
./gradlew run
~~~

Expected output:

~~~text
Hello World!
~~~

## Build and package

Windows:

~~~powershell
.\gradlew.bat assemble
~~~

macOS/Linux:

~~~sh
./gradlew assemble
~~~

The runnable JAR is written to app/build/libs/.

## Query endpoint

This is a command-line application. It does not expose an HTTP query endpoint or web API.

## Retrieval workflow

There is no data retrieval workflow. The program constructs a greeting and writes it to standard output.

## Testing

Run the automated unit tests from the repository root:

~~~powershell
.\gradlew.bat test
~~~

On macOS/Linux, use ./gradlew test. The GitHub Actions workflow builds the application for pushes and pull requests to main; check the repository's **Actions** tab for run results.

## Limitations

- The application currently contains only a sample greeting.
- It has no user input, persistence, network API, or business logic.
- The configured Guava dependency is not used by the current sample.

## Future enhancements

- Add a small command-line feature with input validation.
- Add unit tests for the new behavior and edge cases.
- Use or remove the configured Guava dependency.
- Add release packaging and versioning to CI.

## Summary

This repository is a compact Java and Gradle learning project. It shows how to structure a CLI application, run it with the Gradle Wrapper, test it with JUnit, and build it automatically in GitHub Actions.
