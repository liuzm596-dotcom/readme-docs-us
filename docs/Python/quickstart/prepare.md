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

For detailed instructions, please refer to the Installing IDE section in the overview.

## Developer Registration Information

In order to access OpenAPI, you will need to open and fund your TradeUP account, and then [apply for OpenAPI]() permissions.

During the OpenAPI registration process, you will be asked to sign an API authorization agreement. You will then be prompted to fill in your preferred account configuration and click “update”:

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Name
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        RSA public key
      </td>

      <td>
        Auto-generated. The RSA public key ensures the security of your account.
      </td>
    </tr>

    <tr>
      <td>
        IP Whitelist
      </td>

      <td>
        Optional. If populated, only IP addresses in the whitelist will be able to access OpenAPI. Use  
        “;" to separate multiple IP addresses.
      </td>
    </tr>

    <tr>
      <td>
        Callback URL
      </td>

      <td>
        Optional. A customized callback URL for the user’s program, used to receive updates on order and account statuses. Users may also use the callback function provided in the SDK in order to receive callback messages.
      </td>
    </tr>
  </tbody>
</Table>

**Upon successful registration, you will obtain the following:**

**TigerID:** A unique Developer ID assigned by the OpenAPI platform. Used to identify each developer; you must input your TigerID when implementing OpenAPI in order to access OpenAPI services.

**Account:** Account number, you must pass in your account number when calling trade-related APIs. There are 2 types of accounts: Prime Account and Paper Account.

* **Prime Account:** 5 - 10 digit number (e.g. 51230321)
* **Paper Account:** 17 digit number (e.g. 20191106192858300)

Only active accounts with a balance will be displayed in your Developer Platform or Institutional Hub OpenAPI Authority. If a user has both an active Prime Account and a Paper Account, they will both be shown on the OpenAPI Dashboard.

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
