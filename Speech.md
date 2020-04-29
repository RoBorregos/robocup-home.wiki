# Speech

## Actual state overview
At this moment the Speech stack has two parts: the speech to text and the text to speech.

### Speech to Text Stack
The speech to text consists in 4 components that each is a ROS nodes with topics*.
1. **devices/AudioCapturer[python]**: It is a node that captures the audio using [PyAudio](https://pypi.org/project/PyAudio/) and publishes it to the topic "rawAudioChunk".
2. **devices/InputAudio[c++]**: A node that takes the chunks of audio and, using [RNNoise](https://people.xiph.org/~jm/demo/rnnoise/), checks for a voice, removes the noise, and publishes it to the topic "UsefulAudio".
3. **action_selectors/hear[python]**: A node that checks if there is an internet connection, to know whether to call the offline or online engine.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-The offline engine is in this node, calls [DeepSpeech2](https://arxiv.org/abs/1512.02595) with the content of the topic "UsefulAudio", converts it to text, and publishes it to the topic "RawInput".  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-Regarding the online engine, this node processes the audio of "UsefulAudio" do a resample of 16KHz and publishes it in a new topic called "UsefulAudio16kHZ". 
4. **action_selectors/azureSpeechText[c++]**: A node that takes the audio published in the topic "UsefulAudio16kHZ" and send it to the [Azure SpeechToText API](https://azure.microsoft.com/es-mx/services/cognitive-services/speech-to-text/), receives the text and publishes it to the topic "RawInput".
*These are not the actual names of components.

### Text to Speech Stack
There is a transition from the ROS package `audio_commons`.

## Working On
There is work to train the models used to make the speech recognition. This is trying to fine-tunning the models with a very specific phrases specifically of the competition. For this, some internal dataset using a [website](https://bit.ly/home-dataset) has been created and tools like [kenlm](https://github.com/kpu/kenlm) are being used.

## Installation Requirements
Check [this wiki page](https://github.com/RoBorregos/Robocup-Home/wiki/Speech-Requirements#speech-requirements).

## More Documents
Comming soon.