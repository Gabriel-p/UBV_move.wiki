# UBV-Move

This wiki explains the basic usage of the `UBV_move` code.


### Install

1. Download the [latest release][1] of `UBV-Move`.
1. Unzip it and move inside the code's folder within a terminal session
   (`$ cd UBV_move`).

#### Linux

1. Install the `pip` tool and the `python3-tk` dependency:

        $ sudo apt-get install python3-pip
        $ sudo apt-get install python3-tk

1. Install the necessary requirements with:

        $ python3 -m pip install -r requirements.txt

#### Windows


1. Download the Python 3.6 version of [Miniconda][2] and install it.
1. Create an environment for the code (within the `UBV_move` folder) and
  install the necessary packages requirements with

        $ conda env create -f environment.yml

1. Activate the environment with

        $ activate ubvenv

This last step (activation of the environment) is necessary, every time a new
terminal session is opened. If this command is not run, the code will not run.

### Running

The code is executed with the command:

    $ python3 UBV_move.py

The parameters that determine the code's analysis of the input cluster(s) are
stored in the `params_input.dat` file.

### Input

The code expects all input photometric data files to exist inside the `input/'
folder. All files stored here will be processed sequentially. The format of the
columns in the input files should follow the order:

    ID  x  y  V  e_V  (B-V)  e_BV  (U-B)  e_UB

Any extra columns will be ignored.

### Output

All output is stored in the `output/` folder. The output files are (`clustname`
is the cluster's name taken from the input data file):

* `clustname_stars_out.dat`: stores all the solutions found for each star,
including absolute magnitudes, intrinsic colors, extinctions, distances, and
spectral types.

* `clustname_A.png`: _(B-V) vs. (U-B)_ two-color diagram (TCD) of all observed
stars, segmented by intervals of V magnitude.

[[images/A.png]]

* `clustname_B.png`: density map of all the extinction and distance values found
for all the observed stars in the CMD in various bin sizes. The maximum density
value is displayed and assumed as the most likely extinction and distance values
for the cluster (these two values can also be fixed via the `params_input.dat`
file).

[[images/B.png]]

* `clustname_C.png`: observed TCD (top left), stars with unique solutions in the
TCD (top right), stars with unique solutions in the CMD with colors associated
to the assigned distances (bottom left), positional chart showing stars with
unique solutions encircled in red (bottom right).
[[images/C.png]]

* `clustname_D.png`: TCD showing only the probable members obtained from the
most likely extinction and distance values (top left), CMD with probable members
shown in blue (top right), positional chart showing probable members encircled
in blue (bottom right).

[[images/D.png]]


[1]: https://github.com/Gabriel-p/UBV_move/releases/latest
[2]: https://conda.io/miniconda.html