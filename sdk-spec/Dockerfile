# Runs this SDK, built from source, under the Flagsmith SDK behavioural spec.
# docker build -f sdk-spec/Dockerfile --build-context harness=<sdk-spec>/harness/kotlin .
FROM docker.io/library/gradle:8.10.2-jdk17@sha256:c2900027f3f0681c2cbfb09d527813851ad67aeafbb409997297efa2df20e748 AS build

WORKDIR /sdk
COPY sdk-spec/settings.gradle.kts sdk-spec/build.gradle.kts ./sdk-spec/
RUN gradle --no-daemon --quiet -p sdk-spec dependencies > /dev/null

COPY FlagsmithClient/src/main ./FlagsmithClient/src/main
COPY sdk-spec/src ./sdk-spec/src
COPY sdk-spec/steps.kt ./sdk-spec/steps.kt
COPY --from=harness Harness.kt /harness/Harness.kt
RUN gradle --no-daemon --quiet -p sdk-spec installDist -Pharness=/harness

FROM docker.io/library/eclipse-temurin:17-jre@sha256:7b3f930567d8ba7b2abb76dda6a57a4ee8d626e561358e59913dd10a86284acf

WORKDIR /sdk
COPY --from=build /sdk/sdk-spec/build/install/sdk-spec ./app
COPY sdk-spec/steps.kt ./sdk-spec/steps.kt

ENTRYPOINT ["app/bin/sdk-spec", "sdk-spec/steps.kt"]
