# CI/CD page
This page provides with information regarding the CI/CD part of this microservice.

## CI
CI is provided with githubs actions thus everytime one pushes up to master, .github/workflow/main.yml will trigger the action checkout@v2 and run a single command that is <code> mvn package </code> thus compiling the code into a compiled file.

## CD
Is integrated in heruko, as it waits for the CI to be done in guthub before it checks for the target jar file and deploys it. What this does it allows the programers to continue programing and deploying without creating a new instance over again.