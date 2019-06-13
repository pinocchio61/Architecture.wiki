## Title: Front-end library to interact with smart contract

## Context
When writing data into the smart contract, you will have to wait for the confirmations from the miners to make sure the transaction is valid and is written into blockchain successfully. In this case, the confirmation is an asynchronous request and is difficult for developers to predict when the data is changed in the blockchain. Thus, we hope to find an frontend library that can make developing with smart contracts an easier job. 

## Investigation of different choices
// Since we chose React.js and Redux as our front-end development tool, the investigation also considered whether it supports 

#### Pure Web3.js
Since it's the original library that you can use to interact with smart contracts and other libraries are actually the wrappers of this library, it's the most stable and updated library we could find. However, its defect is that we would have to integrate it with our Redux data work flow on our own. It needs more time to set up at the beginning. However, it's not that difficult or complicated. Also, while the biggest problem of using pure Web3.js is the [callback hell](http://callbackhell.com/), it has been solved by promisifying APIs provided in the newly released versions of Web3.js. 

#### Drizzle

#### Truffle-Contract
When integrating this library into our product, I have encountered an issue and you can check from [this link](https://github.com/MetaMask/metamask-extension/issues/6080). Truffle-Contract may have some leakages when working with some specified version of web3.js. However, although I have used the most stable version, 1.0.0-beta37, I could not solve that problem. Also, it seemed like Truffle-Contract is at its early stage. I worried that we might encounter more issues in the future if we chose to use Truffle-Contract. 

## Decision
This section describes our response to these forces. It is stated in full sentences, with active voice. "We will ..."

## Status
proposed/accepted/rejected/deprecated/superceded(reference)

## Consequences
This section describes the resulting context, after applying the decision. All consequences should be listed here, not just the "positive" ones. A particular decision may have positive, negative, and neutral consequences, but all of them affect the team and project in the future.

## Examples
https://github.com/arachne-framework/architecture

## Reference
* Truffle-Contract version issue: https://github.com/MetaMask/metamask-extension/issues/6080
* Callback Hell: http://callbackhell.com/
* From callback hell to async/await: https://blog.hellojs.org/asynchronous-javascript-from-callback-hell-to-async-and-await-9b9ceb63c8e8