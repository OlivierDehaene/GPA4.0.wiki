## Installation
```
# Clone the repository
git clone https://github.com/OlivierDehaene/word2phonetic

# Install the w2p package and its dependencies
cd word2phonetic
pip install -e .
```

## Dataset preparation
Your dataset needs to be a csv format file with one word and its phonology translation per line. By default the csv separator is set to ";".

### Multiple char phonemes
If the phonology translation is encoded with more than one character phonemes (for example, in the CMUDict: phonetic;F AH N EH T IH K whereas in Manulex:phonème;fonEm), you first need to create a vocabulary file for your dataset. By default the phonology separator is " ".
```
DATA_DIR=$HOME/w2p/data
mkdir -p $DATA_DIR

w2p-create_vocab
  --dataset_path=path \
  --output_dir=$DATA_DIR
```

### Dataset spliting
By default, the test size is 25%. The Tensor2Tensor library will automatically create a 7.5% validation set later on.
```
w2p-train_test_split
  --dataset_path=path \
  --output_dir=$DATA_DIR
```

## Train
By default, w2p builds a char based neural translation model. If your phonology is encoded with more than one char, use word_to_phonetic_vocab instead.
```
TRAIN_DIR=$HOME/w2p/checkpoints
mkdir -p $TRAIN_DIR

# *  If you run out of memory, add --hparams='batch_size=1024'.
# *  If you have a multiple char phonology, add --problem='word_to_phonetic_vocab'
w2p-train # a simple t2t-trainer wrapper with w2p default settings
  --data_dir=$DATA_DIR \
  --output_dir=$TRAIN_DIR 
```

## Decode
Your file should have one word per line. Creates a csv formated file with word,phonology,alignement.
```
DECODE_FILE=./decode_this.txt
echo "Hello" >> $DECODE_FILE
echo "world" >> $DECODE_FILE

w2p-decoder 
  --model_dir=$TRAIN_DIR \
  --data_dir=$DATA_DIR \
  --decode_from_file=$DECODE_FILE \
  --decode_to_file=phonology_gpmatch.csv

  
# See the phonology translation and the grapheme-phoneme alignement
cat phonology_gpmatch.csv
```

## Evaluate
Evaluates the phonology translation using Word Error Rate (WER) and Phoneme Error Rate (PER).
```
w2p-evaluate
  --model_dir=$TRAIN_DIR \
  --data_dir=$DATA_DIR \
  --data=$DATA_DIR/test_dataset.csv 
```

## Statistics
Finds all grapheme-phoneme combinaison in a given file, their frequency, their grapheme consistency and phoneme consistency.
```
w2p-stats
  --model_dir=$TRAIN_DIR \
  --data_dir=$DATA_DIR \
  --data=$DATA_DIR/test_dataset.csv 
```
