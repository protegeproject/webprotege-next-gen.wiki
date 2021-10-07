## WebProtégé Libraries

The table below lists WebProtégé Java libraries that are common to various services.

| Library (Maven Artifact Id)                                  | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| webprotege-common [[GitHub](https://github.com/protegeproject/webprotege-common)] | Contains POJO definitions, such as ProjectId, UserId and some Java interfaces that a required by multiple services.  All Java-based services will likely require this dependency. |
| webprotege-jackson [[GitHub](https://github.com/protegeproject/webprotege-jackson)] | Jackson JSON serialization specifications for OWL API objects, e.g. axioms and class expressions, along with some JSON serialization specification WebProtege objects. All Java-based services will likely require this dependency. |
| webprotege-ipc [[GitHub](https://github.com/protegeproject/webprotege-ipc)] | Functionality for interprocess communication of backend services.  All Java-based services will likely require this dependency. |
| webprotege-entity [[GitHub](https://github.com/protegeproject/webprotege-entity)] | Basic data structures for OWL Entity Data Transfer Objects (DTOs) |
| webprotege-change [[GitHub](https://github.com/protegeproject/webprotege-change)] | Contains low level axiom change application objects such as AddAxiom and RemoveAxiom |
| webprotege-criteria [[GitHub](https://github.com/protegeproject/webprotege-criteria)] | Contains POJOs pertaining to describing entity matching criteria |

## 