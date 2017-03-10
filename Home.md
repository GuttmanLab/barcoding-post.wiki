## Introduction

This repository contains programs for the post-processing of SPRITE data. The SPRITE pipeline results in a BAM file in which the names of each record have had a corresponding barcode (consisting of tags) appended. As an example, suppose a SAM record has the following name:

   `HISEQ:623:HY5KHBCXX:2:2206:7231:7108::[DPM6A5][NYBot35_Stg][NOT_FOUND][Even2Bo19][Odd2Bo69]`

The read's original name is `HISEQ:623:HY5KHBCXX:2:2206:7231:7108`, and four tags were found: `DPM6A5`, `NYBot35_Stg`, `Even2Bo19`, `Odd2Bo69`. Note that this read was expected to have five tags, but the tag in the third position was not successfully identified. Unidentified tags are represented with `[NOT_FOUND]`.

## Installation

Simply clone the repository and run the scripts from the repo directory. A more official packaging and distribution method may be developed in the future, but it's very low priority. The NumPy and Pysam modules are required. The code currently works with NumPy v1.7.1 and Pysam v0.9.0. The code is not compatible with Python 3.

## General pipeline usage

### filter_all_tags.py

If the input BAM file has reads with unidentified tags, the pipeline will not handle it correctly. Remove these reads from your BAM file with `filter_all_tags.py`.

    python filter_all_tags.py --input input.bam --output output.bam

### get_clusters.py

We assume that reads with the same barcode arose from nuclear components that had been crosslinked together due to physical proximity. The next step of the pipeline identifies reads belonging to the same crosslinked complex, or "cluster", and groups them together. Each cluster occupies one line of the resulting text file:

    DPM6A5.NYBot35_Stg.Odd2Bo71.Even2Bo19.Odd2Bo6   chr1:18884355  chr1:18834000  chr2: 200041887

The above line represents a cluster of size three. Each column (aside from the barcode column) contains the alignment start-coordinate of a read that has the corresponding barcode.

    python get_clusters.py --input input.bam --output output.clusters --num_tags N

where `N` is the number of tags in a barcode.

### get_contacts.py

## Supplemental programs

### get_ligation_efficiency.py

