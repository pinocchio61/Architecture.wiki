## Primary Presentation

[Top Level C&C View](https://drive.google.com/file/d/18N0uNBNIwT_YoqV7OK2FG6887JDjuJxC/view?usp=sharing)

[[images/TopView.png]]

## Element Catalog

**Mobile App**

This application represents the user interface written in [React Native](https://facebook.github.io/react-native/). It communicates with the self-host services in HTTP/HTTPS to achieve high performance in auto-transcription services. 
It communicates with the distributed web in two ways:
1. Read: To query data from the blockchain:
    * For example, use [Web3](https://web3js.readthedocs.io/en/1.0/) to interact with the Ethereum Node
2. Write: To deploy and execute a [Smart Contract](https://blockchainhub.net/smart-contracts/) or append data to the blockchain.
    * For example, besides using [Web3](https://web3js.readthedocs.io/en/1.0/), end users need an identity(public key/private key) to write to the Ethereum Network.

**FileProcess Service**

This is a self-host service to transcribe the uploaded audio files. It is asynchronous since auto-transcription is a long-running job. Potential providers can be cloud services([AWS Transcribe](https://aws.amazon.com/transcribe/)), or open source libraries([CMU Sphinx](https://cmusphinx.github.io/)). The backend services can be deployed on Virtual Machine or [Serverless](https://hackernoon.com/what-is-serverless-architecture-what-are-its-pros-and-cons-cc4b804022e9) infrastructure.

**Search Service**

This is a self-host service to provide search capability to the end users. It periodically pulls the updates of the verified transcriptions from the distributed web and then stores them into **Verified Transcriptions**. The Search Service indexes all the files and provides **queryQuote** function, an example can be [ElasticSearch](https://www.elastic.co/)

**Identity Manager**

This client-side application manages the identities of the end-user, such as private/public key pairs. The end-user would use the key to sign the message written to the blockchain. Wallet([Trust Wallet](https://trustwallet.com/dapp)) and Bridge([MetaMask](https://metamask.io/)) are both identity managers

**Blockchain Infrastructure Provider**

Instead of a self-owned blockchain node, a blockchain provider is a proxy between the mobile application and the distributed web. It provides fast, scalable and easy-to-use APIs to access the distributed systems. One example is [Infura](https://infura.io/)

**Blockchain network with Smart Contract**

The blockchain infrastructure: [Ethereum](https://www.ethereum.org/) or [Hyperledger](https://www.hyperledger.org/)

**Distributed File System**

Since blockchain is not efficient to store large trunks of data, a distributed file system is introduced along with blockchain, for example, [IPFS](https://ipfs.io)