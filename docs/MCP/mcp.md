---
title: Usage Instructions
hidden: false
link:
  new_tab: false
---
You can use our MCP tools built on the SDK for TradeUP OpenAPI on any platform that supports [MCP](https://modelcontextprotocol.io/docs/getting-started/intro).
If you haven't opened TradeUP OpenAPI yet, please read [Preparation](/docs/prepare#/) to complete the permission application and obtain necessary information such as tiger id, private key, etc.

<br />

### Install [uv]

<Tabs>
  <Tab title="macOS/Linux">
    If you are using macOS/Linux systems, open "Terminal" and run the following command to complete the installation:

    ```shell
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```
  </Tab>

  <Tab title="Windows">
    If you are using Windows system, open "PowerShell" as administrator and run the following command to complete the installation:

    ```powershell
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    ```
  </Tab>
</Tabs>

Note: [[uv](https://docs.astral.sh/uv/getting-started/installation/)] is a Python package and environment management tool, used here to run MCP Server.

<br />

### Add MCP Server

Find the MCP entry in the tool you are using, select **Manual Configuration**, and paste the following content.

<Tabs>
  <Tab title="Individual Clients">
    Please replace your tiger id, your private key, and your account id with your actual values; also, if you want the server to run in **read-only mode** (disable trading operations), set `TIGERMCP_READONLY` to true, otherwise set to false.

    ```json
    {
      "mcpServers": {
        "tigermcp": {
          "command": "uvx",
          "args": [
            "--python",
            "3.13",
            "tigermcp"
          ],
          "env": {
            "TIGEROPEN_TIGER_ID": "your tiger id",
            "TIGEROPEN_PRIVATE_KEY": "your private key",
            "TIGEROPEN_ACCOUNT": "your account id",
            "TIGERMCP_READONLY": true
          }
        }
      }
    }
    ```
  </Tab>

  <Tab title="Institutional Clients">
    Please replace your tiger id, your private key, your secret key, and your account id with your actual values; **Hong Kong clients should also replace the TBHK 2fa token with the actual value, other clients should delete this line**; also, if you want the server to run in **read-only mode** (disable trading operations), set `TIGERMCP_READONLY` to true, otherwise set to false.

    ```json
    {
      "mcpServers": {
        "tigermcp": {
          "command": "uvx",
          "args": [
            "--python",
            "3.13",
            "tigermcp"
          ],
          "env": {
            "TIGEROPEN_TIGER_ID": "your tiger id",
            "TIGEROPEN_PRIVATE_KEY": "your private key",
            "TIGEROPEN_SECRET_KEY": "your secret key",
            "TIGEROPEN_ACCOUNT": "your account id",
            "TIGEROPEN_TOKEN": "TBHK 2fa token",
            "TIGERMCP_READONLY": true
          }
        }
      }
    }
    ```
  </Tab>
</Tabs>

<Accordion title="macOS 12 or earlier mcp server error and solutions">
  If the system is macOS 12 or earlier, you may encounter the following error when running mcp server:

  ```shell
  /Users/tiger/.cache/uv/archive-v0/5iV7KVbKUQlypQW-eBHBn/bin/tigermcp: line 2: realpath: command not found
  /Users/tiger/.cache/uv/archive-v0/5iV7KVbKUQlypQW-eBHBn/bin/tigermcp: line 2: /Users/tiger/python: No such file or directory
  /Users/tiger/.cache/uv/archive-v0/5iV7KVbKUQlypQW-eBHBn/bin/tigermcp: line 2: exec: /Users/tiger/python: cannot execute: No such file or directory
  ```

  This is due to the missing `realpath` command, which needs to be installed.
  First, open the terminal and type `brew -v` to check if the brew command exists. If an error occurs indicating the command doesn't exist, you need to install it first:

  ```shell
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```

  Then, use brew to install `coreutils`:

  ```shell
  brew install coreutils
  ```

  After installation, you can try running the mcp server again.
</Accordion>

<br />

**Disclaimer**

<span style={{color: 'Grey', fontSize: 'smaller'}}>TIGER MCP serves solely as a tool connecting AI with the TIGER API for users. The actual output depends on the characteristics of the AI tools and the capabilities of the connected large language models (LLMs). Differences in capabilities of reasoning, classification, and data processing, as well as platform-specific limitations, may affect the accuracy and completeness of the results. Specific risks include, but are not limited to, time misunderstandings, data analysis errors, information truncation or omissions, and tool invocation failures.</span>

<br />

<span style={{color: 'Grey', fontSize: 'smaller'}}>All investment decisions or other actions made through the use of TIGER MCP are subject to the independent assessment and judgment of the API users, who are expected to possess the necessary knowledge and perform appropriate security and access management. The TIGER API user shall be solely responsible for all associated risks and liabilities. We make no warranties for the accuracy, completeness, reliability, or timeliness of the output results from relevant AI tools and LLMs, and we assume no responsibilities for any legal liabilities, economic losses or tax issues arising therefrom.</span>
