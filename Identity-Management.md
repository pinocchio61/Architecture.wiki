# Architecture Decision Record: Use ADRs

## Title: Identity Management

## Context
First, when an organizer registers on our platform, he/she will need to provide a public key, which will be used to prove the authorization of uploading audio files at certain event. We assume that the organizer will use computers to register on our platform, so we need to find a tool to support this requirement.

Secondly, when an attendee is signing in an event on our platform, he/she will have to provide a public key (wallet address), which becomes the attendee's identity and it can be used to edit or vote for the content on our platform. Also, the user will use mobile phone to sign in to the event. Thus, we need to find a mobile app to support the requirement. 

## Investigation of different choices
#### On computers 

#### On mobile phones
|                             | Coin Wallet        | Cipher Browser               | Trust Wallet  |
|-----------------------------|--------------------|------------------------------|---------------|
| Popularity                  | 339 ratings        | 48 ratings                   | 2.58K ratings |
| Testing Network             | Rinkeby            | Ropsten Kovan Rinkeby        | None          |
| Performance                 | N/A                | N/A                          | N/A           |
| Security (testnet security) | Great with Rinkeby | Great with Rinkeby and Kovan | N/A           |
| Access device’s GPS         | N                  | Y                            | N             |
| Access device’s camera      | N                  | N                            | N             |
| Cookies (browser cache)     | Y                  | Y                            | Y             |

## Decision
This section describes our response to these forces. It is stated in full sentences, with active voice. "We will ..."

## Status
proposed/accepted/rejected/deprecated/superceded(reference)

## Consequences
This section describes the resulting context, after applying the decision. All consequences should be listed here, not just the "positive" ones. A particular decision may have positive, negative, and neutral consequences, but all of them affect the team and project in the future.

## Examples
https://github.com/arachne-framework/architecture