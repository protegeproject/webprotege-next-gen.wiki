# Introduction

The newest version of WebProtege is built using a microservices architecture.  We are gradually transitioning WebProtege away from being a monolithic application to one that is composed as a bunch of small services.  This will make WebProtege more extensible going forward and will allow it to scale better as we receive more and more projects on webprotege.stanford.edu and as ontologies and knowledge graphs get larger and larger.

## Services

The table below outlines the backend micro-services along with the default ports that they run on.  Any WebProtégé installation will need to set up and run these sevices along with any external dependencies.  This is currently a manual process, but going forward we will be automating the build and deployment process.

Executable JARs are Spring Boot Applications.  The default port can be overriden using -Dserver.port

| Service Name | Brief Description | Default Port | Form| External Dependencies |
|--------------|-------------------|--------------|----------|--------------|
| [webprotege-backend](https://github.com/protegeproject/webprotege-backend) | Represents the current backend monolith.  We are gradually transitioning away from this monolithic service using the strangler vine pattern (see Fowler).  Note that the current backend lies on the "spring" branch | 7770 | Spring Boot Application (Executable JAR)                                                                                                                                 | MongoDB, MinIO |
| [webprotege-authorization-service](https://github.com/protegeproject/webprotege-authorization-service) | Manages user roles and capabilities | 7771 | Spring Boot Application (Executable JAR)                                                                                                                 | MongoDB |
| [webprotege-ontology-processing-service](https://github.com/protegeproject/webprotege-ontology-processing-service) | Processes uploaded ontologies by parsing them, resolving owl:imports and converting them to a format that can be quickly parsed and loaded into a project and revision history | 7772 | Spring Boot Application (Executable JAR)                                                                                                                  | MinIO |
| [webprotege-snapshot-generator-service](https://github.com/protegeproject/webprotege-ontology-processing-service) | Generates snapshots of a particular project revision for download or downstream processing | 7773 | Spring Boot Application (Executable JAR) | MinIO |
| [webprotege-gwt-api-gateway](https://github.com/protegeproject/webprotege-ontology-processing-service) | Provides a unified API for the webprotege-gwt-frontend | 7777 | Spring Boot Application (Executable JAR) | |
| [webprotege-gwt-ui](https://github.com/protegeproject/webprotege-gwt-ui) | Serves the user interface and translates requests from GWT, sent via GWT-RPC, to backend requests routed via the API Gate Way service | 8080 | WAR | |



## Third Party External Services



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

| Library (Maven Artifact Id) | Description                                                  |
| --------------------------- | ------------------------------------------------------------ |
| webprotege-common           | Contains POJO definitions, such as ProjectId, UserId and some Java interfaces that a required by multiple services |
| webprotege-jackson          | Jackson JSON serialization specifications for OWL API objects, e.g. axioms and class expressions, along with some JSON serialization specification WebProtege objects |
| webprotege-ipc              | Functionality for interprocess communication of backend services |
| webprotege-entity           | Basic data structures for OWL Entity Data Transfer Objects (DTOs) |
| webprotege-entity-frames    | Basic data structures for OWL Entity Frame Data Transfer Objects (DTOs) |
| webprotege-change           | Contains low level axiom change application objects such as AddAxiom and RemoveAxiom |
| webprotege-criteria         | Contains POJOs pertaining to describing entity matching criteria |

## WebProtégé API Dependencies

| Dependency Name<br> (Maven Artifact Id) | Remarks                                                      | Relevant API Requests/Responses                              |
| --------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| webprotege-authorization-service-api    | Request/Response objects for getting the authorization status for users | GetAssignedRolesResponse<br/>GetRolesRequest  <br/>GetAuthorizedSubjectsRequest<br/>GetAuthorizedSubjectsResponse<br/>GetRolesResponse<br/>GetAuthorizedResourcesRequest<br/>GetAuthorizedActionsResponse<br/>GetAuthorizedResourcesResponse<br/>GetAuthorizedActionsRequest<br/>GetAssignedRolesRequest<br/>GetAuthorizationStatusRequest<br/>GetAuthorizationStatusResponse<br/>SetAssignedRolesRequest<br/>SetAssignedRolesResponse |
| webprotege-forms-api                    |                                                              | CopyFormDescriptorsAction<br/>CopyFormDescriptorsResult<br/>CreateEntityFromFormDataAction<br/>CreateEntityFromFormDataResult<br/>DeleteFormAction<br/>DeleteFormResult<br/>DeprecateEntityByFormAction<br/>DeprecateEntityByFormResult<br/>GetEntityCreationFormsAction<br/>GetEntityCreationFormsResult<br/>GetEntityDeprecationFormsAction<br/>GetEntityDeprecationFormsResult<br/>GetEntityFormDescriptorAction<br/>GetEntityFormDescriptorResult<br/>GetEntityFormsAction<br/>GetEntityFormsResult<br/>GetProjectFormDescriptorsAction<br/>GetProjectFormDescriptorsResult<br/>SetEntityFormDescriptorAction<br/>SetEntityFormDescriptorResult<br/>SetEntityFormsDataAction<br/>SetEntityFormsDataResult<br/>SetProjectFormDescriptorsAction<br/>SetProjectFormDescriptorsResult<br/>UpdateFormDescriptorAction<br/>UpdateFormDescriptorResult |
| webprotege-backend-api                  | Currently a catch all.  This will gradually be divided in the long run. | GetApplicationSettingsAction<br/>GetApplicationSettingsResult<br/>SetApplicationSettingsAction<br/>SetApplicationSettingsResult<br>AddAxiomsRequest<br/>AddAxiomsResponse<br/>RemoveAxiomsRequest<br/>RemoveAxiomsResponse<br>EditAnnotationsAction<br/>EditAnnotationsResult<br/>MoveEntitiesToParentAction<br/>MoveEntitiesToParentResult<br/>SetAnnotationValueAction<br/>SetAnnotationValueResult<br/>GetProjectChangesAction<br/>GetProjectChangesResult<br/>RevertRevisionAction<br/>RevertRevisionResult<br>GetEntityCrudKitsAction<br/>GetEntityCrudKitSettingsAction<br/>GetEntityCrudKitSettingsResult<br/>GetEntityCrudKitsResult<br/>SetEntityCrudKitSettingsAction<br/>SetEntityCrudKitSettingsResult<br>LookupEntitiesResult<br/>EntityLookupResult<br/>CreateNamedIndividualsResult<br/>CreateNamedIndividualsAction<br/>CreateAnnotationPropertiesAction<br/>GetDeprecatedEntitiesResult<br/>DeleteEntitiesResult<br/>EntityLookupRequest<br/>CreateDataPropertiesResult<br/>LookupEntitiesAction<br/>CreateClassesAction<br/>CreateDataPropertiesAction<br/>GetDeprecatedEntitiesAction<br/>CreateAnnotationPropertiesResult<br/>DeleteEntitiesAction<br/>CreateClassesResult<br/>CreateObjectPropertiesResult<br/>CreateObjectPropertiesAction<br/>MergeEntitiesAction<br/>MergeEntitiesResult<br/>SetEntityDeprecatedRequest<br/>SetEntityDeprecatedResponse<br>GetHierarchyChildrenAction<br/>GetHierarchyChildrenResult<br/>GetHierarchyPathsToRootAction<br/>GetHierarchyPathsToRootResult<br/>GetHierarchyRootsAction<br/>GetHierarchyRootsResult<br/>GetHierarchySiblingsAction<br/>GetHierarchySiblingsResult<br>GetIndividualsAction<br/>GetIndividualsPageContainingIndividualAction<br/>GetIndividualsPageContainingIndividualResult<br/>GetIndividualsResult<br>GetEntityDiscussionThreadsResult<br/>CreateEntityDiscussionThreadAction<br/>DeleteCommentResult<br/>CreateEntityDiscussionThreadResult<br/>GetCommentedEntitiesResult<br/>GetEntityDiscussionThreadsAction<br/>DeleteCommentAction<br/>GetCommentedEntitiesAction<br/>SetDiscussionThreadStatusAction<br/>SetDiscussionThreadStatusResult<br/>UpdateCommentAction<br/>UpdateCommentResult<br>GetProjectLangTagsAction<br/>GetProjectLangTagsResult<br>MergeUploadedProjectAction<br/>MergeUploadedProjectResult<br>GetUploadedOntologiesAction<br/>GetUploadedOntologiesResult<br/>MergeOntologiesAction<br/>MergeOntologiesResult<br>GetOntologyAnnotationsAction<br/>GetOntologyAnnotationsResult<br/>GetRootOntologyIdAction<br/>GetRootOntologyIdResult<br/>ProcessOntologySourcesRequest<br/>ProcessOntologySourcesResponse<br/>SetOntologyAnnotationsAction<br/>SetOntologyAnnotationsResult<br>GetPerspectiveDetailsAction<br/>GetPerspectiveDetailsResult<br/>GetPerspectiveLayoutAction<br/>GetPerspectiveLayoutResult<br/>GetPerspectivesAction<br/>GetPerspectivesResult<br>ResetPerspectiveLayoutAction<br/>ResetPerspectiveLayoutResult<br/>ResetPerspectivesAction<br/>ResetPerspectivesResult<br/>SetPerspectiveDetailsAction<br/>SetPerspectiveDetailsResult<br/>SetPerspectiveLayoutAction<br/>SetPerspectiveLayoutResult<br/>SetPerspectivesAction<br/>SetPerspectivesResult<br>GetAvailableProjectsWithPermissionAction<br/>GetAvailableProjectsWithPermissionResult<br/>GetProjectPrefixDeclarationsRequest<br/>GetProjectPrefixDeclarationsResponse<br/>MoveProjectsToTrashAction<br/>MoveProjectsToTrashResult<br/>RemoveProjectFromTrashAction<br/>RemoveProjectFromTrashResult<br/>SetProjectPrefixDeclarationsAction<br/>SetProjectPrefixDeclarationsResult<br>GetProjectSettingsAction<br/>GetProjectSettingsResult<br/>SetProjectSettingsAction<br/>SetProjectSettingsResult<br>GetEntityHtmlRenderingAction<br/>GetEntityHtmlRenderingResult<br/>GetEntityRenderingAction<br/>GetEntityRenderingResult<br>GetHeadRevisionNumberAction<br/>GetHeadRevisionNumberResult<br/>GetRevisionSummariesAction<br/>GetRevisionSummariesResult<br>GetSearchSettingsAction<br/>GetSearchSettingsResult<br/>PerformEntitySearchAction<br/>PerformEntitySearchResult<br/>SetSearchSettingsAction<br/>SetSearchSettingsResult<br>GetProjectSharingSettingsAction<br/>GetProjectSharingSettingsResult<br/>SetProjectSharingSettingsAction<br/>SetProjectSharingSettingsResult<br/>CreateSnapshotRequest<br/>CreateSnapshotResponse<br>AddProjectTagAction<br/>AddProjectTagResult<br/>GetEntityTagsAction<br/>GetEntityTagsResult<br/>GetProjectTagsAction<br/>GetProjectTagsResult<br/>SetProjectTagsAction<br/>SetProjectTagsResult<br/>UpdateEntityTagsAction<br/>UpdateEntityTagsResult<br>GetEntityUsageAction<br/>GetEntityUsageResult<br>GetUserIdCompletionsAction<br/>GetUserIdCompletionsResult<br>GetProjectEntityGraphDefaultEdgeCriteriaAction<br/>GetProjectEntityGraphDefaultEdgeCriteriaResult<br/>GetUserProjectEntityGraphCriteriaAction<br/>GetUserProjectEntityGraphCriteriaResult<br/>SetEntityGraphActiveFiltersAction<br/>SetEntityGraphActiveFiltersResult<br/>SetUserProjectEntityGraphSettingsAction<br/>SetUserProjectEntityGraphSettingsResult<br>GetWatchesAction<br/>GetWatchesResult<br/>SetEntityWatchesAction<br/>SetEntityWatchesResult |
| webprotege-entity-frame-api             | Request/Response objects for getting and updating entity frames | GetAnnotationPropertyFrameAction<br/>GetAnnotationPropertyFrameResult<br/>GetClassFrameAction<br/>GetClassFrameResult<br/>GetDataPropertyFrameAction<br/>GetDataPropertyFrameResult<br/>GetNamedIndividualFrameAction<br/>GetNamedIndividualFrameResult<br/>GetObjectPropertyFrameAction<br/>GetObjectPropertyFrameResult<br/>GetOntologyFramesAction<br/>GetOntologyFramesResult<br/>UpdateAnnotationPropertyFrameAction<br/>UpdateAnnotationPropertyFrameResult<br/>UpdateClassFrameAction<br/>UpdateClassFrameResult<br/>UpdateDataPropertyFrameAction<br/>UpdateDataPropertyFrameResult<br/>UpdateNamedIndividualFrameAction<br/>UpdateNamedIndividualFrameResult<br/>UpdateObjectPropertyFrameAction<br/>UpdateObjectPropertyFrameResult |























