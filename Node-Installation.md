# Pure-X Node Installation Documentation

This document provides step-by-step instructions on how to install and run the Pure-X node.

## Installation Using Docker

Ensure that Docker software is installed on your machine before proceeding. If not, download and install Docker from the official website.

### 1. Install Pure-X Node

To install the Pure-X node, execute the following command in your terminal or command prompt:

```bash
docker run -i -t purexeth/purexnode 
```

### 2. Verify Node Installation

Once the node is installed, you can verify its availability by listing its files:

```bash
ls
```

You can exit the interactive mode of Docker after verifying the node.

### 3. Running the Pure-X Node from Docker

To run the node from Docker, use the following command:

```bash
docker run -i -t -v [path_to_your_local_data_directory]:/usr/pure-x/bin/DATA --env HTTP_PORT=[port_number] -p [port_number]:[port_number] --env DATA_DIR='/usr/pure-x/bin/DATA/' --env WALLET_SECRET='[12_words_mnemonic]' --env ACCESS_KEY=[access_key] purexeth/purexnode ./purex_node
```

**Example:**

Assuming you want to use the `DATA` sub-directory in your current directory for data storage, port number `3021`, and a mnemonic of 12 words which you can generate using the `wallet_gen` tool:

```bash
docker run -i -t -v $(pwd)/DATA:/usr/pure-x/bin/DATA --env HTTP_PORT=3021 -p 3021:3021 --env DATA_DIR='/usr/pure-x/bin/DATA/' --env WALLET_SECRET='[12_words]' --env ACCESS_KEY=acckey123456 purexeth/purexnode ./purex_node
```

## Local Installation for Debian 12 or Compatible Systems

If you are using Debian 12 or a system compatible with Debian 12 binaries, you can install the node locally.

### 1. Copy Node Binaries

Ensure the Docker container with the Pure-X node is running, then:

1. Open a new terminal window.
2. Copy the node binaries from the Docker container to your local directory using:

```bash
docker cp [container_id]:/usr/pure-x/bin/ .
```

### 2. Running the Pure-X Node Locally

To run the node directly (outside Docker), navigate to the directory where the node binary is located and use:

```bash
HTTP_PORT=[PORT] WALLET_SECRET='[12_words_mnemonic]' ACCESS_KEY=[acc_key] ./purex_node
```

**Example:**

```bash
HTTP_PORT=3021 WALLET_SECRET='[12_words_mnemonic]' ACCESS_KEY=acckey123456 ./purex_node
```

* * *

Now, with these instructions, you should be able to set up and run the Pure-X node either using Docker or directly (on Debian 12 or compatible systems). Ensure to handle mnemonics securely and avoid sharing them or storing them in unencrypted formats.