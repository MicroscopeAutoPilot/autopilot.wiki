# Command Line Tool #

## Features

The AutoPilot command line tool provides a number of capabilities for testing and analysis.
It can:

- map the 3D orientation of a lightsheet within a sample for a defocus stack,
- benchmark focus metrics from defocus stacks contained in a folder,
- compute the focus curve for a single defocus TIFF stack,
- estimate resolution from a single image
- compute a focus map for TIFF stack
- compute the FFT power spectrum of each XY slice in a TIFF stack.


## Usage

The Command line tool can be built using Gradle with the following command:

    ./gradlew cmdlinetool

After that the corresponding jar file can be found here:

    ./build/libs/AutoPilotTool.jar

This is an executable jar that can be run with:

    java -jar AutoPilotTool.jar 

This will output the following list of options:

    -~==============================~-
    AutoPilot Command Line Tool       
    Loic Royer 2015 (royer@mpi-cbg.de)
    Argument "FILE" is required
     FILE                            : Tiff file to analyse or folder to run
                                       mComputeBenchmark on.
     -VerboseLog (--verbose-log)     : Verbose logging
     -a (--compute-angles)           : Computes the lightsheet angle in defocus
                                       stack
     -b (--computebenchmark)         : Benchmarks focus measures on folder full of
                                       TIFF files
     -curve (--focus-curve)          : Output focus curve
     -dz (--focus-step-size) N       : focus step size.
     -er (--estimate-resolution)     : Estimate image resolution
     -ff (--file-filter) VAL         : Benchmark: file filter
     -fp (--fit-prob) N              : Fit probability (p-value) threshold
     -io (--image-orientation) N     : Benchmark: measure filter
     -ka (--keep-alive)              : Keep process alive
     -lr (--lateral-resolution) N    : Lateral resolution (e.g. um)
     -map (--focus-map)              : computes a focus map for TIFF stack
     -mf (--measure-filter) VAL      : Benchmark: measure filter
     -nb (--number-bins) N           : Number of bins
     -psf (--psf-support-diameter) N : PSF support diameter.
     -sfft (--stackfft)              : Computes the FFT power spectrum of each XY
                                       slices of a stack.
     -vl (--visualise-lightsheet)    : Visualize light-sheet in 3D
     -wlog (--window-log)            : Output log in dedicated window
