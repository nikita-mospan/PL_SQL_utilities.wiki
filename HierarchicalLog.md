## Package name: _pk_util_log_  


## Public constants:

|        Name        | Value |                                                 Description                                                |
|:------------------:|:-----:|:----------------------------------------------------------------------------------------------------------:|
| g_status_completed | 'C'   | Completed - means that PL/SQL activity specified by the logging entry completed without throwing exception |
| g_status_running   | 'R'   | Running - means that PL/SQL activity specified by the logging entry is still running                       |
| g_status_failed    | 'F'   | Failed - means that PL/SQL activity specified by the logging entry failed (i.e. exception was thrown)      |  

## API 

### Procedure: stop_logging
_Description_: Clear session logging variables, so that the next logging attempt will be made into the new logging hierarchy.
_No parameters_

### Procedure: resume_logging
_Description_: Initialize logging context based on the parent log id passed as parameter.

| Parameter name  | Type                              | Description                                           |
|-----------------|-----------------------------------|-------------------------------------------------------|
| p_parent_log_id | tech_log_table.parent_log_id%TYPE | Parent log id from which logging context is restored. |

### Function : get_start_log_id
### Procedure: open_next_level
### Procedure: log_record
### Procedure: set_log_name
### Procedure: get_log_name
### Function : get_current_log_id
### Procedure: close_level_success
### Procedure: close_level_fail
### Procedure: add_clob_text