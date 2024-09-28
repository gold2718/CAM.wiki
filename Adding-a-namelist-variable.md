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

    ```
    !! Namelist variables
    use shr_kind_mod, only: cl => shr_kind_cl
    logical,           public, protected :: feat_on = .false.
    integer,           public, protected :: foobar_rounds(2) = -1
    character(len=CL), public, protected :: feat_configfile = 'NONE'
    ```
5. **Add the variable to the namelist reading routine**
    1. **Set a default value in the code**
    2. **Add the variable to the namelist**
    3. **Broadcast the variable's value to all MPI tasks**
    4. **Check for any inconsistency in the variable value**
    5. **Log the variable's value**