A namelist variable is a quantity set at run time in some Fortran module. To add a new namelist variable, first you should find the module where similar (e.g., same physical process) namelist variables are defined. Once you find this, the key information is the name of the namelist containing that variable. For instance, in this Fortran statement:

`namelist /feature_nl/ feat_on, feat_configfile, feat_param`,

the namelist is `feature_nl`. Below, we refer to this as a namelist group while `feat_on`, `feat_param`, and `feat_configfile` are namelist variables.

1. **Define the variable**
    * The namelist variable is defined in &lt;CAM root&gt;/bld/namelist_files/namelist_definition.xml
    * Find the appropriate group (see above for an example of what to look for in the code)
    * Add a new entry at the end of that section. Two examples:
```
    <entry id="feat_on" type="logical" category="microphys"
           group="feature_nl" valid_values="" >
      If .true., compute the new feature using the foobar method.
      Default: .true.
    </entry>

    <entry id="feat_configfile" type="char*256" input_pathname="abs" category="microphys"
           group="feature_nl" valid_values="" >
      ML parameter file for foobar feature method.
      Dunning, D., &amp; Kruger, J. (2024).
      foobar: Convincing ice particles to behave in clouds. Annals of Improbable Research, 30,
      314.
      https://doi.org/12.3456/7890123
      Default: None
    </entry>

    <entry id="feat_param" type="integer(2)" category="microphys"
           group="feature_nl" valid_values="2,3,4,5" >
      Tuning parameters for foobar feature method.
      feat_param(1) is the number of foo rounds
      feat_param(2) is the number of bar rounds
      Dunning, D., &amp; Kruger, J. (2024).
      foobar: Convincing ice particles to behave in clouds. Annals of Improbable Research, 30,
      314.
      https://doi.org/12.3456/7890123
      Default: None
    </entry>
```
    Some notes on these entries:
    * The `id` must be unique across all namelist entries in the namelist_definition.xml file. It also must match the variable in the associated Fortran `namelist` statement.
    * The `type` field can be "integer", "logical", "real", or "char".
        * "char" fields are defined with a length, e.g., "char*16" or "char*256".
        * A namelist variable that is an array also has a array-length specifier in parenthesis, e.g., integer(10), char*256(2).
    * If a namelist variable represents the path to a file, it should include the `input_pathname="abs"` entry.
    * The `category` field is a logical grouping that can be useful when searching for namelist entries.
    * The `group` field is the name of the namelist that will be read. This _must_ match the Fortran namelist entry.
    * `valid_values` is a comma-separated list of valid values for namelist entries with a limited set of valid entries.
   * Good documentation really helps users understand a namelist variable so be sure to fill in this section.
2. **Set at least one default value**
    * Default values for namelist variables are in &lt;CAM root&gt;/bld/namelist_files/namelist_defaults_cam.xml
    * Find a section in the file which has other defaults from the same namelist group and add at least one entry.
    * If the namelist variable is `foo` and the default value is `bar`, the entry would be of the form:

    ` <foo>bar</foo>`
    * If the variable is an array, the values are a comma-separated list:

    ` <foo>bar,bar,baz,qux</foo>`
3. **Make sure the variable shows up in atm_in when appropriate**
    * This is done by adding some perl code to &lt;CAM root&gt;/bld/build-namelist
    * If you are adding a new namelist variable, you should be able to find the section where the current variables in the namelist are located.
    * If there is at least one entry in namelist_defaults_cam.xml, you should be able to simply add:

    `add_default($nl, '<variable_name>');`
4. **Add variable to a module**
    * The desired Fortran variable name can match the namelist variable, however, it does not have to. The sample code below includes examples of both cases.
    * Namelist module variables should be `protected` so that other routines can not modify them.
    * If possible, namelist module variables should be set to an invalid value. Otherwise, they should be set to the default value.
    * See lines 12-14 below for an example
5. **Add the variable to the namelist reading routine**
    1. **Add the variable to the namelist**: lines 34 below
    2. **Set a default value in the code**: lines 37 - 39 below
    3. **Broadcast the variable's value to all MPI tasks**: lines 55 - 59 below
    4. **Set module variable if different**: line 62 below
    4. **Check for any inconsistency in the variable value**: lines 65 - 69 below
    5. **Log the variable's value**: lines 72 - 80 below

```
01: module feature
02: 
03:    use shr_kind_mod, only: cl => shr_kind_cl
04: 
05:    implicit none
06:    private
07: 
08:    !! Public interfaces
09:    public feature_readnl
10: 
11:    !! Namelist variables (public)
12:    logical,           public, protected :: feat_on = .false.
13:    integer,           public, protected :: foobar_rounds(2) = -1
14:    character(len=CL), public, protected :: feat_configfile = 'None'
15: 
16: contains
17: 
18:    subroutine feature_readnl(nlfile)
19:       use mpi,            only: mpi_character, mpi_logical, mpi_integer
20:       use spmd_utils,     only: masterproc, mstrid=>masterprocid, mpicom
21:       use namelist_utils, only: find_group_name
22:       use cam_abortutils, only: endrun
23:       use cam_logfile,    only: iulog
24: 
25:       ! path to file containing namelist input
26:       character(len=*), intent(in) :: nlfile
27: 
28:       ! Local variables
29:       integer                     :: unitn, ierr
30:       integer                     :: feat_param(2)
31:       character(len=*), parameter :: subname = 'sec_ice_readnl'
32: 
33:       ! Define the namelist
34:       namelist /feature_nl/ feat_on, feat_param, feat_configfile
35: 
36:       ! Initialize all namelist variables
37:       feat_on = .false.
38:       feat_configfile = 'None'
39:       feat_param(:) = foobar_rounds(:)
40: 
41:       ! Read the namelist
42:       if (masterproc) then
43:          open(newunit=unitn, file=trim(nlfile), status='old' )
44:          call find_group_name(unitn, 'feature_nl', status=ierr)
45:          if (ierr == 0) then
46:             read(unitn, feature_nl, iostat=ierr)
47:             if (ierr /= 0) then
48:                call endrun(subname//':: ERROR reading namelist')
49:             end if
50:          end if
51:          close(unitn)
52:       end if
53: 
54:       ! Broadcast values to all MPI tasks
55:       call MPI_Bcast(feat_on, 1, mpi_logical, mstrid, mpicom, ierr)
56:       call MPI_Bcast(feat_configfile, len(feat_configfile), mpi_character,    &
57:            mstrid, mpicom, ierr)
58:       call MPI_Bcast(feat_param,      size(feat_param),     mpi_integer,      &
59:            mstrid, mpicom, ierr)
60: 
61:       ! Set module variables (if different)
62:       foobar_rounds(:) = feat_param(:)
63: 
64:       ! Check for inconsistent settings
65:       if (ANY(foobar_rounds) /= -1) then
66:          if (masterproc) then
67:             write(iulog, *) "WARNING: feat_param is set but feat_on is .false."
68:          end if
69:       end if
70: 
71:       ! Report the settings
72:       if (masterproc) then
73:          write(iulog ,*) 'Microphysics feature namelist:'
74:          write(iulog ,*) '  feat_on         = ', feat_on
75:          if (feat_on) then
76:             write(iulog, *) '  foo rounds      = ', foobar_rounds(1)
77:             write(iulog, *) '  bar rounds      = ', foobar_rounds(2)
78:             write(iulog, *) '  feat_configfile = ', trim(feat_configfile)
79:          end if
80:       end if
81:    end subroutine feature_readnl
82: end module feature
```