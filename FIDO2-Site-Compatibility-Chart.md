## [](#header-2)FIDO2 Site Compatibility Chart

Site | FIDO2 supported | Compatible with MiniBLE FIDO2 | Comment
:------------ | :-------------| :-------------| :-------------
microsoft.com (personal account) | :heavy_check_mark: |  :heavy_check_mark: |
microsoft.com (work account) | :heavy_check_mark: |  :x: | MS requires the FIDO2 key to support optional features such as ClientPIN and hmac-secret which MiniBLE does not support. Please see [MS FIDO2 Requirements](https://docs.microsoft.com/en-us/azure/active-directory/authentication/concept-authentication-passwordless#fido2-security-keys) for full requirements
github.com | :heavy_check_mark: |  :heavy_check_mark: |
google.com | :heavy_check_mark: |  :heavy_check_mark: | Note that Google keeps "Passkeys" and "Security Keys for Two-Step Login" partially seperate
yahoo.com | :heavy_check_mark: |  :x: | Yahoo rejects self-signed certificates
cloudflare.com | :heavy_check_mark: |  :heavy_check_mark: |
twitter.com | :heavy_check_mark: |  :heavy_check_mark: |
Gate.io | :heavy_check_mark: |  :x: | Gate.io rejects self-signed certificates

## [](#header-2)FIDO2 Test Sites

Site | FIDO2 supported | Compatible with MiniBLE FIDO2 | Comment
:------------ | :-------------| :-------------| :-------------
webauthn.io | :heavy_check_mark: |  :heavy_check_mark: |
webauthn.me | :heavy_check_mark: |  :heavy_check_mark: |
webauthn.bin.coffee | :heavy_check_mark: |  :heavy_check_mark: |
demo.yubico.com/webauthn | :heavy_check_mark: |  :heavy_check_mark: |
demo.yubico.com/webauthn-technical | :heavy_check_mark: |  :heavy_check_mark: |
token2.com/tools/fido2-test | :heavy_check_mark: |  :heavy_check_mark: |




