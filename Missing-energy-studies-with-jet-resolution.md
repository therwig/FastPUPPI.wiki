## Setup

Setup in the usual way, described in the readme page and run commands from `NtupleProducer/python`.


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

All studies can be run with via `scripts/jetHtSuite.py`. For example, plot a few variables:
```
for var in met mht mhtsig mhtsig-mht100; do
python scripts/jetHtSuite.py perfNano_TTbar_PU200.root perfNano_SingleNeutrino_PU200.root --jecs jecs_TTbar_PU200.210331.root -w my_cfg plot_output/$var -v $var --jer resolutions/TTbar_PU200/resolutions.root
done
```

