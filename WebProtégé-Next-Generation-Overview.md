# Introduction

The newest version of WebProtege is built using a microservices architecture.  We are gradually transitioning WebProtege away from being a monolithic application to one that is composed as a bunch of small services.  This will make WebProtege more extensible going forward and will allow it to scale better as we receive more and more projects on webprotege.stanford.edu and as ontologies and knowledge graphs get larger and larger.

## Services

The table below outlines the backend micro-services along with the default ports that they run on.  Any WebProtégé installation will need to set up and run these sevices along with any external dependencies.  This is currently a manual process, but going forward we will be automating the build and deployment process.

Executable JARs are Spring Boot Applications.  The default port can be overriden using the `server.port` configuration property.

| Service Name | Brief Description and Relevant Configuration Properties | Default Port | Form| External Dependencies |
|--------------|-------------------|--------------|----------|--------------|
| [webprotege-backend](https://github.com/protegeproject/webprotege-backend) | Represents the current backend monolith.  We are gradually transitioning away from this monolithic service using the strangler vine pattern [[Fowler](https://martinfowler.com/bliki/StranglerFigApplication.html), [Richardson](https://microservices.io/patterns/refactoring/strangler-application.html)].  Note that the current backend lies on the "spring" branch.<br><br>Use `spring.data.mongodb.uri`to configure the connection to MongoDB. | 7770 | Spring Boot Application (Executable JAR)                                                                                                                                 | MongoDB, MinIO |
| [webprotege-authorization-service](https://github.com/protegeproject/webprotege-authorization-service) | Manages user roles and capabilities.<br><br>Use `spring.data.mongodb.uri`to configure the connection to MongoDB. | 7771 | Spring Boot Application (Executable JAR)                                                                                                                 | MongoDB |
| [webprotege-ontology-processing-service](https://github.com/protegeproject/webprotege-ontology-processing-service) | Processes uploaded ontologies by parsing them, resolving owl:imports and converting them to a format that can be quickly parsed and loaded into a project and revision history.<br>The following configuration properties should be specified when running this service:  `webprotege.directories.data`, `minio.clientKey`, `minio.clientSecret`, `minio.endPoint` | 7772 | Spring Boot Application (Executable JAR)                                                                                                                  | MinIO |
| [webprotege-snapshot-generator-service](https://github.com/protegeproject/webprotege-ontology-processing-service) | Generates snapshots of a particular project revision for download or downstream processing.<br><br> The following configuration properties should be specified when running this service:  `webprotege.directories.data`, `minio.clientKey`, `minio.clientSecret`, `minio.endPoint` | 7773 | Spring Boot Application (Executable JAR) | MinIO |
| [webprotege-gwt-api-gateway](https://github.com/protegeproject/webprotege-ontology-processing-service) | Provides a unified API for the webprotege-gwt-frontend | 7777 | Spring Boot Application (Executable JAR) | |
| [webprotege-gwt-ui](https://github.com/protegeproject/webprotege-gwt-ui) | Serves the user interface and translates requests from GWT, sent via GWT-RPC, to backend requests routed via the API Gate Way service | 8080 | WAR | |



## Third Party External Services

WebProtégé requires the following third party services:

| Service                                           | Description                                                  | Default Port                           |
| ------------------------------------------------- | ------------------------------------------------------------ | -------------------------------------- |
| [Apache Kafka](https://kafka.apache.org)          | WebProtege uses asynchronous messaging for inter-service communication on the backend. This is facilitated by Apache Kafka | 9092                                   |
| [Apache Zoo Keeper](https://zookeeper.apache.org) | Used in combination with Apache Kafka                        | 2181                                   |
| [MongoDB](https://www.mongodb.com)                | MongoDB is used to store a variety of json documents that represent structured information that WebProtege uses for things like forms, tags, user-roles and capabilities, user-activity, | 27019                                  |
| [MinIO](https://min.io)                           | MinIO is used for blob storage of project snapshots (for download) and uploaded and processed ontologies. MinIO can be run locally or, more commonly, it is used as an interface to something like Amazon S3. | 9000                                   |
| [Apache Tomcat](https://tomcat.apache.org)        | The main WebProtege user interface is written using The Google Web Tooklit (GWT) and this runs as a container based web-app. | 8080 (Note this clashes with Keycloak) |
| [Keycloak](https://www.keycloak.org)              | Provides authentication services                             | 8080                                   |

 WebProtégé also requires access to the local file system for storing ontology change logs.  Change logs are currently stored using the BinaryOWL log format.  WebProtégé needs to be able to create and append changes to files in order for this functionality to be available.

## Common WebProtégé Libraries

The table below lists WebProtégé libraries that are common to various services

| Library (Maven Artifact Id)                                  | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| webprotege-common [[GitHub](https://github.com/protegeproject/webprotege-common)] | Contains POJO definitions, such as ProjectId, UserId and some Java interfaces that a required by multiple services.  All Java-based services will likely require this dependency. |
| webprotege-jackson [[GitHub](https://github.com/protegeproject/webprotege-jackson)] | Jackson JSON serialization specifications for OWL API objects, e.g. axioms and class expressions, along with some JSON serialization specification WebProtege objects. All Java-based services will likely require this dependency. |
| webprotege-ipc [[GitHub](https://github.com/protegeproject/webprotege-ipc)] | Functionality for interprocess communication of backend services.  All Java-based services will likely require this dependency. |
| webprotege-entity [[GitHub](https://github.com/protegeproject/webprotege-entity)] | Basic data structures for OWL Entity Data Transfer Objects (DTOs) |
| webprotege-change [[GitHub](https://github.com/protegeproject/webprotege-change)] | Contains low level axiom change application objects such as AddAxiom and RemoveAxiom |
| webprotege-criteria [[GitHub](https://github.com/protegeproject/webprotege-criteria)] | Contains POJOs pertaining to describing entity matching criteria |

## WebProtégé Inter-Service Communication

WebProtégé uses an asynchornous style of communication between backend services.  You can read more about it on the [API documentation page](https://github.com/protegeproject/webprotege-next-gen/wiki/WebProtégé-API).

















