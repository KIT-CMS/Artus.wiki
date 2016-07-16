*This tutorial is based on the ROOT files generated in the [first step](https://github.com/artus-analysis/Artus/wiki/Tutorial-I:-Reading-ROOT-Input#create-root-files-for-testing-purposes).*

# Labels and legends

All labeling options accept plain strings and/or Latex formulas. **In the PlotRoot the Latex syntax has to follow the special [`TLatex`](https://root.cern.ch/doc/master/classTLatex.html) rules.**

# General plotting styles

## Markers

* ### PlotRoot module

	In the `PlotRoot` module the drawing option for the functions [`TH1.Draw`](https://root.cern.ch/doc/master/classTH1.html#aa53a024a9e94d5ec91e3ef49e49563da), [`TGraph.Draw`](https://root.cern.ch/doc/master/classTGraph.html#a7ee6d3572ef075dd4fa1a6deb939a986) and [`TF1.Draw`](https://root.cern.ch/doc/master/classTF1.html#ab2c6b27e1558988dc7399408666588fa) are always specified by the values of the `-m`/`--markers` arguments. The possible values (for histograms and graphs) are documented in the corresponding [`THistPainter`](https://root.cern.ch/doc/master/classTHistPainter.html#HP01) and [`TGraphPainter`](https://root.cern.ch/doc/master/classTGraphPainter.html) classes of ROOT.
	
	The marker styles and widths are set with `--marker-styles`/`--marker-widths`. Possible values are documented in the [`TAttMarker`](https://root.cern.ch/root/html524/TAttMarker.html) class of ROOT. In cases a legend is drawn, the marker styles in the legend have to manually adjusted using `--legend-markers`, which takes the values documented in the [`TLegend.AddEntry`](https://root.cern.ch/doc/master/classTLegend.html#a0fa2f13a4fea32bf9e1558a7b8df2d24) function.
	
	```bash
	harry.py --plot-modules PlotRoot -m HIST E2 E LINE --legend-markers F F ELP L -i gaussians3.root gaussians3.root gaussians3.root gaussians1000.root -f gaussians1 gaussians2 gaussians3 gaussians -x var0 --labels " -m HIST --legend-markers F" " -m E2 --legend-markers F" " -m E --legend-markers ELP" " -m LINE --legend-markers L" --legend 0.2 0.6 0.5 0.9 -C kRed-10 1 1 2
	harry.py --plot-modules PlotRoot --marker-styles 20 21 24 25 22 --marker-sizes 1.0 0.5 1.5 1.5 2.0 -m E --legend-markers ELP -i gaussians3.root -f gaussians1 -x var0 var1 var2 var3 var4 --legend 0.62 0.6 0.92 0.9 --labels " --marker-styles 20 --marker-sizes 1.0" " --marker-styles 21 --marker-sizes 0.5" " --marker-styles 24 --marker-sizes 1.5" " --marker-styles 25 --marker-sizes 1.5" " --marker-styles 22 --marker-sizes 2.0"
	```
	[<img src="plots/markers_1_root.png" alt="plots/markers_1_root.png" width="100%"/>](plots/markers_1_root.json)
	[<img src="plots/markers_2_root.png" alt="plots/markers_2_root.png" width="100%"/>](plots/markers_2_root.json)

* ### PlotMpl module

	TODO

## Lines

## Colors

## Filling styles

# Legends
