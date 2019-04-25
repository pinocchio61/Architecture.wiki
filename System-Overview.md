## Certifying Speech Authenticity

Data61 is an Australian government research organization. Our team’s mission is to create a solution for Data61 to certify speech authenticity by utilizing blockchain technologies. The goal of the project is to further the reputation of Data61 in the blockchain area among the academic fields and scholars. 

Our project verifies speech authenticity for public speaking events. To do this, we have an attendee upload a speaker’s audio file and have other attendees verify that the audio file is accurate and not modified from its original form based on the blockchain technology. This audio file is tied to a specific event in our system. A visitor to our system is able to search content, knowing that the content has not been tampered with or taken out of context.

## Functionality

### Event organizer
* As an event organizer, I need to register an account on the Pinocchio platform in order to host events where event contents can later be authenticated via crowdsourcing
* As an event organizer, I can create and publish an event page so that I can invite attendees to join the event

### Attendee
* As an attendee, I can register for an event so that I can attend that event in the future
* As an attendee(uploader), I can upload the audio file recorded in the event so that it will be verified
* As an attendee(uploader), I can edit the auto-generated transcript from the media file to ensure the transcript is consistent with the file
* As an attendee(verifier), I can vote for other unverified files uploaded by attendees

### Visitor
* As a visitor, I can check the authenticity of any speech available on Pinocchio
* As a visitor, I can search for media files based on keywords or a sentence to see the full transcripts so the visitor can better understand the context
* As a visitor, I can cite a piece of specific content from Pinocchio

[Use Case](https://drive.google.com/file/d/14FAbUauRncI977YuhgW3A50zDiDG_nHr/view?usp=sharing)
[[images/UseCase.png]]

## Quality Attributes

### Modifiability

* Priority: High
* Stimulus: New and improved blockchain component
* Source: Client
* Environment: Runtime
* Artifacts: System
* Response: New component is integrated and operational
* Response Measure: It will take “X” person-months of efforts

***

* Priority: High
* Stimulus: Requirement to add the incentive mechanism
* Source: Client
* Environment: Design time
* Artifacts: System
* Response: Create, test, and deploy the new requirement
* Response Measure: It will take “X” person-months of efforts / Y modules will be impacted

### Security
* Priority: High
* Stimulus: Data corruption (Data integrity)/ Tamper with the audio/transcription / Identity theft / Voting manipulation
* Source: Malicious users
* Environment: Online (normal operation)
* Artifacts: Produced or consumed data in the system
* Response: The defensive protection mechanism takes effect / Check the authenticity of the logged in user / The system maintains an audit trail
* Response measure: Time to detect the attack/Percentage of attacks successfully defended/The impact of compromised data = importance of data compromised * quantity

### Performance
* Priority: Medium
* Stimulus: Incoming requests / The search query for the context of a quote / Upload audio to be processed
* Source: Visitor/Uploader
* Environment: Online (normal operation)
* Artifacts: System
* Response: Events are processed/Search results will appear / Audio files are successfully uploaded
* Response measure: Latency: Maximum time to return an acceptable result should not be more than X seconds, Throughput: Minimum concurrent queries should be supported in 1 second
