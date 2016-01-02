# Foreward

Polly was a Bitcoin hardware wallet project started in 2014 and terminated in late 2015. Difficulties with the physical hardware development contractor and pressures from my day job led me to abandon this project before launch. The source code for the firmware and test harness is now fully open source for anyone to use as they please. I am not planning to continue any development, but for those with questions about the firmware or hardware feel free to contact me.

# Overview

Polly is what some call a 'hardware wallet'. However, more accurately it is a key vault and signing device implemented in a small single-purpose hardware device running a lightweight firmware stack. Polly does not perform blockchain related communication and requires external software to track balances and send/receive transactions. Its purpose is to keep the most sensitive aspect of owning Bitcoins, the private keys, on a hardened and dedicated device not subject to vulnerabilities and malware that software running on a general purpose OS is exposed to.

Polly is fully deterministic and uses the [BIP32] key generation strategy. In short, this means that from a single seed an infinite chain of Bitcoin public and private keys can be deterministically generated. This has two implications: first if the device is lost all keys can be recovered from the initial seed, and second the deterministic algorithm allows the device to generate an infinite number of addresses without storing anything other than the seed. Of course, the seed is a critical thing to protect as a compromise would compromise the entire set of keys - more on the security model later.

Polly allows the untrusted Bitcoin wallet software to perform the following operations:

* Provide another source of entropy for generating the initial seed
* Get a new public Bitcoin address
* Request signing of a transaction

# Hardware

Polly firmware runs with the following hardware:

* TI CC2538 microcontroller with:
  * ARM Cortex M3 CPU
  * Accelerated ECC (elliptic curve cryptography) operations
  * USB2.0
* Sharp Memory LCD LS013B7DH03
* RN42 Bluetooth Module
* 4 push button or capacitive touch buttons

The CC2538 was chosen for its large flash capacity, very low power CPU operation (Cortex M3), native USB2.0 support, and the ability to offload the computationally demanding elliptic curve cryptography. The Sharp memory LCD allows for excellent contrast in both full sun and night operation (using a frontlight) with a very low power consumption. The RN42 bluetooth module allows for wireless communication with the Bitcoin wallet software running on a desktop, smartphone, laptop, etc. 

# Security Model

![](https://www.lucidchart.com/publicSegments/view/4eb3f5f8-5078-42ac-a2c5-0d288f9888b2/image.png)
![](https://www.lucidchart.com/publicSegments/view/c907dcc8-2d66-4a0a-bd28-2c2a60788c07/image.png)
![](https://www.lucidchart.com/publicSegments/view/1d907a43-8365-458e-935d-e4b7209db1e1/image.png)
![](https://www.lucidchart.com/publicSegments/view/8841ce0e-8a7f-444c-97d6-78e1f49de577/image.png)

# User Input

TODO

[BIP32]: https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki