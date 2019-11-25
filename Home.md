### Bali Nebula™ Document Repository
This project provides a JavaScript version of the document repository classes for the _Bali Nebula™_. It defines the interface to the document repository and the following implementations of that interface:
 * **LocalRepository** - This implementation uses the local filesystem as the repository and is only for testing.
 * **RemoteRepository** - This implementation uses a remote repository service and accesses it via HTTPS.
 * **S3Repository** - This implementation uses the AWS S3 filesystem as the repository and is only accessible with the proper AWS credentials.

![Pyramid](docs/images/BaliPyramid.png)

![Logo](docs/images/CraterDogLogo.png)

### Welcome
You have arrived at version 2 of the _Bali Document Repository™_ project.  The _Bali Document
Repository™_ project defines an API that can be used to store documents that were notarized using
the [_Bali Digital Notary™_](https://github.com/craterdog-bali/js-bali-digital-notary/wiki).

![Pyramid](docs/images/BaliPyramid.png)

This project also provides the following classes that implement the API:
 * _CachedRepository_ - A memory based version of the repository that can be placed in front of any
 of the other repositories to speed them up.
 * _LocalRepository_ - A local filesystem based repository that can be used for local testing.
 * _RemoteRepository_ - A proxy to a remote repository that is accessed as a web service.
 * _S3Repository_ - An AWS S3 bucket based repository located in the Amazon cloud.
 * _ValidatedRepository_ - A memory based version of the repository that validates the notary seals
 on the documents prior to storing them in one of the other repositories.

Version 2 is the first stable version of the document repository and is ready for general use.
There are likely some bugs remaining in the code so watch for _minor releases_ which fix bugs and
add functionality, and for _emergency bug patches_. Minor releases (e.g. `v2.x`) and emergency bug
patches (e.g. `v2.x.y`) should **never break** the public interface for the digital notary library.

### An Example Notarized Document
To whet your appetite, here is a short example of a notarized document that could be stored in the
Bali Document Repository™.
```
[
    $transactionId: #LYZ6PJ9GBABSF18MQMBSJDV7KAPV4MS7
    $timestamp: <2017-12-30T17:38:35.726>(
        $city: "Madrid"
        $country: "Spain"
    )
    $consumer: [
        $accountId: #SFNYCS6WTNCAVQ43DDS9HQJQX2A1XAPZ
        $email: <mailto:jane.smith@gmail.com>
    ]
    $merchant: [
        $accountId: #GYR0D0N7D7RGLAMM50TA7YYP9TRCYFF0
        $name: "Cool Deals R Us"
    ]
    $items: [
        [
            $name: "Hover Board"
            $version: v2.65
            $quantity: 1
            $price: 142($currency: $USD)
        ]
        [
            $name: "Hover Battery Packs"
            $version: v15.3.7
            $quantity: 2
            $price: 16($currency: $USD)
        ]
    ]
    $tax: 10.77($currency: $EUR)
    $total: 184.77($currency: $EUR)
]($type: /acme/accounting/Transaction/v3.4)
```

The document itself is fairly straight forward. It captures the transaction information associated
with a payment from a consumer to a merchant. The example has been overly simplified but it gives
you the types of documents that can be stored in the Bali Document Repository™.


### In Summary
The Bali Document Repository™ library allows a developer to assemble both client-side and
server-side document repositories that work together for optimum performance and security.

To dive in deeper on the parts of the library that interest you most, click on links listed in
the side bar in the upper right corner [↗️](Home) of this page.
