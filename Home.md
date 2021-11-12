## Welcome to the gruut-lb wiki!

Here is the description how Luxembourgish is added as additional language in rhasspy/gruut.

### model.crf creation for IPA lexicon

1. replace the pipe / | / in file [lexicon-LOD-gruut-pipe.txt]() with [space] to create the file [lexicon-LOD-ipa.txt]()

2. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.lexicon2db --casing lower --lexicon gruut-lang-lb/ipa-input/lexicon-LOD-ipa.txt --database gruut-lang-lb/gruut_lang_lb/lexicon.db`

3. in folder `PHONETISAURUS/phonetisaurus-pypi`, run the command `phonetisaurus train --corpus /home/mbarnig/GRUUT/gruut/gruut-lang-lb/ipa-input/g2p.corpus --model /home/mbarnig/GRUUT/gruut/gruut-lang-lb/ipa-input/g2p.fst /home/mbarnig/GRUUT/gruut/gruut-lang-lb/ipa-input/lexicon-LOD-ipa.txt` 

4. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.g2p train --corpus gruut-lang-lb/ipa-input/g2p.corpus --output gruut-lang-lb/gruut_lang_lb/g2p/model.crf`  

### model.crf creation for eSpeak lexicon

5. replace the pipe / | / in file [lexicon-LOD-espeak-pipe.txt]() with [space] to create the file [lexicon-LOD-espeak.txt]() or use the script [espeak-lexicon-lb.sh]() to create the file [lexicon-LOD-espeak-2.txt]() :      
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

6. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.lexicon2db --casing lower --lexicon /home/mbarnig/Downloads/lb-lb/LOD/lexicon-LOD-espeak-2.txt --database /home/mbarnig/Downloads/lb-lb/LOD/espeak/lexicon.db`

7. in folder `PHONETISAURUS/phonetisaurus-pypi`, run the command `phonetisaurus train --corpus /home/mbarnig/Downloads/lb-lb/LOD/espeak/g2p.corpus --model /home/mbarnig/Downloads/lb-lb/LOD/espeak/g2p.fst /home/mbarnig/Downloads/lb-lb/LOD/lexicon-LOD-espeak-2.txt` 

8. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.corpus2db --corpus /home/mbarnig/Downloads/lb-lb/LOD/espeak/g2p.corpus --database /home/mbarnig/Downloads/lb-lb/LOD/espeak/lexicon.db` to add the grapheme/phoneme alignments from g2p.corpus to the lexicon database

9. in folder `GRUUT/gruut/`, run the command `python3 -m gruut.g2p train --corpus /home/mbarnig/Downloads/lb-lb/LOD/espeak/g2p.corpus --output g/home/mbarnig/Downloads/lb-lb/LOD/espeak/model.crf`   

