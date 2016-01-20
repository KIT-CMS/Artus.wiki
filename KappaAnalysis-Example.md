# Building a new analysis based on Artus/KappaAnalysis

## Step 1 - Create C++ executable

A simple C++ executable based on the Artus/KappaAnalysis has been added by the commit [a8ea4a0d](https://github.com/artus-analysis/Artus/commit/a8ea4a0d4d810d9dcd7bcb7d6cab5fd57879b2df). It uses the KappaTypes, namely the KappaEvent, KappaProduct and KappaSettings classes. Therefore it can use everything that is provided by this package. In this simple example, no easy extension is possible.

## Step 2 - Simple JSON configuration

A simple JSON configuration is added by the commit [aca57239](https://github.com/artus-analysis/Artus/commit/aca57239eefce338f66ae8a6887c8354401623ca). It runs on a file containing events of a DY MC sample, reads in the muon collections, selects well-identified muons and writes out a cutflow and muon-related quantities.
```bash
KappaAnalysisExample $CMSSW_BASE/src/Artus/KappaAnalysisExample/data/SimpleKappaExample.json
```

You can have a look at the outputs by using the next two commands, for example.
```bash
harry.py -i output.root -f tight/ntuple loose/ntuple -x leadingMuonPt [--x-bins 30,0,150 --labels tight loose -m . --line-styles - --step true --x-errors false --y-errors true]
harry.py -i output.root -f tight/muons loose/muons -x "object[0].p4.Pt()" [--x-bins 30,0,150 --labels tight loose -m . --line-styles - --step true --x-errors false --y-errors true]
```
[![plots/leadingMuonPt.png](plots/leadingMuonPt.png)](plots/leadingMuonPt.json)
