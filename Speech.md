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
**General**
* [audio_common](http://wiki.ros.org/audio_common/Tutorials/Streaming%20audio) (ROS)
* portaudio19-dev
* pyaudio, pynput

**RNNoise** The version that is being used is [here](https://github.com/xiph/rnnoise/). It is automatically downloaded, built, and added to the code by cmake. 
* Linux
* autoconfig
* ar
* make

**DeepSpeech2** The one used is the implementation in PaddlePaddle by Baidu. It is a specific forked version [here](https://github.com/diegocardozo97/DeepSpeech) that was copied into the repository. Also, because some problems, there is a specific version needed of PaddlePaddle and no later version of TensorFlow can be there. An example of installing the dependencies is [here](https://colab.research.google.com/drive/1nuATXsoNIFRD6F8Z0NtES3GszNIMvCQR).
* python2
* paddlepaddle==1.2.1
* pkg-config, libflac-dev, libogg-dev, libvorbis-dev, libboost-dev, swig
* scipy, resampy, SoundFile, python_speech_features
* swig_decoders (A library built by DeepSpeech when installing it; remember to clean the directory after finishing installing it)
* tensorflow==1.12 (not required, but to note that all this breaks later TF versions)

## More Documents
Comming soon.