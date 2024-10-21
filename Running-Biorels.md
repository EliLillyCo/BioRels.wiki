
At this stage, you should have:

- Set up the environment and source setenv.sh

- Created the container

- Created the database and the tables

- Configured the global variables and the data sources you wish to
  process.


Great! You are ready to run biorels!!!!

We have currently two ways to run BioRels: Either via an SGE Cluster or using a single CPU.

# Running BioRels

## Running with SGE Cluster:

> [!NOTE]
> Make sure you have configured the SGE cluster configuration in setenv.sh and sourced it before running BioRels

To do so, nothing’s easier, just run the following command:

biorels_monitor

> [!NOTE]
> Biorels_monitor is an alias to ```biorels_php $TG_DIR/BACKEND/SCRIPT/monitor_job.php```


This will trigger the master job that will look at each job, check if a
job meets all criteria and submit it. 

Thank you for using Biorels – We hope you enjoy it!

## Running on a single CPU – Experimental

You don’t have a SGE Cluster available or you just want to test it without additional headache, that’s alright. In this case, you will have to go to $TG_DIR/BACKEND/INSTALL. In that directory, there is a script called gen_single_script.php. It will generate a list of shell commands executing the different scripts. 

> [!WARNING]
> You will need php and postgresql tool installed locally on your machine. 
> The Postgres database can be located elsewhere.

```
cd $TG_DIR/BACKEND/INSTALL

php gen_single_script.php \> ../commands.sh
```
And to execute that script:
```
cd \$TG_DIR/BACKEND/

sh commands.sh
```

gen_single_script.php will look at your CONFIG_USER file and the
dependencies between the different scripts to generate a list of scripts
in the order they are supposed to run. When executing the commands.sh
script, it will execute the individual script in their corresponding
order, one at the time.

### Limitation of single CPU:

BioRels is constantly being improved upon and we will work hard to make it fully compatible with single CPU run. However, there are currently some limitations associated with this configuration.

- The commands.sh will needs to be manually triggered

- If a script fails for any reason, the next script will still be triggered, resulting in undefined behavior.

- In the case of parallelized jobs, nothing will be triggered.



## Monitoring BioRels

A lot will be happening at the beginning since everything needs to be loaded in the database. You will have a few ways to monitor what’s
happening.

### Biorels_monitor output:

Biorels_monitor is the main script in charge of running the different
scripts. It provides an output that will look like this image below:

![image](https://github.com/user-attachments/assets/2e86eaa5-f3a9-4e70-8049-e7ee11632f88)

<table>
<colgroup>
<col style="width: 27%" />
<col style="width: 72%" />
</colgroup>
<thead>
<tr>
<th>Column</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>A</td>
<td>Header</td>
</tr>
<tr>
<td>B</td>
<td>Timestamp</td>
</tr>
<tr>
<td>C</td>
<td>List of failed jobs. Biorels Job ID followed by job name</td>
</tr>
<tr>
<td>D</td>
<td>Currently running jobs, with their SGE Job ID, BioRels Job ID and
job name</td>
</tr>
<tr>
<td>E</td>
<td>Summary of job running &amp; ended.</td>
</tr>
<tr>
<td colspan="2"><strong>Latest job run:</strong></td>
</tr>
<tr>
<td>F</td>
<td>BioRels Job ID</td>
</tr>
<tr>
<td>G</td>
<td>Job Name</td>
</tr>
<tr>
<td>H</td>
<td>Working directory in [PRIVATE_]PROCESS/[JOB_DIR]/</td>
</tr>
<tr>
<td>I</td>
<td><p>Date that job was processed and generated new data.</p>
<p>A script that checks for a new release and didn’t find any will
update run_date and last_check_date but not processed_date.</p></td>
</tr>
<tr>
<td>J</td>
<td>Date that job was ready to run</td>
</tr>
<tr>
<td>K</td>
<td>Date the job was run</td>
</tr>
<tr>
<td>L</td>
<td>Run time</td>
</tr>
<tr>
<td>M</td>
<td>T: Job run successfully. F: failed</td>
</tr>
<tr>
<td>N</td>
<td>Cause of the job failing</td>
</tr>
</tbody>
</table>

The output will show the list of currently running jobs, failed jobs and
latest job run. However, it does not provide why a job has been
triggered or not.

#### MONITOR_STATUS

Monitor_status files are located in \$TG_DIR/BACKEND/LOG. When running
biorels_monitor, the script will generate up to 20 versions of that
file, one for each iteration of biorels_monitoring checks. Therefore,
MONITOR_STATUS_20 will represent a snapshot of the decision making 20
iterations ago.

![image](https://github.com/user-attachments/assets/bd4d6c43-0202-4a38-8d48-3ea852e7e057)
<table>
<colgroup>
<col style="width: 27%" />
<col style="width: 72%" />
</colgroup>
<thead>
<tr>
<th>Column</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>A</td>
<td>Dependency Level</td>
</tr>
<tr>
<td>B</td>
<td>BioRels JOB ID</td>
</tr>
<tr>
<td>C</td>
<td>Job name</td>
</tr>
<tr>
<td>D</td>
<td>Workding directory. -1 if never run</td>
</tr>
<tr>
<td>E</td>
<td>For level 1, which are triggered on a time basis, shows next
submission</td>
</tr>
<tr>
<td colspan="2"><strong>Dependency level 2 and above:</strong></td>
</tr>
<tr>
<td>F</td>
<td>Dependency level</td>
</tr>
<tr>
<td>G</td>
<td><p>Ruleset. Db_gene <strong>requires:</strong></p>
<p>Dl_gene and wh_taxonomy to have a newer date than db_gene date</p>
<p>OR</p>
<p>Pp_uniprot OR dl_chembl to have a newer date than db_gene date</p>
<p>To be triggered.</p></td>
</tr>
<tr>
<td>H</td>
<td>Wh_go as dependency level 3 required db_pubmed, which is already up
to date and ck_go_rel. Therefore wh_go is waiting on ck_go_rel to run
successfully.</td>
</tr>
<tr>
<td>I</td>
<td>Wh_reactome required 4 data sources. 3 are up to date but it is
waiting on ck_reactome_rel</td>
</tr>
</tbody>
</table>


## Manual changes

### Disable a script

To disable a script, you will need to:
* open $TG_DIR/BACKEND/CONFIG/CONFIG_USER
* locate the script of interest
* replace T by F. (this section is tab delimited)

If you are using an SGE_CLUSTER, you will have to stop & restart the job monitoring.
If you are running on a single CPU, you will have to regenerate the commands.sh file


### Enable a script

To disable a script, you will need to:
* open $TG_DIR/BACKEND/CONFIG/CONFIG_USER
* locate the script of interest
* replace T by F. (this section is tab delimited)

If you are using an SGE_CLUSTER, you will have to stop & restart the job monitoring.
If you are running on a single CPU, you will have to regenerate the commands.sh file

### Disable a data source

To disable a data source, you have the possible to either disable all scripts of that data source in CONFIG_USER (see section above) OR run prep_config_job.php script again, located in BACKEND/INSTALL/. For the latter, simply do not provide that data source in the list of data sources to process.


### Enable a data source

To enable a data source, it is strongly recommended to run prep_config_job.php script again, located in BACKEND/INSTALL. The main reason is to ensure that all dependencies are also enabled.

### Reset a job

If a job has failed for some network issues for instance and you wish to run it again, you have two options:

* Run it manually: ```biorels_php SCRIPT_PATH/SCRIPT_NAME```. This will run your process and the job monitoring will automatically trigger the next scripts if any.
* Modify the database: 
 ```biorels_sql``` to run psql and connect to your database
 Run the following query: ```UPDATE [schema_name].biorels_timestamp set processed_date=null, last_check_date=null where job_name='[YOUR_JOB_NAME]'```
