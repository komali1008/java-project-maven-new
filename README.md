# Java CI/CD Pipeline with Jenkins on AWS

GitHub → Maven → SonarQube → Quality Gate → Amazon S3 → Tomcat

| Tool | Purpose |
|---|---|
| Jenkins | Runs the pipeline |
| Maven | Builds the WAR file |
| SonarQube | Checks code quality |
| Amazon S3 | Stores the WAR file |
| Tomcat 11 | Hosts the application |

Jenkins, SonarQube and Tomcat ran on separate EC2 instances.
The pipeline is in the [Jenkinsfile](Jenkinsfile).

## Problems I solved
- **Tomcat 401 error:** tested the login with `curl`, then fixed the Manager settings
- **SonarQube webhook blocked:** allowed only the Jenkins private IP
- **S3 "bucket is not valid":** removed an extra space from the bucket name

## Screenshots
![Pipeline](screenshots/pipeline.png)
![SonarQube](screenshots/sonarqube.png)
![S3](screenshots/s3.png)
![Website](screenshots/website.png)

## Credit
Sample application by [ReyazShaik](https://github.com/ReyazShaik/java-project-maven-new).
I built the CI/CD pipeline and AWS setup.
