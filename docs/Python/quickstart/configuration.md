---
title: Configuration [WIP - IY]
excerpt: Using a .properties configuration file
deprecated: false
hidden: false
metadata:
  robots: index
---
Export the configuration file `tiger_openapi_config.properties` from the developer website and place it in an appropriate system path, such as `/Users/demo/props/`. Then, specify this path in the `props_path` parameter of `TigerOpenClientConfig` (or place the configuration file in the current program directory; the SDK will default to the current path).

The content format of the `tiger_openapi_config.properties` file is as follows.
