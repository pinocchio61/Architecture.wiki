## Primary Presentation

[Top Level C&C View](https://drive.google.com/file/d/18N0uNBNIwT_YoqV7OK2FG6887JDjuJxC/view?usp=sharing)

## Element Catalog

**Mobile App**

This application represents the user interface written in [React Native](https://facebook.github.io/react-native/). It communicates with the self-host services in HTTP to achieve high performance in auto-transcription and query indexed transcriptions. 
It communicates with the distributed web in two ways:
1. Read: To query data from the blockchain, use [Web3](https://web3js.readthedocs.io/en/1.0/) to interact with the Ethereum Node
2. Write: To deploy or execute a [Smart Contract](https://blockchainhub.net/smart-contracts/), besides using Web3, end users need an identity(public key/private key) to write to the Ethereum

**FileProcess Service**

This is a self-host backend service to transcribe the uploaded audio files. It is asynchronous since auto-transcription is a long-running job. Potential providers can be [AWS Transcribe](https://aws.amazon.com/transcribe/), [CMU Sphinx](https://cmusphinx.github.io/) 

**Search Service**

This is a self-host backend service to provide search capability to the end users. It periodically pulls the updates of the verified transcriptions from the distributed web and then saves them into **Verified Transcriptions**. The Search Service may index all the files and provide **queryQuote** function, similar to [ElasticSearch](https://www.elastic.co/)


