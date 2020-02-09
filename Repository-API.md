![Logo](docs/images/CraterDogLogo.png)

### Document Repository Architecture
The following diagram shows the architecture for the document repository project.
![Architecture](docs/images/DocumentRepositoryArchitecture.png)

The _Repository API_ provides a unified interface for managing notarized documents and named
citations to notarized documents in the _Bali Document Repository™_. The types of notarized documents
that are supported include:
 * **Draft Documents**
 * **Committed Documents**
 * **Messages**

For detailed information about documents and document citations visit the
[Bali Digital Notary™](https://github.com/craterdog-bali/js-bali-digital-notary/wiki) project.

### Document Repository Interface
The following UML class diagram shows details of the functions defined by the repository API and the
key parameter types for each function.
![Interface](docs/images/DocumentRepositoryInterface.png)

Notice that the `DocumentRepository` class implements the API and uses a `StorageModule` that also
implements the API for the actual storage of the documents.

### Named Citations
The following provides a more detailed discussion of each function in the API.
 * **`nameExists`** - This function checks to see whether or not there is a citation associated
with the specified name in the repository.
 * **`readName`** - This function returns the citation associated with the specified name from
the repository. If no citation exists, an exception is thrown.
 * **`writeName`** - This function creates a new association between the specified name and the
specified citation in the repository. If an association between the two already exists, an
exception is thrown.

### Draft Documents
 * **`draftExists`** - This function checks to see whether or not the specified draft document
exists in the repository.
 * **`readDraft`** - This function retrieves a copy of the specified draft document from the
repository. If the draft document does not exist, an exception is thrown.
 * **`writeDraft`** - This function updates the specified draft document in the repository. If the
 draft document does not yet exist it is created.
 * **`deleteDraft`** - This function deletes the specified draft document from the repository. If
the draft document does not exist, the function does nothing.

### Committed Documents
 * **`documentExists`** - This function checks to see whether or not the specified document exists
in the repository.
 * **`readDocument`** - This function retrieves a copy of the specified document from the
repository. If the document does not exist, an exception is thrown.
 * **`writeDocument`** - This function creates the specified document in the repository. If the
 document already exists an exception is thrown.

### Bagged Messages
 * **`addMessage`** - This function adds the specified message to the specified bag in the
repository. If the bag does not exist it is created. If this function is called multiple times,
multiple copies of the message will be added to the bag.
 * **`borrowMessage`** - This function removes a random message from the specified bag in the
repository and returns it to the calling program. If the bag is empty or does not exist, then
nothing is returned.


