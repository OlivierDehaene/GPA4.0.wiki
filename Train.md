## Installation
```
# Clone the repository
git clone https://github.com/OlivierDehaene/GPA4.0

# Install the gpa package and its dependencies
cd GPA4.0
pip install -e .
```

## Dataset preparation
Your dataset needs to be a csv format file with one word and its phonology translation per line. By default the csv separator is set to "," and the phonology is separated every char. 

### Vocabulary
You first need to create a vocabulary file for your dataset.
```
DATA_DIR=$HOME/gpa/data
mkdir -p $DATA_DIR

gpa-create_vocab \
  --dataset_path=path \
  --output_dir=$DATA_DIR
```

### Dataset spliting
By default, the test size is 25%. The Tensor2Tensor library will automatically create a 7.5% validation set later on.
```
gpa-train_test_split \
  --dataset_path=path \
  --output_dir=$DATA_DIR
```

## Train
```
TRAIN_DIR=$HOME/gpa/checkpoints
mkdir -p $TRAIN_DIR

# *  If you run out of memory, add --hparams='batch_size=1024'.

# a simple t2t-trainer wrapper with gpa default settings
gpa-train \ 
  --data_dir=$DATA_DIR \
  --output_dir=$TRAIN_DIR 
```

## Decode
Your file should have one word per line. Creates a csv formated file with word,phonology,alignement. You can provide a GpProg csv file to add lessons.
```
DECODE_FILE=./decode_this.txt
echo "Hello" >> $DECODE_FILE
echo "world" >> $DECODE_FILE

# *  If you have a gpProg.csv, add --gp_prog=path_to_prog.
gpa-decoder \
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
gpa-evaluate \
  --model_dir=$TRAIN_DIR \
  --data_dir=$DATA_DIR \
  --data=$DATA_DIR/test_dataset.csv 
```

## Statistics
Finds all grapheme-phoneme combinaison in a given file, their frequency, their grapheme consistency and phoneme consistency.
```
gpa-stats \
  --model_dir=$TRAIN_DIR \
  --data_dir=$DATA_DIR \
  --data=$DATA_DIR/dataset.csv \
  --output_dir=$DATA_DIR
```
