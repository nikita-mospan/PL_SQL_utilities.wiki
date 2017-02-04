## Package name: _pk_util_log_

## Public constants:

|        Name        | Value |                                                 Description                                                |
|:------------------:|:-----:|:----------------------------------------------------------------------------------------------------------:|
| g_status_completed | 'C'   | Completed - means that PL/SQL activity specified by the logging entry completed without throwing exception |
| g_status_running   | 'R'   | Running - means that PL/SQL activity specified by the logging entry is still running                       |
| g_status_failed    | 'F'   | Failed - means that PL/SQL activity specified by the logging entry failed (i.e. exception was thrown)      |