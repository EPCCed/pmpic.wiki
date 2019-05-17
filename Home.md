# Welcome to the PMPIC wiki

## Physics in PMPIC

The MPIC model is described [here](https://rmets.onlinelibrary.wiley.com/doi/10.1002/qj.3319) and compared to MONC [here](https://rmets.onlinelibrary.wiley.com/doi/abs/10.1002/qj.3532). 

## PMPIC development

Parallel MPIC was developed as part of eCSE project 12-10 "A fully Lagrangian dynamical core for the Met Office NERC Cloud Model" 

## Running PMPIC

Running pmpic should be as simple as executing:

`[mpiexec/aprun ...] /path/to/monc --config=[config file]`

The config file controls which components are run (and in what order) and also runtime parameters. There is also a global_config file which contains basic settings required for MONC to operate. This shouldn't be edited unless you know what you're doing.

The config file and global_config should be placed in the working directory.

The default settings should run a 32^3 gridcell simulation of a spherical plume of moist buoyant air for 8 time units. When run on N processes, it should produce 9N `grids_*.dat` and `parcels_*.dat` files, n per process per time step.

The final files should have timestep number 144, and using `display_parcels.py` as

`python display parcels.py 144 [N]` 

(where N is the number of processes used in the simulation) you should get the following image:

![](https://user-images.githubusercontent.com/17198605/49156538-82419900-f315-11e8-89a3-8533f580acc8.png)

Congratulations you have successfully run PMPIC!

The default case is small and should be able to run on a laptop in around a minute or less.

## Important

When the code is slow, please first try running with
``` bash
export OMP_NUM_THREADS=1
```
as by default OpenMP uses all cores on your system, so you may end out running many more threads+processes than you have cores.

## Components

==> basic_parcelsetup/src/basic_parcelsetup.F90 <==  
!basic parcel setup - parcels are created to fill the volume with n_per_dir parcels per  
!grid cell per direction. Only x, y and z and vol. All the other properties are zero  

==> debugger/src/debugger.F90 <==  
!> General purpose debugger. By changing the priority and other logic we can plug it in  
!! whereever we want in the run to dump out information  

==> decomposition/src/decomposition.F90 <==  
!> Parallel decomposition to determine the grid points and data columns that  
!! are located on this process.  

==> euler_integrator/src/euler_integrator.F90 <==  
!A basic Euler integrator component (superseded by the RK4 integrator component) 

==> grid2partest/src/grid2partest.F90 <==  
!sets up some parcels and grids then tests grid2par  

==> haloswapper/src/haloswapper.F90 <==  
!> Performs halo swapping. In the parallel case this is between neighbouring processes  
!! and in the serial case it still needs to wrap the halos around for the boundary conditions.
**(Not used) **

==> laplinv_test/src/laplinv.F90 <==  
!component that tests the tridiagonal laplacian inversion method  

==> modelsynopsis/src/modelsynopsis.F90 <==  
!> Displays information about the current state_mod of the model run  

==> parcel_mixing/src/parcel_mixing.F90 <==  
! Allows for parcel mixing - both the absorbtion and removal of small parcels and adding in new parcels to fill holes  

==> parcel_splitting/src/parcel_splitting.F90 <==  
! This module splits parcels if they have obtained a stretch larger than 4  
module parcel_splitting_mod  

==> parcelsetup_base/src/parcelsetup_base.F90 <==  
!reads in parcel options from config file and allocates memory.
!Also initialises parcel haloswapping and parcel interpolation routines.
! Does **not** place any parcels, merely allocate memory for them.
! This has to be done by a user-written component.

==> plume_parcelsetup/src/plume_parcelsetup.F90 <==  
!Creates an initial condition of a spherical thermal from Dritschel et al. 2018

==> prescribed_parcel_velocity/src/velocity.F90 <==  
!Component that prescribes parcel velocities according to an analytical velocity field
!(test component - do not use on prodiction runs)


==> readfromfile_parcelsetup/src/readfromfile_parcelsetup.F90 <==  
!Recovers the model state from a saved parcel dump

==> rk4_integrator/src/rk4_integrator.F90 <==   
!Runge Kutta 4th order integrator component   

==> setup_grid/src/setup_grid.F90 <==  
!Component to set up prognostic grids for Moist Parcel In Cell code   
!This should be called before the parcelsetup component   

==> simplesetup/src/simplesetup.F90 <==  
! Sets up the thermal case (Not used)

==> terminationcheck/src/terminationcheck.F90 <==
!> This component will check for termination conditions at stages of the model run and terminate that   

==> vort2vel/src/vort2vel.F90 <==  
!component that obtains the velocity from the vorticity via  
! laplacian(A) = vort, where velocity = -curl(A)   

==> vorticity_tendency/src/vorticity_tendency.F90 <==  
!component that determines the vorticity tendency

==> writeparcels/src/writeparcels.F90 <==  
!very basic parcel and grid writing routine   

==> writegrids/src/writegrids.F90 <==  
!netcdf grid writing routines  

## Included scripts

display_grid.py: displays a field (currently buoyancy)  
display_parcels.py: renders a field based on a Gaussian kernel   
planner.py: calculates the approximate memory footprint of PMPIC (total and per process)  
timing.py: reads previously created timing data (need to specify this beforehand in MONC configuration file)  
visualise.py: older visualisation routine (obsolete?)  

## Writing your own initial condition component

PMPIC comes with two initial condition components. The `basic_parcelsetup` component (which places parcels uniformly in space but does not assign any values to them) and the `plume_parcelsetup` component which sets up the initial condition used [here](https://rmets.onlinelibrary.wiley.com/doi/10.1002/qj.3319). 

To write your own initial condition component, it is easiest to create a copy of the `basic_parcelsetup` directory in `components/` and call it something else (let's say `my_parcelsetup`). Change into this directory and alter the name of `src/basic_parcelsetup.F90` to `src/my_parcelsetup.F90`. Also remember to modify the makefile in this directory to point to the newly renamed file. 

Now to edit `my_parcelsetup.F90`. First of all, change the module name to `my_parcelsetup_mod`. Change the `basic_parcelsetup_get_descriptor` function to 

```Fortran
type(component_descriptor_type) function my_parcelsetup_get_descriptor()
    my_parcelsetup_get_descriptor%name="my_parcelsetup"
    my_parcelsetup_get_descriptor%version=0.1
    my_parcelsetup_get_descriptor%initialisation=>initialisation_callback

  end function my_parcelsetup_get_descriptor
```

Now you can go and edit the subroutine `initalisation_callback` to put in the initial conditions you want.

To enable this component, alter your config file to have the line
`my_parcelsetup_enabled=.true.`
(ensuring that the other parcelsetup components are disabled). 

After recompiling monc you should now be able to use your new component!


## NetCDF libraries

We have made output to Netcdf available in PMPIC. This requires a version of netcdf with parallel netcdf support

These libraries are available under ARCHER as the cray-hdf5-parallel cray-netcdf-hdf5parallel modules. Note that if you change compiler environment (compilation has been tested with the GNU compiler on ARCHER) you may need to unload and then reload the modules.

On your own system you may want to compile this version of netcdf as a standalone version, in which case you will need to set the NETCDF_ROOT environment variable to the path where you compile it. This is a bit tricky. 
Using ldd, you can check both which libraries monc is linked to as well as how libraries (.so files) link to other libraries.

Compilation has been tested using the following libraries:

zlib-1.2.11 (https://zlib.net/)  
hdf5-1.10.4 (https://support.hdfgroup.org/ftp/HDF5/prev-releases/hdf5-1.10/hdf5-1.10.4/src/)  
netcdf-4.6.1 (https://www.unidata.ucar.edu/downloads/netcdf/index.jsp)  
netcdf-fortran-4.4.4 (https://www.unidata.ucar.edu/downloads/netcdf/index.jsp)  

For compilation, extract the tarballs, and make a directory to compile the libraries (e.g. $HOME/dependencies).

For zlib:

```bash
./configure --prefix=$HOME/dependencies/zlib CC=mpicc  
sudo make install
```

For HDF5

```bash
./configure --with-zlib=$HOME/dependencies/zlib --enable-parallel \
--prefix=$HOME/dependencies/hdf5 CC=mpicc CXX=mpicxx FC=mpif90  
sudo make install
```

In some cases. you may need to be even more specific (i.e. provide the full path) about the location of mpicc/mpicxx/mpif90.
For netcdf (C, with the CURL library disabled)

```bash
./configure CPPFLAGS=\
"-I $HOME/dependencies/zlib/include -I $HOME/dependencies/hdf5/include" \
LDFLAGS="-L$HOME/dependencies/hdf5/lib -L$HOME/dependencies/zlib/lib" \
--prefix=$HOME/dependencies/netcdf CC=mpicc FC=mpif90 \
--enable-netcdf4 --disable-dap  
sudo make install
```

For netcdf (FORTRAN, here installed in the same directory after NETCDF C, note you will need both)

```bash
./configure CPPFLAGS=\
"-I $HOME/dependencies/zlib/include -I $HOME/dependencies/hdf5/include -I $HOME/dependencies/netcdf/include" \
LDFLAGS="-L$HOME/dependencies/hdf5/lib -L$HOME/dependencies/netcdf/lib -L$HOME/dependencies/netcdf/lib" \
--prefix=$HOME/dependencies/netcdf CC=mpicc FC=mpif90
sudo make install
```
The compilation settings can be found by running:

```bash
$HOME/dependencies/netcdf/bin/nf-config --all
```


Finally, you may need to set:

```bash
export LD_LIBRARY_PATH="$HOME/dependencies/netcdf/lib:$HOME/dependencies/hdf5/lib:$HOME/dependencies/zlib/lib:$LD_LIBRARY_PATH"
```

and

```bash
export NETCDF_ROOT="$HOME/dependencies/netcdf/"
```
and

```bash
export PKG_CONFIG_PATH="$HOME/dependencies/netcdf/lib/pkgconfig/:$PKG_CONFIG_PATH"
```

Before running. It could be worth adding these to your '''.bashrc''' file. Note, however, that setting the LD_LIBRARY_PATH may cause ncview to generate an error. You may want to set

```bash
export HDF5_DISABLE_VERSION_CHECK=1
```

Or empty the LD_LIBRARY_PATH before using ncview.