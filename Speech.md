# Speech

## Actual state overview
At this moment the Speech stack is composed of two main components:
- Speech To Text
- Text To Speech

### Speech to Text Stack
Consists of 5 components that each is a ROS nodes with topics.
1. AudioCapturer

    **devices/AudioCapturer [python]**: It is a node that captures the audio using [PyAudio](https://pypi.org/project/PyAudio/) and publishes it to the topic _rawAudioChunk_.

2. GetUsefulAudio
    
    There are two options to get the useful audio:

    **devices/InputAudio [c++]**: A node that takes the chunks of audio and, using [RNNoise](https://people.xiph.org/~jm/demo/rnnoise/), checks for a voice, cut the audio, removes the noise, and publishes it to the topic _UsefulAudio_.
    RNNoise approach fails after running for a while, very long silences affect it.
    
    **devices/UsefulAudio [python]**: A node that takes the chunks of audio and, using [webrtcvad](https://github.com/wiseman/py-webrtcvad), checks for a voice, cut the audio and publishes it to the topic _UsefulAudio_.
    Webrtcvad approach was made as an alternative that don´t remove silence but obtains the pieces of audio when someone speaks perfectly, it has a very good performance.

3. Engine Selector
    
    **action_selectors/hear [python]**: This node receives the requests of STT. It checks if there is an internet connection, to know whether to call the offline or online engine; this can be overridden with FORCE_ENGINE parameter.
    * Online engine: it is in _AzureSpeechToText_ node. For that, this node processes the audio of _UsefulAudio_ do a resample of 16KHz and publishes it in a new topic called _UsefulAudioAzure_ to relay it to that node. 
    * Offline engine: it is in _DeepSpeech_ node. For that, this node redirect the audio of _UsefulAudio_ to a new topic called _UsefulAudioDeepSpeech_ to relay it to that node.

4. Azure Engine
    
    **action_selectors/AzureSpeechToText [c++]**: A node that takes the audio published in the topic _UsefulAudioAzure_ and send it to the [Azure SpeechToText API](https://azure.microsoft.com/es-mx/services/cognitive-services/speech-to-text/), receives the text and publishes it to the topic _RawInput_.
5. DeepSpeech2 Engine
    
    **action_selectors/DeepSpeech [python]**: A node that takes the audio published in the topic _UsefulAudioDeepSpeech_ and calls [DeepSpeech2](https://arxiv.org/abs/1512.02595), converts it to text, and publishes it to the topic _RawInput_.

### Text To Speech Stack
Consists of 1 component that is a ROS node with topics.
1. Say
    
    **devices/say [python]**: It is a node that say through the speakers what is published under _robot_text_ topic. It has a topic to notify another nodes that the robot is talking  _inputAudioActive_. It uses Google [gTTS engine](https://gtts.readthedocs.io/en/latest/) as an online alternative or [pyttsx3](https://pyttsx3.readthedocs.io/en/latest/engine.html) as an offline alternative.

### Launch File
[TMR 2021 version](https://github.com/RoBorregos/robocup-home/blob/97b9a98f15b1c56737e3ac3d6a72c259fdc5bef6/catkin_home/src/action_selectors/launch/conversation_speech.launch)
```shell
roslaunch src/action_selectors/launch/conversation_speech.launch
```

### Miscellaneous
* **Retrain LM**: To reduce and adapt the LM to our case, [kenlm](https://github.com/kpu/kenlm) is used. With the kenlm's `lmplz`, `filter` and `build_binary` a "fine-tunning" is done to generate a new adapted LM with specific phrases of the competition. Check it [here](https://colab.research.google.com/drive/19yFRsJxfKhZDz-MX0GhfKwGs-Tlzw7ay).
* **Others**: An internal dataset using a [website](https://bit.ly/home-dataset) has been created to fine-tune the speech model.

## Installation Requirements
Check [this wiki page](https://github.com/RoBorregos/Robocup-Home/wiki/Speech-Requirements#speech-requirements).

## Documents
* A review of the speech-related technologies we have used and use [here](https://docs.google.com/document/d/e/2PACX-1vRK65RH9Fs-2zWzggWJzXKEDN0QfSXC9-ORRLN-8DTEVedc2VYEYrcf5gd55K7siCwB_qCtXdFiyvFD/pub).


# Conversation
Inside RASA Folder

1-. Setup Environment.
```bash
virtualenv -p python3 venv
sudo make install
```

2-. Train and Create model.
```bash
sudo make rasa.train
```

3-. Start action server, interact through shell.
```bash
sudo make rasa.develop.run
```

4-. Start action server, interact though API.
```bash
sudo make rasa.run
```