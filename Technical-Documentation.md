# Classification
NEAM makes use of Java and Python. Details on how to modify both are given here.

## Java
Stanford CoreNLP is written in Java, so the part of NEAM dedicated to interfacing with it is also written in Java. We've managed to limit the use of Java down to one file, along with the CoreNLP JAR files; the JARs are located at `/neam/java/lib`, and the rest is located at `/neam/java/neam/clms/neam/classify/`. If you need to modify the Java code, a handy compilation script is located at `/neam/java/neam/compile`. Instructions on how to use the CoreNLP Java API are found on Stanford's [website](https://stanfordnlp.github.io/CoreNLP/api.html), and further details can be found in the [Javadocs](https://nlp.stanford.edu/nlp/javadoc/javanlp/).

## Python
Most of NEAM's source code is written in Python.

### Modifying the pipeline
To add to the pipeline, create a new file in `/neam/python/classification/`, and define a class that extends `neam.python.classification.processing.NEAMProcessor`. You will need to create an `__init__` method that passes up the expected input and output types of your processor, as well as a `run` method that defines how the processor will process the incoming data.

##### /neam/python/classification/my_processor.py
```
from neam.python.classification.processing import NEAMProcessor

class MyProcessor(NEAMProcessor):
    def __init__(self):
        super().__init__(str, str)

    def run(self, text):
        # Process the text in some way
        return text
```
To add your processor to the pipeline, create a new instance of it within the pipeline in `/neam/python/neam.py`:

##### /neam/python/neam.py
```
from neam.python.classification.my_processor import MyProcessor
...

def neam(input_file, model=None, year=1900, expand=None, retag=None):
    ...
    pipeline = Pipeline([
        TitleAnnotator(),
        MyProcessor(),
        ...
    ])
    ...
```
Processors in the pipeline are run in the order they are listed, so you are free to place your processor at a point that makes sense for the input and output you expect.

### Retraining the title annotator
The processor that tags titles was only trained on a couple of Emma B. Andrews' journals (volumes 7 and 18), so it is very likely that it will run into problems if you try to use it on a different author. However, NEAM comes with a tool that will let you rapidly generate new training data for the title classifier. To use it, open a terminal and navigate to `/neam/python/tools` (relative to the NEAM root directory), and then type:

`python3 annotate.py path/to/input/journal path/to/output/model`

You will be presented with each line in the file, along with the lines before and after it, at which point you should either type `I` (for "inside a title") or `O` (for "outside a title"), and press `Enter`.

At this point, you can navigate to `/neam/python/classification`, where you can run

`python3 title_classifier.py path/to/output/model`

This will train NLTK's MaxEnt classifier using the data you created. This will take a while, as the trainer will run for 20 iterations before terminating.

You are also free to use data that you train from multiple files; to do so, simply copy the text from one file and paste it after all of the text of the other file. (Or, if you prefer, `cat file1 >> file2`.) This must be done before the model is trained; training should be done on this resulting file.

### Wikidata
NEAM makes use of the Wikidata dataset to estimate whether named entities identified in the CoreNLP tagger are correctly tagged by direct comparison against real-world knowledge. The pywikibots library is used to search for a likely entity match between Wikidata and the named entity identified by CoreNLP. Then, a SPARQL query is executed to Wikidata (https://www.wikidata.org/) to ascend nodes in the Wikidata ontology and check whether ancestor classes of the entity suggest that it is a person, location, or organization. If entity is identified as being of a different class than the class determined by the named entity recognition component of the pipeline, it is retagged to reflect the Wikidata estimation of the tag. 

# Evaluation
`evaluate.sh` in the root directory is intended as a development tool. It allows the user to compare a TEI-tagged text with the gold standard tagging of that same text and evaluate the accuracy of the tags. The script works by doing pairwise token comparisons to find when tags match or don't match those in the gold standard. For this reason, it is necessary for the text contained in all of the tags to be identical in the file to be evaluated and the gold standard.

Both MUC and CoNLL-style evaluations are done by the script. In MUC-style evaluation, a maximum of two points are granted per tag: one for correct tag and one for correct span. In CoNLL-style evaluation, on the other hand, a maximum of one point is granted per tag: the tag must have the correct category and correct span to get the point.

The three measures used in evaluation are precision, recall, and f-measure. These are calculated in the same fashion for both evaluation styles as follows:
* Precision = correct guesses / guesses made
* Recall = correct guesses / possible correct guesses
* F-measure = 2 * ((precision*recall) / (precision+recall))

The maximum value for each of these measures is 1, while the minimum is 0.

Given the nature of The Emma B. Andrews Diary Project, it is possible that there will be many discrepancies between the two files being compared. This would be due to the fact that the text in the raw text document fed to NEAM was not the same as the text present in the XML gold standard due to proofing that human annotators did while creating the XML file. The evaluation script, upon encountering a discrepancy, will print the two different tokens and their context in the test file (the file being evaluated) and the gold file (the gold standard file). One of the files will need to be edited so the two no longer differ, and the script can be run again. If one of the files has more tokens than the other, these tokens will be dumped to stdout. The two files need to have the same number of tokens before evaluation can be carried out.

It is advised to redirect stderr to a file, as when incorrect or missing tags are encountered they are dumped to stderr for error analysis. The dump includes what is present in the test file surrounded by square brackets, followed by "VS", followed by what is present in the gold file surrounded by square brackets.

In the original development of NEAM, Volume 18 of the Emma B. Andrews diaries were used as a dev set and Volume 1 was used for the final test. There are a number of differences between these two volumes, such as Volume 1 containing references to many more tombs and other entities. For this reason it may be preferable for future developers to use a different volume as their dev set.

# Web application
NEAM is able to be packaged up into a web application and hosted on a server.

## Installation
To install NEAM on a server, your server must meet all of NEAM's regular [requirements](https://github.com/Linguistics575/neam/wiki/User-Guide), including Python 3 and Java 1.8, but must also have [Redis](https://redis.io/) installed. Redis is a simple, high efficiency database available on most web servers. The setup process will vary by the server architecture, and specific server setup details are beyond the scope of this documentation. You're going to want to see how your particular server wants Python applications (specifically [Flask](http://flask.pocoo.org/) applications) installed, as well as how to access its installation of Java. NEAM's web app route is located at `/neam/python/app`.

## Editing assets
Editing of the web framework should be done by following the [Flask](http://flask.pocoo.org/) documentation. If you need to change NEAM's CSS or JavaScript assets, they are found in `/neam/python/app/assets`. To compile them, NEAM makes use of [laravel-mix](https://github.com/JeffreyWay/laravel-mix). You will need [NPM](https://www.npmjs.com/) installed; once you have it, typing `npm install` from `/neam/python/app` will install `laravel-mix`, along with all other web dependencies NEAM needs for development. `npm run prod` will compile all of the assets for the web.

**N.B. You should NOT run `npm install` on a production environment, as it has the potential to open your site up to malicious JavaScript insertion.** Only install it on a local environment (e.g. your personal computer).