# Checkpointing

Checkpointing refers to saving information from a program into a file (the
"checkpoint") such that the program may restart the same calculation by loading
the checkpoint file.

## Advantages of Checkpoints and Restarts

There are many reasons you may wish to add checkpoint-and-restart capability to
your programs or even analysis scripts.

Kitsune, like many other supercomputers, does not support queued jobs with
indefinite runtime.  Thus, if your computational task cannot be completed
within the maximum job walltime, we recommend adding to your program the
capability to restart from a checkpoint file.

Checkpoint-and-restart workflows also support reproducibility and debugging.
If an error only appears millions of core-hours into a calculation, it can be
very helpful to re-compile your program in debug mode and restart from a
checkpoint immediately before the error manifested.

Finally, despite the valiant efforts of system administrators, sometimes
hardware failures or external circumstances render supercomputer malfunctions
unavoidable.  If your supercomputing job is thus halted by the system, you can
benefit greatly from restarting your calculation from the last saved
checkpoint.

## Techniques for Checkpoints and Restarts

In this guide, we outline some of the techniques available for adding
checkpoint-restart functionality to your supercomputing applications.  All of
these techniques implement checkpoint-restart functionality as two basic
program features: first, saving the computation state to a file, and second,
restarting your computation from a saved file.

When designing your checkpoint strategy, it is essential to consider what
information you need to save in order for a later restarted calculation to
yield identical results as if your calculation had run continuously from the
start.  This information depends on what scientific computing algorithms you
are running. For example, a PDE solver that advances the solution from a start
time to an end time by a sequence of time steps may require you to save the
current time, current time step, and current PDE solution state.  If your
algorithm involves pseudo-random number generation, getting the identical
answer from a restarted calculation as from the corresponding continuous
calculation will require you to save and reload the state of your random number
generator so that the sequence of random numbers is identical after any restart
to the sequence you would obtain from a continuously running calculation.

The following sections describe techniques for saving and re-loading program
state information in different programming languages supported on Kitsune.
Many of these techniques rely on HDF5, a common data archival format in
scientific computing.  For more information about HDF5, see the HDF5
documentation at
[https://support.hdfgroup.org/documentation/hdf5/latest/](https://support.hdfgroup.org/documentation/hdf5/latest/).

### Python

#### Using h5py To Save And Load Datasets

If your program data is of a simple numeric type or array, such data is very well-supported by the HDF5 format.

Here is a simple example where we save an array into a checkpoint file and then reload it to continue our calculation.

```
Simple Example
```

For more information, see the `h5py` documentation at [https://docs.h5py.org/en/stable/index.html](https://docs.h5py.org/en/stable/index.html).

#### Using Pickle To Save And Load Python Objects

Sometimes the structure of your Python objects may not be convertible to simple
numeric or string datatypes in a simple manner.

In such cases, it can be very useful to save a complex Python object directly
to a file and then reconstruct the Python object from the file upon restart,
with the conversion to or from binary format handled automatically for you.
Python offers this feature through a process called "pickling" where one
"pickles" Python objects to a file and then "unpickles" Python objects from a
file. Python provides this functionality through the `pickle` module.

```
Simple Example
```

For more information, see the `pickle` documentation at [https://docs.python.org/3/library/pickle.html](https://docs.python.org/3/library/pickle.html).

### Julia

#### Using `JLD2.jl` To Save And Load Julia Data

Julia's `JLD2.jl` package provides a data format (JLD2) based on the HDF5
format while automatically handling serialization and de-serialization of Julia
objects. `JLD2.jl` provides Julia users the advantages of HDF5 format without
requiring users to manually convert Julia objects to HDF5 data structures and
types.

```
Simple Example
```

Note: `JLD2.jl` is a pure Julia package and does not depend on an external,
compiled HDF5 implementation. So you do not need to load a system module for
the C HDF5 library in order to use `JLD2.jl`.

For more information, see the `JLD2.jl` documentation at [https://juliaio.github.io/JLD2.jl/stable/](https://juliaio.github.io/JLD2.jl/stable/).

### C

Requires loading a HDF5 module. (link to Kitsune HDF5 module guide)

#### Using The C HDF5 Interface To Save And Load Datasets

```
Simple Example
```

Documentation for the C HDF5 interface is available at [https://support.hdfgroup.org/documentation/hdf5/latest/](https://support.hdfgroup.org/documentation/hdf5/latest/).

### C++

Requires loading a HDF5 module. (link to Kitsune HDF5 module guide)

#### Using The C++ HDF5 Interface To Save And Load Datasets

```
Simple Example
```

Documentation for the C++ HDF5 interface is available at [https://support.hdfgroup.org/documentation/hdf5/latest/](https://support.hdfgroup.org/documentation/hdf5/latest/).

### Fortran

Requires loading a HDF5 module. (link to Kitsune HDF5 module guide)

#### Using The Fortran HDF5 Interface To Save And Load Datasets

```
Simple Example
```

Documentation for the Fortran HDF5 interface is available at [https://support.hdfgroup.org/documentation/hdf5/latest/](https://support.hdfgroup.org/documentation/hdf5/latest/).
