<img align="right" width="250" height="47" src="media/Gematik_Logo_Flag.png"/> <br/> 
 
# Release notes
## Release 1.3.2
- Updated minor/patch versions of dependencies
- updated docker base image to gematik1/osadl-alpine-openjdk25-jre:1.1.4
- updated spring-parent to 4.1.20
- remove swagger-jakarta dependency (springdoc brings it)

## Release 1.3.1
- fixed handling of falsy custom environment variables (false, 0) in helm chart
- updated spring-parent to version 4.1.11
- added vex documents
- Updated minor/patch versions of dependencies
- changed purger.retention.days from 30 to 180
- updated Docker base image to gematik1/osadl-alpine-openjdk25-jre:1.1.1

## Release 1.3.0
- Added prometheus pod annotations to helm charts
- arranged jvm options and resource limits
- optimized custom environment variables handling in helm chart
- updated docker base image to gematik1/osadl-alpine-openjdk25-jre:1.0.5
- updated to spring-boot 4

## Release 1.2.0 
- updated base-image and updated from java 21 to java 25

## Release 1.1.0 
- Removed istio helm chart
- Updated Libraries (incl. Spring-Parent)

## Release 1.0.0
- Initial implementation of reader, writer and purger services
- definition of schema
- setup DB liquibase scripts 
- tests for all services
- Setup of CI/CD pipelines