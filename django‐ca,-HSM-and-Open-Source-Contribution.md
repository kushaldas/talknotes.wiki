## CA

> In [cryptography](https://en.wikipedia.org/wiki/Cryptography), a certificate authority or certification authority (CA) is an entity that stores, signs, and issues [digital certificates](https://en.wikipedia.org/wiki/Public_key_certificate). A digital certificate certifies the ownership of a public key by the named subject of the certificate. This allows others (relying parties) to rely upon signatures or on assertions made about the private key that corresponds to the certified public key. A CA acts as a trusted third party—trusted both by the subject (owner) of the certificate and by the party relying upon the certificate.[[1]](https://en.wikipedia.org/wiki/Certificate_authority#cite_note-1) The format of these certificates is specified by the [X.509](https://en.wikipedia.org/wiki/X.509) or [EMV](https://en.wikipedia.org/wiki/EMV) standard.

-- [Wikipedia](https://en.wikipedia.org/wiki/Certificate_authority)


## django-ca

[django-ca introduction](https://django-ca.readthedocs.io/en/latest/cli/intro.html)

- Set up a secure local certificate authority in just a few minutes.
- Certificate revocation via CRLs and OCSP.
- Certificate issuance via ACMEv2, command line, web interface or REST API.
- Management via command line and/or via Django’s admin interface.
- Get email notifications about certificates about to expire.
- Written in Python 3.9+, Django 4.2+ and cryptography 42+.

[Open PR for HSM](https://github.com/mathiasertl/django-ca/pull/139)


## HSM

> A hardware security module (HSM) is a physical computing device that safeguards and manages secrets (most importantly [digital keys](https://en.wikipedia.org/wiki/Digital_keys)), performs [encryption](https://en.wikipedia.org/wiki/Encryption) and decryption functions for [digital signatures](https://en.wikipedia.org/wiki/Digital_signature), [strong authentication](https://en.wikipedia.org/wiki/Strong_authentication) and other cryptographic functions.[[1]](https://en.wikipedia.org/wiki/Hardware_security_module#cite_note-1) These modules traditionally come in the form of a plug-in card (so called internal HSM) or an external device that attaches directly to a [computer](https://en.wikipedia.org/wiki/Computer) or [network server](https://en.wikipedia.org/wiki/Server_(computing)) (so called network HSM).

-- [Wikipedia HSM page](https://en.wikipedia.org/wiki/Hardware_security_module)

- HSMs provide both logical and physical protection of secret materials, including cryptographic keys, from disclosure, non-authorized use, and potential adversaries

## Python cryptography module

- Start with [sign](https://github.com/pyca/cryptography/blob/d54d67353b5384bee303024cbc55b1392a87ee6d/src/cryptography/x509/base.py#L967) method.

- [create_x509_certificate](https://github.com/pyca/cryptography/blob/d54d67353b5384bee303024cbc55b1392a87ee6d/src/rust/src/x509/certificate.rs#L887)

- [sign_data](https://github.com/pyca/cryptography/blob/main/src/rust/src/x509/sign.rs#L283)
- PrivateKey implementations [RSAPrivateKey.sign](https://github.com/pyca/cryptography/blob/d54d67353b5384bee303024cbc55b1392a87ee6d/src/cryptography/hazmat/primitives/asymmetric/rsa.py#L38)