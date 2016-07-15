*This tutorial is based on the ROOT files generated in the [first step](https://github.com/artus-analysis/Artus/wiki/Tutorial-I:-Reading-ROOT-Input#create-root-files-for-testing-purposes).*

There are three important plotting modules in HarryPlotter: `PlotRoot`, `PlotMpl` and `ExportRoot`. The first two generate plots using either ROOT or matplotlib functionallity. The corresponding options and settings are compared in this tutorial side-by-side. The latter module is used to write ROOT objects, that have been generated during a HarryPlotter run into ROOT files.

# Drawing options for different ROOT objects

## Histograms

* ### Filled 1D histogram
	```bash
	harry.py --plot-modules PlotRoot -m HIST -i gaussians3.root -f gaussians1 -x var0
	```
	[<img src="plots/histogram_1d_filled_root.png" alt="plots/histogram_1d_filled_root.png" width="48%"/>](plots/histogram_1d_filled_root.json)

* ### 1D histogram as line
	```bash
	harry.py --plot-modules PlotRoot -m LINE -i gaussians3.root -f gaussians1 -x var0
	```
	[<img src="plots/histogram_1d_line_root.png" alt="plots/histogram_1d_line_root.png" width="48%"/>](plots/histogram_1d_line_root.json)

* ### Histogram with points and error bars
	```bash
	harry.py --plot-modules PlotRoot -m E -i gaussians3.root -f gaussians1 -x var0
	```
	[<img src="plots/histogram_1d_errorbar_root.png" alt="plots/histogram_1d_errorbar_root.png" width="48%"/>](plots/histogram_1d_errorbar_root.json)

* ### 2D histograms
	```bash
	harry.py --plot-modules PlotRoot -m COLZ -i gaussians3.root -f gaussians1 -x var0 -y var1
	```
	[<img src="plots/histogram_2d_colormap_root.png" alt="plots/histogram_2d_colormap_root.png" width="48%"/>](plots/histogram_2d_colormap_root.json)

## Drawing Graphs

* ### 1D Graphs as points with error bars
	```
	harry.py --plot-modules PlotRoot -m P -i gaussians3.root -f gaussians1 -x Entry$:0.3 -y "var0:sqrt(abs(var0))" --tree-draw-options TGraphErrors -w "Entry$ < 20"
	```
	[<img src="plots/graph_1d_errobar_root.png" alt="plots/graph_1d_errobar_root.png" width="48%"/>](plots/graph_1d_errobar_root.json)

* ### 1D Graphs as lines
	```
	harry.py --plot-modules PlotRoot -m L -i gaussians3.root -f gaussians1 -x Entry$ -y var0 --tree-draw-options TGraph -w "Entry$ < 20"
	```
	[<img src="plots/graph_1d_line_root.png" alt="plots/graph_1d_line_root.png" width="48%"/>](plots/graph_1d_line_root.json)

* ### 2D Graphs

## Drawing Functions

# General plotting styles

## Colors

## Line styles

## Filling styles

# Legends
