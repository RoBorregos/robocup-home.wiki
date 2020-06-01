# Speech

## Actual state overview
At this moment the Speech stack has two parts: the speech to text and the text to speech.

### Speech to Text Stack
The speech to text consists in 4 components that each is a ROS nodes with topics.
1. **devices/AudioCapturer [python]**: It is a node that captures the audio using [PyAudio](https://pypi.org/project/PyAudio/) and publishes it to the topic _rawAudioChunk_.
2. **devices/InputAudio [c++]**: A node that takes the chunks of audio and, using [RNNoise](https://people.xiph.org/~jm/demo/rnnoise/), checks for a voice, removes the noise, and publishes it to the topic _UsefulAudio_.
3. **action_selectors/hear [python]**: A node that checks if there is an internet connection, to know whether to call the offline or online engine; this can be overridden.  
    * The **offline engine** is in this node, calls [DeepSpeech2](https://arxiv.org/abs/1512.02595) with the content of the topic _UsefulAudio_, converts it to text, and publishes it to the topic _RawInput_.  
    * Regarding the **online engine**, this node processes the audio of _UsefulAudio_ do a resample of 16KHz and publishes it in a new topic called _UsefulAudio16kHZ_. 
4. **action_selectors/azureSpeechText [c++]**: A node that takes the audio published in the topic _UsefulAudio16kHZ_ and send it to the [Azure SpeechToText API](https://azure.microsoft.com/es-mx/services/cognitive-services/speech-to-text/), receives the text and publishes it to the topic _RawInput_.

### Text to Speech Stack
There is a transition from the ROS package `audio_commons`.

### Miscelaneus
* **Retraine LM**: To reduce and adapt the LM to our case, [kenlm](https://github.com/kpu/kenlm) is used. With the kenlm's `lmplz`, `filter` and `build_binary` a "fine-tunning" is done to generate a new adapted LM with specific phrases of the competition. 
* **Others**: An internal dataset using a [website](https://bit.ly/home-dataset) has been created to fine-tune the speech model.

## Working on
There is work to update the DeepSpeech code to use the lastest releases and the latest PaddlePaddle for it. Also, review the use of TFLite to create DP2 to make inference faster. Other things are speaker localization and hot-word detection.

## Installation Requirements
Check [this wiki page](https://github.com/RoBorregos/Robocup-Home/wiki/Speech-Requirements#speech-requirements).

## More Documents
Comming soon.