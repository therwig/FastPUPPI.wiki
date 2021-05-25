## Setup

Setup in the usual way, described in the readme page and run commands from `NtupleProducer/python`.
If the jet resolutions are not yet merged into the main FastPuppi branch (they are NOT as of 4/27/21), replace the line
```
git clone git@github.com:p2l1pfp/FastPUPPI.git -b 11_1_X
```
with 
```
git clone git@github.com: therwig/FastPUPPI.git -b invisibleZ
```
instead.

### Jet/met/ht files

Produce the standard set of 'perfNano' files with jet/met/ht inputs, along with ntuples used to extract the jet resolutions.
Must produce background (minBias) and as many signals as you'd like to study:

```
./scripts/prun.sh runPerformanceNTuple.py --110X_v2 SingleNeutrino_PU200 SingleNeutrino_PU200
./scripts/prun.sh runPerformanceNTuple.py --110X_v2 TTbar_PU200 TTbar_PU200
./scripts/prun.sh runPerformanceNTuple.py --110X_v2 VBF_HToInvisible_PU200 VBF_HToInvisible_PU200
```

From a sample with many jets (e.g. ttbar), produce the jet energy correction (JEC) file.
```
python scripts/makeJecs.py perfNano_TTbar_PU200.root -A -o jecs_TTbar_PU200.root
```

### Jet resolutions

From the common inputs, produce ntuples for jet resolution for a single sample with many jets, such as ttbar:

```
./scripts/prun.sh runRespNTupler.py --110X_v2 TTbar_PU200 TTbar_PU200
```

From the ntuple, produce eta-binned jet resolutions as a function of pt.  Replace `my_cfg` with `l1fpfpu` or whatever setup you'd like to run.
```
python scripts/respPlots.py respTupleNew_TTbar_PU200.root resolutions/TTbar_PU200 -w my_cfg -p jet --no-eta --writeResolutions
```
Along with the plots, the resolutions are written to a single file `resolutions/TTbar_PU200/resolutions.root`


## Performance studies

All studies can be run with via `scripts/jetHtSuite.py`. For example, produce plots for a few variables:
```
for var in met mht mhtsig mhtsig-mht100; do
python scripts/jetHtSuite.py perfNano_TTbar_PU200.root perfNano_SingleNeutrino_PU200.root --jecs jecs_TTbar_PU200.210331.root -w my_cfg plot_output/$var -v $var --jer resolutions/TTbar_PU200/resolutions.root
done
```

It can also be very useful to run scans, e.g., of various cuts and thresholds.  For example, to vary the size of the jet resolution correction for MHT re-calculation one can do
```
for var in mhtcorr0 mhtcorr0.5 mhtcorr1 mhtcorr1.5 mhtcorr2 mhtcorr2.5; do
python scripts/jetHtSuite.py perfNano_TTbar_PU200.root perfNano_SingleNeutrino_PU200.root \
    --jecs jecs_TTbar_PU200.210331.root --jer resolutions/TTbar_PU200/resolutions.root \
    -w my_cfg myOutputDir/$var -v $var -e 5.0 -p 30
done
```

And then combine the curves into a single plot, collecting the input files like this:
```
rocFList=""
iso20FList=""
for var in mhtcorr0 mhtcorr0.5 mhtcorr1 mhtcorr1.5 mhtcorr2 mhtcorr2.5; do
 rocFList=$rocFList" ${var}=myOutputDir/${var}/${var}roc-myCfg_eta5.0_pt30_gen150.root"
 iso20FList=$iso20FList" ${var}=myOutputDir/${var}/${var}isorate-myCfg_eta5.0_pt30_20kHz.root"
done

python scripts/stackPlotsFromFiles.py myOutputDir/isorate20 L1Puppi_eff $iso20FList --suffix png,pdf
python scripts/stackPlotsFromFiles.py myOutputDir/roc Graph --logy --legend TL $rocFList --suffix png,pdf
```






## Description of some variables to plot

You can run the `jetHtSuite.py` to make plots for any of these variables:
- mht: "Missing HT", which is the negative vector sum of momenta of Puppi jets.
- mhtsig: "Missing HT significance", which is the uncertainty on MHT divided by MHT.
- mhtEvtCorr
- mhtcorr
- mhttoy
- mhtsig-mht100: "Missing HT significance" with a cut that requires MHT is large (e.g. MHT > 100 GeV here)
- mht-mhtsig5:  "Missing HT" with an additional cut on MHT significance (e.g. MHT significance > 5 here)

These are all different ways of studying missing energy triggers.

