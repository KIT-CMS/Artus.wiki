*This tutorial is based on the ROOT files generated in the [first step](https://github.com/artus-analysis/Artus/wiki/Tutorial-I:-Reading-ROOT-Input#create-root-files-for-testing-purposes).*

# Labels and legends

All labeling options accept plain strings and/or Latex formulas. **In the PlotRoot the Latex syntax has to follow the special [`TLatex`](https://root.cern.ch/doc/master/classTLatex.html) rules.**

# General plotting styles

## Markers

* ### PlotRoot module

	In the `PlotRoot` module the drawing option for the functions [`TH1.Draw`](https://root.cern.ch/doc/master/classTH1.html#aa53a024a9e94d5ec91e3ef49e49563da), [`TGraph.Draw`](https://root.cern.ch/doc/master/classTGraph.html#a7ee6d3572ef075dd4fa1a6deb939a986) and [`TF1.Draw`](https://root.cern.ch/doc/master/classTF1.html#ab2c6b27e1558988dc7399408666588fa) are always specified by the values of the `-m`/`--markers` arguments. The possible values (for histograms and graphs) are documented in the corresponding [`THistPainter`](https://root.cern.ch/doc/master/classTHistPainter.html#HP01) and [`TGraphPainter`](https://root.cern.ch/doc/master/classTGraphPainter.html) classes of ROOT.
	
	The marker styles and widths are set with `--marker-styles`/`--marker-widths`. Possible values are documented in the [`TAttMarker`](https://root.cern.ch/root/html524/TAttMarker.html) class of ROOT. In cases a legend is drawn, the marker styles in the legend have to manually adjusted using `--legend-markers`, which takes the values documented in the [`TLegend.AddEntry`](https://root.cern.ch/doc/master/classTLegend.html#a0fa2f13a4fea32bf9e1558a7b8df2d24) function.

* ### PlotMpl module

	TODO

## Lines

## Colors

## Filling styles

# Legends
