# Preparation

## Create testing ROOT file

For testing purposes, there is a script to fill a TTree in a ROOT file with Gaussian random numbers.
```bash
generateCorrelatedGaussians.py
```
Execute it to get an example file for plotting. This tutorial is based on the output of this file (`gaussians.root`).

## Inspect ROOT files

There are several ways to inspect the contend of a ROOT file.

* TBrowser in interactive ROOT sessions

	```bash
	tBrowser.sh gaussians.root
	```

* Print objects (and types) within ROOT files in the shell

	```bash
	get_root_file_content.py gaussians.root
	```
	This script is in many cases the fastest option to see what objects a ROOT file contains.