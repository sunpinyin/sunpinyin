# Training the SunPinyin language model

`SLM-train.mk` drives the whole process. It turns a raw text corpus and a
lexicon into a pruned back-off trigram model, `lm_sc.3gm.arpa`, which is the
file distributed by open-gram and consumed by `sunpinyin-dictgen` and
`SLM-inst.mk`.

## Quick start

Build SunPinyin and make sure the tools (`mmseg`, `slmbuild`, ...) are in
`PATH`. In an empty directory:

    cp /path/to/SLM-train.mk Makefile
    ln -s /path/to/dict.utf8 dict.utf8        # lexicon, from open-gram
    ln -s /path/to/corpus.utf8 corpus.utf8    # plain UTF-8 text
    export LC_ALL=C.UTF-8
    make JOBS=4 bootstrap3

`JOBS` splits the corpus at line boundaries and segments the parts in
parallel; the result does not depend on it. It needs GNU `split`.

A UTF-8 locale is mandatory. With `LC_ALL=C`, `mmseg` aborts with
`File read error` and an uncaught exception.

Do not use `make -j`: the steps of each iteration must run in order.

Reference: 76 million characters take about 16 minutes on one core and need
about 1 GB of disk for intermediate files.

## Inputs

* `dict.utf8`: one word per line, `word id pinyin[:weight%] ...`. IDs below 100
  are reserved (unknown word, sentence boundary, punctuation and so on); real
  words start at 100.
* `corpus.utf8`: plain text with markup removed. The model reflects the style
  of the corpus: a model trained on Chinese Wikipedia alone is weak on
  colloquial words. Mix in spoken-style text if you can.
  Check that the licence of each source permits redistributing derived data.

## Pipeline

| Step | Tool | Output | Notes |
|---|---|---|---|
| 1 | `mmseg` | `lm_sc.ids` | Forward maximum matching. `-a 9` marks ambiguous spans with ID 9, `-s 10` marks sentence boundaries with ID 10 |
| 2 | `ids2ngram` | `lm_sc.id.3gm` | Trigram counts |
| 3 | `slmbuild` | `lm_sc.3gm.raw` | Back-off model with absolute discounting. `-c 0,2,2` drops rare bigrams and trigrams; `-b 10 -e 9` are the break and exclude IDs from step 1 |
| 4 | `slmprune` | `lm_sc.3gm` | Entropy-based pruning. `R 100000 2500000 1000000` is the number of uni-, bi- and trigrams to keep |
| 5 | `slmthread` | `lm_sc.t3g` | Threaded, quantised model used at run time |
| 6 | `slmseg` | `lm_sc.ids` | Re-segments the corpus with the model from step 5 |

Step 1 leaves every span with an overlap ambiguity out of the first model:
10-15% of the characters of a typical corpus, frequent phrases such as 我们的
and 就可以 among them. Step 6 segments those spans with the model, so they are
back from the second model on.

`bootstrap3` runs steps 1-4, then twice runs 5-6 and rebuilds the model, and
finally exports `lm_sc.3gm.arpa` and `pydict_sc.bin` from the last model.

## Limits

From the bit fields in `src/slm/slm.h`:

* word IDs are 18 bits: at most 262,144 IDs
* child indices are 23 bits: at most about 8.4 million nodes per level

## Publishing

Distribute `lm_sc.3gm.arpa` together with the matching `dict.utf8`. Do not
distribute the output of `tslminfo` (`lm_sc.t3g.arpa`) in its place: its extra
parenthesised back-off links confuse `slmpack` and give wrong word frequencies. To convert
such a file:

    sed 's/[ \t]*(.*//' < lm_sc.t3g.arpa > lm_sc.3gm.arpa

## Checking a model

Look at the last words of the surviving trigrams in `lm_sc.3gm.arpa`. A healthy
model has many thousands of distinct ones. If only a few punctuation marks and
function words are left, the model was pruned by a `slmprune` that weighted
n-grams by the probability of their last word instead of their history. This
was the case before the fix in `CSlmPruner::CalcDistance()`, and the
published `lm_sc.3gm.arpa-20140820` shows the symptom. The lost n-grams cannot
be recovered from the ARPA file; the model must be retrained.
