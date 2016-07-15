*This tutorial is based on the ROOT files generated in the [first step](https://github.com/artus-analysis/Artus/wiki/Tutorial-I:-Reading-ROOT-Input#create-root-files-for-testing-purposes).*

There are three important plotting modules in HarryPlotter: `PlotRoot`, `PlotMpl` and `ExportRoot`. The first two generate plots using either ROOT or matplotlib functionallity. The corresponding options and settings are compared in this tutorial side-by-side. The latter module is used to write ROOT objects, that have been generated during a HarryPlotter run into ROOT files.

# Drawing options for different ROOT objects

## Histograms



* ### Filled 1D histogram
	```bash
	harry.py --plot-modules PlotRoot -m HIST -i gaussians3.root -f gaussians1 -x var0
	# harry.py --plot-modules PlotMpl <options> -i gaussians3.root -f gaussians1 -x var0
	```
	[<img src="plots/histogram_1d_filled_root.png" alt="plots/histogram_1d_filled_root.png" width="48%"/>](plots/histogram_1d_filled_root.json)
	[<img src="plots/histogram_1d_filled_mpl.png" alt="plots/histogram_1d_filled_mpl.png" width="48%"/>](plots/histogram_1d_filled_mpl.json)

* ### 1D histogram as line
	```bash
	harry.py --plot-modules PlotRoot -m LINE -i gaussians3.root -f gaussians1 -x var0
	# harry.py --plot-modules PlotMpl <options> -i gaussians3.root -f gaussians1 -x var0
	```
	[<img src="plots/histogram_1d_line_root.png" alt="plots/histogram_1d_line_root.png" width="48%"/>](plots/histogram_1d_line_root.json)
	[<img src="plots/histogram_1d_line_mpl.png" alt="plots/histogram_1d_line_mpl.png" width="48%"/>](plots/histogram_1d_line_mpl.json)

* ### Histogram with points and error bars
	```bash
	harry.py --plot-modules PlotRoot -m E -i gaussians3.root -f gaussians1 -x var0
	# harry.py --plot-modules PlotMpl <options> -i gaussians3.root -f gaussians1 -x var0
	```
	[<img src="plots/histogram_1d_errorbar_root.png" alt="plots/histogram_1d_errorbar_root.png" width="48%"/>](plots/histogram_1d_errorbar_root.json)
	[<img src="plots/histogram_1d_errorbar_mpl.png" alt="plots/histogram_1d_errorbar_mpl.png" width="48%"/>](plots/histogram_1d_errorbar_mpl.json)

* ### 2D histograms
	```bash
	harry.py --plot-modules PlotRoot -m COLZ -i gaussians3.root -f gaussians1 -x var0 -y var1
	# harry.py --plot-modules PlotMpl <options> -i gaussians3.root -f gaussians1 -x var0 -y var1
	```
	[<img src="plots/histogram_2d_colormap_root.png" alt="plots/histogram_2d_colormap_root.png" width="48%"/>](plots/histogram_2d_colormap_root.json)
	[<img src="plots/histogram_2d_colormap_mpl.png" alt="plots/histogram_2d_colormap_mpl.png" width="48%"/>](plots/histogram_2d_colormap_mpl.json)

## Drawing Graphs

* ### 1D Graphs as points with error bars
	```bash
	harry.py --plot-modules PlotRoot -m P -i gaussians3.root -f gaussians1 -x Entry$:0.3 -y "var0:sqrt(abs(var0))" --tree-draw-options TGraphErrors -w "Entry$ < 20"
	# harry.py --plot-modules PlotMpl <options> -i gaussians3.root -f gaussians1 -x Entry$:0.3 -y "var0:sqrt(abs(var0))" --tree-draw-options TGraphErrors -w "Entry$ < 20"
	```
	[<img src="plots/graph_1d_errobar_root.png" alt="plots/graph_1d_errobar_root.png" width="48%"/>](plots/graph_1d_errobar_root.json)
	[<img src="plots/graph_1d_errobar_mpl.png" alt="plots/graph_1d_errobar_mpl.png" width="48%"/>](plots/graph_1d_errobar_mpl.json)

* ### 1D Graphs as lines
	```bash
	harry.py --plot-modules PlotRoot -m L -i gaussians3.root -f gaussians1 -x Entry$ -y var0 --tree-draw-options TGraph -w "Entry$ < 20"
	# harry.py --plot-modules PlotMpl <options> -i gaussians3.root -f gaussians1 -x Entry$ -y var0 --tree-draw-options TGraph -w "Entry$ < 20"
	```
	[<img src="plots/graph_1d_line_root.png" alt="plots/graph_1d_line_root.png" width="48%"/>](plots/graph_1d_line_root.json)
	[<img src="plots/graph_1d_line_mpl.png" alt="plots/graph_1d_line_mpl.png" width="48%"/>](plots/graph_1d_line_mpl.json)

## Drawing Functions

* ### 1D functions as lines
	```bash
	harry.py --plot-modules PlotRoot -m L --input-modules InputInteractive -x "x^2" --x-bins 100,-10,10
	# harry.py --plot-modules PlotMpl <options> --input-modules InputInteractive -x "x^2" --x-bins 100,-10,10
	```
	[<img src="plots/function_1d_line_root.png" alt="plots/function_1d_line_root.png" width="48%"/>](plots/function_1d_line_root.json)
	[<img src="plots/function_1d_line_mpl.png" alt="plots/function_1d_line_mpl.png" width="48%"/>](plots/function_1d_line_mpl.json)

* ### 2D functions
	```bash
	harry.py --plot-modules PlotRoot -m COLZ --input-modules InputInteractive -x "x*y" --x-bins 100,-10,10 --y-bins 100,-10,10
	# harry.py --plot-modules PlotMpl <options> --input-modules InputInteractive -x "x*y" --x-bins 100,-10,10 --y-bins 100,-10,10
	```
	[<img src="plots/function_2d_colormap_root.png" alt="plots/function_2d_colormap_root.png" width="48%"/>](plots/function_2d_colormap_root.json)
	[<img src="plots/function_2d_colormap_mpl.png" alt="plots/function_2d_colormap_mpl.png" width="48%"/>](plots/function_2d_colormap_mpl.json)

# General plotting styles

## Colors

## Line styles

## Filling styles

# Legends
