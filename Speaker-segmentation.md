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
from pyAudioAnalysis import audioSegmentation as aS
```
