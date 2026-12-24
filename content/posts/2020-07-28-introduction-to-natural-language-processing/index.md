+++
title = "Introduction to Natural Language Processing"
date = "2020-07-28T17:40:11-04:00"
draft = false
author = "Sebastian Castro"
description = "A high-level overview of Natural Language Processing (NLP), with a focus on rule-based and statistical (machine learning) systems for understanding text."
summary = "A high-level overview of Natural Language Processing (NLP), with a focus on rule-based and statistical (machine learning) systems for understanding text."
categories = ["Artificial Intelligence", "Machine Learning"]
tags = ["Natural Language Processing", "nlp", "nlu"]
thumbnail = "nlp_banner.png"
featureImage = "nlp_banner.png"
url = "2020/07/28/introduction-to-natural-language-processing"
+++

In this post I will introduce Natural Language Processing (NLP) at a high level.

This is adapted from a presentation I created for [RoboCup@Home Education](https://www.robocupathomeedu.org/learn/online-classroom) -- a great initiative I began supporting a few years ago thanks to my former job at MathWorks.

If reading long blog posts is not your style, you can find the [video](https://youtu.be/r1TLHEIz_FU) below and access my [GitHub repo](https://github.com/sea-bass/intro-nlp) for the code and slides.

{{< youtube r1TLHEIz_FU >}}

---

## What is NLP?

NLP is a branch of artificial intelligence dealing with communication between humans and artificially intelligent agents.
Since this is foremost a robotics blog, let's suppose our agent is a robot.

The "natural" part refers to how we communicate with the robot -- in an ideal world, we would interact with robots exactly the same way we would communicate with humans.
In contrast, "unnatural" languages might be a programming language that lets us send commands or monitor sensor values, or a monitor with messages, graphs, and blinking lights that would let us interpret the robot's status.
Basically, you need some expertise with that particular system to be productive, whereas with natural language *anyone* could interact with the robot.
I think this is the main motivation for NLP in robotics.

Communication is *verbal* and *non-verbal*, and technology exists to deal with both.
Let's simplify the problem by assuming that our robot will strictly deal with verbal communication.
We can therefore break down a communication problem into the following steps:

- **Speech Recognition:** Processing raw audio from a human into a verbal representation (words)
- **Natural Language Understanding (NLU):** Extracting information, or meaning, from words.
- **Natural Language Generation / Text-To-Speech (TTS):** Synthesizing words and/or audio to play back to a human.

{{< image src="nlp_overview.png" >}}
Diagram of a typical NLP system.<br>*Icons made by [Freepik](https://www.flaticon.com/authors/freepik) from [www.flaticon.com](https://www.flaticon.com/)*
{{< /image >}}

To say a bit more about nonverbal communication: Imagine that a robot could interpret the state of a human directly from audio or from other modalities like vision.
If the human has their arms crossed, is frowning, and/or is speaking in a harsh tone, this may imply they are angry regardless of the words being spoken (which could actually be contradictory).
Similarly, a robot could infer that the appropriate reaction to an angry person is to synthesize a response that is calming or apologetic, as might be the case for a service robot.
In a different application where the robot assumes a less subservient role, it may instead "take offense" and scold the human for being rude.
Communication is complicated and robots don't make it any less so.

NLP, like most other branches of AI, can consist of a combination of *rule-based* and *statistical* components.
Rule-based systems require manually programmed instructions whereas statistical systems learn a model from data.
These have their advantages and disadvantages, which we will discuss throughout the rest of this post.

---

## Rule-Based NLP

Rule-based systems are constructed manually, meaning a programmer must put together a known set of rules, knowledge, and logic to process language.
This has the advantage of being completely deterministic and interpretable -- unless we introduced a bug in implementation, we know the exact output the system will produce given an input.
However, language is imperfect, fluid, and can have more exceptions than rules... so it's extremely time-consuming for these types of systems to generalize to all the scenarios one might expect in natural conversation (i.e., infinite scenarios).
Thus, encoding rules is most often practical for simple, constrained cases and not so much for general-purpose communication.

One of the most famous rule-based systems is [Cyc](https://www.cyc.com/), which has taken developers a tremendous amount of time and effort to build a knowledge base and rule set.
For a quick introduction (and marketing pitch) to Cyc, check out [this video](https://youtu.be/J_dK24FW548).

Some of the simplest rule-based methods for processing text might accept text that goes through a pipeline similar to the one in the diagram below.
In this example, suppose we want a robot to respond to various types of commands involving fruit.
After some basic preprocessing of the text, we can match *keywords* in the sentence to a knowledge base of known fruits (e.g., apple) and actions to perform on those fruits (e.g., get).
In most languages, there are several words to describe the same action, so we can encode some robustness to our system by also maintaining synonyms in our knowledge base (e.g., bring, fetch) -- or even anticipating common mistakes (e.g., birng).

Building a basic rule-based system can be relatively easy and effective for highly focused tasks -- and you can do this more or less with core functionality in any programming language.
However, I hope you can see that maintaining these systems can become a tremendous effort for any sufficiently complex task -- something that the Cyc developers claim to have been tending to for 30 years!

{{< image src="rule_based_nlp.png" >}}
Sample rule-based system that performs keyword matching against a knowledge base to produce outputs given an input text command.
This output could then be synthesized into a plan for a robot to carry out in simulation or in the real world.
{{< /image >}}

The more popular (and admittedly more interesting) body of rule-based NLP deals with applying linguistics to computational problems.
There are many standard tools -- most notably [NLTK](http://www.nltk.org/) and [spaCy](https://spacy.io/) in Python -- to perform these kinds of tasks.
Following the example pipeline in the diagram below, we can extract some common themes:

1.  **Preprocessing:** The conversion of a *document* of raw text to a list of *sentences*, each of which is split into a list of *tokens* (typically words and punctuation).
2.  **Part-of-speech (POS) tagging:** A common step in various NLP applications.
    Tagging sentences with their parts of speech can help a system extract context from a sentence.
    Refer to [this page](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html) to understand what POS tags such as "DT", "NN", and "VB" mean.
    Spoiler alert: POS tagging is typically *not* rule-based!
3.  **Extracting information:** Once each token in a sentence has been tagged, we can apply a *[grammar](https://www.cs.upc.edu/~gatius/mai-ihlp/syntax2018.pdf)* to break the sentence into higher-level elements such as phrases -- e.g. noun phrases or verb phrases.
    Grouping related elements of a sentence and forming a parse tree, AI systems can more easily extract useful information such as "what is the subject/object?" (*named entity recognition*) or "what does 'it' refer to in the third sentence?" (*coreference resolution*).

{{< image src="grammar_nlp.png" >}}
Sample NLP pipeline based on linguistics -- pay specific attention to part-of-speech tagging (typically NOT rule-based) and then chunking based on grammar (typically rule-based).<br>Source <https://www.nltk.org/book/ch07.html>
{{< /image >}}

You can learn more about this example from [Chapter 7 of the NLTK book](https://www.nltk.org/book/ch07.html).
Let me also reiterate that some parts of this system are not rule-based -- namely the part-of-speech (POS) tagging, which is incredibly difficult to do with rules and is today almost uniformly done using statistical approaches learned from data ([see why at this link](https://www.tutorialspoint.com/natural_language_processing/natural_language_processing_part_of_speech_tagging.htm)).
This leads us into the next section on statistical NLP.

---

## Statistical NLP

I've hopefully made it clear by now that language is messy.
This makes rule-based systems notoriously brittle especially if you expect them to deploy them around the world, where users are expected to bring with them a huge set of linguistic idiosyncrasies (for example, using big words for no reason).

The solution that has changed NLP over the last few decades is to use statistics -- in other words, instead of directly engineering and implementing rules, have the AI system learn its own internal model given a massive *corpus\** of data.
Machine learning today is at the core of modern NLP in all its forms: *unsupervised*, *supervised*, and *reinforcement learning*.

> *\** Corpus (plural: corpora) is Latin for "body"  
> ...as in, "a body of text".

Such models, of course, deal with numeric data and not raw text or speech.
Much of this section will be devoted to answering the question: *how do we encode a sentence to plug into machine learning models?*

{{< image src="nlp_unsupervised.png" >}}
Unsupervised Learning: Extracting patterns and/or structure from unlabeled data.
{{< /image >}}

{{< image src="nlp_supervised.png" >}}
Supervised Learning: Learning from labeled data to make predictions about new data.
{{< /image >}}

{{< image src="nlp_reinforcement.png" >}}
Reinforcement Learning: Interacting with an environment to learn actions that maximize the reward of taking future actions.
{{< /image >}}

### Traditional Methods: Before Deep Learning

Recall that much of practical machine learning is making sure that features extracted from the physical world are meaningful for a statistical model.
Here I will try to summarize the approaches historically used to get features from text.
Near the end of the post I will say a little about speech as well.

**One-hot encoding:** This is a simple concept -- suppose your dataset consists of 10 distinct words.
Our feature vector can then be a 10-dimensional vector, where each element is *0* if the word is not in the sentence and *1* if the word is in the sentence.
Of course, real vocabularies are much bigger than 10 words, so this often leads to sparse feature vectors which can be challenging for machine learning.
It also doesn't take into account the ordering (unless you roll each word out as a sequence) or the word counts in a sentence.

{{< image src="one_hot_encoding_1.png" >}}
Suppose we have the following toy vocabulary containing 6 words...
{{< /image >}}

{{< image src="one_hot_encoding_2.png" >}}
The sentence "the big apple" could be encoded as a 6-by-3 sequence, or as a single 6-element vector.
{{< /image >}}

{{< image src="one_hot_encoding_3.png" >}}
The sentence "a big red dog" could be encoded as a 6-by-4 sequence, or as a single 6-element vector.
{{< /image >}}

**Bag of Words:** This approach is similar to one-hot encoding except that the feature vector how handles *word counts* as well.
For example, in the sentence "the dog in the park", the feature vector element corresponding to the word "the" would actually have a value of 2 instead of 1.
Bag of words encoding has a few extra techniques named **Tf-Idf** which can also help with learning compared to one-hot encoding, which are explained in the slideshow below and in [this Datacamp post by Avinash Navlani](https://www.datacamp.com/community/tutorials/text-analytics-beginners-nltk).

{{< image src="bag_of_words_1.png" >}}
"Plain vanilla" bag of words representation for a simple dataset consisting of 3 documents.
{{< /image >}}

{{< image src="bag_of_words_2.png" >}}
The same dataset with Tf-Idf weighting.
Tf and Idf weighting helps to address words that are more or less common across the whole dataset and across documents, respectively.
{{< /image >}}

**n-grams:** One-hot encoding and/or bag-of-words does not necessarily have to operate on words -- you could do this with lower-level features like characters, or higher-level features like sequences of words.
Imagine that instead of assigning a unique feature dimension to each word, you did this for every pair or triplet of consecutive words.
These are known as *bigrams* and *trigrams*, respectively, and belong to a general class of *n-grams* for various values of n (trivially, 1-grams are just individual words).
This type of encoding has been shown to help with learning because it honors the context in which words appear, but has the problem of being even more data-hungry because it's more difficult to get a dataset that contains a diversity of n-grams vs. individual words.
As with anything in AI, there is [no free lunch](https://en.wikipedia.org/wiki/No_free_lunch_theorem).

In fact, clever uses of n-grams were the state-of-the art in text encoding, especially for sequence-based tasks like machine translation and text summarization.
This was before deep learning based approaches took over in more recent years.

{{< image src="n_grams_1.png" >}}
n-grams (for n=1, 2, and 3) extracted from a sample sentence.
Instead of individual words (or 1-grams), we can use n-grams to build a one-hot or bag of words encoding for our favorite machine learning models.
{{< /image >}}

**Unsupervised learning:** On its own, unsupervised learning is used extract patterns from unlabeled data.
However, unsupervised learning can also help us extract compressed feature representations from unlabeled data that are suitable inputs for supervised learning.
Methods like *[principal component analysis (PCA)](https://setosa.io/ev/principal-component-analysis/)* or *[topic modeling](https://www.machinelearningplus.com/nlp/topic-modeling-visualization-how-to-present-results-lda-models/)* are common in this space.

{{< image src="unsupervised_nlp.png" >}}
Topic modeling, which is an example of unsupervised learning for text.<br>Source: <https://www.machinelearningplus.com/nlp/topic-modeling-visualization-how-to-present-results-lda-models/>
{{< /image >}}

Regardless of how you choose to encode your text, once you have a numerical representation for your text data you can train any type of model.
Tools like [scikit-learn](https://scikit-learn.org/stable/) in Python are helpful both for building the feature vectors and iterating through a variety of model types and training parameters (i.e., the "fun" part of machine learning).

### Modern Methods: After Deep Learning

It took a lot of brain power to come up with smart ways to encode text into numerical representations for use with statistical models like [Support Vector Machines (SVMs)](https://scikit-learn.org/stable/modules/svm.html), but the field has evolved to tackle more complex problems that require more complex solutions.
Here are the main issues with the "old school" of machine learning for NLP:

1.  **Hand-engineered features are inefficient.**
2.  **Long and/or variable-sized sequences are challenging.**
3.  **Representational capacity of “shallow” models is limited.**

This is where we get into the time period that neural networks took the world by storm.
Deep learning has been effective in NLP for two main uses:

- **Extracting lower-dimensional, dense embeddings** from text representations
- **Using novel model structures** that can deal with long and/or variable-length text sequences, and have massive representational capacity

#### Word Embeddings

Many the text feature vector representations we discussed requires one extra dimension for each word / n-gram in the vocabulary.
This means that feature vectors are *sparse*: that is, a typical sentence will have few nonzero elements.

Also, each word / n-gram is treated independently -- the feature vector for e.g. “the big dog walks” vs. “the large hound walked” would look completely different and it's up to our model to learn from data that these sentences mean almost the same thing... as well as learning whatever other problem we want the model to solve.

> Learning text embeddings solves Issue \#1: Hand-engineered features are inefficient.

The key principle here is splitting up the problem into two parts: First, we encode these giant word feature vectors, into a lower-dimensional, dense representation -- also known as an *embedding*.
Then, we use these embeddings as the input to our task-specific model.

Typically, this is done using supervised learning techniques that learn to predict words from their neighboring context.
After training, we pull out the "encoder" part of the network and use it as the starting point for training a bigger model that solves our desired task.

There are many types of word embeddings, which roughly fall into two categories.

- Embedding single words -- e.g., [Word2Vec](https://code.google.com/archive/p/word2vec/), [GloVe](https://nlp.stanford.edu/projects/glove/), [FastText](https://fasttext.cc/)
- Embedding word sequences -- e.g., [InferSent](https://research.fb.com/downloads/infersent/), [ELMo](https://allennlp.org/elmo)

{{< image src="word2vec-skip-gram.png" >}}
Skip-gram model in Word2Vec.
Source https://lilianweng.github.io/lil-log/2017/10/15/learning-word-embedding.html
{{< /image >}}

{{< image src="word2vec-cbow.png" >}}
Continuous bag of words (CBOW) model in Word2Vec.
Source https://lilianweng.github.io/lil-log/2017/10/15/learning-word-embedding.html
{{< /image >}}

Many of the models below come with open, pretrained versions that we can use for research or practice.
I have personally used the [GloVe embeddings](https://nlp.stanford.edu/projects/glove/) from Stanford in some of my work on NLP for service robotics.
For an introduction to working with the GloVe embeddings, check out [my example on GitHub](https://github.com/sea-bass/intro-nlp/blob/main/examples/deep_learning/word_embeddings.ipynb).
Lilian Weng from OpenAI also has a [great blog post](https://lilianweng.github.io/lil-log/2017/10/15/learning-word-embedding.html) talking generally about text embeddings.

{{< image src="glove_embeddings.png" >}}
Visualization of [GloVe embeddings](https://nlp.stanford.edu/projects/glove/) showing similar words appearing near each other.
{{< /image >}}

One final note: **Learned embeddings do not have to be word embeddings**, though they are the most common.
You can also embed characters, [phonemes](https://en.wikipedia.org/wiki/Phoneme), entire sentences, or really any other subdivision of text you can put through a machine learning model.

#### Neural Networks in NLP

Regardless of the features we use to encode our text, the simplest type of deep neural network -- a *multi-layer perceptron*, or *fully connected network* -- can often outperform some of the traditional models like [logistic regression](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression).
This is because multiple layers with nonlinear activation functions in between, plus the sheer number of learnable parameters in neural networks, can add more representational power at the expense of requiring much more data (again, no free lunch).

> Deep neural networks solve Issue \#2: Representational capacity of “shallow” models is limited.

Many traditional models accept fixed-size data, which is why we collapsed sequences into a single vector that ignored the order of words (except n-grams, which kept some of that order around for short windows).
But, n-grams are impractical beyond 4- or 5-grams because of combinatorial explosion on the feature vector size and the size of training data required to get good coverage of possible n-grams.

Word embeddings (or other similar text embeddings) get around the dimensionality issue, but not so much the variable-length issue.
Unsurprisingly, natural language is full of variable-length sequences, so this was a big breakthrough that novel neural network architectures could handle.
Namely, these are *convolutional neural networks (CNNs)* and *recurrent neural networks (RNNs)*.

> Deep neural networks solve Issue \#3: Long and/or variable-sized sequences are challenging.

Specifically, RNNs were the state-of-the-art for NLP until around 2017.
RNNs consist of individual recurrent units that share parameters, and can thus be chained to any length to handle sequences over time that have different lengths -- and similarly, can be trained using *backpropagation through time*.
In our case, we're mostly dealing with variable-length sequences of word embedding vectors that must perform some output, such as classification or sequence generation.
Go through the images below for some examples, or for more detail check out [Andrej Karpathy's blog post](http://karpathy.github.io/2015/05/21/rnn-effectiveness/).

{{< image src="rnn-unrolled.png" >}}
Unrolled RNN, where "x" is the input and "h" is the hidden state at each sequence index.
Source https://colah.github.io/posts/2015-08-Understanding-LSTMs/
{{< /image >}}

{{< image src="rnn_types.jpeg" >}}
RNNs can be used in many configurations to solve different tasks.
Source http://karpathy.github.io/2015/05/21/rnn-effectiveness/
{{< /image >}}

{{< image src="rnn_classification.png" >}}
RNN for text clasification.
Source https://www.oreilly.com/library/view/neural-networks-and/9781492037354/ch04.html
{{< /image >}}

{{< image src="rnn_seq_to_seq.png" >}}
RNN for sequence-to-sequence (seq-to-seq) tasks like machine translation.
Source https://www.oreilly.com/library/view/neural-networks-and/9781492037354/ch04.html
{{< /image >}}

RNNs in their plain "vanilla" forms still have their own issues in dealing with long sequences of text, but many enhancements over the years sought to deal with these issues.
Some important ones used often in practice are:

1.  **Long-Short Term Memory (LSTM) units:** Vanilla RNNs suffer from the problem of *vanishing and exploding gradients* over long sequences, which makes them difficult to train.
    Clever types of recurrent units such as LSTMs and Gated Recurrent Units (GRUs) have helped with this.
    I like [this blog post](https://colah.github.io/posts/2015-08-Understanding-LSTMs/) as an introduction to LSTMs.
2.  **Bidirectional RNNs:** Regular RNNs go through a sequence in one direction (typically the forward direction).
    If you have access to the full input sequence ahead of time, it can help to chain two RNNs together -- one passing forward and one passing backward through the sequence.
3.  **Attention mechanisms:** It can be challenging for a network to "remember" what happened earlier in its final encoding of the entire sequence, especially if that sequence is long.
    Even though LSTMs and bidirectional RNNs can address this to some extent, it's far from perfect.
    Attention mechanisms augment RNNs with more learnable weights that perform some operation on the hidden states which mathematically create "shortcuts" from earlier content in the sequence to the output of the encoder (much like [ResNets](https://arxiv.org/abs/1512.03385) did for CNNs in computer vision).
    In the official machine learning jargon, these models can "attend" to specific context along the sequence by assigning higher weights to things that have been learned to have significant impact.
    [Lilian Weng's blog](https://lilianweng.github.io/lil-log/2018/06/24/attention-attention.html) comes through yet again with great learning resources.

Unsurprisingly, all of the tweaks above have one common theme: More representational power at the expense of a bigger model with more learnable parameters.
Have I said "no free lunch" already?

Attention in particular was shown to be extremely successful at helping to learn (and retain) context for longer sequences.
It was so succesful, in fact, that scientists at Google Brain published a paper in [2017 titled "Attention Is All You Need"](https://arxiv.org/abs/1706.03762) which introduced the **Transformer** network architecture.

Transformers are exclusively based on attention mechanisms -- so no recurrent elements -- with the exception of one "hack" which is to track on a positional encoding input to give the network *some* spatial information about the text.
On the plus side, Transformers are highly parallelizable for training, which is harder for RNNs since outputs depend on previous inputs.
However, Transformers are massive networks which means they are compute-hungry in every aspect.
Yet another tradeoff!

{{< image src="transformer_architecture.png" >}}
Transformer network architecture.
Source <https://arxiv.org/abs/1706.03762>
{{< /image >}}

Today, most state-of-the-art results on NLP benchmarks come from some flavor of Transformer network -- one of the most recent being [OpenAI's GPT-3](https://arxiv.org/abs/2005.14165).
A fantastic resource to learn more about Transformer networks is [Jay Alammar's blog post "The Illustrated Transformer"](http://jalammar.github.io/illustrated-transformer/).

If you're left yearning for more information on state-of-the-art applications of deep learning in NLP, I would strongly encourage going to [nlpoverview.com](https://nlpoverview.com/index.html).

As far as software tools, [PyTorch](https://pytorch.org/) and [TensorFlow](https://www.tensorflow.org/) dominate this space.
Specifically for Transformer networks, I would like to recommend the [HuggingFace Transformers](https://github.com/huggingface/transformers) library, which works with both PyTorch and TensorFlow.

---

## NLP Is More Than Text

In this last section I want to briefly revisit the non-text part of NLP, which includes audio (a huge part of language) as well as combining NLP with other sensing modalities such as vision, since this is how people actually communicate with each other ... when they're not texting or instant messaging, anyways.

### NLP with Speech

Language at its core is speech *and* text, where text can only express a limited subset of what speech can.
Going back to the introduction, NLP also encompasses speech recognition and speech synthesis.
Just as we showed with text, there is a whole body of work around machine learning using audio.

To summarize in a few bullets, speech based NLP may consist of:

- **Encoding audio into a numeric representation usable by machine learning models.**
  Some common approaches include manually extracting features using signal processing techniques, discretizing an audio signal into a numeric sequence for use with RNNs, or converting an audio signal to a [spectrogram](https://en.wikipedia.org/wiki/Spectrogram) for use with CNNs.
- **Extracting information from audio.**
  The biggest thing on everyone's mind should be speech-to-text conversion, or speech recognition.
  However, you can also directly extract data from audio for applications like sentiment analysis, respiratory disease detection, and more.
- **Synthesizing audio.**
  Many artificially intelligent agents are created with the goal of pushing the boundary of how natural our interactions with machines truly are.
  Think of how commercial products have progressed from generating clearly robotic voices to voices that sound "human", perhaps even with the ability to demonstrate various emotions to help express intent.
  There are other applications like vocal style transfer -- which shockingly has uses outside of deepfakes, such as [generating synthetic voices for people unable to speak](https://vocalid.ai/).

{{< image src="spectrogram.png" >}}
Spectrogram of an audio signal.
Source https://www.kdnuggets.com/2020/02/audio-data-analysis-deep-learning-python-part-1.html
{{< /image >}}

{{< image src="audio_ml.png" >}}
Example CNN architecture with a spectrogram as input.
Source https://levelup.gitconnected.com/audio-data-analysis-using-deep-learning-with-python-part-2-4a1f40d3708d
{{< /image >}}

Below are some Python based resources for NLP with speech.
If you are interested take a look.

- [The Ultimate Guide to Speech Recognition with Python](https://realpython.com/python-speech-recognition/)
- [How to Convert Text to Speech in Python](https://www.thepythoncode.com/article/convert-text-to-speech-in-python)
- Audio Data Analysis Using Deep Learning with Python \[[Part 1](https://levelup.gitconnected.com/audio-data-analysis-using-deep-learning-part-1-7f6e08803f60)\] \[[Part 2](https://levelup.gitconnected.com/audio-data-analysis-using-deep-learning-with-python-part-2-4a1f40d3708d)\]

### Multimodal NLP

Finally we get to combining NLP (whether speech, text, or both) with other sensing modalities such as vision.
While this post may indicate otherwise, I'm especially interested in this richer form of human-machine interaction because I'm a roboticist and robots have all these sensors and actuators available that could -- and should -- be used to effectively communicate with humans.

Here are some interesting examples I found.

- [This introductory blog post from DrivenData](https://www.drivendata.co/blog/hateful-memes-benchmark/) shows a benchmark approach for detecting hateful memes using machine learning on combined vision and text.
- [Multimodal Speech Emotion Recognition Using Audio and Text, by David Yoon](https://arxiv.org/abs/1810.04635) demonstrates how we can encode numeric features from both speech and text to train a machine learning emotion classifier.
  The key idea here is that both of these inputs can provide complementary insight into a human's emotion.
- [Vision-Language Navigation by Microsoft Research](https://www.microsoft.com/en-us/research/blog/see-what-we-mean-visually-grounded-natural-language-navigation-is-going-places) shows a reinforcement learning approach that combines of vision and text input to teach a simulated agent to navigate household scenes from moderately complex set of instructions.

In my own work at [MIT CSAIL](https://www.csail.mit.edu/), our group adapted and integrated prior work on [Leveraging Past References for Robust Language Grounding](https://www.aclweb.org/anthology/K19-1040.pdf) for service robotics (shout out to Mike Noseworthy!).
This approach uses a combination of images with labeled object instances and natural language to identify specific objects in a scene.
For our robot, we are able use a combination of rule-based systems and machine learning to translate a complex natural language command into

{{< image src="groundnet_example.png" >}}
Example service robotics problem statement and solution approach from my work at MIT CSAIL.
{{< /image >}}

{{< youtube G1tCc4eUcjY >}}

---

## Conclusion

This post provided a broad, yet still extremely lengthy, overview of NLP.
Although NLP has many application areas, I did put a slight spin on robotics because robots are objectively cool.
If you disagree, this may not be the place for you.

My key takeaways are:

1.  NLP involves communication between humans and artificially intelligent agents, with the goal that the human should require little to no additional effort, knowledge, or expertise to communicate with the agent.
2.  Like with many other areas of AI, NLP system components can be based on rules or statistical methods -- most notably machine learning.
3.  NLP is not just text processing, and not just verbal communication.
    Speech, vision, and other sensing modalities can augment the performance of AI systems because they provide additional information about the state of the world.
4.  Once you have a way to encode text (or audio, images, etc.) into a numerical representation, any machine learning approach can be applied to such representations.
    Machine learning has largely been successful in recent years because of a) clever ways to compress data from such sources in a practical manner and b) compute power allowing the use of deep neural networks as the model architecture of choice.
5.  Decoding language representations with the same encoding methods above is just as important if the desired task is to generate language rather than make numeric predictions, such as class probabilities.

To learn more, check out my [YouTube presentation](https://youtu.be/r1TLHEIz_FU) and [GitHub repo](https://github.com/sea-bass/intro-nlp) with code and slides.
If you would like me to dig deeper into any particular topic(s) for future posts, let me know in the comments or reach out directly.
