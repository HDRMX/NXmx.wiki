# Introduction

A question which occurred  is how to handle shadows on Eiger data sets - e.g. from back stops (static) or goniometers (dynamic). At the moment we encode in the data analysis software a model of e.g. goniometers which can be used to mask pieces of the image array where the data are known to be compromised - however this does not (as a principle) scale well. There is an existing mask definition which is used to define the bad pixels and tile joins, which could be extended for this use, but that typically comes from the detector which should - ideally - have no idea about the wider beamline environment.

# Proposed Solution

Add a new data set e.g. /entry/shadow (which could be external) which contains a small-bit-depth data array either the same size as the image (for static shadows) or the same size as the data set in it’s entirety (for dynamic ones). This may sound insane but there are some practical benefits:

* the data compress very well - especially useful if chunked the same way as the image data
* the calculations are done once and saved henceforth rather than every time the data are processed
* the acquisition system is responsible for creating the shadow mask rather than the data analysis developers guessing

# First Implementation

```
dials.import /path/to/eiger_master.h5
dev.dials.generate_shadow_mask compression=lz4 shadowed.json output=Thau_5_2_shadow.h5
```

will give

```
Grey-Area i04-eiger-shadows :) $ dev.dials.generate_shadow_mask compression=lz4 shadowed.json output=Thau_5_2_shadow.h5
The following parameters have been modified:

output = "Thau_5_2_shadow.h5"
compression = gzip lzf *lz4
input {
  datablock = shadowed.json
}

..........................................................................22.92s
Grey-Area i04-eiger-shadows :) $ du -hs Thau_5_2_shadow.h5 
 37M	Thau_5_2_shadow.h5
```

for 1,800 x Eiger2 16M images - not too bad. Linking in to the master file as:

```
import h5py
f = h5py.File('Thau_5_2_master.h5', 'r+')
f['/entry/shadow'] = h5py.ExternalLink('Thau_5_2_shadow.h5', '/shadow')
f.close()
```

seems straightforward. Using the mask is also straightforward - if e.g. in XDS where values of -2 are known to be untrusted the calling code can use vector calculations as

```
image = -2 * mask + (~mask) * image
```

to apply the mask to the original image data. 