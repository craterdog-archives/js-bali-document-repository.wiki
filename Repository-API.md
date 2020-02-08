![Logo](docs/images/CraterDogLogo.png)

### Document Repository Architecture
The following diagram shows the architecture of the document repository project.
![Architecture](docs/images/DocumentRepositoryArchitecture.png)

The _Repository API_ provides a unified interface for managing notarized documents and citations to
documents in the _Bali Document Repository™_. The types of notarized documents that are supported
include:
 * **Document Citations**
 * **Draft Documents**
 * **Committed Documents**
 * **Compiled Types**
 * **Queued Messages**

### Document Repository Interface
The following UML class diagram shows the details of each function provided by the repository API.
![Interface](docs/images/DocumentRepositoryInterface.png)

The following provides a more detailed discussion of each function in the API.
 * **`citationExists`** - This function checks to see whether or not there is a citation associated
with the specified name in the repository.
 * **`fetchCitation`** - This function returns the citation associated with the specified name from
the repository. If no citation exists, an exception is thrown.
 * **`createCitation`** - This function creates a new association between the specified name and the
specified citation in the repository. If an association between the two already exists, an
exception is thrown.
 * **`draftExists`** - This function checks to see whether or not the specified draft document
exists in the repository.
 * **`fetchDraft`** - This function retrieves a copy of the specified draft document from the
repository. If the draft document does not exist, an exception is thrown.
 * **`saveDraft`** - This function updates the specified draft document in the repository. If the
 draft document does not yet exist it is created.
 * **`deleteDraft`** - This function deletes the specified draft document from the repository. If
the draft document does not exist, the function does nothing.
 * **`documentExists`** - This function checks to see whether or not the specified document exists
in the repository.
 * **`fetchDocument`** - This function retrieves a copy of the specified document from the
repository. If the document does not exist, an exception is thrown.
 * **`createDocument`** - This function creates the specified document in the repository. If the
 document already exists an exception is thrown.
 * **`typeExists`** - This function checks to see whether or not the specified compiled type exists
in the repository.
 * **`fetchType`** - This function retrieves a copy of the specified compiled type from the
repository. If the compiled type does not exist, an exception is thrown.
 * **`createType`** - This function creates the specified compiled type in the repository. If the
 compiled type already exists an exception is thrown.
 * **`queueMessage`** - This function adds the specified message to the specified queue in the
repository. If the queue does not exist it is created. If this function is called multiple times,
multiple copies of the message will be added to the queue.
 * **`dequeueMessage`** - This function removes a random message from the specified queue in the
repository and returns it to the calling program. If the queue is empty or does not exist, then
nothing is returned.


