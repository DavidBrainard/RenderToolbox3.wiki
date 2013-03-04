RenderToolbox3 needs to know where to find input files and where to put output files.  Here are the conventions for input files and the preferences you can set for output files.

### Input Files

Matlab path and which()
* BatchRender() and MakeMontage() arguments on pwd() or path
* mappings right-hand values resolved with which()
* not same as shell path, which can't be as long as the Matlab path

AddWorkingPath()
* recursive, temporary
* good idea to add project folder
* current folder automatically added

### Output Files
may be absolute or relative, in which case they depend on pwd().  empty is pwd().

BatchRender() uses a subfolder for each renderer.

temp files
* copy of collada file, adjustments file, geometry dumps, various scene files
* not spectra or images

data files
* multi-spectral .mat files
* others in future?

image files
* MakeMontage() images
* others in future?

#### hints vs get/setpref()
* GetDefaultHints()
* custom hints, default to getpref()
* hints affect only current run
* setpref() affects subsequent runs