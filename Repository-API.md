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
Any _committed_ document can be associated with a _named citation_ to that document. The name provides
context for the document and makes it easier to find. For example, the name `/bali/examples/profile/v1`
could be associated with the following document citation:
```
[
    $protocol: v2
    $tag: #62R984S73DX8CFS2HCM6VKD6T3MQZXH5
    $version: v1
    $digest: '
        8F9MKQ1K2CDG0RWWYZ7SQTR03457H7PLVMY8XXQJMZ55TGAHV49BF2G77GT4
        T92CA0GWHHB7QZZYZGVHTF5FWKQJV5QTYC95MAMJ88H
    '
]($type: /bali/notary/Citation/v1)
```

Nothing in the document citation provides any idea what type of document it actually is:
```
[
    $protocol: v2
    $timestamp: <2020-02-03T23:49:12.248>
    $account: #ASD8KRRJDXSA7K9LLCVNXLBHW7MMN94R
    $content: [
        $name: "Jane Doe"
        $age: 30
        $email: <mailto:jane.doe@gmail.com>
    ](
        $type: /bali/examples/Profile/v1
        $tag: #62R984S73DX8CFS2HCM6VKD6T3MQZXH5
        $version: v1
        $permissions: /bali/permissions/private/v1
        $previous: none
    )
    $certificate: [
        $protocol: v2
        $tag: #11G2L640N174R92V58SQF3JTRP77X5LD
        $version: v1
        $digest: '
            R6YBMTZDW7PJ94D930CPJH774SYJH0YXH7THF5DC963D3MBCAWT44KR9MKX4
            JB0HNW33NJL891KP2H5HCQH9ZWK1D1A5V2N6WLM6GVR
        '
    ]($type: /bali/notary/Citation/v1)
    $signature: '
        X687ZXK1568FQL9Z8SXGAKZVWB41Z3VKXCXNC49QJQ0ARXFVHP2FFP7QJZ58
        XMMNZJWHKWYAQ0SL7Z0Y4BY1JR1S66RX7MHCGLMGY2R
    '
]($type: /bali/notary/Document/v1)
```
But the name `/bali/examples/profile/v1` tells us that it probably contains a person's profile
information.

The API functions that deal with named citations and retrieving their cited documents are as follows:
 * **`nameExists(name)`** - This function determines whether or not there is a citation associated
with the specified name in the repository.
 * **`readName(name)`** - This function retrieves the committed document that is associated with the
specified named citation, or nothing if the named citation does not exist.
 * **`writeName(name, citation)`** - This function creates a new association between the specified name
and document citation in the repository. The cited document must exist and must be a committed document
(not a draft or message). If the named citation already exists in the document repository, an exception
is thrown.

### Draft Documents
Once a document has been _committed_ to the document repository, it cannot be changed or deleted (though
new versions of the document may be created). Therefore when creating a new document it is useful to
be able to save a draft of the document without having to permanently commit it to the document
repository while you are working on it.

The API functions that deal with draft documents are as follows:
 * **`draftExists(citation)`** - This function determines whether or not the specified draft document
exists in the repository.
 * **`readDraft(citation)`** - This function retrieves the cited draft document from the repository, or
nothing if the cited draft document does not exist.
 * **`writeDraft(citation, draft)`** - This function updates the cited draft document in the repository. If the
 draft document does not yet exist it is created. A citation to the updated draft is returned.
 * **`deleteDraft`** - This function attempts to delete the cited draft document from the repository. If
the draft document does not exist in the document repository, the function does nothing. If the draft did
exist it is returned.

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


