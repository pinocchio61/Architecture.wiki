# Architecture Decision Record: Use ADRs

## Title: Front-end library to interact with smart contract

## Context
When writing data into the smart contract, you will have to wait for the confirmations from the miners to make sure the transaction is valid and is written into blockchain successfully. In this case, the confirmation is an asynchronous request and is difficult for developers to predict when the data is changed in the blockchain. Thus, we hope to find an frontend library that can make developing with smart contracts an easier job. 

## Investigation of different choices
* Pure Web3.js 
* Drizzle 
* Truffle-Contract

### Pure Web3.js

### Drizzle


### Truffle-Contract
When integrating this library into our product, I have encountered an issue and you can check from [this link](DOMException Failed to execute 'postMessage' on 'Window'). Truffle-Contract may have some leakages when working with some specified version of web3.js. However, although I have used the most stable version, 1.0.0-beta37, I could not solve that problem. Also, it seemed like Truffle-Contract is at its early stage. I worried that we might encounter more issues in the future if we chose to use Truffle-Contract. 

## Decision
This section describes our response to these forces. It is stated in full sentences, with active voice. "We will ..."

## Status
proposed/accepted/rejected/deprecated/superceded(reference)

## Consequences
This section describes the resulting context, after applying the decision. All consequences should be listed here, not just the "positive" ones. A particular decision may have positive, negative, and neutral consequences, but all of them affect the team and project in the future.

## Examples
https://github.com/arachne-framework/architecture