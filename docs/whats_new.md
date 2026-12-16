---
title: What's new in the LUMI software stack
search:
  boost: 1
hide:
- navigation
---

# What's new in the LUMI software stack

## Release 20261216

No further releases are planned before the LUMI system maintenance starting on January 11.

-   [SuperLU_DIST](s/SuperLU_DIST/index.md) with HIP support for cpeCray and cpeGNU.

-   Update of [Kokkos](k/Kokkos/index.md) and [Kokkos-kernels](k/Kokkos-kernels/index.md)

-   [ccpe/26.03 containers](c/ccpe/index.md): Update with the software stacks as they will
    be deployed after the system update of January 11. Only minor changes are expected at
    the moment compared to the content of these containers.

    More information will also become available in the 
    ["Expected changes during the January 2027 maintenance" document](https://lumi-supercomputer.github.io/LUMI-training-materials/User-Updates/Update-202701/).


## Release 20261127

-   The `craype-accel-none` module is now available as a way to unload any
    `craype-accel` module without having to know which one is loaded and 
    without the side-effects of using `craype-accel-host` when using the 
    Cray compiler.

-   Hugepages have been disabled for now due to an unpatched security vulnerability.
    Loading the modules will show a warning.

    Hugepages have been disabled in the EasyConfigs of
    [PLUMED](p/PLUMED/index.md) and [GROMACS](g/GROMACS/index.md)
    that used them, but no recompilation should be needed as they were only 
    enabled at runtime when one of the `craype-hugepages*` modules is loaded,
    and these had to be loaded manually.

-   New package: [Umpire](u/Umpire/index.md).

-   [Hypre](h/Hypre/index.md) is now available with ROCm(tm) support, and there is a 
    version of [PETSc](p/PETSc/index.md) using this solver.

-   Update of [carm-roofline](c/carm-roofline/index.md).

-   System update previews:

    -   [ccpe/26.03-noRocm-SP7-LUMI container](c/ccpe/index.md): Contains a preview of the
        26.03 toolchains that will be used on LUMI after the upgrade, based on ROCm(tm) 7.0.3.
    
        User-installable from [ccpe-26.03-noRocm-SP7-LUMI.eb](c/ccpe/ccpe-26.03-noRocm-SP7-LUMI.md)
        and may need to be re-installed as the container evolves.

        The container has changed a little for this release of the LUMI Software Stack and
        rebuilding is encouraged.

    -   [ccpe/26.03-rocm-7.2.4-SP7-LUMI container](c/ccpe/index.md): Less mature but closer to
        what we expect the system to be like after the system update. Contains a preview of the
        26.03 toolchains based on ROCm(tm) 7.0.3 and over time we will build up 26.04 toolchains
        that actually use mostly the same compilers and libraries as 26.03 (and basically the 
        26.03 Cray Programming Environment), but with ROCm(tm) 7.2.4. Not all functionality is
        supported in this version. In particular, the ROCm(tm) flang compiler cannot be used
        as it is not compatible with the Fortran modules of Cray MPICH and not supported by
        Cray LibSci (and other libraries with Fortran interfaces).

        User-installable from [ccpe-26.03-rocm-7.2.4-SP7-LUMI.eb](c/ccpe/ccpe-26.03-rocm-7.2.4-SP7-LUMI.md)
        but with a higher chance that it will need re-installation to 
        maintain full functionality.

    -   We have made the switch to AOCC 5.2.0 (from 5.1.0) in 26.03, and from EasyBuild 5.4.1 to 
        EasyBuild 5.4.2.
    
    -   Switch to a security fixed version of [Brotli](b/Brotli/index.md). If you are already using
        Brotli from 26.03, you will need to change to the 1.2.1 modules and may have to rebuild 
        modules that load the former 1.2.0 module.


## Release 20161105

-   Users of [carm-roofline](c/carm-roofline/index.md) who installed before October 23, 2026
    should re-install the package as it pulled in a dependency with a security vulnerability. 

-   Users of [VisIt](v/VisIt/index.md) should also consider re-installing once the Cray
    Python modules are fixed.

-   Some minor corrections to the documentation: [libxc](l/libxc/index.md),
    [LAMMPS](l/LAMMPS/index.md).

-   Correction to the [course EasyConfigs](e/eb-tutorial/index.md).


## Release 20261028

-   Security warnings for the old [PyTorch](p/PyTorch/index.md),
    [jax](j/jax/index.md), [TensorFlow](t/TensorFlow/index.md) and
    [mpi4py](m/mpi4py/index.md) containers.

-   [EasyBuild/5.4.1](e/EasyBuild/index.md)  in 26.03 with fixed version of certifi.


## Release 20261014

-   Stronger recommendation to use the LAIF containers for [PyTorch](p/PyTorch/index.md).

-   New packages: [FDS - Fire Dynamics Simulator](f/FDS/index.md).

-   Updated packages:

    -   [AWS OFI plugin for the 26.03 ccpe container](a/aws-ofi-nccl/index.md).

    -   [AdaptiveCpp](a/AdaptiveCpp/index.md)

    -   [CuPy](c/CuPy/index.md)

    -   [ELPA](e/ELPA/index.md) and [PETSc](p/PETSc/index.md) and various dependencies with the Cray compilers,
        the latter triggered by a porting project using the Cray Fortran compiler.

    -   [magma](m/magma/index.md)

    -   [RSPt](r/RSPt/index.md)

-   Archived the buggy [VASP 6.6.0 version](v/VASP/index.md).


## Release 20260925

-   New pre-installed package in 25.03 and later: 
    [libzip](l/libzip/index.md).

-   New or updated user-installable packages: [FFmpeg 9.0.1](f/FFmpeg/index.md)
    and [VASP 6.6.1](v/VASP/index.md).

    **The VASP developers report a serious issue with VASP 6.6.0, so please switch
    to VASP 6.6.1 as soon as possible if you're using 6.6.0.**

-   Improvements to 26.03 user-installable packages: Switched from the no longer 
    maintained [Szip](s/Szip/index.md) libraries to [libaec](l/libaec/index.md).


## Release 20260916

-   New version with bug fixes of [lumi-container-wrapper](l/lumi-container-wrapper/index.md).

-   [QuantumESPRESSO GPU version](q/QuantumESPRESSO/index.md). This is currently a rather
    bare-bones version and performance is not yet optimal either. The latter will improve
    significantly ones ROCm(tm) 7 is fully supported on the system.

-   Version of [seff](s/seff/index.md) compatible with the version of Slurm after the
    2 September 2026 mandatory system update.

-   Other updates: [OpenFOAM dev version](o/OpenFOAM/index.md) and
    [dlb](d/dlb/index.md).

-   New package: [carm-roofline](c/carm-roofline/index.md).

-   Additional software packages for the 26.03 container environment and a slightly updated
    EasyConfig for [ccpe/26.03-noRocm-SP7-LUMI](c/ccpe/index.md).


## Release 20260824

-   [VASP 6.6.0 with GPU support](v/VASP/index.md) though without any optional component.

-   [OpenMM via lumi-container-wrapper](o/OpenMM/index.md) as a customisable alternative for
    the CSC `openmm` modules.

-   Extensions to the [`ccpe/26.03` container](c/ccpe/index.md) - Re-installation recommended:

    -   `cpeAOCC` in `partition/L` and `partition/G`.

    -   An effort to get the `ftn` Fortran compiler wrapper working with `cpeAMD` by replacing
        the Fortran compiler in the `rocm/7.0.3` module with classic Flang.


## Release 20260804

-   [Score-P 10.0](s/Score-P/index.md)

-   A build recipe for [Yambo with SLEPc](y/Yambo/index.md)

-   Fix an output issue in [WPS](w/WPS/index.md)

-   Update of some of the [ROCm modules documentation](r/rocm/index.md)


## Release 20260616

-   New spack modules based on a recent Spack release, with config files for CPU and
    GPU installations, making use of CPE components but without pre-installed software. 
    The idea is to make optimal use of [Spack environments](https://spack-tutorial.readthedocs.io/en/latest/tutorial_environments.html).

-   Development version of the AMD Flang compiler based on the new generation Flang in the module
    [AMD-flang-experimental/23.2.1-cray-mpich-8.1.33](a/AMD-flang-experimental/index.md). 
    Do [read this page before using](a/AMD-flang-experimental/index.md).

-   Update to the [lumi-tools module](l/lumi-tools/index.md) with some improvements to 
    tools that are only for LUST members, but also with two new tools: 
    `pushover` to send notification to the [pushover service](https://pushover.net/)
    and `pushslack` to send notifications to [Slack](https://slack.com/).
    These can be used, e.g., in job scripts to receive a notification when a job starts
    as e-mail notification are not provided on LUMI.
    See the manual pages for these commands and the 
    [page in the LUMI software library](l/lumi-tools/index.md)
    for further information.


## Release 20260527

-   New version of [lumi-tools](l/lumi-tools/index.md) with additional information shown
    in various tools. The output of `lumi-workspaces` has a totally different layout, but
    the old version is still available as the `lumi-workspaces-classic` command.

-   Updated [`lumio` module](l/lumio/index.md) with a bug fix for `lumio-conf`.
    Users who configured their `rclone` setup with `lumio-conf` should regenerate
    their `rclone.conf` file.

-   Additions to the [rocm/6.3.4-extras](r/rocm/index.md) and [rocm/6.4.4](r/rocm/index.md)
    documentation with more instructions on how to use the modules.


## Release 20260520

-   Fixes to [rocm/6.3.4-extras](r/rocm/index.md) and [rocm/6.4.4](r/rocm/index.md)
    so that the ROCm(tm) profiles should work.
-   [lumio-ext-tools/1.0.0 module](l/lumio-ext-tools/index.md) has been removed as it
    has a security issue.


## Release 20260505

-   Security fix of `rclone` via new [lumio-ext-tools/1.1.0](l/lumio-ext-tools/index.md)
    module, now also automatically loaded by the [`lumio`module](l/lumio/index.md).

    The former `lumio-ext-tools/1.0.0` module will be removed at the next software stack
    update.


## Release 20260504

-   Update to the documentation of [QuantumESPRESSO](q/QuantumESPRESSO/index.md)
    based on experience gained from a ticket.

-   Corrected a typo in the modulefiles of [buildtools](b/buildtools/index.md).

-   A minor improvement to the EasyConfig for [Celerity 0.7.0](c/Celerity/index.md).


## Release 20260416

-   Updated message-of-the-day

-   Added the `lstopo` command to the [systools](s/systools/index.md) module so that the
    experiments in the notes of the bindings talk of the intro course
    can again work (update follows at the course on April 22).

-   New version of [lumi-training-tools](l/lumi-training-tools/index.md)
    for the intro course on April 22.

-   Removing some older recipes that don't work properly anymore after
    the January 2026 system update.


## Release 20260317

-   Local-LAIF module that makes the LUMI AI Factory modules available.

-   [VASP 6.6.0 for CPU](v/VASP/index.md) with dependencies
    [mctc-lib](m/mctc-lib/index.md) and 
    [DFTD4](d/DFTD4/index.md)

-   [Neko 1.0.1](n/Neko/index.md). Note though that the performance of
    the cpeCray version is currently not very good as `-O0` had to be
    used for Fortran as one of the files introduced wrong results when
    compiled with a higher level of optimisation.


## Release 20260312

-   Some fixes in the LUMI Software Library that didn't make it in the
    previous release.


## Release 20260311

-   A new message-of-the-day warning for the new Terms of Use for LUMI.

-   [`rocm/6.3.4-extras` module](r/rocm/index.md) that can replace the
    `rocm/6.3.4` module on the system but provides the new ROCm(tm)
    compute and systems profilers and debug and address sanitizer
    libraries.


## Release 20260305

-   Many base packages for LUMI/25.09. This is a somewhat experimental stack.
    It is the first stack to use Cray MPICH 9, which is currently based on the
    MPICH 4.1 codebase and hence a big upgrade over Cray MPICH 8.1 which was
    still based on MPICH 3.4a. The stack also uses its own ROCm(tm) module 
    rather than using the default system version as ROCm(tm,) 6.4 is the best
    match with CCE 20.

    As a result of this, users should be very much aware that the default for 
    the HPC Cray programming environment, is to run applications with a default
    set of libraries, which are those of version 25.03 of the programming 
    environment. Therefore, even though at compile time you would be using 
    Cray MPICH 9.0, at run-time you'd be using Cray MPICH 8.1 and this can lead
    to issues as your application may expect functionality that is not present
    at run-time. The solution is to adapt `LD_LIBRARY_PATH` and there are different
    ways to do that, explained in [a slide of the CPE lecture in the intro 
    course](https://lumi-supercomputer.github.io/LUMI-training-materials/2day-20251020/102-CPE/#warning-1-you-do-not-always-get-what-you-expect).
    Please check these materials carefully before using LUMI/25.09. The easiest
    way to run in a proper environment is likely to simply load the
    `lumi-CrayPath` module after loading all other modules, and to reload it
    after every change to the modules.

    There are also already a few user-installable packages for LUMI/25.09, mainly
    some configurations of [GROMACS](g/GROMACS/index.md) and 
    [ADIOS2](a/ADIOS2/index.md) and its dependencies.

    LUMI/25.09 is meant for experienced users who understand how the HPE Cray 
    Programming Environment works and for those cases where upgrading to
    LUMI/25.09 solves issues in 25.03. Other users are recommended to use
    LUMI/25.03.

-   [cotainr](c/cotainr/index.md) in LUMI/25.03 with new base images for ROCm
    containers. The `lumi-g` image is now based on the Ubuntu AI containers
    from the LUMI AI factory.

-   [NAMD](n/NAMD/index.md) needed new checksums and a change to the HIP patch.
    The 23.09 and 24.03 versions have been archived as there are various issues
    with those.

-   New version of [dlb](d/dlb/index.md) for LUMI-G in 25.03.

-   EasyConfig as an example of how to do a development version of 
    [OpenFOAM](o/OpenFOAM/index.md). This is unsupported though as we don't
    support alpha, beta or development versions of software. These are meant
    for people who can debug and hence also install such software themselves.

-   A new EasyConfig for [ABINIT](a/ABINIT/index.md), contributed by the developers.

-   A new CPU version of [QuantumESPRESSO](q/QuantumESPRESSO/index.md) for 25.03.

-   A new version of [Siesta](s/Siesta/index.md) for GPU in 25.03.

-   [GPAW 25.7.0](g/GPAW/index.md) for CPU and GPU in 25.03.

-   Some configurations of the [TAU profiler](t/TAU/index.md).

-   Some performance issues fixed with [CP2K](c/CP2K/index.md) for GPU in 25.03.
    This will require re-installing if you already installed the package. Before
    doing so, first remove `$EBU_USER_PREFIX/ebfiles_repo/LUMI-25.03/LUMI-G/CP2K`.

-   [VeloxChem](v/VeloxChem/index.md) for LUMI/25.03.

-   An update to the [QUDA](q/QUDA/index.md) package for LUMI/25.03.


## Release 20260219

-   Updated version of [cotainr](c/cotainr/index.md) in `LUMI/24.03` and `CrayEnv`.
    A version for 25.03 is forthcoming, but we are waiting for a container with a
    newer ROCm(tm) version that better aligns with the system ROCm(tm).

-   Fix support for Cray Fortran in CMake in [buildtools](b/buildtools/index.md).

-   Improvements to the documentation for [ROCm(tm)](r/rocm/index.md) and
    [PyTorch](p/PyTorch/index.md), also linking to the 
    [documentation of the LUMI AI factory](https://docs.lumi-supercomputer.eu/laif/software/ai-environment/).

-   New contributed EasyConfig for [MicroHH](m/MicroHH/index.md).

-   Some [fixes for permission issues with the ROCm EasyConfigs](r/rocm/index.md).

-   Clean-up of deprecated modules.


## Release 20260211

-   Additional [METIS](m/METIS/index.md) and [ParMETIS](p/ParMETIS/index.md) modules with clearer
    naming. They will replace the old naming in the next software stack.

-   Additional [ROCm(tm)](r/rocm/index.md) versions: 

    -   Version 6.2.4 as an alternative version for 25.03 as that version of the Cray Programming
        Environment was really tested with ROCm 6.2 and as we have seen one user code where this
        solved issues.

    -   Version 6.4.4 is available in CrayEnv and will be used in the 25.09 LUMI stack.

    -   Version 6.1.3 is available as a user-installable module and intended for some very 
        specialised use with the 23.09 stack as it is the only version of ROCm(tm) compatible
        with the current driver and based on LLVM 17, the version used by the Cray compilers
        in 23.09.

    -   Version 7.0.3 is offered as a user-installable module. There are no compatible Cray 
        Programming Libraries at the moment. There is no compatible MPI implementation on 
        LUMI and RCCL is also broken. It is basically useful to experiment with a single
        process and mostly on a single GPU.

-   Many additional user-installable EasyConfigs, including recipes for
    [Amber](a/Amber/index.md), [CP2K](c/CP2K/index.md) for GPU,
    [GROMACS 2026](g/GROMACS/index.md) including a new HIP version,
    [hipfort](h/hipfort/index.md), [LAMMPS](l/LAMMPS/index.md),
    [VASP](v/VASP/index.md), [WRF-SFIRE](w/WRF-SFIRE/index.md),
    [WPS](w/WPS/index.md) for use with WRF-SFIRE 
    and some dependencies for VeloxChem.


## Release 20260202

-   Fixes to [GROMACS](g/GROMACS/index.md) recipes in 24.03 and new recipes for
    CPU-only versions for 25.03.

    Versions form 23.09 have been archived as we expect MPI issues with most of them.

-   Fix for EasyBuild 4.8.2 so that some old EasyConfigs may build again, without 
    guarantee that they will also run properly.


## Release 20260130

-   [lumi-container-wrapper](l/lumi-container-wrapper/index.md) is now also available
    in 25.03.

-   Fix to the `htop` command in the [systools](s/systools/index.md) module

-   Fix for an infinite loop in LMOD when loading a different version of the LUMI
    stack with a toolchain loaded in another version of the stack.

-   Various minor other fixes to user-installable packages.


## Release 20260123

-   Official release of the 25.03 software stack. The LUMI Software Library should
    now be a lot more consistent with what is on the system. A number of EasyBuild
    recipes though isn't functioning anymore but have not yet been archived as we
    are looking for solutions.

-   Some additional warnings in modules about software that doesn't work anymore.

-   EasyConfigs for several configurations of [Score-P](s/Score-P/index.md) and
    [Scalasca](s/Scalasca/index.md).

-   EasyBuild recipes for modules for containers based on ROCm(tm) before 6.1
    have been removed as these containers are not supported on the current
    GPU driver.


## Release 20260121

-   First fixes for the modified ROCm version after the January 2026 system update
    have been implemented.

!!! Note "Inconsistent state"
    <span style="color:DarkRed">
    The software available on the system may not completely correspond to what the
    LUMI Software Library claims. This is because after an update, the system is made
    available to users again as soon as the basic system software and programming
    environment are installed, but before all application software stacks can be 
    installed.
    </span>


## Release 20251212

-   [VeloxChem](v/VeloxChem/index.md) and dependencies

-   Additional warnings about deprecated modules.

-   A number of 24.11 EasyConfigs for the ccpe container now documented in the
    LUMI Software Library.

-   A number of 25.03 EasyConfigs for the ccpe container now documented in the
    LUMI Software Library. 

    This is at the same time a preview of the software stack that can be 
    expected after the January 2026 system update.


## Release 20251203

-   Update of the message-of-the-day and messages for the LUMI and cpe modules
    indicating what is expected after the January 2026 system update.


## Release 20251130

-   Various minor documentation corrections, including one to 
    one of the [PyTorch](p/PyTorch/index.md) recipes which showed wrong
    versions of some components.

-   Preparations for rolling out EasyBuild 5 in future software stacks, including
    switching to a patched MesonNinja EasyBlock in the EasyBuild module itself
    rather than in the location for custom EasyBlocks.

-   Improvements to the fortune text shown at login.


## Release 20251117

-   Update to the [Alphafold](a/Alphafold/index.md) license information as
    version 2 had some restrictions that not every user may realise, but version 3
    is unsupportable by LUST due to the license restrictions.

-   [QuantumESPRESSO 7.4.1](q/QuantumESPRESSO/index.md) CPU-only

-   A small fix for the [GROMACS 2025.1](g/GROMACS/index.md) recipe.

-   Recipes for [dlb](d/dlb/index.md) and [Extrae](e/Extrae/index.md)
    contributed by the developers of those packages.

-   [Score-P 9.3](s/Score-P/index.md), contributed by the developers of the package.


## Release 20250930

-   [OpenFOAM.com v2506](o/OpenFOAM/index.md) build recipe and clean-up of the 
    recipes for OpenFOAM.org version 12 and 13, with builds of the main release
    and latest patch version of each, deprecating the older EasyConfigs.

    The update also includes a fix for the [SZ EasyConfigs](s/SZ/index.md) as
    the sources have recently been moved to a different repository.

-   [Open MPI 5 with ROCm support for SlingShot](o/OpenMPI/index.md). 
  
    Note that is is an entirely experimental version offered for people with thorough
    knowledge of Open MPI 5. Cray MPICH remains our recommended MPI implementation
    and the one for which we do build software.

-   A fix for an issue with one of the [Charm++ EasyConfigs](c/Charm++/index.md)
    used in the [NAMD builds](n/NAMD/index.md).

-   The [GROMACS documentation](g/GROMACS/index.md) has been updated.


## Release 20250916

-   New Pytorch container based on [PyTorch 2.7.1](p/PyTorch/index.md) with AITER.
    The container is still a bit experimental and a step towards trying to get
    newer versions of vLLM to work on LUMI.
-   Two new recipes for [NAMD on GPU](n/NAMD/index.md): One more efficient but
    limited to a single node, and one with MPI support.
-   New [ELPA](e/ELPA/index.md) recipe.
-   Slight improvement to the documentation of [Open MPI](o/OpenMPI/index.md).


## Release 20250909

-   Documentation improvements  and Lustre support for MPI I/O for the 
    [ccpe containers](c/ccpe/index.md).

    Lustre support requires re-installing the container module.
    Please re-install from within the 
    `/appl/local/containers/LUMI-EasyBuild-containers/easybuild/easyconfigs/c/ccpe`
    subdirectory to avoid accidentally re-installing an older version.

-   New recipe for [OpenFOAM 13](o/OpenFOAM/index.md)


## Release 20250806

-   [VASP 6.5.1](v/VASP/index.md) recipe (contributed by a user).

-   Improvements to the [ccpe containers](c/ccpe/index.md): Better procedure to
    run with the containers.
   
    Use of the `ccpe-srun` script requires re-installing the container module.
    Please re-install from within the 
    `/appl/local/containers/LUMI-EasyBuild-containers/easybuild/easyconfigs/c/ccpe`
    subdirectory to avoid accidentally re-installing an older version.


## Release 20250729

-   Improved documentation for [lumi-container-wrapper](l/lumi-container-wrapper/index.md)
    clearly mentioning the license restrictions when using packages from the regular 
    Anaconda repositories. Warnings have also been added to the modules.

-   Improvements to the [ccpe containers](c/ccpe/index.md). Users of the `-B-` versions
    will have had most of those improvements already, while users of the `-C-` versions
    need to re-install. Please re-install from within the 
    `/appl/local/containers/LUMI-EasyBuild-containers/easybuild/easyconfigs/c/ccpe`
    subdirectory to avoid accidentally re-installing an older version.

-   Two new [PyTorch](p/PyTorch/index.md) containers, including one for PyTorch 2.7. 
    There were also some improvements to the scripts provided for all PyTorch 2.6 and
    2.7 containers to bring their behaviour closer to that of the CSC-provided
    `pytorch` modules.

-   Improved [JAX](j/jax/index.md) containers. These containers now support some 
    CSC-style scripts and have a pre-defined virtual environment with tools to pack
    the Python installation in the virtual environment in a filesystem-friendly way
    similar to the [PyTorch](p/PyTorch/index.md) containers.


## Release 20250724

-   New version (0.4.2) of [lumi-container-wrapper](l/lumi-container-wrapper/index.md).
-   Updated EasyConfigs for the [ccpe](c/ccpe/index.md) containers. Re-installation is recommended, and 
    please install from the directory `/appl/local/containers/LUMI-EasyBuild-containers/easybuild/easyconfigs/c/ccpe`
    to ensure that EasyBuild does not use the older cached EasyConfig file. 
-   Version 9.2 of [Score-P](s/Score-P/index.md).
-   [Celerity](c/Celerity/index.md), a C++ library fro programming on clusters with accelerator nodes.

## Release 202560707

-   New contributed EasyConfigs: [MicroHH](m/MicroHH/index.md), [WRF-SFIRE](w/WRF-SFIRE/index.md) and
    matching version of [WPS](w/WPS/index.md).


## Release 20250630

-   Update of the [HPE HPC Affinity Tracker tool (`hpcat`)](https://github.com/HewlettPackard/hpcat)
    in the [lumi-CPEtools modules](l/lumi-CPEtools/index.md) modules for `LUMI/24.03`.

-   Recipe for [GPAW 25.1.0](g/GPAW/index.md) for LUMI-C built with [libvdwxc](l/libvdwxc/index.md).

-   [magma](m/magma/index.md) and [CuPy](c/CuPy/index.md) built with ROCm 6.2.2, for the developer
    version of GPAW with ROCm GPU support (no EasyConfig for the developer version though).

-   The [SEACAS Exodus library](s/seacas-exodus/index.md) compiled with the GNU compilers.


## Release 20250526

-   Containers with the Cray Programming Environment version 24.11 and 25.03: 
    [ccpe](c/ccpe/index.md).

    Note that these containers are only meant for users who understand very well
    how the programming environment works and how environments and modules work
    on an HPC system. They are not meant for beginners. Features and support are 
    limited. 25.03 is also not fully functional on the GPU nodes as it requires
    ROCm(tm) 6.3 which is not supported by the current driver.

-   The remark on the availability of GPU support in
    [QuantumESPRESSO](q/QuantumESPRESSO/index.md) has been updated in the 
    documentation page.

-   Corrected the name of a [TensorFlow](t/TensorFlow/index.md) EasyConfig.

-   Some bugfixes in the visibility of modules.


## Release 20250521

-   [Score-P 9.0](s/Score-P/index.md) and a bugfix release of
    [Scalasca](s/Scalasca/index.md).

-   As `htop` was broken in `systools/24.03-1`, this module is replaced with
    [`systools/24.03-2`](s/systools/index.md) which still contains `pbzip2`

-   Software stack for LUMI-D, provided in `partition/D`.
    Some packages take a lot of time to compile. Yet because so many different
    configurations are possible and full testing is not possible with the size
    of LUST, they are offered as user-installable packages. Some base packages
    are pre-installed though in a standard configuration that should fit most
    work on LUMI.

    Visualisation packages include [ParaView](p/ParaView/index.md), 
    [VisIt](v/VisIt/index.md) and the [VTK libraries](v/VTK/index.md).

    As we have no upstream support for most of these tools, they can only be offered
    "as-is" with no guarantee that we can solve all issues. Often one may be better
    served by containerised visualisation software, but there are cases where those cannot
    be used and we want to focus on those use cases. So these packages are not meant to
    be a replacement of the packages offered in the LUMI web interface.


## Release 20250429

-   [Vampir](v/Vampir/index.md) has been upgraded to version 10.6.1. 
    The [VampirServer](v/VampirServer/index.md) recipes will be ported on request.
-   [systools](s/systools/index.md) update to `systools/24.03-1`, which now
    also includes `pbzip2`, a parallel implementation of bzip2 compression.

    Note that `pbzip2` is unmaintained software, so we cannot guarantee that we
    can keep offering this tool.

-   [GROMACS 2024.3](g/GROMACS/index.md) with CP2K QM/MM support.

## Release 20250415

-   Updated containers for [PyTorch](p/PyTorch/index.md) and [jax](j/jax/index.md).

    The PyTorch 2.6 container modules now also provide wrappers similar to the CSC 
    modules.
    
-   [ESMF](e/ESMF/index.md) with support for MPI and PIO
-   [OpenFOAM 12](o/OpenFOAM/index.md) with [ParMETIS](p/ParMETIS/index.md)
-   [fpocket](f/fpocket/index.md)


## Release 20250331

-   [GROMACS 2025.1](g/GROMACS/index.md) EasyConfigs
-   [STRUMNPACK 7.0.1](s/STRUMPACK/index.md) EasyConfig ported to 24.03  
-   [libxc](l/libxc/index.md) packages come without a checksum for now 
    as it appears those change over time 
    ([libxc GitLab issue #511](https://gitlab.com/libxc/libxc/-/issues/511)).

## Release 20250321

-   The [`PRoot`](p/PRoot/index.md) module now provides the `proot` command for `partition/container` in
    the LUMI software stacks. Its main use case is to enable the developement of EasyConfigs that modify
    an existing container and install it together with a module file for bindings etc. in 
    `partition/container`. This will, e.g., be used in upcoming recipes for containers with more recent
    or experimental versions of the HPE Cray Programming Environment.
-   [Kokkos](k/Kokkos/index.md) and [Kokkos-kernels](k/Kokkos-kernels/index.md) for 
    cpeGNU and cpeAMD.
-   Modified build recipe for [PETSc](p/PETSc/index.md), now using an external build of Kokkos.


## Release 20250227

-   Replaced PLUMED 2.9.2 with [PLUMED 2.9.3](p/PLUMED/index.md#user-installable-modules-and-easyconfigs),
    with updated EasyConfigs for [GROMACS](g/GROMACS/index.md#user-installable-modules-and-easyconfigs) and 
    for one of the [CP2K](c/CP2K/index.md) variants.
-   A bugfix in one of the [PETSc](p/PETSc/index.md) build recipes.
-   Extra development version of [Wannier90](w/Wannier90/index.md) as the released version 3.1.0 has some
    [known issues with GCC 12/13](https://github.com/wannier-developers/wannier90/issues/521).
-   Spack modules are no longer automatically included in the output
    of module spider, to speed up the generation of the Lmod cache
    and make the output of `module spider` less confusing.


## Release 20250214

-   EasyConfig for [Elk 10.3.12](e/Elk/index.md) contributed by Johan Hellsvik (KTH).
-   EasyConfigs for [VASP 6.5.0](v/VASP/index.md) and dependencies.


## Release 20250203

-   User-installable [feh](f/feh/index.md) image viewer, with dependencies
    [Imlib2](i/Imlib2/index.md) and [libexif](l/libexif/index.md)
-   User-installable [singularity-AI-bindings](s/singularity-AI-bindings/index.md)
    module as used in the February 2025 AI training. Please check the documentation as this
    module is meant for some very specific AI software containers and not for just any such
    container!
-   Update to the [VASP](v/VASP/index.md/#tuning-recommendations) documentation, documenting why the STOPCAR
    `LABORT` option should not be used on LUMI and is not turned on in our build
    recipes.
-   Some improvements to the warnings given when loading containers with ROCm versions
    other than the current system version.


## Release 20250115

-   Inclusion of the [HPE HPC Affinity Tracker tool (`hpcat`)](https://github.com/HewlettPackard/hpcat)
    in the [lumi-CPEtools modules](l/lumi-CPEtools/index.md) modules for `LUMI/24.03`.
-   Updated EasyBuild container module recipes for
    [jax](j/jax/index.md), [mpi4py](m/mpi4py/index.md), [PyTorch](p/PyTorch/index.md),
    [rocm](r/rocm/index.md) and [TensorFlow](t/TensorFlow/index.md).
-   EasyConfig for [AdaptiveCpp](a/AdaptiveCpp/index.md) 24.10.0 in `LUMI/24.03`.
-   Corrections to some EasyConfigs for 
    [CP2K](c/CP2K/index.md), [LAMMPS](l/LAMMPS/index.md) and
    [libxsmm](l/libxsmm/index.md).


## Release 20241129

-   Removing the last update of [`cotainr`](c/cotainr/index.md) as it contains an annoying bug.
-   Update of the `lumio-conf` tool in the [lumio](l/lumio/index.md) module. Note that the name
    of the endpoints in the rclone configuration file has changed to align with the names used
    by the credential management web interface config files and those generated by the tools in
    Open OnDemand.
-   [Neko](n/Neko/index.md) for cpeGNU and cpeCray. There is a known issue with cpeGNU though.
-   [VASP](v/VASP/index.md) for LUMI/24.03
-   [CP2K](c/CP2K/index.md) for LUMI/24.03 fix. Re-install if you get suspicious results and 
    make sure you do so from the directory with the EasyConfig 
    (`/appl/lumi/LUMI-EasyBuild-contrib/easybuild/easyconfigs/c/CP2K`) and use the `-f`
    flag to force re-installation.

## Release 20241112

-   Updated version of [`cotainr`](c/cotainr/index.md) with some bug fixes and minor enhancements.
    The [on-line documentation of cotainr](https://cotainr.readthedocs.io/en/2024.10.0/)
    has also been updated to reflect the changes on LUMI after the September 2024 maintenance
    period.
-   A correction to one of the [CP2K with PLUMED](c/CP2K/index.md) recipes.
-   [GPAW](g/GPAW/index.md) recipes for 24.03.
-   Python support for [Amber with AmberTools](a/Amber/index.md)

## Release 20241024

-   Fix for `htop` on `LUMI/24.03` so that it is now in [systools/24.03](s/systools/index.md).

-   [cotainr](c/cotainr/index.md) in `LUMI/24.03` to avoid user confusion as many users
    expect to find the most recent cotainr in the most recent LUMI stack.

-   [hpcat](h/hpcat/index.md) experimental tool to study bindings (Cray compiler only)

-   Updated [singularity-bindings](s/singularity-bindings/index.md)

-   [ELPA](e/ELPA/index.md) for cpeCray and ROCm 6 (some performance degradation observed)

-   Fixes for double linking of LibSci in some [PETSc](p/PETSc/index.md) EasyConfigs

-   [GROMACS+PLUMED](g/GROMACS/index.md) for CPU with full Python support for Cray Python.

## Release 20241004

-   [ROCm 6.2.2 in LUMI/24.03 partition/G](r/rocm/index.md). Note that this module does
    not work well with the CCE compilers prior to version 18 (still in beta and not on
    the system) as the bytecode generated by LLVM 18 used in ROCm 6.2 causes errors
    during linking.

-   Update to [cotainr](c/cotainr/index.md) in CrayEnv.

-   [STAR rna sequencing](s/STAR/index.md) EasyBuild recipe.

-   Fix for the visibility problems in the LUMI stack.


## Release 20241002

-   Extra configuration for [Score-P](s/Score-P/index.md).

-   Configurations of [GROMACS](g/GROMACS/index.md) with [PLUMED](p/PLUMED/index.md).

-   Deprecation warnings for old Spack modules.


## Release 20240927

-   Modules to load the local CSC and quantum computing stacks (`Local-CSC` and `Local-quantum`)

-   Framework to stop indexing the Spack modules and avoid indexing the modules from the local
    stacks unless explicitly requested.

    Do `module help ModuleFullSpider/on` for more information. 


## Release 20240920

-   [lumi-container-wrapper](l/lumi-container-wrapper/index.md) updated with an openSUSE
    LEAP 15.5 image and installed in CrayEnv, LUMI/23.12 and LUMI/24.03.

-   Updated EasyConfigs for [R](r/R/index.md) for LUMI/2024.03

-   [Score-P](s/Score-P/index.md) for LUMI/2024.03, cpeAOCC version missing due to
    instrumentation issues. 


## Release 20240916

-   See the [user update after the august-september 2024 maintenance](https://lumi-supercomputer.github.io/LUMI-training-materials/User-Updates/Update-202409/)
    for a more complete list of changes.

-   New software stacks for the 23.12 and 24.03 versions are provided.

    -   `LUMI/24.03` is our preferred software stack and the only one we can fully support.
        We already provide a lot of user-installable EasyConfigs for this stack.

    -   `LUMI/23.12` is offered as-is. We do not intend to develop much software on top of it
        as it will likely be rather short-lived and as we do not receive upstream support for 
        this stack as it does not officially support ROCm 6.0. As most software versions are 
        the same as in 23.09, it should be easy to update build recipes and give you some
        bug fixes in the GNU and CCE compilers. The AMD compilers in both cpeAOCC and
        cpeAMD though are much newer versions with all consequences this has...

-   Several build recipes for `LUMI/23.09` have been revised to try to work around problems.
    Note however that the preferred solution is to move to `LUMI/24.03`.

-   Several old build recipes that we know do not work properly anymore, have been archived.


## Release 20240909

-   Internal release only as the system was down much longer than expected due to 
    a power delivery issue.

-   The first fixes to be able to use old programming environments again, at
    least to run on LUMI.

-   See the [user update after the august-september 2024 maintenance](https://lumi-supercomputer.github.io/LUMI-training-materials/User-Updates/Update-202409/).


## Release 20240807

-   A fix for problems with [buildtools-python](b/buildtools-python/index.md)
    in the version for Cray Python in LUMI/23.09.

-   New package: [Yambo](y/Yambo/index.md) (CPU-only)

-   [QuEST](q/QuEST/index.md) for LUMI/23.09

-   Warning for the upcoming system maintenance in the message-of-the-day.

## Release 20240718

-   [`cotainr`](c/cotainr/index.md) has been updated in `CrayEnv` to the latest
    version with the images used during the AI course of May 2024, and has been
    made available in `LUMI/23.09`.
    The examples used in the AI course in Copenhagen should now work again
    even without specifying a specific version of the `LUMI` stack though we 
    do discourage that behaviour.

    `cotainr` in the future will be available in `CrayEnv` as it really needs nothing
    from the `LUMI` stacks, and some versions will be available in some `LUMI` stacks.
    The latest version will usually be available in the latest `LUMI` stack, but as
    we only change the default version when that stack is sufficiently populated, the
    default version of the `LUMI` stack may not always contain the latest version of
    `cotainr` or any other software package.

-   [`lumi-container-wrapper`](l/lumi-container-wrapper/index.md) is now available in
    `LUMI/23.09`.

-   An EasyConfig for [GPAW on GPU](g/GPAW/index.md). This is currently not containerised
    so only suitable to run on a moderate number of MPI ranks as otherwise starting GPAW
    could put a very high stress on the file system.

-   Some minor improvements to the [OpenFOAM documentation](o/OpenFOAM/index.md)
    after issues reported on other sides that turned out not to affect our EasyConfigs.


## Release 20240709

-   `LUMI/23.09` is now the default version of the `LUMI` module.
-   Some updated EasyConfigs for the containers for 
    [PyTorch](p/PyTorch/index.md) and [TensorFlow](t/TensorFlow/index.md).
-   Updated EasyConfig for [Siesta](s/Siesta/index.md)


## Release 20240607

-   EasyBuild-user module enhanced to enable running EasyBuild in a container to install
    software outside of the container. This feature is mostly meant for LUST and some 
    projects that get test versions of compilers.
-   Warnings when using `LUMI/22.08` and `LUMI/22.12` as their end-of-life is approaching
    fast and they will not be supportable after the August 2024 system update.

    LUST will do its best to keep `LUMI/23.09` running after the update, but even there 
    recompilation may be required, or switching to newer compilers. However, helping users
    who are already on 23.09 will have a higher priority than helping those who postponed
    using the newer toolchain.

-   Security fixes to the processing behind the LUMI Software Library and corrections to
    the fortune messages shown at login.


## Release 20240524

-   Improved [lumi-tools](l/lumi-tools/index.md) with bug fixes to `lumi-ldap-userinfo`
    and `lumi-ldap-projectinfo` and the new `lumi-ldap-projectlist` command for LUST.
-   Support for [Score-P](s/Score-P/index.md) on LUMI-G with `cpeCray` and `cpeAMD`,
    though with some restrictions mentioned in 
    [the documentation in the LUMI Software Library](s/Score-P/index.md#user-documentation-user-installation)
-   [PyTorch](p/PyTorch/index.md): 
    [Additional containers](p/PyTorch/index.md#singularity-containers-with-modules-for-binding-and-extras), 
    including one with vLLM


## Release 20240517

-   [OpenFOAM.org 10](o/OpenFOAM/index.md) EasyConfig for the GNU compilers in 23.09.
-   Improved EasyConfig for [GROMACS 2024.01 on GPU](g/GROMACS/index.md),
    using ROCm 5.4.6 which is a better choice on the LUMI AMD GPU driver at this
    moment.
-   JSC PerfTools [Score-P 8.4](s/Score-P/index.md), which also requires 
    [Scalasca 2.6.1](s/Scalasca/index.md), 
    [libbfd 2.42](l/libbfd/index.md),
    [OTF2 3.0.3](o/OTF2/index.md),
    [OPARI2 2.0.8](o/OPARI2/index.md),
    [CubeLib 4.8.2](c/CubeLib/index.md) and
    [CubeWriter 4.8.2](c/CubeWriter/index.md).
    Currently only LUMI-C is supported.


## Release 20240412

-   [singularity-bindings](s/singularity-bindings/index.md) EasyConfig to be used while 23.09 is 
    the system default version of the HPE Cray Programming Environment, and improved
    documentation for this module.
-   [lumi-training-tools](l/lumi-training-tools/index.md) EasyConfig to install software
    used in the course notes and exercises of the Amsterdam course given by LUST in
    May 2024. 


## Release 20240329

-   A new [PyTorch container](p/PyTorch/index.md)
-   Much extended documentation for the [PyTorch container](p/PyTorch/index.md)
    and [rocm container](r/rocm/index.md)
-   The `proot` command is now included in [`systools/23.09`](s/systools/index.md)
    available in LUMI/23.09 and CrayEnv. This is useful for using so-called
    "unprivileged `proot` builds" in SingularityCE.


## Release 20240322

-   [CP2K 2024.1](c/CP2K/index.md) with GPU support for LUMI/23.09
-   Improvement to a [PETSc](p/PETSc/index.md) EasyConfig
-   [ROCm container for 5.6.0](r/rocm/index.md)


## Release 20240308

-   `rocm/5.4.6` module in `CrayEnv` and `LUMI/23.09 partition/G` as we notice too
    much problems with `rocm/5.6.1` on the current driver version. ROCm 5.4.x is the last
    supported ROCm version on the driver that we have, but that does not mean that 
    5.4.x will always work correctly with the HPE Cray PE as that one is mostly tested
    with ROCm 5.2 on the current OS version of LUMI and ROCm 5.5 on SUSE 15 SP5.
-   EasyBuild module for `LUMI/23.09` now also loads 
    [EasyBuild-tools](e/EasyBuild-tools/index.md) with extra tools that might be needed 
    for some EasyConfigs.
-   [JAX](j/jax/index.md): Containers made available through EasyBuild-generated modules
-   Improved documentation for the [PyTorch containers](p/PyTorch/index.md), 
    and initial steps to offer containers that support a Python virtual environment for 
    adding packages out-of-the-box.
-   [Quantum ESPRESSO](q/QuantumESPRESSO/index.md),
    [GROMACS 2024.1](g/GROMACS/index.md) and
    [NAMD 2.14](n/NAMD/index.md): EasyConfigs for `LUMI/23.09`.
    An initial effort to compile [NAMD 3.0b6](n/NAMD/index.md) with GPU support is also included.
    Due to the beta nature of this package, problems are to be expected.
-   New EasyConfig for a GPU-enabled [PETSc](p/PETSc/index.md) with the Cray toolchain  


## Release 20240301

-   [VASP](v/VASP/index.md): VASP 6.4.2 for cpeGNU/23.09.
-   Fixes for the binding issues in the [rocm containers](r/rocm/index.md)
-   New documentation feature: We can now add some documentation to individual EasyConfigs
    to make it more clear which EasyConfig offers what features. See, e.g., 
    [PyTorch](p/PyTorch/index.md).


## Release 20240207

-   [SCOTCH 7](s/SCOTCH/index.md) for cpeCray
-   Updated documentation for [HyperQueue](h/HyperQueue/index.md), 
    [GROMACS](g/GROMACS/index.md), [CP2K](c/CP2K/index.md)
-   New [PyTorch 2.2.0 container with flash-attention](p/PyTorch/index.md) 
    and new snapshots of the other containers.


## Release 20240129

-   New package: [Magma](m/magma/index.md) for cpeGNU, cpeCray and cpeAMD.
-   Updated EasyConfig for [openFOAM](o/OpenFOAM/index.md)
-   ROCm 5.7.1 container, and re-generated versions of the other ROCm containers.


## Release 20240116

-   New package: [DL_POLY_4](d/DL_POLY_4/index.md): dl-poly in a basic configuration
-   New package: [QUDA](q/QUDA/index.md)
-   Updates to [Rust](r/Rust/index.md), [HyperQueue](h/HyperQueue/index.md),
    [PETSc](p/PETSc/index.md), [ELPA](e/ELPA/index.md).

## Release 20240110

-   Improved search in the LUMI Software Library, though for performance reasons we've 
    chosen not to search the EasyConfigs themselves too.
-   Some software brought to 23.09, such as [R](r/R/index.md), 
    [GDAL](g/GDAL/index.md), [GEOS](g/GEOS/index.md) and dependencies
-   [KaHIP](k/KaHIP/index.md)
-   [AdaptiveCpp](a/AdaptiveCpp/index.md)
-   [Boost](b/Boost/index.md) for cpeCray/23.09.
  
    Note that a workaround was needed for Boost to avoid a linker problem. See the
    technical documentation on the [Boost page](b/Boost/index.md) to find out what we
    did if you also run into link problems.

## Release 20231215

-   [rocm/5.6.1](r/rocm/index.md) and [amd/5.6.1](a/amd/index.md) 
    modules installed in `CrayEnv` and `LUMI/23.09 partition/G`.
-   Updated user-installable recipes for Java, including [Java/21](j/Java/index.md).
-   User-installable recipe for the [UNICORE UFTP client](u/unicore-uftp/index.md).
-   User-installable recipe for the installation of [SIESTA (CPU version)](s/Siesta/index.md)


## Release 20231208

-   [GROMACS](g/GROMACS/index.md) with [hipSYCL](h/hipSYCL/index.md) and dependencies, including a version with heFFT.
-   [nvtop](n/nvtop/index.md)
-   Extra user-installable version of [SCOTCH](s/SCOTCH/index.md) (64-bit integers)
-   Update of the [aws-ofi-rccl plugin](a/aws-ofi-rccl/index.md)
-   Fix for [ELPA](e/ELPA/index.md)
-   Improved [Open MPI](o/OpenMPI/index.md) with [OSU micro-benchmarks](o/OSU-Micro-Benchmarks/index.md)
    as test code and user-installable adapted versions of [lumi-CPEtools](l/lumi-CPEtools/index.md)
    for checking task and thread distribution and pinning.


## Release 20231121

-   Bug fixes for the module view
-   More container recipes


## Release 20231116

-   Initial release of the `LUMI/23.09` central software stack, including a first
    selection of user-installable build recipes
-   Initial support for creating modules that ease working with containers
    provided on LUMI.
-   New version of the [cotainr](c/cotainr/index.md) module
-   Bug fix for the `lumi-ldap-projectinfo` command.
