# CodeAlpha Gradle Java App

A small Java application built with Gradle.

## Run locally

```powershell
./gradlew.bat run
```

## Build the application

```powershell
./gradlew.bat assemble
```

The runnable JAR is created in `app/build/libs/`.

## Dependencies

The app uses Guava. Gradle keeps dependency versions in `gradle/libs.versions.toml` and declares the app dependency in `app/build.gradle`.

## Continuous integration

The GitHub Actions workflow in `.github/workflows/gradle.yml` builds the app on pushes and pull requests to `main`, then uploads the JAR as a workflow artifact.
