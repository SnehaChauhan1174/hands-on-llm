## embeddings 
what really an embedding represent
Embeddings attempt to capture meaning by representing the properties of words.

Embeddings are tremendously helpful as they allow us to measure the semantic similarity between two words. Using various distance metrics, we can judge how close one word is to another. if
we were to compress these embeddings into a two-dimensional representation, you would notice that words with similar meaning tend to be closer. 

## types of embeddings
- __word mebeddings__
- __sentence embeddings__
  word2vec generates embeddings for words only

> embeddings can be created for different types of inputs
>Unlike a standard neural network that only processes the current input, an RNN processes data one element at a time and carries a memory (hidden state) from previous elements, allowing it to understand sequences such as sentences.

An RNN computes
```Output = f(Current Input, Previous Memory)```
or
```Hidden_t = f(Input_t, Hidden_(t−1))```
where
Inputₜ = current word
Hiddenₜ₋₁ = memory from previous words
However, they had a major limitation: as sequences became long, they struggled to retain information from far back in the sequence (the vanishing/exploding gradient problem). This led to improved variants like LSTMs and GRUs, and eventually to Transformers, which can access all words in a sequence directly instead of relying on a single evolving memory.

**each step is autoregressive** -- when generating the next word, architecture needs to consume all previously generated words

now in RNNs, at each step the hidden state being calculated and just like when we will reach at last embedding 
that last state will be given to decoder to generate the translated sentence 
now this works well for small senetenes, this is called context embedding as it contains kindof whole information of prvious states
now this context embedding or final hidden state has a fixed size like 512 now what is senetcne was too long to contain in final state
means Everything has to fit into one vector.
The context embedding in this architecture is simply the encoder's final hidden state:
```
h0
 ↓
"I"      → h1
 ↓
"love"   → h2
 ↓
"llamas" → h3  ← Context embedding
```

The hope is that h3 contains enough information about the entire sentence for the decoder to reconstruct it in another language. This worked reasonably well for short sentences, but as sentences became longer, forcing all information into a single vector became a major bottleneck. That limitation motivated the introduction of attention, and later Transformers, which avoid compressing the entire sentence into one fixed-size vector.

## now what happens in transformer:
After passing through self-attention layers, each word gets a new contextual representation
So the encoder output is a matrix, not a single vector
If there are 10 words and the hidden size is 768:

Encoder output
10 × 768
instead of
1 × 768

### Then how does the decoder translate?
Suppose it is generating
```Ik```
The decoder asks:
"Which input words are most useful for producing this word?"
Attention may assign weights like
| Word   | Attention |
| ------ | --------: |
| I      |      0.90 |
| love   |      0.05 |
| llamas |      0.02 |
| others |      0.03 |
```
Sentence
      ↓
Encoder
      ↓
Word1 representation
Word2 representation
Word3 representation
...
WordN representation
      ↓
Decoder attends to whichever ones it needs
```
The Transformer does not have one single context embedding for the sentence (at least not in the original encoder-decoder architecture).

Instead, it has one contextual embedding per token:
```
I        → z1
love     → z2
llamas   → z3
```
Each zi is called a __contextual embedding__ because it represents that word after considering the entire sentence.
For example, after __self-attention__:
z1 represents "I" in the context of "love llamas".
z2 represents "love" in the context of "I" and "llamas".
z3 represents "llamas" in the context of "I love".
So every word gets its own context-aware vector instead of compressing everything into one fixed-size vector.



