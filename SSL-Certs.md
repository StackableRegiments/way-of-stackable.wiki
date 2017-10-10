# Process

- Service (MeTL) provider (SVC): publishes a services at the domain, has public certificate (supported by intermediate certificate) and private key
- Certificate provider (CP): owns the intermediate certificate (public certificate for signer of other public certificates, signed by root authority), and generate cryptographically-related public certificates
- Domain Manager (DM): is able to add records to DNS for the domain

1. SVC generates private key
2. SVC creates CSR (certificate request) for a domain, that contains crypto from private key but not the key itself
3. SVC sends CSR to CP
4. CP provides an control verification record (CVR) to SVC, that it requires be added to DNS to prove that SVC is trusted (controls the domain that is requested)
5. SVC provides CVR to DM 
6. DM adds a TXT record to DNS containing the CVR
7. CP reads TXT record to verify that SVC is able to manage (via proxy) the domain
8. CP provides a bundle containing public certificate and intermediate to SVC
9. SVC installs the public certificate and private key to a keystore so that the webserver can refer to them (eg Jetty)

# Parties for SLU

- SVC is Stackable
- CP is Thawte (presumably)
- DNS manager is SLU