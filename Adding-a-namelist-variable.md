1. **Define the variable**
2. **Set at least one default value**
3. **Make sure the variable shows up in atm_in when appropriate**
4. **Add variable to a module**
5. **Add the variable to the namelist reading routine**
    1. **Set a default value in the code**
    2. **Add the variable to the namelist**
    3. **Broadcast the variable's value to all MPI tasks**
    4. **Check for any inconsistency in the variable value**
    5. **Log the variable's value**