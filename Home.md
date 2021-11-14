## Welcome to the gruut-lb wiki!

Here is the description how Luxembourgish is added as additional language in rhasspy/gruut.

I modified the following files :   
* gruut/const.py
* gruut/lang.py
* README.md
* scripts/test-lang-dirs.sh

I added the following files :  
* gruut-lang-lb/LANGUAGE 
* gruut-lang-lb/README.md
* gruut-lang-lb/setup.py
* gruut-lang-lb/gruut_lang_lb/VERSION
* gruut-lang-lb/gruut_lang_lb/`__init__.py`
* data/lb/phonemes.txt
* data/lb/language.yml
* gruut-lang-lb/gruut_lang_lb/lexicon.db
* gruut-lang-lb/gruut_lang_lb/g2p/model.crf
* gruut-lang-lb/gruut_lang_lb/espeak/lexicon.db
* gruut-lang-lb/gruut_lang_lb/espeak/g2p/model.crf


For future reference I saved also the following files :

* data/lb/archive/ipa/lexicon-LOD-gruut-pipe.txt  
* data/lb/archive/ipa/lexicon-LOD-ipa.txt  
* data/lb/archive/ipa/g2p.corpus
* data/lb/archive/ipa/g2p.fst
* data/lb/archive/ipa/lexicon_nonaligned.db
* data/lb/archive/ipa/reduce_phonemes.py
* data/lb/archive/espeak/lexicon-LOD-espeak-pipe.txt
* data/lb/archive/espeak/lexicon-LOD-espeak.txt
* data/lb/archive/espeak/lexicon-LOD-espeak-2.txt
* data/lb/archive/espeak/g2p.corpus
* data/lb/archive/espeak/g2p.fst
* data/lb/archive/espeak/lexicon_nonaligned.db
* data/lb/archive/espeak/espeak-lexicon-lb.sh
* data/lb/archive/espeak/replace_phonemes.sh
* data/lb/archive/espeak/replace_longvowel.sh

## modifications

### gruut/const.py
At position 28 I added the following line to the script [gruut/const.py](https://github.com/mbarnig/gruut-lb/edit/lëtzebuergesch/gruut/const.py)
`"lb-lb": "lb",`    

### gruut/lang.py
At positions 146 and 464 and  I added the following lines to the script [gruut/lang.py](https://github.com/mbarnig/gruut-lb/blob/lëtzebuergesch/gruut/lang.py)
```  
if lang_only == "lb":
    # Lëtzebuergesch
    return get_lb_settings(lang_dir, **settings_args)
...
# -----------------------------------------------------------------------------
# Luxembourgish (lb-lb, Lëtzebuergesch)
# -----------------------------------------------------------------------------

def get_lb_settings(lang_dir=None, **settings_args) -> TextProcessorSettings:
    """Create settings for Luxembourgish"""
    settings_args = {
        "major_breaks": {".", "?", "!"},
        "minor_breaks": {",", ";", ":", "..."},
        "word_breaks": {"-", "_"},
        "begin_punctuations": {'"', "“", "«", "[", "(", "<", "„"},
        "end_punctuations": {'"', "”", "»", "]", ")", ">"},
        "default_currency": "EUR",
        "default_date_format": InterpretAsFormat.DATE_DMY,
        "replacements": [("’", "'")],  # normalize apostrophe
        **settings_args,
    }
    return TextProcessorSettings(lang="lb", **settings_args)
```   
### README.md
In the chapter `Supported Languages` I added the line `Luxembourgish (lb)`  

### scripts/test-lang-dirs.sh
At positions 71 and 87 I added the following lines in the shaell script [scripts/test-lang-dirs.sh](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/scripts/test-lang-dirs.sh) :   
```  
sentences['lb']="An der Zäit hunn sech den Nordwand an d’Sonn gestridden."
voices['lb']='lb'
```   

## Additions

### gruut-lang-lb/LANGUAGE
The file [gruut-lang-lb/LANGUAGE](https://github.com/mbarnig/gruut-lb/blob/lëtzebuergesch/gruut-lang-lb/LANGUAGE) contains one statement : `lb Lëtzebuergesch`  

### gruut-lang-lb/README.md
Here is the content of the [gruut-lang-lb/README.m](https://github.com/mbarnig/gruut-lb/blob/lëtzebuergesch/gruut-lang-lb/README.md) file : `Language-specific files for Luxembourgish (lb) in gruut`  

### gruut-lang-lb/setup.py
I copied the script [gruut-lang-lb/setup.py](https://github.com/mbarnig/gruut-lb/blob/lëtzebuergesch/gruut-lang-lb/setup.py) from other languages and replaced the language code by `lb` :   

```  
### gruut-lang-lb/gruut_lang_lb/VERSION

### gruut-lang-lb/gruut_lang_lb/__init__.py


"""Setup file for gruut_lang_lb"""
from pathlib import Path

import setuptools

module_name = "gruut_lang_lb"

this_dir = Path(__file__).parent
module_dir = this_dir / module_name

# -----------------------------------------------------------------------------

# Load README in as long description
long_description: str = ""
readme_path = this_dir / "README.md"
if readme_path.is_file():
    long_description = readme_path.read_text(encoding="UTF-8")

version_path = module_dir / "VERSION"
with open(version_path, "r", encoding="utf-8") as version_file:
    version = version_file.read().strip()


# Extra package data files
extra_files = []
maybe_extra_files = ["pos/model.crf", "pos/postagger.model"]
for maybe_extra_str in maybe_extra_files:
    extra_path = module_dir / maybe_extra_str
    if extra_path.is_file():
        extra_files.append(maybe_extra_str)

# -----------------------------------------------------------------------------

setuptools.setup(
    name=module_name,
    description="Luxembourgish language files for gruut tokenizer/phonemizer",
    version=version,
    author="Marco Barnig",
    author_email="mbarnig@pt.lu",
    url="https://github.com/mbarnig/gruut-lb",
    packages=setuptools.find_packages(),
    package_data={
        module_name: [
            "VERSION",
            "lexicon.db",
            "g2p/model.crf",
            "espeak/lexicon.db",
            "espeak/g2p/model.crf",
        ]
        + extra_files
    },
    classifiers=[
        "Programming Language :: Python :: 3",
        "License :: OSI Approved :: MIT License",
    ],
    long_description=long_description,
    long_description_content_type="text/markdown",
)
```   
### gruut-lang-lb/gruut_lang_lb/VERSION
I use [semantic versioning](https://en.wikipedia.org/wiki/Software_versioning) to assign a version number to my code. This is a formal convention for specifying compatibility using a three-part version number: major version; minor version; and patch. The patch number is incremented for minor changes and bug fixes which do not change the software's application programming interface. The minor version is incremented for releases that add new, but backward-compatible, API features and the major version is incremented for API changes which are not backward-compatible. My first idea for this first release, which can be considered as advanced beta software, was to use the following numbers :   
* major version : 0
* minor version : 9
* patch : 0
Finally I preferred using the same [version number 2.0.0](https://github.com/mbarnig/gruut-lb/blob/lëtzebuergesch/gruut-lang-lb/gruut_lang_lb/VERSION) as the other languages to avoid a version mismatch.

### gruut-lang-lb/gruut_lang_lb/__init__.py
I copied the script [gruut-lang-lb/gruut_lang_lb/__init__.py](https://github.com/mbarnig/gruut-lb/blob/lëtzebuergesch/gruut-lang-lb/gruut_lang_lb/__init__.py) from other languages and changed only the first line :   
```  
"""Luxembourgish language resources"""
from pathlib import Path

_DIR = Path(__file__).parent

def get_lang_dir() -> Path:
    """Get directory with language resources"""
    return _DIR
```   

### Luxembourgish pronunciation files
The main source for the creation of the different pronunciation files is the [phonetic transcription](https://github.com/PeterGilles/Luxembourgish-language-resources/blob/master/phonetic%20transcription%20LOD.txt) of the wordlist of the Lëtzebuerger Online Dictionnaire (LOD), published on Github by [Peter Gilles](https://wwwfr.uni.lu/recherche/fhse/dhum/people/peter_gilles/), linguist at the University of Luxembourg. I edited this transcribed list in a text-editor to correct a few errors and to replace some phonemes. I named the modified list [lexicon-LOD-revised-pipe.txt](https://raw.githubusercontent.com/mbarnig/gruut-lb/l%C3%ABtzebuergesch/data/lb/archive/lexicon-LOD-revised-pipe.txt). I used the script [reduce_phonemes.py](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/ipa/reduce_phonemes.py) to create the list [lexicon-LOD-gruut-pipe](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/ipa/lexicon-LOD-gruut-pipe.txt). I used the scripts [replace_phonemes.py](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/espeak/replace_phonemes.py) and [replace_longvowel.py](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/espeak/replace_longvowel.py) to create the list [lexicon-LOD-espeak-pipe.txt](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/espeak/lexicon-LOD-espeak-pipe.txt).

The commands to create the following tools are described in the next chapters :    

* data/lb/archive/ipa/lexicon_nonaligned.db
* gruut-lang-lb/gruut_lang_lb/lexicon.db
* data/lb/archive/ipa/g2p.corpus
* data/lb/archive/ipa/g2p.fst
* gruut-lang-lb/gruut_lang_lb/g2p/model.crf
* data/lb/archive/espeak/lexicon_nonaligned.db
* gruut-lang-lb/gruut_lang_lb/espeak/lexicon.db
* data/lb/archive/espeak/g2p.corpus
* data/lb/archive/espeak/g2p.fst
* gruut-lang-lb/gruut_lang_lb/espeak/g2p/model.crf

#### ipa files
1. replace the pipe / | / in file [lexicon-LOD-gruut-pipe.txt](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/ipa/lexicon-LOD-gruut-pipe.txt)  with [space] to create the file [lexicon-LOD-ipa.txt](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/ipa/lexicon-LOD-ipa.txt)

2. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.lexicon2db --casing lower --lexicon /home/mbarnig/Downloads/lb-lb/LOD/lexicon-LOD-ipa.txt --database /home/mbarnig/Downloads/lb-lb/LOD/ipa/lexicon.db`. A copy of the database is renamed [lexicon_nonaligned.db](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/ipa/lexicon%20_nonaligned.db). 

3. in folder `PHONETISAURUS/phonetisaurus-pypi`, run the command `phonetisaurus train --corpus /home/mbarnig/Downloads/lb-lb/LOD/ipa/g2p.corpus --model /home/mbarnig/Downloads/lb-lb/LOD/ipa/g2p.fst /home/mbarnig/Downloads/lb-lb/LOD/lexicon-LOD-ipa.txt` 

4. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.corpus2db --corpus /home/mbarnig/Downloads/lb-lb/LOD/ipa/g2p.corpus --database /home/mbarnig/Downloads/lb-lb/LOD/ipa/lexicon.db` to add the grapheme/phoneme alignments from the [g2p.corpus](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/ipa/g2p.corpus) to the lexicon database

5. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.g2p train --corpus /home/mbarnig/Downloads/lb-lb/LOD/ipa/g2p.corpus --output /home/mbarnig/Downloads/lb-lb/LOD/ipa/model.crf`  

#### espeak files

6. replace the pipe / | / in file [lexicon-LOD-espeak-pipe.txt](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/espeak/lexicon-LOD-espeak-pipe.txt) with [space] to create the file [lexicon-LOD-espeak.txt](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/espeak/lexicon-LOD-espeak.txt) or use the script [espeak-lexicon-lb.sh](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/espeak/espeak-lexicon-lb.sh) to create the file [lexicon-LOD-espeak-2.txt](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/espeak/lexicon-LOD-espeak-2.txt) :      
```  
filename="/home/mbarnig/Downloads/lb-lb/LOD/LOD-words.txt"
lexiconfile="/home/mbarnig/Downloads/lb-lb/LOD/lexicon-LOD-espeak.txt"

function get_ipa {
    text="$1"
    espeak-ng -q --ipa --sep=' ' -v "lb-lb" "${text}" | sed -e 's/^[ ]\+//'
}

while read word; do
    ipa="$(get_ipa "${word}")"
    echo "${word} ${ipa}" >> $lexiconfile
done < $filename
```    

7. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.lexicon2db --casing lower --lexicon /home/mbarnig/Downloads/lb-lb/LOD/lexicon-LOD-espeak-2.txt --database /home/mbarnig/Downloads/lb-lb/LOD/espeak/lexicon.db`

8. in folder `PHONETISAURUS/phonetisaurus-pypi`, run the command `phonetisaurus train --corpus /home/mbarnig/Downloads/lb-lb/LOD/espeak/g2p.corpus --model /home/mbarnig/Downloads/lb-lb/LOD/espeak/g2p.fst /home/mbarnig/Downloads/lb-lb/LOD/lexicon-LOD-espeak-2.txt` 

9. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.corpus2db --corpus /home/mbarnig/Downloads/lb-lb/LOD/espeak/g2p.corpus --database /home/mbarnig/Downloads/lb-lb/LOD/espeak/lexicon.db` to add the grapheme/phoneme alignments from [g2p.corpus](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/espeak/g2p.corpus) to the lexicon database

10. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.g2p train --corpus /home/mbarnig/Downloads/lb-lb/LOD/espeak/g2p.corpus --output /home/mbarnig/Downloads/lb-lb/LOD/espeak/model.crf`   

### Installation and test
Here are the commands to install the forked gruut project and to run the first tests :  
```   
python3 -m venv GRUUT-LB
source GRUUT-LB/bin/activate
cd GRUUT-LB
git clone https://github.com/mbarnig/gruut-lb.git
cd gruut-lb
pip3 install .
python3 -m gruut --language lb "Moien Lëtzebuerg"
```       
The gruut command is line-oriented, consuming text and producing JSONL.   

![gruut-moien](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/data/lb/archive/gruut-moien.png)

With [jq](https://stedolan.github.io/jq/) we can format the JSONL output from gruut : `python3 -m gruut --language lb "Moien Lëtzebuerg" | jq`   

```  
(GRUUT-LB) mbarnig@mbarnig-MS-7B22:~/GRUUT-LB/gruut-lb$ python3 -m gruut --language lb "Moien Lëtzebuerg" | jq
{
  "idx": 0,
  "text": "Moien Lëtzebuerg",
  "text_with_ws": "Moien Lëtzebuerg",
  "text_spoken": "Moien Lëtzebuerg",
  "par_idx": 0,
  "lang": "lb",
  "voice": "",
  "words": [
    {
      "idx": 0,
      "text": "Moien",
      "text_with_ws": "Moien ",
      "leading_ws": "",
      "trailing_ws": " ",
      "sent_idx": 0,
      "par_idx": 0,
      "lang": "lb",
      "voice": "",
      "pos": null,
      "phonemes": [
        "m",
        "o",
        "j",
        "ə",
        "n"
      ],
      "is_major_break": false,
      "is_minor_break": false,
      "is_punctuation": false,
      "is_break": false,
      "is_spoken": true,
      "pause_before_ms": 0,
      "pause_after_ms": 0,
      "marks_before": null,
      "marks_after": null
    },
    {
      "idx": 1,
      "text": "Lëtzebuerg",
      "text_with_ws": "Lëtzebuerg",
      "leading_ws": "",
      "trailing_ws": "",
      "sent_idx": 0,
      "par_idx": 0,
      "lang": "lb",
      "voice": "",
      "pos": null,
      "phonemes": [
        "l",
        "ə",
        "ʦ",
        "ə",
        "b",
        "uː",
        "ɐ",
        "ɕ"
      ],
      "is_major_break": false,
      "is_minor_break": false,
      "is_punctuation": false,
      "is_break": false,
      "is_spoken": true,
      "pause_before_ms": 0,
      "pause_after_ms": 0,
      "marks_before": null,
      "marks_after": null
    }
  ],
  "pause_before_ms": 0,
  "pause_after_ms": 0,
  "marks_before": null,
  "marks_after": null
} 
```    
Here is the output from test `scripts/test-lang-dirs.sh` :   

```   
...
it-it: ˈunasolaˈliŋɡwaˈnonɛˈmaiabbaˈstant͡sa‖
it-it: ˌʊnasolalˈiŋɡwanonemajabːastˈantsa‖

lb: ɑndɐʦæːɪthunzəɕdənnoʀdvɑntɑndzongəʃtʀidən‖
lb: ˈɑndʁʦˈæːɪthˈunzˈəɕdˈənnˈoʀdvɑntˈɑndˌəzongəʃtʀˈidən‖
Expected ɑndʁʦæːɪthunzəɕdənnoʀdvɑntɑndzongəʃtʀidən but got ɑndʁʦæːɪthunzəɕdənnoʀdvɑntɑndəzongəʃtʀidən

nl: ənˈɛnkələtaːlɪsˈnɔːitɣənux‖
nl: ənˈɛŋkələtˈaːlˈɪsnˈoːjtɣənˈux‖
...
```    
I did the same insertions for the file [scipts/test-lang-packages.sh](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/scripts/test-lang-packages.sh).
  
To create a zip-archive of the Luxembourgish gruut language package in the distribution folder `dist` I run the shell script [zip-models.sh](https://github.com/mbarnig/gruut-lb/blob/l%C3%ABtzebuergesch/scripts/zip-models.sh).
```   
...
running sdist
running egg_info
creating gruut_lang_lb.egg-info
writing gruut_lang_lb.egg-info/PKG-INFO
writing dependency_links to gruut_lang_lb.egg-info/dependency_links.txt
writing top-level names to gruut_lang_lb.egg-info/top_level.txt
writing manifest file 'gruut_lang_lb.egg-info/SOURCES.txt'
reading manifest file 'gruut_lang_lb.egg-info/SOURCES.txt'
writing manifest file 'gruut_lang_lb.egg-info/SOURCES.txt'
running check
creating gruut_lang_lb-2.0.0
creating gruut_lang_lb-2.0.0/gruut_lang_lb
creating gruut_lang_lb-2.0.0/gruut_lang_lb.egg-info
creating gruut_lang_lb-2.0.0/gruut_lang_lb/espeak
creating gruut_lang_lb-2.0.0/gruut_lang_lb/espeak/g2p
creating gruut_lang_lb-2.0.0/gruut_lang_lb/g2p
copying files to gruut_lang_lb-2.0.0...
copying README.md -> gruut_lang_lb-2.0.0
copying setup.py -> gruut_lang_lb-2.0.0
copying gruut_lang_lb/VERSION -> gruut_lang_lb-2.0.0/gruut_lang_lb
copying gruut_lang_lb/__init__.py -> gruut_lang_lb-2.0.0/gruut_lang_lb
copying gruut_lang_lb/lexicon.db -> gruut_lang_lb-2.0.0/gruut_lang_lb
copying gruut_lang_lb.egg-info/PKG-INFO -> gruut_lang_lb-2.0.0/gruut_lang_lb.egg-info
copying gruut_lang_lb.egg-info/SOURCES.txt -> gruut_lang_lb-2.0.0/gruut_lang_lb.egg-info
copying gruut_lang_lb.egg-info/dependency_links.txt -> gruut_lang_lb-2.0.0/gruut_lang_lb.egg-info
copying gruut_lang_lb.egg-info/top_level.txt -> gruut_lang_lb-2.0.0/gruut_lang_lb.egg-info
copying gruut_lang_lb/espeak/lexicon.db -> gruut_lang_lb-2.0.0/gruut_lang_lb/espeak
copying gruut_lang_lb/espeak/g2p/model.crf -> gruut_lang_lb-2.0.0/gruut_lang_lb/espeak/g2p
copying gruut_lang_lb/g2p/model.crf -> gruut_lang_lb-2.0.0/gruut_lang_lb/g2p
Writing gruut_lang_lb-2.0.0/setup.cfg
creating dist
Creating tar archive
removing 'gruut_lang_lb-2.0.0' (and everything under it)
/home/mbarnig/GRUUT-LB/gruut-lb/gruut-lang-lb
...
```   