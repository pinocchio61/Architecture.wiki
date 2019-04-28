# Pre-Experiment
_The experiment goal and the experiment design._

## Purpose
As a crowdsourced speech verification platform, speech transcribing is a key functionality component to enable the crowd can verify speech at ease - by reading off the transcription.

There are various ways to enable speech transcribing, and we mainly investigated 3 categories:
1. Cloud solution
2. Open-source
3. Library

## Description of the Experiment
To select the most suitable speech-to-text transcription solution, we have conducted experiment to compare different solutions in the following 4 criteria:
* Accuracy
* Cost
* Ease to use/develop
* Speed

We have also considered if the selected tool is compatible with existing system architecture and tradeoffs.

## Artifacts Created
Auto-generated transcription based on the sample audio. We used a section of Obama speech audio file for the experiment. Chosen audio file is a public speech, has background noise, 29-second long with 54 words count. Audio file sized 458kb.

## Completion Criteria
An open-source transcription is proposed and clients agree on the decision. 
Clients need a transcription tool works for mobile application with at least 80% of accuracy and lowest possible cost.

# Post-Experiment
_Experiment results and decision._

## Summary of Findings
### Cloud Solution: Amazon Transcribe

Other options: Google Cloud, Text-to-Speech, [IBM](https://www.ibm.com/watson/services/speech-to-text/), Microsoft Bing Speech to text
### Open-source Solution: CMU Sphinx

### Library: 
1. Speech Framework on iOS

2. Speech Recognizer API on Android


## Engineer's Recommendations

