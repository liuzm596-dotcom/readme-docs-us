---
title: Preparation ✓
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
## Environment Requirements

* Supported OS: Windows / macOS / Linux
* Programming Language: Python 3.4 or later

## Install Python

For the best support and to reduce compatibility issues, we recommend installing the latest version of Python. Versions earlier than Python 3.4 may not run properly. You may check your Python version or verify your installation by typing `python3 -V` in your terminal or command prompt.

**Installing the Latest Version of Python**

1. Visit the official Download page on the <Anchor label="Python" target="_blank" href="https://www.python.org/downloads/">Python</Anchor> website

2. Select your operating system, download the installation package, and install as prompted

## Install TradeUP OpenAPI Python SDK

**Method 1: Using pip (Recommended)**

In Terminal or cmd, enter the following command to install the OpenAPI Python SDK:

<Columns layout="auto">
  <Column />

  <Column>
    `pip3 install tigeropen`
  </Column>

  <Column />
</Columns>

For subsequent version upgrades, you can use:

<Columns layout="auto">
  <Column />

  <Column>
    `pip3 install tigeropen --upgrade`
  </Column>

  <Column />
</Columns>

**Method 2: Github**

The source code of the OpenAPI SDK project is also available on <Anchor label="Github" target="_blank" href="https://github.com/tigerfintech/openapi-python-sdk">Github</Anchor>.

To install:

1. Clone the project into your local directory

2. Run setup.py in your directory directory using the following command:

<Columns layout="auto">
  <Column />

  <Column>
    `python3 setup.py install`
  </Column>

  <Column />
</Columns>

## Install IDE

We recommend using <Anchor label="PyCharm" target="_blank" href="https://www.jetbrains.com/pycharm/download/">PyCharm</Anchor> as your integrated development environment (IDE).

For detailed instructions, see the [Authentication section](doc:api-setup#authentication) for more details.

## Developer Registration Information

In order to access OpenAPI, you will need to open and fund your TradeUP account, and then [apply for OpenAPI]() permissions.

For detailed instructions for individual investors, please refer to [Developer Registration Information](https://tradeupopenapi.readme.io/docs/account-type#for-retail-users-register-through-personal-center)

For detailed instructions for institutional investors, please refer to [Developer Registration Information](https://tradeupopenapi.readme.io/docs/account-type#-for-institutional-user-register-through-institution-center)

## RSA Keys

OpenAPI uses RSA encryption for authentication. The RSA bidirectional signature authentication mechanism is used to prevent interface requests from being maliciously tampered with. _Users must save their private keys locally._

<Callout icon="❗️" theme="error">
  **Please​ store your private key in a local and secure place to prevent unauthorized exposure or loss of personal information.**

  Your private key will not be stored on TradeUP’s server and will disappear automatically when the page is refreshed. If you fail to save your private key, it may be replaced by clicking the ​​re-generate​ button.​
</Callout>

<Callout icon="⚠️" theme="warn">
  **Attention:**

  The Python SDK private key format is different from that used by the Java SDK. The Python private key uses PKCS#1. Please ensure your private key is in the correct format.
</Callout>
