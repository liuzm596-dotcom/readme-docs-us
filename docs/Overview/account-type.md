---
title: Applying for API Service ✓
excerpt: >-
  To use OpenAPI, you must first open a TradeUP account and complete a deposit.
  Users can use OpenAPI for free as long as they have an active and funded
  TradeUP account. OpenAPI is a free service—there are no additional fees for
  orders placed via OpenAPI.
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
OpenAPI is suitable for quantitative investors with a basic understanding in quantitative trading strategies and a working knowledge of software development.

## For Individual Investors:

Simply open and fund your TradeUP account in order to apply for OpenAPI access. Login to your TradeUP account on the <Anchor label="Developer Platform" target="_blank" href="https://www.tradeup.com/login?next=https%3A%2F%2Fdeveloper.tradeup.com%2Fprofile&lang=en_US">Developer Platform</Anchor> to complete the onboarding process. Please note your OpenAPI Account ID circled below, which differs from your TradeUP Account ID.

<Image align="center" border={false} width="700px" src="https://files.readme.io/8c831ae69660843b2b556b1a30297b44eb36d4dacf9de1cb7bbfea5b5542c54a-image.png" />

<Image border={false} src="https://files.readme.io/df72b246187c879a9e422a602c2b1a10aa441e5db25316c7f10d0495854b5895-image.png" />

<br />

## For Institutional Investors:

Once your account has been opened and funded, you can log in to your TradeUP account on the <Anchor label="Institutional Hub" target="_blank" href="https://www.tradeup.com/acct/auth/login?next=%2F">Institutional Hub</Anchor>. Head to Trade Setting > OpenAPI Authority to complete the onboarding process.

<Image align="center" border={false} width="400px" src="https://files.readme.io/29dd470ad238d5897dd6568d78f573071a798cf328041736522482eb5ce4f98e-image.png" />

<Image border={false} src="https://files.readme.io/6d0a8197a12a67a78caafc556de0b3d67cb2a204c5310951b21bbcb445f71728-image.png" />

<br />

Please find your OpenAPI Account ID on the User Data tab by clicking the edit button. Note that this is different from       your TradeUP Account ID.

<Image align="center" border={false} src="https://files.readme.io/20fcaa70af13df6e2d53ec3fe815c6839e108301d55fce1f7745217f628762af-image.png" />

<Image border={false} src="https://files.readme.io/7547b08e4a36004b6659b904c6c2d1807b72968431f9e95f4acdfe73f69a4db8-image.png" />

<br />

Institutional users will be required to enter a `secret_key` in the properties configuration file, which you can find circled below.

<Image border={false} src="https://files.readme.io/d4c01bc13397d08cd0188ba0a81a027d94ac849b6787d389457746da063f8aaf-image.png" />

<Image border={false} src="https://files.readme.io/c5c7960487bb0f987712844cc444c7907d0e08341acc319efcd05fa0a3c9fbab-image.png" />

<br />

Once approved, you can refer to the quick start documentation for integration. If you encounter any issues during the setup process, please contact us at **[service@tradeup.com](mailto:service@tradeup.com)**.

<br />

## Installing IDE

## For Retail users, Register through Personal Center

Before using the API, please first open permissions. Individual users should visit the API official website to [register developer identity](https://developer.itigerup.com/profile).
**We recommend using Chrome browser to open.**

**Note: Opening Open API requires opening an account with Tiger and making a deposit, and the developer and user will be required to sign an API authorization agreement.**

You will then need to complete the registration of developer information on this page. Please fill in and submit your information.

**After successful registration, you can obtain the following information on this page:**

* **tigerId:** A unique ID assigned by the open platform to each developer, used to identify a developer. All API interface calls will use tigerId.
* **account:** The user's fund account, which needs to be used when requesting trading-related interfaces. Specifically divided into Global Account, Prime Account, and Paper Account:
  * **Global Account**: Starts with uppercase letter U, such as: U12300123,
  * **Prime Account**: A shorter string of numbers (5 to 10 digits), such as: 51230321,
  * **Paper Trading Account**: 17 digits, such as: 20191106192858300,

After successfully registering developer information, only fund accounts and paper accounts that have been successfully deposited will be returned. If both the user's Global Account and Prime Account have been successfully deposited, both will be returned.

**Developer Registration Page:** You can register with your mobile phone number and verification code.

<Image border={false} src="https://files.readme.io/0ef9972508e88942399dd46b82a3dfb5bcec04f1e394664b0b09f5f899d3a742-image.png" />

<Image border={false} src="https://files.readme.io/cab92e8cb72cae990a66b7875d50181a32fbe6b7d396d8aeea1029b0d0a31a5f-image.png" />

<br />

**Developer Information Page:** Tiger ID, live account, paper account, license and other information need to be used in OpenAPI.

<Image border={false} src="https://files.readme.io/8166a8bad849e2f00579a5dd4760ad9b693118038af2a8d61182e439783cdeff-image.png" />

<Image border={false} src="https://files.readme.io/98d5cd2011319aef316b4e71b24a75fd64d7d437993fa4306c73e39162f510ae-image.png" />

<br />

**Note: You need to save the private key part shown in the image below locally and keep it safe to prevent leakage. If leakage is discovered, please update it in time. The private key will not be saved on the Tiger server, and users need to save it properly before refreshing the page. After the page is refreshed, the private key will automatically disappear. If the private key is not saved properly, you can use the `Regenerate` button to replace it.**

**After regenerating, download the tiger_openapi_config.properties file locally. Copy the tiger_openapi_config.properties file to the directory configured by ClientConfig.DEFAULT_CONFIG.configFilePath.**

<Image border={false} src="https://files.readme.io/e7dd7cf983d22ece535f5141025c3dbc8b820c96da3492b389fd20914bb30eeb-image.png" />

The content format of the tiger_openapi_config.properties file is as follows. The account is the default account, which can be switched between live fund account and paper account.

```text
private_key_pk1=MIICXgIBAAKBgQCodM4fM5cz+tj8SUuxxSbSMFxNHM23hftjAuXr9THweyFtTmA/mxwo9HYEhYjxCgYAJt78xbzw7aiKu+pI45O8il8ns6UL3mT59QlCKu0+FZmF2g54teyqoiol71xcM096D3ss0oJzKGt+btvlBzdcrXM6+pZqbK14ASWGE4uBEQIDAQABAoGAX5iBjFVTngzhbDIQAZ73C9qj1qLc3yPqZ+KyJbgskeLeMlCC8DWOwnMQMjqxXtAoXZexfVKdiT/lIG3JY3m6URzfYwJt5VUD9LeIcyPxuj7Eg2vxlZwJ6slT7DQ6LJCbUe1PUDlKKXYe/wEUNJ3dEJ/eFEhR8vNyFlW8DJj+az0CQQDhQwYUZIcq+9WDcSen5Sm5oS765aMAyWcOdkpokau+fZ/H9NwT0U+jaEHyswZMJBTDJ42iS8HV0MuGdtLJ7JzHAkEAv3Fq1AHHJ1Tyxtf/VWHBRfx304NFlDX87Ji7uyv1t+05ZYVT0U8Q5CUPdBA3QexMBKd1i6BXUH/xOY5aX+UrZwJBAKR7ej79wK0kQh2+TESOUs9W4KUXdNSoO3YV7fM5Gvz3Yepx4xkdZ1dcU3tSObDzT63IfeUaCCmGUnaW4QfMnBUCQQCMOsK6mrbLe7D9sBgK7bkJz73iA+UChG1IzTOuDaxGVpDVaU0VI2pHA1KHfJ1NP44LVrKGXSO4Bo+mzjwqxA3/AkEApA8roUKXtKTqC2rb8hs5AscMpHFUl7ZbVeKX14gAg9QPWxkh8BcB1dljAsrp7irEtq4VezD2Cf40b52Fcx+pvA==
private_key_pk8=MIICeAIBADANBgkqhkiG9w0BAQEFAASCAmIwggJeAgEAAoGBAKh0zh8zlzP62PxJS7HFJtIwXE0czbeF+2MC5ev1MfB7IW1OYD+bHCj0dgSFiPEKBgAm3vzFvPDtqIq76kjjk7yKXyezpQveZPn1CUIq7T4VmYXaDni17KqiKiXvXFwzT3oPeyzSgnMoa35u2+UHN1ytczr6lmpsrXgBJYYTi4ERAgMBAAECgYBfmIGMVVOeDOFsMhABnvcL2qPWotzfI+pn4rIluCyR4t4yUILwNY7CcxAyOrFe0Chdl7F9Up2JP+UgbcljebpRHN9jAm3lVQP0t4hzI/G6PsSDa/GVnAnqyVPsNDoskJtR7U9QOUopdh7/ARQ0nd0Qn94USFHy83IWVbwMmP5rPQJBAOFDBhRkhyr71YNxJ6flKbmhLvrlowDJZw52SmiRq759n8f03BPRT6NoQfKzBkwkFMMnjaJLwdXQy4Z20snsnMcCQQC/cWrUAccnVPLG1/9VYcFF/HfTg0WUNfzsmLu7K/W37TllhVPRTxDkJQ90EDdB7EwEp3WLoFdQf/E5jlpf5StnAkEApHt6Pv3ArSRCHb5MRI5Sz1bgpRd01Kg7dhXt8zka/Pdh6nHjGR1nV1xTe1I5sPNPrch95RoIKYZSdpbhB8ycFQJBAIw6wrqatst7sP2wGArtuQnPveID5QKEbUjNM64NrEZWkNVpTRUjakcDUod8nU0/jgtWsoZdI7gGj6bOPCrEDf8CQQCkDyuhQpe0pOoLatvyGzkCxwykcVSXtltV4pfXiACD1A9bGSHwFwHV2WMCyunuKsS2rhV7MPYJ/jRvnYVzH6m8
tiger_id=20150001
account=12345678
license=TBHK
env=PROD
```

### Token (Optional)

**TBHK License (users with other licenses can ignore this), you need to generate a token. After the token expires, you need to regenerate it and download the tiger_openapi_token.properties file locally. Copy the tiger_openapi_token.properties file to the directory configured by ClientConfig.DEFAULT_CONFIG.configFilePath.**

<Image border={false} src="https://files.readme.io/b6367adc6a363ca3a9689f6312119a9a81bf8a354590f7646fba5c08c8c6914e-image.png" />

The token is valid for 30 days. If it expires, you need to go to the developer information page to regenerate and export a new token file. Before expiration, you can renew it through the token refresh API interface. The SDK does not automatically refresh by default. If you configure `clientConfig.isAutoRefreshToken = true`, the default mechanism is: refresh the token every 5 days. After successful refresh, the local `tiger_openapi_token.properties` file will be updated simultaneously. You can configure the automatic refresh cycle days (refreshTokenIntervalDays) and specific time (refreshTokenTime). If you need to refresh the token yourself, please configure `clientConfig.isAutoRefreshToken = false`.

**Additional Configuration (Optional):**

| Information  | Required | Description                                                                                                                                                                                                                               |
| ------------ | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IP Whitelist | No       | Only IPs in the whitelist can access API interfaces. Multiple IPs are separated by ";". Optional                                                                                                                                          |
| Callback URL | No       | The callback address of the user application, which can be used to receive order, position, and asset change messages. Optional, users can also directly receive callback messages through the subscription interface provided by the SDK |

## For Institutional user, Register through Institution Center

Institutional users please visit [Institution Account Center](/docs/contact#institution_link)

After the account is opened and funds are injected, you can log in to the Tiger account in the institution account center and go to "Trade Setting > OpenAPI Authority" to complete the opening process.

<Image border={false} src="https://files.readme.io/379dc193f321a071fc0b47b3a66d6df0ae4d2e762a71cae4e77194578934c666-image.png" />

<Image border={false} src="https://files.readme.io/4f79eaf77c3e4f94b6e6b31c2dbf175a9261c115d2a383f9f5cf89a4dcda6095-image.png" />

<br />

**You can obtain public and private keys on the basic configuration page**

* When enabling or regenerating public and private keys, you only need to click "Get Public and Private Keys" to automatically generate the key information.
* If you don't need the keys we generate, you can choose custom, copy and paste your public key into the form to complete saving and confirmation.

**Note**: You need to save the private key part locally and keep it properly to prevent leakage. If leakage is discovered, please update it promptly. The private key will not be saved on Tiger's servers, and clients need to save or download it themselves. If clients accidentally lose or forget the private key, they can regenerate it.

<Image border={false} src="https://files.readme.io/2f3f43c83695379d41b9b3259138a713ffbd8a56ab9095020aacd8b5233abf1e-image.png" />

<Image border={false} src="https://files.readme.io/4904b113d93aeb3cc70fa623550e40c9bd8a4a272708c164804678973cbcc69a-image.png" />

<br />

**Private Key Format Instructions:**

* Java SDK: Requires PKCS#8 format private key
* Python SDK: Requires PKCS#1 format private key

**Note:** When SDK calls encounter exceptions, please first check private key format compatibility

<Image border={false} src="https://files.readme.io/760d83bba3a5bfe403e11a58f750eeeaf425f59aa0062884ee2063054cf7e17f-image.png" />

<Image border={false} src="https://files.readme.io/ec59db56747d96435d3b01173e0102c7e858bb109eaf6551e5de825be7c9a105-image.png" />

<br />

The generated configuration file tiger_openapi_config.properties has the following format. The account is the default account, which can be switched between live trading account and paper trading account. For institutional accounts, you also need to configure `secret_key` (obtain from the institutional center).

```
private_key_pk1=MIICXgIBAAKBgQCodM4fM5cz+tj8SUuxxSbSMFxNHM23hftjAuXr9THweyFtTmA/mxwo9HYEhYjxCgYAJt78xbzw7aiKu+pI45O8il8ns6UL3mT59QlCKu0+FZmF2g54teyqoiol71xcM096D3ss0oJzKGt+btvlBzdcrXM6+pZqbK14ASWGE4uBEQIDAQABAoGAX5iBjFVTngzhbDIQAZ73C9qj1qLc3yPqZ+KyJbgskeLeMlCC8DWOwnMQMjqxXtAoXZexfVKdiT/lIG3JY3m6URzfYwJt5VUD9LeIcyPxuj7Eg2vxlZwJ6slT7DQ6LJCbUe1PUDlKKXYe/wEUNJ3dEJ/eFEhR8vNyFlW8DJj+az0CQQDhQwYUZIcq+9WDcSen5Sm5oS765aMAyWcOdkpokau+fZ/H9NwT0U+jaEHyswZMJBTDJ42iS8HV0MuGdtLJ7JzHAkEAv3Fq1AHHJ1Tyxtf/VWHBRfx304NFlDX87Ji7uyv1t+05ZYVT0U8Q5CUPdBA3QexMBKd1i6BXUH/xOY5aX+UrZwJBAKR7ej79wK0kQh2+TESOUs9W4KUXdNSoO3YV7fM5Gvz3Yepx4xkdZ1dcU3tSObDzT63IfeUaCCmGUnaW4QfMnBUCQQCMOsK6mrbLe7D9sBgK7bkJz73iA+UChG1IzTOuDaxGVpDVaU0VI2pHA1KHfJ1NP44LVrKGXSO4Bo+mzjwqxA3/AkEApA8roUKXtKTqC2rb8hs5AscMpHFUl7ZbVeKX14gAg9QPWxkh8BcB1dljAsrp7irEtq4VezD2Cf40b52Fcx+pvA==
private_key_pk8=MIICeAIBADANBgkqhkiG9w0BAQEFAASCAmIwggJeAgEAAoGBAKh0zh8zlzP62PxJS7HFJtIwXE0czbeF+2MC5ev1MfB7IW1OYD+bHCj0dgSFiPEKBgAm3vzFvPDtqIq76kjjk7yKXyezpQveZPn1CUIq7T4VmYXaDni17KqiKiXvXFwzT3oPeyzSgnMoa35u2+UHN1ytczr6lmpsrXgBJYYTi4ERAgMBAAECgYBfmIGMVVOeDOFsMhABnvcL2qPWotzfI+pn4rIluCyR4t4yUILwNY7CcxAyOrFe0Chdl7F9Up2JP+UgbcljebpRHN9jAm3lVQP0t4hzI/G6PsSDa/GVnAnqyVPsNDoskJtR7U9QOUopdh7/ARQ0nd0Qn94USFHy83IWVbwMmP5rPQJBAOFDBhRkhyr71YNxJ6flKbmhLvrlowDJZw52SmiRq759n8f03BPRT6NoQfKzBkwkFMMnjaJLwdXQy4Z20snsnMcCQQC/cWrUAccnVPLG1/9VYcFF/HfTg0WUNfzsmLu7K/W37TllhVPRTxDkJQ90EDdB7EwEp3WLoFdQf/E5jlpf5StnAkEApHt6Pv3ArSRCHb5MRI5Sz1bgpRd01Kg7dhXt8zka/Pdh6nHjGR1nV1xTe1I5sPNPrch95RoIKYZSdpbhB8ycFQJBAIw6wrqatst7sP2wGArtuQnPveID5QKEbUjNM64NrEZWkNVpTRUjakcDUod8nU0/jgtWsoZdI7gGj6bOPCrEDf8CQQCkDyuhQpe0pOoLatvyGzkCxwykcVSXtltV4pfXiACD1A9bGSHwFwHV2WMCyunuKsS2rhV7MPYJ/jRvnYVzH6m8
tiger_id=20150001
account=12345678
license=TBHK
env=PROD
secret_key=fcfca571-71db-35c1-9352-9a557cc8258d
```

**After successful registration, you can obtain the following information in user profile:**

* **Username**: The name used when logging into the institution center
* **User ID**: User ID
* **Tiger ID**: Developer unique identifier (required parameter for all API calls)
* **Secret Key**: Trader key, institutional users need to set this key in the config.properties configuration file for secure authentication of API requests
* **Account ID**: User's fund account ID, which needs to be used when requesting trading-related interfaces. Click the "Edit" button on the page to view the corresponding Account ID under the user

<Image border={false} src="https://files.readme.io/e3af30ca1a707f11bada5d80caad9a06c6c11a2e2ffb643df8ed777281565256-image.png" />

<Image border={false} src="https://files.readme.io/afe588cf7ad3ae11030db71f2f7cd00e4e0d7016bcc4843b26e438c8b6afe5dc-image.png" />

<br />

<Image border={false} src="https://files.readme.io/4eaf0df3b8a13a963b8e3ddc66735d38019b62bad5155dd76abda638df66c56d-image.png" />

<Image border={false} src="https://files.readme.io/35f68be677604137c21c4ec10d820d889c6c7fbef35d8b3a95cff934069dab88-image.png" />

<br />

**Special Note**

Each User ID corresponds to one Tiger ID, and each Tiger ID can establish one long connection. If multiple long connections are needed, you can achieve this by creating multiple Users. You can go to **User Management** - **Manage User Permissions** to add new users, then go to the API permissions interface and click **Add New User Profile** to add new users.

<Image border={false} src="https://files.readme.io/322e9a5e37b079c5c30eb59892b382e2bea774d4ce1aa822e88fdf8a1fcd1cc7-image.png" />

<Image border={false} src="https://files.readme.io/f0acd0e79bd2447be025336bab3f3d754b3930ebfd56771090ac401557c16a3e-image.png" />

<br />

The API request permissions corresponding to each User ID are subject to the permission settings in the manage user permissions. You can limit the user's view, trading, assets and other permissions for each account according to roles.

<Image border={false} src="https://files.readme.io/cba3b01fe6547044bcdd1b33d5805684f163ff844577e5c059b2eb6743691a8d-image.png" />

<Image border={false} src="https://files.readme.io/cd71a6a920a077b4aeb9701836cf9924960a0fb77ec4e8f00f9d7a172a066947-image.png" />

<Image border={false} src="https://files.readme.io/f0da490c9164f98befb7301ef22967bfb1e1ac621145b905a7edd1f2d1dc3dbc-image.png" />

<Image border={false} src="https://files.readme.io/78d9451970a999d113ce068d31bf6b84e655ffdc1c55619af48a4c31ab402d6d-image.png" />

<br />
