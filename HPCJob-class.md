The core building block within the hpc_pipeline is the HPCJob class. This class defines 3 key methods that the main loop of the hpc_pipeline will execute and that every custom block must implement. These are: `start_job`, `is_finished` and `log_status`. 

## `start_job`
Does exactly what it says, this method is responsible for starting a job running on the compute cluster. It will be called when the job is initially started as well as any time the job needs to be restarted.

## `is_finished`
This method needs to return True when the job is completed, it may need to send commands over ssh to the compute cluster to check when files exist. While this method returns False the hpc_pipeline will repeatedly call the `start_job` method (once every six hours) whenever the job is not actively running or in a queue on the compute cluster. 

## `log_status`
Log status just writes a status message to the log file. This message is then used whenever someone checks on the state of the hpc_pipeline (using the `pstat` command on the zfish server). The message must begin with the string 'FISH_STATUS:' follow by whatever message should be displayed. Try to keep this message concise.

## Other comments
Whenever the HPCJob class starts a new job it also keeps track of the jobID that the compute cluster assigned the job. The hpc_pipeline uses this jobID to keep track of when that job has finished executing. These jobIDs are stored in the class attribute `job_ids` and the latest jobID can be accessed through the `get_latest_job_id` method. For the HPCJob class to keep track of the jobIDs for you in any custom classes it is recommended you use the `do_qsub_check_errors` method. 

### `do_qsub_check_errors` 
This method takes a string representing a bash command to run on the compute cluster that will launch a compute job (causes the `qsub` command to execute on the compute cluster). This method then parses the returned output from executing this command and saved the jobID so it can check on the status of the job later (and restart the job if it stops). 