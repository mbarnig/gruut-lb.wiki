## Welcome to the gruut-lb wiki!

Here is the description how Luxembourgish is added as additional language in rhasspy/gruut.

I modified the following files :   
* gruut/const.py
* gruut/lang.py
* README.md

I added the following files :  
* gruut-lang-lb/LANGUAGE 
* gruut-lang-lb/README.md
* grutt-lang-lb/VERSION
* gruut-lang-lb/setup.py
* gruut-lang-lb/gruut_lang_lb/lexicon.db
* gruut-lang-lb/gruut_lang_lb/g2p/model.crf
* gruut-lang-lb/gruut_lang_lb/espeak/lexicon.db
* gruut-lang-lb/gruut_lang_lb/espeak/g2p/model.crf
* data/lb/phonemes.txt
* data/lb/language.yml

For future reference I saved also the following files :  
* data/lb/ipa/g2p.corpus
* data/lb/ipa/g2p.fst
* data/lb/ipa/lexicon_nonaligned.db
* data/lb/espeak/g2p.corpus
* data/lb/epseak/g2p.fst
* data/lb/espeak/lexicon_nonaligned.db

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
    return TextProcessorSettings(lang="lb_LU", **settings_args)
```   
### README.md
In the chapter `Supported Languages` I added the line `Luxembourgish (lb)`  

### gruut-lang-lb/LANGUAGE
The file [gruut-lang-lb/LANGUAGE](https://github.com/mbarnig/gruut-lb/blob/lëtzebuergesch/gruut-lang-lb/LANGUAGE) contains one statement : `lb Lëtzebuergesch`  

### gruut-lang-lb/README.md
Here is the content of the [gruut-lang-lb/README.m](https://github.com/mbarnig/gruut-lb/blob/lëtzebuergesch/gruut-lang-lb/README.md) file : `Language-specific files for Luxembourgish (lb) in gruut`  

### gruut-lang-lb/setup.py

 

### model.crf creation for IPA lexicon

1. replace the pipe / | / in file [lexicon-LOD-gruut-pipe.txt]() with [space] to create the file [lexicon-LOD-ipa.txt]()

2. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.lexicon2db --casing lower --lexicon /home/mbarnig/Downloads/lb-lb/LOD/lexicon-LOD-ipa.txt --database /home/mbarnig/Downloads/lb-lb/LOD/ipa/lexicon.db`

3. in folder `PHONETISAURUS/phonetisaurus-pypi`, run the command `phonetisaurus train --corpus /home/mbarnig/Downloads/lb-lb/LOD/ipa/g2p.corpus --model /home/mbarnig/Downloads/lb-lb/LOD/ipa/g2p.fst /home/mbarnig/Downloads/lb-lb/LOD/lexicon-LOD-ipa.txt` 

4. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.corpus2db --corpus /home/mbarnig/Downloads/lb-lb/LOD/ipa/g2p.corpus --database /home/mbarnig/Downloads/lb-lb/LOD/ipa/lexicon.db` to add the grapheme/phoneme alignments from g2p.corpus to the lexicon database

5. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.g2p train --corpus /home/mbarnig/Downloads/lb-lb/LOD/ipa/g2p.corpus --output /home/mbarnig/Downloads/lb-lb/LOD/ipa/model.crf`  

### model.crf creation for eSpeak lexicon

6. replace the pipe / | / in file [lexicon-LOD-espeak-pipe.txt]() with [space] to create the file [lexicon-LOD-espeak.txt]() or use the script [espeak-lexicon-lb.sh]() to create the file [lexicon-LOD-espeak-2.txt]() :      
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

9. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.corpus2db --corpus /home/mbarnig/Downloads/lb-lb/LOD/espeak/g2p.corpus --database /home/mbarnig/Downloads/lb-lb/LOD/espeak/lexicon.db` to add the grapheme/phoneme alignments from g2p.corpus to the lexicon database

10. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.g2p train --corpus /home/mbarnig/Downloads/lb-lb/LOD/espeak/g2p.corpus --output /home/mbarnig/Downloads/lb-lb/LOD/espeak/model.crf`   

