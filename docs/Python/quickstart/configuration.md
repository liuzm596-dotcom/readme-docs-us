---
title: Configuration [WIP - IY]
excerpt: Using a .properties configuration file
deprecated: false
hidden: false
metadata:
  robots: index
---
### For Individual Investors:

Export the configuration file `tiger_openapi_config.properties` from the Developer Platform (after registration, navigate to _Your RSA Key > Regenerate > Receive & Input SMS Verification Code > Download_), and place it in an appropriate system path, such as `/Users/demo/props/`. 

<Image align="center" border={false} width="400px" src="https://files.readme.io/1dd1cda74c6fa3317bf538e05b84776d1a9ed354a3a28f14a450adc9b61b93cf-image.png" />

Specify this path in the `props_path` parameter of `TigerOpenClientConfig`. Alternatively, you may place the configuration file in the current program directory; the SDK will default to the current path.

The content format of the `tiger_openapi_config.properties` file is as follows:

```cplusplus tiger_openapi_config.properties
private_key_pk1=MIICeAIBADANBgkqhkiG9w0BAQEFAASCAmIwggJeAgEAAoGBAKh0zh3342PxJS7HFJtIwXE0czbeF+2MC5ev14rf7IWssYD+bHCj0dgSFiPEKBgAm3vzFvPDtqIq733fjk7yKXyezpQveZPn1CUIq7T4VmYXaDni17KqiKiXvXFwzT3oPeyzSgnMoa35u2+UHN1ytczr6lmpsrXgBJYYTi4ffegMBAAECgYBfmIGMVVOeDOFsMhABnvcL2qPWotzfI+pn4rIluCyR4t4yUILwNY7CcxAyOrFe0Chdl7F9Up2JP+UgbcljebpRHN9jAm3lVQP0t4hzI/G6PsSDa/GVnAnqyVPsNDoskJtR7U9QOUopdh7/ARQ0nd0Qn94USFHy83IWVbwMmP5rPQJBAOFDBhRkhyr71YNxJ6flKbmhLvrlssss2SmiRq759n8f03BPRT6NoQfKzBkwkFMMnjaJLwdXQy4Z20snsnMcCQQC/cWrUAccnVPLG1/9VYcFF/HfTg0WUNfzsmLu7K/W37TllhVPRTxDkJQ90EDdB7EwEp3WLoFdQf/E5jlpf5StnAkEApHt6Pv3ArSRCHb5MRI5Sz1bgpRd01Kg7dhXt8zka/Pdh6nHjGR1nV1xTe1I5sPNPrch95RoIKYZSdpbhB8ycFQJBAIw6wrqatst7sP2wGArtuQnPveID5QKEbUjNM64NrEZWkNVpTRUjakcDUod8nU0/jgtWsoZdI7gGj6bOPCrEDf8CQQCkDyuhQpe0pOoLatvyGzkCxwykcVSXtltV4pfXiACD1A9bGSHwFwHV2WMCyunuKsS2rhV7MPYJ/jRvnYVwer3r
tiger_id=20550001
account=12345678
license=TBUS
env=PROD
secret_key=
#secret_key is required for institutional clients only
```

<br />
