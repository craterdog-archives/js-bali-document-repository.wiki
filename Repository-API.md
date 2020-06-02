<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Document Repository Architecture
The following diagram shows the architecture for the document repository project.
![Architecture](docs/images/DocumentRepositoryArchitecture.png)

The _Repository API_ provides a unified interface for managing documents and named contracts
in the _Bali Document Repository™_. The types of documents that are supported include:
 * **Documents**
 * **Contracts**
 * **Messages**
 * **Events**

For detailed information about documents, document citations and notarized contracts visit the
[Bali Digital Notary™](https://github.com/craterdog-bali/js-bali-digital-notary/wiki) project.

### Document Repository Interface
The following UML class diagram shows details of the functions defined by the document repository API
and the key parameter types for each function.
![DocumentRepository](docs/images/DocumentRepository.jpg)

The `DocumentRepository` class uses a `StorageModule` that handles the actual storage of the documents.

### Document Citations
A document may be cited using a _document citation_ which references its unique tag and version number
along with a digest of the entire contents of the document:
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
The digest ensures that the document has not been modified since it was cited. Modifying even a single
character in the original document will result in a completely different digest.

### Documents
The above document citation could refer to a document that looks like this:
```
[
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
```
Each document is parameterized with information about its type, its unique tag and version string, the
permissions required to access it, and a document citation to a previous version if one exists.

### Notarized Contracts
Documents can be _committed_ to the document repository as _notarized contracts_. Once committed to the
document repository that _version_ of the contract cannot be changed or deleted.  The notarized contract
containing the previous document might look something like this:
```
[
    $protocol: v2
    $timestamp: <2020-02-03T23:49:12.248>
    $account: #ASD8KRRJDXSA7K9LLCVNXLBHW7MMN94R
    $document: [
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
The signature parameter is a digital signature of the entire contract that was created using the owner of
the contract's private notary key.  The certificate parameter is a document citation to the public notary
certificate that may be used to verify the authenticity of the digital signature.  These two parameters
ensure that once a contract has been notarized it cannot be modified later on, and the owner of the contract
cannot claim they did not notarize it.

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
