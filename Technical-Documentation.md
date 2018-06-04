# Evaluation
`evaluate.sh` in the root directory is intended as a development tool. It allows the user to compare a TEI-tagged text with the gold standard tagging of that same text and evaluate the accuracy of the tags. The script works by doing pairwise token comparisons to find when tags match or don't match those in the gold standard. For this reason, it is necessary for the text contained in all of the tags to be identical in the file to be evaluated and the gold standard.

Both MUC and CoNLL-style evaluations are done by the script. In MUC-style evaluation, a maximum of two points are granted per tag: one for correct tag and one for correct span. In CoNLL-style evaluation, on the other hand, a maximum of one point is granted per tag: the tag must have the correct category and correct span to get the point.

The three measures used in evaluation are precision, recall, and f-measure. These are calculated in the same fashion for both evaluation styles as follows:
* Precision = correct guesses / guesses made
* Recall = correct guesses / possible correct guesses
* F-measure = 2 * ((precision*recall) / (precision+recall))

Given the nature of The Emma B. Andrews Diary Project, it is possible that there will be many discrepancies between the two files being compared. This would be due to the fact that the text in the raw text document fed to NEAM was not the same as the text present in the XML gold standard due to proofing that human annotators did while creating the XML file. The evaluation script, upon encountering a discrepancy, will print the two different tokens and their context in the test file (the file being evaluated) and the gold file (the gold standard file). One of the files will need to be edited so the two no longer differ, and the script can be run again. If one of the files has more tokens than the other, these tokens will be dumped to stdout. The two files need to have the same number of tokens before evaluation can be carried out.

It is advised to redirect stderr to a file, as when incorrect or missing tags are encountered they are dumped to stderr for error analysis. The dump includes what is present in the test file surrounded by square brackets, followed by "VS", followed by what is present in the gold file surrounded by square brackets.