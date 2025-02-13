# Description
The gdoc-api library is a python module, a set of scripts, and an AWS Lambda application that is used to synchronize documents from DGACM's gDoc system to the Library's Central Database.

* Type: Module, scripts, and AWS Lambda application
* Stack: Python

# Repository
https://github.com/dag-hammarskjold-library/gdoc-api

# Users and Stakeholders
IAMU

# Deployment and Infrastructure
* As a module, imported locally or wherever code needs to run.
* As a set of scripts, run locally or invoked remotely.
* CI/CD: As a Lambda function, deploys to AWS Lambda and executes there on a schedule. See https://github.com/dag-hammarskjold-library/gdoc-api/blob/main/.github/workflows/deploy-lambda.yml
* AWS services used: Lambda (gdoc-dlx-lambda); AWS Parameter Store; IAM Role

# Monitoring
* Public Dashboard:  https://cloudwatch.amazonaws.com/dashboard.html?dashboard=Lambda-gDoc&context=eyJSIjoidXMtZWFzdC0xIiwiRCI6ImN3LWRiLTk1MDIzNjUzNzk0OSIsIlUiOiJ1cy1lYXN0LTFfb256a1pUMmphIiwiQyI6IjZycXFqbm1mZzc2c3RyZzc3ZTZiZW1pbmZzIiwiSSI6InVzLWVhc3QtMTowMmJlZTI5Ny1hNjQwLTQwMGYtYWNiMS02Y2Q0ZWI5MTI3OTUiLCJPIjoiYXJuOmF3czppYW06Ojk1MDIzNjUzNzk0OTpyb2xlL3NlcnZpY2Utcm9sZS9DbG91ZFdhdGNoRGFzaGJvYXJkLVB1YmxpYy1SZWFkT25seUFjY2Vzcy1MYW1iZGEtZ0RvYy1KVzYyNVRaVSIsIk0iOiJQdWJsaWMifQ%3D%3D&start=PT168H&end=null
* AWS Cloudwatch (gdoc-dlx-lambda log group)

# Administration
* AWS Lambda: Edit parameters and config, run test
* Cloudwatch Events: Edit execution of the Lambda function (better done in the deployment workflow, if necessary at all)