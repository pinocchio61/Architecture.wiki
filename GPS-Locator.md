# Architecture Decision Record: Use ADRs

## Title: ADR-1-Noun

## Context
Forces that cause the decision. Describe with facts.

## Investigation of different choices

|                   | QR Code                                             | GPS           | Beacon                                                                         | Wifi                                                  |
|-------------------|-----------------------------------------------------|---------------|--------------------------------------------------------------------------------|-------------------------------------------------------|
| Location accuracy | 1. IP address: only city level 2. GPS: 5-20 m       | 5-20 meters   | 1-3 meters                                                                     | 5-15 meters                                           |
| Range             | 1 inch QR code → 10 inch distance to scan           | Unlimited     | < 30 meters                                                                    | < 150 meters                                          |
| Platform Specific | iOS & Android                                       | iOS & Android | iOS & Android                                                                  | Android only                                          |
| Language specific | Javascript                                          | HTML5         | Swift/Java                                                                     | Swift/Java                                            |
| Price             | <$1 + GPS feature vendor 10~30 per month            | FREE          | 1. $0 iBeacon/Eddystone 2. $25                                                 | 1. $0 using FIND3 2. Not free if using Infsoft/meraki |
| Developing cost   | 2 person-days,  May need to build an in-app scanner | 2 person-days | 15+ person-days,  Have to build 2 native apps and work on different libraries. | 10+ person-days,  Have to build a native app.         |
| Security          | N/A                                                 | N/A           | beacon spoof man-in-the-middle interception                                    | Possible Sybil attack                                 |

### Other concerns
1. QR Code
  a. Rely on third-party service
  b. None of the dapp browsers supports to access camera
2. GPS
  a. GPS signal may be blocked when the devices are indoors.
3. Beacon
  a. Bad user experience (attendee may have to switch between mobile app and web app)
4. Wifi
  a. Not sure the quality of package `FIND3`. 
  b. The event location may not be equipped with Wifi service. 
  c. Security and privacy concerns 
  d. Bad user experience (attendee may have to switch between mobile app and web app)

## Decision
This section describes our response to these forces. It is stated in full sentences, with active voice. "We will ..."

## Status
proposed/accepted/rejected/deprecated/superceded(reference)

## Consequences
This section describes the resulting context, after applying the decision. All consequences should be listed here, not just the "positive" ones. A particular decision may have positive, negative, and neutral consequences, but all of them affect the team and project in the future.

## Examples
https://github.com/arachne-framework/architecture