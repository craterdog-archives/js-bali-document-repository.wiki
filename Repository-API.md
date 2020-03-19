<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Document Repository Architecture
The following diagram shows the architecture for the document repository project.
![Architecture](docs/images/DocumentRepositoryArchitecture.png)

The _Repository API_ provides a unified interface for managing notarized documents and named
citations to notarized documents in the _Bali Document Repository™_. The types of notarized documents
that are supported include:
 * **Draft Documents**
 * **Committed Documents**
 * **Shared Messages**

For detailed information about documents and document citations visit the
[Bali Digital Notary™](https://github.com/craterdog-bali/js-bali-digital-notary/wiki) project.

### Document Repository Interface
The following UML class diagram shows details of the functions defined by the document repository API
and the key parameter types for each function.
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

The API functions that deal with named citations and retrieving their cited documents include the following:
 * **`nameExists(name)`** - This function determines whether or not there is a citation associated
with the specified name in the document repository.
 * **`readName(name)`** - This function retrieves the committed document that is associated with the
specified named citation, or nothing if the named citation does not exist.
 * **`writeName(name, citation)`** - This function creates a new association between the specified name
and document citation in the document repository. The cited document must exist and must be a committed
document (not a draft or message). If the named citation already exists in the document repository, an
exception is thrown.

### Draft Documents
Once a document has been _committed_ to the document repository, it cannot be changed or deleted (though
new _versions_ of the document may be created). Therefore when creating a new document it is useful to
be able to save a _draft_ of the document to the document repository while you are working on it.

The API functions that deal with draft documents include the following:
 * **`draftExists(citation)`** - This function determines whether or not the cited draft document
exists in the document repository.
 * **`readDraft(citation)`** - This function retrieves the cited draft document from the document
repository, or nothing if the cited draft document does not exist.
 * **`writeDraft(draft)`** - This function updates the draft document in the document repository. If the
 draft document does not yet exist it is created. In either case, a citation to the updated draft is returned.
 * **`deleteDraft(citation)`** - This function attempts to delete the cited draft document from the
document repository. If the draft document does not exist in the document repository, the function does
nothing. If the draft document did exist it is returned.

### Committed Documents
Documents can be _committed_ to the document repository whether or not a draft of the document exists. Once
committed to the document repository that _version_ of the document cannot be changed or deleted. When a version
of a document is committed to the document repository any draft of the same version of that document is
**automatically** removed from the document repository.

The API functions that deal with committed documents include the following:
 * **`documentExists(citation)`** - This function determines whether or not the cited document exists
in the document repository.
 * **`readDocument(citation)`** - This function retrieves the cited document from the document repository,
or nothing if the cited committed document does not exist.
 * **`writeDocument(document)`** - This function commits the specified document to the document repository.
If the same committed version of the document already exists in the document repository an exception is thrown.

### Shared Messages
Traditionally, _messages_ are placed in queues by one set of processes and removed and operated on by another
set of processes.  The messages are retrieved in "first in, first out" (FIFO) order. But in a globally
distributed environment like the [_Bali Nebula™_](https://github.com/craterdog-bali/aws-bali-nebula), the order
in which messages are received is somewhat arbitrary as is the order in which they are retrieved. So the queue
model is not really appropriate for the document repository's handling of messages (which themselves are
notarized documents).

Instead, the document repository follows the [_Tuple Space_](https://en.wikipedia.org/wiki/Tuple_space) model
developed by [David Gelernter](https://en.wikipedia.org/wiki/David_Gelernter) in 1986 and extended later with a
leasing model within [JavaSpaces™](https://en.wikipedia.org/wiki/Tuple_space#JavaSpaces) by [Sun Microsystems™](https://en.wikipedia.org/wiki/Sun_Microsystems). What these models call a _space_, the document repository
simply calls a _bag_. Messages can be put into a bag, and then pulled out from the bag in no specific order.

The beauty of this model becomes apparent when we look at the leasing aspect. When one client _adds_ a message
to a bag, it becomes available to any other client with the proper permission to access the bag. A client
can then _borrow_ a message from the bag which makes that message no longer available to other clients for a
period of time defined as the _lease_. The client that borrowed the message can then process it.

If the processing of the message is successful, that client _deletes_ the message from the bag permanently. If the
processing fails or the client process terminates unexpectedly, the message is automatically placed back in the
bag once the lease time expires. If the client that borrowed the message decides not to process it, that client
may choose to _return_ the message to the bag (modified or otherwise) before the lease expires so that another
client has a chance to process it.

A bag itself is a committed document that defines the access permissions for that bag.

The API functions that deal with shared messages include the following:
 * **`messageAvailable(bag)`** - This function determines whether or not any messages are available in the
cited bag.
 * **`messageCount(bag)`** - This function returns the number of messages are currently available in the
cited bag.
 * **`addMessage(bag, message)`** - This function adds the specified message to the cited bag in the document
repository. A unique _tag_ identifying the new message is returned. If the message already exists in the cited
bag (as an available message or one that is currently being processed), an exception is thrown.
 * **`borrowMessage(bag)`** - This function removes a **randomly** selected message from the set of available
messages in the cited bag and returns it. If the cited bag is empty or does not exist, then nothing is returned.
 * **`returnMessage(bag, message)`** - This function returns the specified message to the cited bag in the
document repository to make it available again for processing by another client. The function returns whether
or not the original message was still being processed when the call was made.
 * **`deleteMessage(bag, tag)`** - This function deletes from the cited bag the message specified by the unique
tag. This cancels any outstanding lease on the message and permanently removes it from the document repository.
This function returns whether or not the deleted message still existed when the call was made.

