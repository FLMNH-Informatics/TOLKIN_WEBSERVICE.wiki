
<pre class="brush: plain">#XML Schema files of abstract workflow and service description.
schemaLocation=/path/to/where/schema/files/are/stored

#URL of the backend high performance computer.
hpcUrl=hpc.machine

#Name of the user used for logging in the HPC.
hpcUser=username

#Private key file location when connecting the HPC.
privateKey=/usr/your/account/keyfile

#Directory on the HPC where all workflow working directories are located.
#The login user must have full privilege in this directory.
rootWorkingDir=/var/workflow

#Local directory where XML files of generated Kepler workflow are saved.
keplerWorkflowDir=/path/to/directory/where/workflows/are/stored

#Local directory where all input files are temporarily buffered.
rootInputDir=/path/to/directory/where/input/is/saved
</pre>
