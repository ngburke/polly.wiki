# Foreward

Polly was a Bitcoin hardware wallet project started in 2014 and terminated in late 2015. Difficulties with the physical hardware development contractor and pressures from my day job led me to abandon this project before launch. The source code for the firmware and test harness is now fully open source for anyone to use as they please. I am not planning to continue any development, but for those with questions about the firmware or hardware feel free to contact me.

# Overview

Polly is what some call a 'hardware wallet'. However, more accurately it is a key vault and signing device implemented in a small single-purpose hardware device running a lightweight firmware stack. Polly does not perform blockchain related communication and requires external software to track balances and send/receive transactions. Its purpose is to keep the most sensitive aspect of owning Bitcoins, the private keys, on a hardened and dedicated device not subject to vulnerabilities and malware that software running on a general purpose OS is exposed to.

Polly firmware runs with the following hardware:

* CC2538 running an ARM Cortex M3 CPU
  * test

