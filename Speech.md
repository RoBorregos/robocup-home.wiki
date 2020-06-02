# Speech

## Actual state overview
At this moment the Speech stack has two parts: the speech to text and the text to speech.

### Speech to Text Stack
The speech to text consists in 4 components that each is a ROS nodes with topics.
1. **devices/AudioCapturer [python]**: It is a node that captures the audio using [PyAudio](https://pypi.org/project/PyAudio/) and publishes it to the topic _rawAudioChunk_.
2. **devices/InputAudio [c++]**: A node that takes the chunks of audio and, using [RNNoise](https://people.xiph.org/~jm/demo/rnnoise/), checks for a voice, removes the noise, and publishes it to the topic _UsefulAudio_.
3. **action_selectors/hear [python]**: This node receives the requests of STT. It checks if there is an internet connection, to know whether to call the offline or online engine; this can be [overridden](https://github.com/RoBorregos/Robocup-Home/blob/develop/catkin_home/src/action_selectors/scripts/hear.py#L33).  
    * Offline engine: is in this node, calls [DeepSpeech2](https://arxiv.org/abs/1512.02595) with the content of the topic _UsefulAudio_, converts it to text, and publishes it to the topic _RawInput_.  
    * Online engine: it is in other node, _AzureSpeechToText_. For that, this node processes the audio of _UsefulAudio_ do a resample of 16KHz and publishes it in a new topic called _UsefulAudio16kHZ_ to relay it to that node. 
4. **action_selectors/AzureSpeechToText [c++]**: A node that takes the audio published in the topic _UsefulAudio16kHZ_ and send it to the [Azure SpeechToText API](https://azure.microsoft.com/es-mx/services/cognitive-services/speech-to-text/), receives the text and publishes it to the topic _RawInput_.

### Text to Speech Stack
There is a transition from the ROS package `audio_commons`.

### Miscellaneous
* **Retrain LM**: To reduce and adapt the LM to our case, [kenlm](https://github.com/kpu/kenlm) is used. With the kenlm's `lmplz`, `filter` and `build_binary` a "fine-tunning" is done to generate a new adapted LM with specific phrases of the competition. Check it [here](https://colab.research.google.com/drive/19yFRsJxfKhZDz-MX0GhfKwGs-Tlzw7ay).
* **Others**: An internal dataset using a [website](https://bit.ly/home-dataset) has been created to fine-tune the speech model.

## Working on
There is work to update the DeepSpeech to the lastest releases and use a newer PaddlePaddle for it. Also, review the use of TFLite to implement DS2 to make inference faster. Other things are speaker localization and hot-word detection.

## Installation Requirements
Check [this wiki page](https://github.com/RoBorregos/Robocup-Home/wiki/Speech-Requirements#speech-requirements).

## Documents
* A review of the speech-related technologies we have used and use [here](https://docs.google.com/document/d/e/2PACX-1vRK65RH9Fs-2zWzggWJzXKEDN0QfSXC9-ORRLN-8DTEVedc2VYEYrcf5gd55K7siCwB_qCtXdFiyvFD/pub).
