<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Importing the Modules
The following code shows a typical set of imports for using the _Bali Digital Notary™_ and how to initialize the notary and repository APIs.
```
const debug = 1;  // debug level: [0..3]
const bali = require('bali-component-framework').api(debug);
const account = bali.tag();  // new account
const directory = 'config/';  // for testing purposes only
const notary = require('bali-digital-notary').test(account, directory, debug);
const repository = require('bali-document-repository').test(notary, directory, debug);
```
The `debug` level can be set to one of the following values:
 * 0 - no logging to `console.log` or `console.error` will occur
 * 1 - exceptions will be logged to `console.error`
 * 2 - additional validation of arguments passed into the API will occur
 * 3 - detailed information will be logged to `console.log`

Note that the above example uses a **test** version of the digital notary and document repository. The actual
statements required depends on whether the code resides in a client application or if it is part of a service
that implements the document repository.

#### Client Application
When implementing a client application that uses the remote document repository service use the
following declarations:
```
const uri = 'https://bali-nebula.net/repository';  // the URI for the remote document repository
const hsm = require('bali-hsm-proxy').proxy(directory, debug);  // hardware security module proxy
const notary = require('bali-digital-notary').notary(hsm, account, directory, debug);
const repository = require('bali-document-repository').client(notary, uri, debug);
```

#### Service Implementation
When implementing a remote document repository service use something like the following declarations:
```
const configuration = {
    names: 'bali-nebula-names-us-east-1',
    drafts: 'bali-nebula-drafts-us-east-1',
    documents: 'bali-nebula-documents-us-east-1',
    messages: 'bali-nebula-messages-us-east-1'
};
const notary = require('bali-digital-notary').service(debug);
const repository = require('bali-document-repository').service(notary, configuration, debug);
```

Note, the AWS buckets listed in this configuration are private. Anyone implementing their own document
repository service must setup their own AWS environment.

### Initializing the Digital Notary and Publishing the Public Certificate
Once the proper imports are done, the _digital notary_ needs to be initialized with a new _private notary key_ and
its associated _public certificate_ published to the _Bali Nebula™_. The private notary key will be used to _notarize_
documents. The public certificate is published so that it may be made available to anyone who wants to use it
to verify the validity of any document notarized using the private notary key.
```
const publicKey = await notary.generateKey();
const certificate = await notary.notarizeDocument(publicKey);
await notary.activateKey(certificate);
console.log('certificate: ' + certificate);
```

For more details on how the digital notary works and how to use it, see the
[bali-digital-notary](https://github.com/craterdog-bali/js-bali-digital-notary/wiki) project.

The resulting notarized public certificate is shown below.
```
certificate: [
    $protocol: v2
    $timestamp: <2020-02-03T23:49:12.102>
    $account: #ASD8KRRJDXSA7K9LLCVNXLBHW7MMN94R
    $content: [
        $publicKey: '9NK64016Y4FFBCSRL3DH466GFKVVFLLS29QTHBJ39Y8KH7NGNJD0'
        $algorithms: [
            $digest: "SHA512"
            $signature: "ED25519"
        ]
    ](
        $type: /bali/notary/Certificate/v1
        $tag: #11G2L640N174R92V58SQF3JTRP77X5LD
        $version: v1
        $permissions: /bali/permissions/public/v1
        $previous: none
    )
    $certificate: none
    $signature: '
        QKQ4J0JZL8JBKNQB3MRQ3YL1PJ9H6VFTXYNZLTP3DFPK2SDKB00BRJNTXT19
        PZV6WBM02LG26V0BZJ4GF2QMZ4K88G7FCAX591VHF10
    '
]($type: /bali/notary/Document/v1)
```

We now commit the public certificate to the document repository in the _Bali Nebula™_.
```
await repository.writeDocument(certificate);
```
Once committed, the document cannot be changed in the repository. New versions of the document, however, may be created
and committed.

### Creating a Draft Document
Now we are ready to create and publish our own documents to the document repository. We start by creating a _draft_
document which can modified at any time.

First, we create a new _catalog_ component using a JavaScript object containing the attributes that define the profile. In this case the content will contain
profile information about someone famous.
```
var profile = bali.catalog({
    $name: 'Jane Doe',
    $age: 30,
    $email: bali.reference('mailto:jane.doe@gmail.com')
}, {
    $type: '/bali/examples/Profile/v1',
    $tag: bali.tag(),  // new random document tag
    $version: bali.version(),  // initial version of the document (v1)
    $permissions: '/bali/permissions/private/v1',
    $previous: bali.pattern.NONE  // no previous version of the document
});
```
The catalog is also _parameterized_ using a second JavaScript object containing standard attributes that are required by all documents that are to be notarized. These include the _type_ of document, the _unique tag_ and _version string_ that identify the document, a named reference to the _permissions_ that define who is allowed to access the document (in this case only the owner), and finally, a citation to the _previous version_ of the document if one exists (in this case it doesn't).

Next, we must notarize the profile information which wraps it in a document containing a _notary seal_ that can be used
later on to verify the authenticity of the document.
```
var draft = await notary.notarizeDocument(profile);
console.log('draft: ' + draft);
```

The resulting notarized draft document containing the profile information and the notary seal looks something like this:
```
draft: [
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
Notice the `$certificate` and `$signature` attributes at the end of the document. They make up the
notary seal. The `$certificate` attribute is a document citation to the public certificate that we
published to the document repository earlier. It can be used to retrieve the public certificate
from the repository. The `$publicKey` attribute in the certificate can then be used to validate
the `$signature` attribute which was created using the corresponding private notary key based on
the bytes that make up the entire document minus the `$signature` attribute. If even a single byte
gets changed after the document was notarized, the signature will no be valid.

### Saving the Draft Document to the Repository

Once the draft document has been notarized we can save it to the document repository.
```
var citation = await repository.writeDraft(draft);
console.log('citation: ' + citation);
```
What gets returned is a _document citation_ to the new draft document that can be used later on to retrieve the draft
from the document repository.
```
citation: [
    $protocol: v2
    $tag: #62R984S73DX8CFS2HCM6VKD6T3MQZXH5
    $version: v1
    $digest: '
        8F9MKQ1K2CDG0RWWYZ7SQTR03457H7PLVMY8XXQJMZ55TGAHV49BF2G77GT4
        T92CA0GWHHB7QZZYZGVHTF5FWKQJV5QTYC95MAMJ88H
    '
]($type: /bali/notary/Citation/v1)
```
Each document citation contains a `$tag` attribute that uniquely identifies the document, a `$version`
attribute that defines the version number of the document, and a `$digest` attribute that acts as a digital "fingerprint"
for the contents of the document. The digest is similar to the digital signature except that it does not
require a private notary key to generate one. This means anyone can generate it and use it to determine if the
document has been tampered with since it was created.

### Updating the Draft Document in the Repository
Once a draft document has been saved to the repository it is simple to retrieve it again using the document
citation that references it.
```
draft = await repository.readDraft(citation);
```

We can then update the value of the `$age` attribute and re-notarize the draft document as follows.
```
profile = draft.getValue('$content');
profile.setValue('$age', 29);
draft = await notary.notarizeDocument(profile);
console.log('draft: ' + draft);
```

The resulting draft document now looks like this.
```
draft: [
    $protocol: v2
    $timestamp: <2020-02-03T23:49:12.359>
    $account: #ASD8KRRJDXSA7K9LLCVNXLBHW7MMN94R
    $content: [
        $name: "Jane Doe"
        $age: 29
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
        HJH0PAJ85N243QH0MG2CWPW5J5T32NYR9NG9GGBD86D03VKN0XMLDT27B2AC
        KCK1S11RA3375MNP2V1491WAFVQYV4MQNJC63ZZMY3R
    '
]($type: /bali/notary/Document/v1)
```
Notice that in addition to the `$age` attribute, the `$timestamp` and `$signature` attributes have changed
as well.

We now save the updated document to the document repository. This **overwrites** the existing copy of the draft document.
```
await repository.writeDraft(draft);
```

### Committing the Document Permanently
Once we have the draft document the way we want it, we can _commit_ it as a permanent document in the document repository.
```
citation = await repository.writeDocument(draft);
console.log('citation: ' + citation);
```
Notice the `$signature` attribute for the document citation has changed from its previous value since the content of
the document changed.

We can show that a draft of the document no longer exists in the repository as follows.
```
const draftExists = await repository.draftExists(citation)
console.log('draft exists: ' + draftExists);
```
And it does not exist.

### Naming a Committed Document
A document that has been committed to the repository can be given a name that makes it easier to find and retrieve.
```
const name = bali.component('/acme/profiles/JaneDoe/v1');
await repository.writeName(name, citation);
```
The name is actually associated with the document citation, but the cited document is what is retrieved.
```
document = await repository.readName(name);
console.log('document: ' + document);
```
The named document is shown below.
```
document: [
    $protocol: v2
    $timestamp: <2020-02-03T23:49:12.359>
    $account: #ASD8KRRJDXSA7K9LLCVNXLBHW7MMN94R
    $content: [
        $name: "Jane Doe"
        $age: 29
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
        HJH0PAJ85N243QH0MG2CWPW5J5T32NYR9NG9GGBD86D03VKN0XMLDT27B2AC
        KCK1S11RA3375MNP2V1491WAFVQYV4MQNJC63ZZMY3R
    '
]($type: /bali/notary/Document/v1)
```
