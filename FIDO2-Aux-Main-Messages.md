## [](#header-1) Communications Between Aux and Main MCU
This describes the FIDO2 messages sent between Aux MCU and Main MCU.

## [](#header-2) Message Structure and Serial Link Specs 
Each FIDO2 message is wrapped in the header defined as follows:

| byte 4 - 5         | byte 6 - 7        | byte 8 - 555  |
|:-------------------|:------------------|:--------------|
| FIDO2 Message Type | Reserved          | Payload       |

**FIDO2 Message Type:**
- 0x0001: [Authenticate Credential Request](https://github.com/mooltipass/minible/wiki/FIDO2-Message-Details#fido2-authenticate-credential-request)
- 0x0002: [Authenticate Credential Response](https://github.com/mooltipass/minible/wiki/FIDO2-Message-Details#fido2-authenticate-credential-response)
- 0x0003: [Make Credential Request](https://github.com/mooltipass/minible/wiki/FIDO2-Message-Details#fido2-make-credential-request)
- 0x0004: [Make Credential Response](https://github.com/mooltipass/minible/wiki/FIDO2-Message-Details#fido2-make-credential-response)
- 0x0005: [Get Assertion Request](https://github.com/mooltipass/minible/wiki/FIDO2-Message-Details#fido2-get-assertion-request)
- 0x0006: [Get Assertion Response](https://github.com/mooltipass/minible/wiki/FIDO2-Message-Details#fido2-get-assertion-response)

**Payload**
Payload is described by the individual messages linked above.

