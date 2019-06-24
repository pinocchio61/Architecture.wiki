## Title: Who will upload?

## Context
After the event finishes, there is a ["Prior Voting" phase](https://drive.google.com/file/d/1CZT-CUdhe64rXSXVaGXc2OX54Z8neT9L/view?usp=sharing), when uploading and transcribing will take place. The key question is "Who will upload the audio?". To discuss the problem, we assume that the presence in the speech has already been validated.

## Investigation of different choices
Basically, there are two alternatives:
1. Organizers upload. [Sequence Diagram](https://drive.google.com/file/d/14DBGEiBQiH-VEIbQhrpywwVvStare7hZ/view?usp=sharing)

2. Attendees upload. [Sequence Diagram](https://drive.google.com/file/d/1kpsn9jzZEX--7sfGFqSS3mDzjwGHaA-o/view?usp=sharing)

The comparison is:

| Alternatives  | Organizers Upload | Attendees Upload | 
| ------------- | ------------- | ---------------- |
| Pros  | We can trust organizers more than we can in attendees| Crowdsourced created transcription, instead of relying on the organizer |
|       | No synchronization issue| Can scale easily |
|       | Save cost on transcriptions ||
| Cons  | Single source of the audio | Synchronization issue among different  transcripts (global clock)|
|       |  | Attendee incentive to upload audio content |
|||There might not be a full transcription for the entire event|
|||Audio files uploaded by different attendees will have different qualities and noises involved|


## Decision
This section describes our response to these forces. It is stated in full sentences, with active voice. "We will ..."

## Status
proposed/accepted/rejected/deprecated/superceded(reference)

## Consequences
This section describes the resulting context, after applying the decision. All consequences should be listed here, not just the "positive" ones. A particular decision may have positive, negative, and neutral consequences, but all of them affect the team and project in the future.

## Examples
https://github.com/arachne-framework/architecture