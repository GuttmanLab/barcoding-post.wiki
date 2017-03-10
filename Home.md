## Introduction

This repository contains programs for the post-processing of SPRITE data. The SPRITE pipeline results in a BAM file in which the names of each record have had a corresponding barcode (consisting of tags) appended. As an example, suppose a SAM record has the following name:

   `HISEQ:623:HY5KHBCXX:2:2206:7231:7108::[DPM6A5][NYBot35_Stg][NOT_FOUND][Even2Bo19][Odd2Bo69]`

The read's original name is `HISEQ:623:HY5KHBCXX:2:2206:7231:7108`, and four tags were found: `DPM6A5`, `NYBot35_Stg`, `Even2Bo19`, `Odd2Bo69`. Note that this read was expected to have five tags, but the tag in the third position was not successfully identified. Unidentified tags are represented with `[NOT_FOUND]`.

## Installation

Simply clone the repository and run the scripts from the repo directory. A more official packaging and distribution method may be developed in the future, but it's very low priority. The NumPy and Pysam modules are required. The code currently works with NumPy v1.7.1 and Pysam v0.9.0.

## General pipeline usage

### filter_all_tags.py

If the input BAM file has reads with unidentified tags, the pipeline will not handle it correctly. Remove these reads from your BAM file with `filter_all_tags.py`.

    python filter_all_tags.py --input input.bam --output output.bam

### get_clusters.py

### get_contacts.py

## Supplemental programs

### filter_all_tags.py

If the input BAM file has reads with unidentified tags, the pipeline will not handle it correctly. (It will treat `[NOT_FOUND]` as a valid tag.) Remove these reads from your BAM file

### get_ligation_efficiency.py

