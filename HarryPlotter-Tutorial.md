# Preparation

## Create ROOT files for testing purposes

For testing purposes, there is a script to fill a TTree in a ROOT file with Gaussian random numbers.
```bash
generateCorrelatedGaussians.py
generateCorrelatedGaussians.py -t gaussians1 gaussians2 gaussians3 -o gaussians3.root
generateCorrelatedGaussians.py --n-events 100 -o gaussians100.root
```
Execute it to get an example file for plotting. This tutorial is based on the output of these commands (`gaussians.root`, `gaussians3.root` and `gaussians100.root`).

## Inspect ROOT files

There are several ways to inspect the contend of a ROOT file. This works for arbitrary ROOT files.

* ### TBrowser in interactive ROOT sessions

	```bash
	tBrowser.sh gaussians.root
	```

* ### Print objects (and types) within ROOT files in the shell

	```bash
	get_root_file_content.py gaussians.root [--log-level debug]
	```
	This script is in many cases the fastest option to see what objects a ROOT file contains. By using the debug logging option, the `TObject.Print` functions are called.

* ### Print numbers of entries of all trees in a ROOT file
	```bash
	get_entries.py gaussians.root
	```

* ### Print contents of all trees in a ROOT file
	```bash
	print_trees.py gaussians.root
	```
	The size of the output corresponds to the size of the trees. Therefore this script is rather recommended for small trees.

* ### Print binning of all histograms in a ROOT file
	```bash
	get_binning.py gaussians.root
	```
	*This does not give an output for the file `gaussians.root`, because it does not contain any histogram.*

Similar tools can be easily added. Get inspired by looking at the code of these scripts.

# Plotting

*The examples here are based on the testing files generated [above](#create-testing-root-file).*

The default input module of HarryPlotter (`InputRoot`) is able to read in data from ROOT trees as well as every other drawable ROOT object (e.g. histograms, graphs and functions). Two arguments are important to specify the input: `-i` and `-f`. The first takes the input ROOT file(s) and the second the folder(s)/path(s) inside the ROOT file pointing either to a `TDirectory` containing drawable objects or to a `TTree` object.

## Trees as input

*In this section, all plots are done with the PlotRoot backend with the additional option `--plot-modules PlotRoot`.*

### Fill a histogram with the values of a single branch

```bash
harry.py --plot-modules PlotRoot -i gaussians3.root -f gaussians1 -x var0
```
[![plots/var0.png](plots/var0.png)](plots/var0.json)


