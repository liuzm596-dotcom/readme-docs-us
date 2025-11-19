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

The content format of the `tiger_openapi_config.properties` file is as follows.

<br />
