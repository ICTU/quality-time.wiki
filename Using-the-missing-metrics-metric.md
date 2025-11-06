The [missing metrics metric](https://quality-time.readthedocs.io/en/latest/reference.html#missing-metrics) can be very useful as it provides insights in the capabilities of Quality-time that are not utilised in the current report.

This metric can be used to notify the user if there are metrics in your report/subject, that could be added to provide more valuable insights.

To do this properly, the user should tell Quality-time, by configuring the source of the missing metrics metric, what stack is being used in this project.

Before configuring this metric, the development team should run through the below list to identify which sources are being used in the stack of this software development project.
# Setting the source filter
After identifying the sources available for this software development project, the source filter can be configured for the missing metrics metrics so that it will provide more accurate alerts.
![[Pasted image 20250527152101.png]]

# List of possible sources Quality-time can connect to

## Java stack sources
- [Cobertura](https://quality-time.readthedocs.io/en/latest/reference.html#cobertura)
- [Cobertura Jenkins plugin](https://quality-time.readthedocs.io/en/latest/reference.html#cobertura-jenkins-plugin)
- [JUnit XML report](https://quality-time.readthedocs.io/en/latest/reference.html#junit-xml-report)
- [JaCoCo](https://quality-time.readthedocs.io/en/latest/reference.html#jacoco)
- [JaCoCo Jenkins plugin](https://quality-time.readthedocs.io/en/latest/reference.html#jacoco-jenkins-plugin)
- [OJAudit](https://quality-time.readthedocs.io/en/latest/reference.html#ojaudit)
## Python stack sources
- [Bandit](https://quality-time.readthedocs.io/en/latest/reference.html#bandit)
- [Pyupio Safety](https://quality-time.readthedocs.io/en/latest/reference.html#pyupio-safety)
- [pip](https://quality-time.readthedocs.io/en/latest/reference.html#pip)
- MyPy → Cobertura.XML
## Rust stack sources
- [Cargo Audit](https://quality-time.readthedocs.io/en/latest/reference.html#cargo-audit)
## PHP stack sources
- [Composer](https://quality-time.readthedocs.io/en/latest/reference.html#composer)
## .NET stack sources
- [NCover](https://quality-time.readthedocs.io/en/latest/reference.html#ncover)
- [Visual Studio TRX](https://quality-time.readthedocs.io/en/latest/reference.html#visual-studio-trx)
## Javascript stack sources
- [npm](https://quality-time.readthedocs.io/en/latest/reference.html#npm)
## Security scanning tools
- [Anchore](https://quality-time.readthedocs.io/en/latest/reference.html#anchore)
- [Anchore Jenkins plugin](https://quality-time.readthedocs.io/en/latest/reference.html#anchore-jenkins-plugin)
- [Bandit](https://quality-time.readthedocs.io/en/latest/reference.html#bandit)
- [Checkmarx CxSAST](https://quality-time.readthedocs.io/en/latest/reference.html#checkmarx-cxsast)
- [Dependency-Track](https://quality-time.readthedocs.io/en/latest/reference.html#dependency-track)
- [Harbor](https://quality-time.readthedocs.io/en/latest/reference.html#harbor)
- [Harbor JSON](https://quality-time.readthedocs.io/en/latest/reference.html#harbor-json)
- [OWASP Dependency-Check](https://quality-time.readthedocs.io/en/latest/reference.html#owasp-dependency-check)
- [OWASP ZAP](https://quality-time.readthedocs.io/en/latest/reference.html#owasp-zap)
- [OpenVAS](https://quality-time.readthedocs.io/en/latest/reference.html#openvas)
- [JSON file with security warnings](https://quality-time.readthedocs.io/en/latest/reference.html#json-file-with-security-warnings)
- [SARIF](https://quality-time.readthedocs.io/en/latest/reference.html#sarif)
- [Snyk](https://quality-time.readthedocs.io/en/latest/reference.html#snyk)
- [Trivy JSON](https://quality-time.readthedocs.io/en/latest/reference.html#trivy-json)
## Pipeline, CI, repository sources and project tracking boards
- [Azure DevOps Server](https://quality-time.readthedocs.io/en/latest/reference.html#azure-devops-server)
- [Bitbucket](https://quality-time.readthedocs.io/en/latest/reference.html#bitbucket)
- [GitHub](https://quality-time.readthedocs.io/en/latest/reference.html#github)
- [GitLab](https://quality-time.readthedocs.io/en/latest/reference.html#gitlab)
- [Jenkins](https://quality-time.readthedocs.io/en/latest/reference.html#jenkins)
- [Jenkins test report](https://quality-time.readthedocs.io/en/latest/reference.html#jenkins-test-report)
- [Jira](https://quality-time.readthedocs.io/en/latest/reference.html#jira)
- [Trello](https://quality-time.readthedocs.io/en/latest/reference.html#trello)
## Performance testing tools
- [Gatling](https://quality-time.readthedocs.io/en/latest/reference.html#gatling)
- [Grafana k6](https://quality-time.readthedocs.io/en/latest/reference.html#grafana-k6)
- [JMeter CSV](https://quality-time.readthedocs.io/en/latest/reference.html#jmeter-csv)
- [JMeter JSON](https://quality-time.readthedocs.io/en/latest/reference.html#jmeter-json)
- [Performancetest-runner](https://quality-time.readthedocs.io/en/latest/reference.html#performancetest-runner)
## Accessibility scanning tools
- [Axe CSV](https://quality-time.readthedocs.io/en/latest/reference.html#axe-csv)
- [Axe HTML reporter](https://quality-time.readthedocs.io/en/latest/reference.html#axe-html-reporter)
- [Axe-core](https://quality-time.readthedocs.io/en/latest/reference.html#axe-core)
## Testing frameworks and tools
- [Robot Framework](https://quality-time.readthedocs.io/en/latest/reference.html#robot-framework)
- [Robot Framework Jenkins plugin](https://quality-time.readthedocs.io/en/latest/reference.html#robot-framework-jenkins-plugin)
- [TestNG](https://quality-time.readthedocs.io/en/latest/reference.html#testng)
## Code quality scanning tools
- [SonarQube](https://quality-time.readthedocs.io/en/latest/reference.html#sonarqube)
- [cloc](https://quality-time.readthedocs.io/en/latest/reference.html#cloc)