## WebProtégé Libraries

The table below lists WebProtégé Java libraries that are common to various services.  The libraries should be built in the specified order.  For each library you can clone the repository that houses the library, switch to the directory that was cloned and then run `mvn clean install`.

A complete list of repositories containing libraries is [here](https://github.com/search?q=topic%3Awebprotege-library+org%3Aprotegeproject+fork%3Atrue)

| Library (Maven Artifact Id)                                  | Description/Notes                                            |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| webprotege-common [[GitHub](https://github.com/protegeproject/webprotege-common)] | Contains POJO definitions, such as ProjectId, UserId and some Java interfaces that a required by multiple services.  All Java-based services will likely require this dependency.<br><br>`git clone https://github.com/protegeproject/webprotege-common.git` |
| webprotege-authorization [[GitHub](https://github.com/protegeproject/webprotege-authorization)] | Contains APIs and related data structures for accessing information about authorization<br><br>`git clone https://github.com/protegeproject/webprotege-authorization.git` |
| webprotege-jackson [[GitHub](https://github.com/protegeproject/webprotege-jackson)] | Jackson JSON serialization specifications for OWL API objects, e.g. axioms and class expressions, along with some JSON serialization specification WebProtege objects. All Java-based services will likely require this dependency.<br><br>`git clone https://github.com/protegeproject/webprotege-jackson.git` |
| webprotege-ipc [[GitHub](https://github.com/protegeproject/webprotege-ipc)] | Functionality for interprocess communication of backend services.  All Java-based services will likely require this dependency.<br><br>`git clone https://github.com/protegeproject/webprotege-ipc.git`.  Note that tests in this library require a running instance of Apache Pulsar. |
| webprotege-entity-data [[GitHub](https://github.com/protegeproject/webprotege-entity-data)] | Basic data structures for OWL Entity Data Transfer Objects (DTOs)<br><br>`https://github.com/protegeproject/webprotege-entity-data.git` |
| webprotege-entity-frames [[GitHub](https://github.com/protegeproject/webprotege-entity-frames)] | Basic data structures for representing entity frames along with commands for retrieving and updating entity frames.<br><br>`https://github.com/protegeproject/webprotege-entity-frames.git` |
| webprotege-change [[GitHub](https://github.com/protegeproject/webprotege-change)] | Contains low level axiom change application objects such as AddAxiom and RemoveAxiom.<br><br>`git clone https://github.com/protegeproject/webprotege-change.git` |
| webprotege-criteria [[GitHub](https://github.com/protegeproject/webprotege-criteria)] | Contains POJOs pertaining to describing entity matching criteria.<br><br>`git clone https://github.com/protegeproject/webprotege-criteria.git` |
| webprotege-forms [[GitHub](https://github.com/protegeproject/webprotege-forms)] | Contains data structures for form representation and form related commands.<br><br>`git clone https://github.com/protegeproject/webprotege-forms.git` |
| webprotege-backend-api [[GitHub](https://github.com/protegeproject/webprotege-backend-api)] | Contains backend monolith calls and related data structures.<br/><br/>`git clone https://github.com/protegeproject/webprotege-backend-api.git` |
| webprotege-revision-manager [[GitHub](https://github.com/protegeproject/webprotege-revision-manager)] | Contains functionality for reading a binary OWL based revision history.<br><br>`git clone https://github.com/protegeproject/webprotege-revision-manager.git` |

## 