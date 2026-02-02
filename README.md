# SSL Info Endpoint Test

Test result for [PR #48967](https://github.com/spring-projects/spring-boot/pull/48967) - Show certificates from truststore in SSL info endpoint.

```bash
$ curl -u user:password http://localhost:8080/actuator/info | jq
{
  "ssl": {
    "bundles": [
      {
        "certificateChains": [
          {
            "alias": "localhost2",
            "certificates": [
              {
                "issuer": "CN=localhost2",
                "serialNumber": "7c0d2291bd0268b480da8cd8d3a8019c041829ed",
                "signatureAlgorithmName": "SHA256withRSA",
                "subject": "CN=localhost2",
                "validity": {
                  "status": "VALID"
                },
                "validityEnds": "2027-01-28T10:13:38Z",
                "validityStarts": "2026-01-28T10:13:38Z",
                "version": "V3"
              }
            ]
          },
          {
            "alias": "localhost",
            "certificates": [
              {
                "issuer": "CN=localhost",
                "serialNumber": "6e4f49403001e86b964c2c79d1dd019c041062ad",
                "signatureAlgorithmName": "SHA256withECDSA",
                "subject": "CN=localhost",
                "validity": {
                  "status": "VALID"
                },
                "validityEnds": "2027-01-28T10:05:08Z",
                "validityStarts": "2026-01-28T10:05:08Z",
                "version": "V3"
              }
            ]
          }
        ],
        "name": "mybundle",
        "trustStoreCertificates": [
          {
            "alias": "localhost-trust",
            "certificates": [
              {
                "issuer": "CN=localhost",
                "serialNumber": "6e4f49403001e86b964c2c79d1dd019c041062ad",
                "signatureAlgorithmName": "SHA256withECDSA",
                "subject": "CN=localhost",
                "validity": {
                  "status": "VALID"
                },
                "validityEnds": "2027-01-28T10:05:08Z",
                "validityStarts": "2026-01-28T10:05:08Z",
                "version": "V3"
              }
            ]
          },
          {
            "alias": "localhost3",
            "certificates": [
              {
                "issuer": "CN=localhost2",
                "serialNumber": "7c0d2291bd0268b480da8cd8d3a8019c041829ed",
                "signatureAlgorithmName": "SHA256withRSA",
                "subject": "CN=localhost2",
                "validity": {
                  "status": "VALID"
                },
                "validityEnds": "2027-01-28T10:13:38Z",
                "validityStarts": "2026-01-28T10:13:38Z",
                "version": "V3"
              }
            ]
          },
          {
            "alias": "localhost2",
            "certificates": [
              {
                "issuer": "CN=localhost2",
                "serialNumber": "7c0d2291bd0268b480da8cd8d3a8019c041829ed",
                "signatureAlgorithmName": "SHA256withRSA",
                "subject": "CN=localhost2",
                "validity": {
                  "status": "VALID"
                },
                "validityEnds": "2027-01-28T10:13:38Z",
                "validityStarts": "2026-01-28T10:13:38Z",
                "version": "V3"
              }
            ]
          }
        ]
      }
    ]
  }
}
```
