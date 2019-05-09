## Primary Presentation

[Top Level C&C View](https://drive.google.com/file/d/18N0uNBNIwT_YoqV7OK2FG6887JDjuJxC/view?usp=sharing)

![TopView](https://raw.githubusercontent.com/wiki/pinocchio61/Architecture/images/TopView.png)

## Element Catalog

**Mobile**

The client-side mobile application provides a user interface to communicate with other system elements. This is achieved by communicating, via HTTP/HTTPS, from self-hosted servers to third-party services, such as a transcription provider. The mobile application is used by attendees to upload audio, edit transcriptions, and vote on transcriptions. It interacts directly with both blockchain and distributed file system via corresponding providers.

**Web**

Visitors are able to access our search service by a web application to query the context of a quote or check the authenticity of a speech.

**Audio Service**

This is a self-hosted service that performs the following three functions: audio pre-processing,  sending the pre-processed audio to the transcription provider, and post-processing the resulting transcription. 
Pre-processing includes downloading audio files and converting them to supported formats while post-processing includes storing the results into the local file system (HashToTranscription) and transforming the result to a user-friendly format.

**Transcription Provider**

Potential providers can be cloud services or open source libraries. The audio service will periodically communicate with the transcription provider to retrieve transcribed results. 

**Search Service**

This is a self-hosted service to provide search capability to end users. The service will periodically pull verified transcription updates from the distributed systems and then store them into the local file system (**Verified Transcriptions**). The Search Service indexes all of the verified transcriptions and enables web users to query these transcriptions.

**Key Management**

This client-side key management application manages end-user identities, such as private/public key pairs. The end users will use their keys to sign the message written to the blockchain.

**Blockchain Provider and Blockchain network**

Rather than hosting a blockchain node on our own servers, a blockchain provider acts as a proxy between the mobile application and blockchain network. This provides easy-to-use APIs for blockchain interactions, such as voting for transcriptions, accessing voting results, and publishing voting contracts.

**Storage Provider and Distributed File System**

The distributed file system provides storage for both audio and transcription files. The Audio Service, Search Service, Web, and Mobile applications can retrieve a file by its corresponding hash.