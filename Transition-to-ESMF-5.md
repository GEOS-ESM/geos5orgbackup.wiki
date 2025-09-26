---
title: Transition to ESMF-5
last_updated: 2013-03-27T14:13:53+00:00
---
## Why ESMF-5?

- Version 5.2.0rp2 is the last public release from the [ESMF](http://www.earthsystemmodeling.org/) core team
- More stable interfaces (standardization)
- Better performance
- Supports faster regridding (Ben’s testing)
- Conservative regridding
- Interoperability with other modeling groups
- Native methods for I/O methods for `Fields` and `FieldBundles` (read and write netCDF in parallel)
- Internal releases (6.1.0 released in November, 6.1.1 January 2013, 6.2.0 coming soon): no code changes are required!
- Next public release anticipated in the fall of 2013

## Changes Between ESMF-4.0.0rp2 and ESMF-5.2.0.rp2

- [Interface Changes between ESMF-4.0.0rp2 and ESMF-5.0.0](http://www.earthsystemmodeling.org/esmf_releases/non_public/ESMF_5_0_0/ESMF_5_0_0_Interface_Changes.html)
- [Interface Changes between ESMF-5.0.0 and ESMF-5.1.0](http://www.earthsystemmodeling.org/esmf_releases/non_public/ESMF_5_1_0/ESMF_5_1_0_Interface_Changes.html)
- [Interface Changes between ESMF-5.1.0 and ESMF-5.2.0 (PDF)](http://www.earthsystemmodeling.org/esmf_releases/non_public/ESMF_5_2_0/ESMF_5_2_0_Interface_Changes.pdf)
- [Interface Changes between ESMF-5.1.0 and ESMF-5.2.0 (PDF)](http://www.earthsystemmodeling.org/esmf_releases/public/ESMF_5_2_0r/InterfaceChanges510to520.pdf)
- [Interface Changes between ESMF-5.2.0 and ESMF-5.2.0r (PDF)](http://www.earthsystemmodeling.org/esmf_releases/public/ESMF_5_2_0r/InterfaceChanges520to520r.pdf)
- [Interface Changes between ESMF-5.2.0r and ESMF-5.2.0rp1 (PDF)](http://www.earthsystemmodeling.org/esmf_releases/public/ESMF_5_2_0rp1/InterfaceChanges520rto520rp1.pdf)
- There were no Interface Changes between ESMF-5.2.0rp1 and ESMF-5.2.0rp2

## Key Differences

- `use ESMF_Mod` -\> `use ESMF`

<figure>
<img src="images/ESMF_Mod.png" title="ESMF_Mod.png" />
<figcaption>ESMF_Mod.png</figcaption>
</figure>

- keyword arguments are now required for all optional arguments

<figure>
<img src="images/ESMF_Keywords.png" title="ESMF_Keywords.png" />
<figcaption>ESMF_Keywords.png</figcaption>
</figure>

- Argument name changes

<!-- -->

- **<span style="color:red">Ordering of items in container classes (`ESMF_State` and `ESMF_FieldBundle`)</span>**

## Important Interface Changes

- `ESMF_Initialize`
  - Add `logKindFlag=ESMF_LOGKIND_NONE`

<figure>
<img src="images/ESMF_Logging.png" title="ESMF_Logging.png" />
<figcaption>ESMF_Logging.png</figcaption>
</figure>

- `ESMF_GridCompSetEntryPoint` (and `MAPL_GridCompSetEntryPoint`):
  - `ESMF_SETINIT` -\> `ESMF_METHOD_INITIALIZE`
  - `ESMF_SETRUN` -\> `ESMF_METHOD_RUN`
  - `ESMF_SETFINAL` -\> `ESMF_METHOD_FINALIZE`

<figure>
<img src="images/ESMF_SETRUN.png" title="ESMF_SETRUN.png" />
<figcaption>ESMF_SETRUN.png</figcaption>
</figure>

- `ESMF_StateAdd`
- `ESMF_FieldBundleAdd`
  - Both calls now require a list (vector!) of fields, or fieldBundles.

<figure>
<img src="images/ESMF_StateAdd.png" title="ESMF_StateAdd.png" />
<figcaption>ESMF_StateAdd.png</figcaption>
</figure>

We suggest to use MAPL wrappers:

- `MAPL_StateAdd`
- `MAPL_FieldBundleAdd`

<figure>
<img src="images/FieldBundleAdd.png" title="FieldBundleAdd.png" />
<figcaption>FieldBundleAdd.png</figcaption>
</figure>

## Status of the Transition

- Ganymed-3_0 just released
  - Zero diffs for restarts and history output
  - Ability to read/write netCDF restarts
  - Switch to MVAPICH2 (from Intel MPI 3)
  - Switch to Intel 13 real soon
  - Note that the order of variable in netCDF output in now alphabetical and comparison with previous output is more involved

<!-- -->

- SI team plans to convert:
  - DAS
  - Coupled Model
  - MAPL Tutorials

## Known Issues

- Better garbage collection by `VM_Finalize`
- This might cause crashes inside `ESMF_Finalize`
- Workaround: call `MPI_Finalize` instead

## Summary

- Do not rely on order inside `ESMF_State` or `ESMF_FieldBundle`

<!-- -->

- Make use of MAPL

<!-- -->

- If you have issues with converting your code, see any SI team member

<a href="Category:SI_Team" class="wikilink" title="Category:SI Team">Category:SI Team</a> <a href="Category:Brown_Bags" class="wikilink" title="Category:Brown Bags">Category:Brown Bags</a>
