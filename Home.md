## Introduction

This repository contains programs for the post-processing of SPRITE data. The SPRITE pipeline results in a BAM file in which the names of each record have had a corresponding barcode (consisting of tags) appended. An example:

   `HISEQ:623:HY5KHBCXX:2:2206:7231:7108::[DPM6A5][NYBot35_Stg][Odd2Bo79][Even2Bo19][Odd2Bo69]`

In this case, the read's original name is `HISEQ:623:HY5KHBCXX:2:2206:7231:7108`, and five tags were found: `DPM6A5`, `NYBot35_Stg`, `Odd2Bo79`, `Even2Bo19`, `Odd2Bo69`. Missing tags should be represented as `[NOT_FOUND]`. Be aware that the main post-processing code assumes that tags were successfully identified in all reads; reads with `[NOT_FOUND]` tags should have been filtered out previously.

## Installation

Simply clone the repository and run the scripts from the repo directory. A more official packaging and distribution method may be developed in the future, but it's very low priority. The NumPy and Pysam modules are required. The code currently works with NumPy v1.7.1 and Pysam v0.9.0.

## Usage

### get_clusters.py

### get_contacts.py

### get_ligation_efficiency.py

