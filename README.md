# What did Caulaincourt tell Napoleon?

**Châtillon-sur-Seine · 25 February 1814 · Dispatch 131 · Partial decipherment**

An Austrian courier arrives. Someone questions the postilion, the rider who handled the post horses. His answer, as reconstructed from the cipher, is almost comically brief.

> … dit n’avoir rien ouï …  
> … says he heard nothing …

A second source appears to have been more useful. A local man reached Langres at noon the previous day and left again that morning. The report goes on to describe troop movements and the expectation that the Austrian emperor would come to Langres.

This is a **proposed reading** of a diplomatic dispatch with 465 cipher groups. The postilion passage has the clearest short chain of evidence. The account of the local man requires more reconstruction. The report that the emperor was expected in Langres does not establish that he arrived.

[Read the dispatch in French and English](DISPATCH.md) · [Test the evidence](WITNESS.md) · [All 465 positions](positions.tsv) · [Česky](README.cs.md)

## Six numbers you can check

The sequence is on folio 891, line 4, positions 143–148. Both transcriptions agree on all six numbers. A number may stand for part of a word or a whole word. Several numbers can have the same reading.

| Group | Proposed reading | Check in a different letter |
|---:|:---|:---|
| 996 | dit | No. 130, f884 L03, between *me* and *il*. Also in *on dit que* in no. 170. |
| 200 | n | Starts *n’aurait* and lies inside *vinssent*. Of the possible prefixes, only N occurs there. |
| 30 | avoir | No. 170, f971v L10, in *sans avoir rien conclu*. |
| 1048 | rien | The next group in that same phrase. Both words have pencil glosses. |
| 140 | ou | No. 170, f972r L09, between *empêcher* and *faciliter*. |
| 751 | i / j | Starts *j’en* as well as *j’apprends*. The reading *ouï* assumes interchangeable I and J. |

The French has editorial accents, punctuation and word breaks. The next group might give *dire*. It is left out of the excerpt because its evidence is weaker.

## Who was questioned?

Four groups following an unknown number suggest *[po]–s–ti–l–lon*. Searching two French word lists independently for words ending in **stillon** gives a useful cross-check.

| Word list | All matches after normalization |
|---|---|
| Cyphersolver historical lexicon | castillon, chastillon, postillon |
| French Hunspell | croustillon, postillon |

Only **postillon** occurs in both. The surrounding groups suggest an Austrian courier, *le … que j’ai fait* and *dit n’avoir rien ouï*. That context makes a postilion a much better fit than a place name. The verb *interroger* is an inference. [See the alternative readings and assumptions](WITNESS.md).

## How to reproduce it

With Python 3.10 or later, run from this directory. No packages or network access are needed.

```sh
python3 verify.py
```

This checks input hashes, both transcriptions, repeated sequences, alternative word divisions and saved dictionary results. It regenerates three tables in place and compares them and the run log with the checked-in copies. [Full dictionary and place-name tests](WITNESS.md#repeat-the-searches) use separately downloaded, hash-checked files. The program tests the proposed reconstruction. It does not generate a complete translation from scratch.

## What remains open

Of 465 positions, 296 have preferred readings, 89 have probable readings, 30 are tentative, 21 may separate sections and 29 remain unassigned, including six closing groups. These are editorial judgments. A cluster of words can depend on one choice. **There is no measured percentage of correct plaintext.** Four readings go beyond the published consensus. The [position table](positions.tsv) flags them individually.

Particularly useful checks would be photographs of f891v L10 g1 and f892 L05 g12, a draft of this dispatch, or additional cipher/decipherment pairs from the same file. [Predictions to test](WITNESS.md#what-could-change-the-reading) are recorded before such material is examined.

## Source and credit

Archives nationales, France, **AF/IV/1676, plaquette 4/III, no. 131, ff. 890–892**. The archival reference and transcriptions come from [Cyphersolver, target 534](https://cyphersolver.com/caulaincourt1814.html). Jean-Loko photographed the microfilm and prepared the original transcriptions and key with AI assistance. The source also credits Brice Dudout for the inventory lead. Dan Bourdeau published the [source project](https://github.com/dbourdeau/cyphersolver/tree/1f1043b44cc8b5e884761d85e8624d37d9851eda/targets/caulaincourt1814). The copied materials retain the [upstream MIT notice](inputs/LICENSE).

The source project already supplied a partial key and isolated readings. This AI-assisted follow-up proposes connected readings and tests them against dispatches 130 and 170 and the contemporary decipherment 171. The two readings of the photographs share the same source. The photographs themselves were unavailable for inspection. No complete decipherment or priority claim is made.

[Original notes](inputs/NOTES.md) · [Reconstruction by line](lines.md) · [Code concordance](concordance.tsv) · [Test log](verification.txt)
