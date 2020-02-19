# Speech

## Actual state overview
At this moment the Speech stack has two parts: the speech to text and the text to speech.

### Speech to Text Stack
The speech to text consists in 3 components that each is a ROS nodes with topics*.
1. devices/AudioCapturer[python]: It is a node that captures the audio using [PyAudio](https://pypi.org/project/PyAudio/) and publishes it to the topic "rawAudioChunk".
2. devices/InputAudio[c++]: A node that takes the chunks of audio and, using [RNNoise](https://people.xiph.org/~jm/demo/rnnoise/), checks for a voice, removes the noise, and publishes it to the topic "UsefulAudio".
3. action_selectors/hear[python]: A node that takes the voice audio (calling [DeepSpeech2](https://arxiv.org/abs/1512.02595)), converts to text, and publishes it to the topic "RawInput".

*These are not the actual names of components.

### Text to Speech Stack
There is a transition from the ROS package `audio_commons`.

## Working On
There is work to have an offline text-to-speech engine and the option to call an online one.
Also, there is work to train the models used to make the speech recognition. This is trying to fine-tunning the models with a very specific phrases specifically of the competition. For this, some internal dataset using a [website](https://bit.ly/home-dataset) has been created and tools like [kenlm](https://github.com/kpu/kenlm) are being used.

## Installation Requirements
Check [this wiki page](https://github.com/RoBorregos/Robocup-Home/wiki/Speech-Requirements#speech-requirements).

## More Documents
Comming soon.