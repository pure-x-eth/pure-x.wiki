# Pure-X Tools Documentation

Welcome to the Pure-X Tools documentation. Below you'll find step-by-step instructions for installing and utilizing the tools.

## Installation

Before installation, ensure that you have Docker software installed on your machine. If not, download and install Docker from the official website.

**Step 1:** To install Pure-X tools, execute the following command in your terminal or command prompt:

```bash
docker run -i -t purexeth/tools 
```

After executing this command, Docker will run in interactive mode and you can start using the tools.

## Tools

### 1. ping_node Tool

This tool allows users to ping an existing node and verify if it responds, or to check if it's offline.

**Usage:**

```bash
./ping_node [NODE_ID]
```

**Example:**

```bash
./ping_node 63906fd5f4e9a837d9a073f2c3dd928b123425a63122f522bfc749a80cfe46aa
```

**Output:**

```markdown
random swarm publicKey: 20baf995ff0b5dca76c0b58d800c863da505602c444e344f5ca9f72c0b70d55f
======================================================
try to connect with:  63906fd5f4e9a837d9a073f2c3dd928b123425a63122f522bfc749a80cfe46aa
* got a connection from: 63906fd5f4e9a837d9a073f2c3dd928b123425a63122f522bfc749a80cfe46aa *
```

### 2. wallet_gen Tool

The `wallet_gen` tool is designed to generate a new wallet. It can also output the keys of an existing wallet if you have its mnemonic.

#### a) Generating a New Wallet

To generate a new wallet, simply run the tool without any parameters:

```bash
./wallet_gen
```

**Output:**

```less
SAVE mnemonic: [mnemonic, 12 words]

PureDEX wallet generated:  
- Address : [address],
- Key : [private key],
- Mnemonic : [mnemonic (the same)]

Ethereum wallet generated from seed:  
- Address : [address],
- Key : [private key]

BTC wallet generated from seed:  
- Address : [address],
- Key : [private key]

swarm publicKey: [swarm pk, equal to PureDEX address]
```

#### b) Retrieving Existing Wallet Keys Using Mnemonic

To retrieve the keys of an existing wallet, use the `MNEMONIC` environment variable:

```bash
MNEMONIC='plate entry champion fire grass clog riot odor pottery aware ritual base' ./wallet_gen
```

**Output:** Same as generating a new wallet.

### Local Installation for Debian 12 or Compatible Systems

If you're running Debian 12 or a system compatible with Debian 12 binaries, you can install the tools locally:

1. Ensure the Docker container with Pure-X tools is running.
2. Open a new terminal window.
3. Copy the tool binaries from the Docker container to your local directory:

```bash
docker cp [container_id]:/usr/wgen/bin/ .
```

Replace `[container_id]` with your Docker container's ID. The command above copies the files to the current directory.

* * *

With the tools installed, you're now equipped to generate wallets and ping nodes efficiently. Remember to handle your private keys and mnemonics with care, ensuring they remain confidential and secure.