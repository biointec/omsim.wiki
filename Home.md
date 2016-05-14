##OMSim: simulating optical map read data

OMSim is a simulation tool for optical map reads of the Irys platform (BioNano Genomics).  

OMSim is currently in development. Future versions are not guaranteed to be backwards compatible with configuration scripts of the current version.  

This wiki refers to the latest version on the master branch. Any other versions may not be compatible with this wiki.

Input
=====
OMSim takes as input a genome file in fasta format and an XML file specifying the knicking enzymes. Both of these and all other (optional) parameters can be specified in an XML file. Example XML files are provided (example.xml and minimal.xml).  

The output is a BNX file (per chip) containing the reads. Additionally a BED file is produced, specifying the origin of the simulated reads.

Dependencies
============
At the moment OMSim requires Python 2.7 and numpy. It has been tested on Linux.

Quick start
==========
To jump right in, make a copy of minimal.xml and replace "genome.fasta" with the location of your input fasta file. Running OMSim (with the predefined BspQI enzyme) then simply becomes:  

    python src/omsim.py minimal.xml

The output will be in files omsim_output.label_0.xxx.bnx .

Finetuning
==========
Many parameters can be fine tuned. True positive and false negative rates are enzyme dependent and have to be specified in the enzymes file (e.g. enzymes.xml). All other settings can be specified in the main XML file (see example.xml).