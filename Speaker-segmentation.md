- Direction of arrival estimation https://github.com/morriswmz/doatools.py
- Aidan Hogg 2019 ICASSP https://github.com/ahogg/hogg2019-icassp-paper

Etc. (these are for advanced use cases, particularly diarisation with a fixed cast)

I'm interested more in just segmenting a file into component files, to avoid
having two voices in a single file (for preprocessing in an STT pipeline)

First set up a conda environment for pyAudioAnalysis (these are the version numbers
of the main requirements that'd otherwise be built from wheels, conda is better):

```sh
conda create -n speakerseg python numpy==1.18.1 matplotlib==3.1.2 scipy==1.4.1 tqdm==4.46.0 plotly==4.1.1
conda activate speakerseg
git clone git@github.com:tyiannak/pyAudioAnalysis.git
pip install -r pyAudioAnalysis/requirements.txt
pip install pyAudioAnalysis/
```

Then use the audio segmentation module:

```py
from pyAudioAnalysis.audioSegmentation import speaker_diarization
audio_filename = "/home/louis/Music/sample_audio/r4-today-feb-13_two-speakers.wav"
speaker_vec = speaker_diarization(audio_filename, 2, lda_dim=0)
```

This works well **provided you know the correct number of speakers**.

Otherwise it will insert extra speaker changes in, and for a short clip this can butcher the
segmentation.

On the other hand, it changes the task of labelling into a task of simply counting participants.
This is trivial in some situations (e.g. a meeting of N participants), rarely ever difficult.

There's also [inaSpeechSegmenter](https://github.com/ina-foss/inaSpeechSegmenter)

```sh
conda create -n inaseg
conda activate inaseg
conda install python tensorflow-gpu
pip install inaSpeechSegmenter
```

Then use the audio segmentation command-line script:

```sh
ina_speech_segmenter.py -i "/home/louis/Music/sample_audio/r4-today-feb-13_two-speakers.wav" -o "/home/louis/Music/sample_audio/seg/" -g "false"
```
