## Introduction

[Word2Phonetic](https://github.com/OlivierDehaene/word2phonetic), or
[w2p](https://github.com/OlivierDehaene/word2phonetic) is a submodule developed for the [Tensor2Tensor](https://github.com/tensorflow/tensor2tensor) library. 
It provides an easy to use grapheme-phoneme alignement tool for any given language.

## Methodology

W2p builds on [JOINTLY LEARNING TO ALIGN AND CONVERT GRAPHEMES TO PHONEMES
WITH NEURAL ATTENTION MODELS](https://arxiv.org/pdf/1610.06540.pdf) and [ATTENTION IS ALL YOU NEED](https://arxiv.org/pdf/1706.03762.pdf), using the Tensor2Tensor Transformer model to provide state of the art phonology translation, relying on its intern encoder self-attention and encoder-decoder attention to create a likely grapheme-phoneme alignement for any given corpus.

