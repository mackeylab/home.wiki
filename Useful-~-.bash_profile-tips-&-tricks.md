
*Things you can add to your `~/.bash_profile` (locally or on the cluster) to make your life easier 😄*

Log in to the CfN cluster with one word
```
chead( ) {
ssh -Y utooley@chead.uphs.upenn.edu
}
```
Log in to Rico computer (at the scanner) with one word
```
rico( ) {
ssh -Y firmmproc@10.150.146.50
}
```
Log in to CUBIC with one word
```
cbica( ) {
ssh -Y tooleyu@cbica-cluster.uphs.upenn.edu
}
```
Open Matlab from the Terminal
```
matlab(){
  open /Applications//MATLAB_R2018a.app
}
```
Open Atom (a text editor) with one word
```
atom(){
  open /Applications//Atom.app/
}
```
Use Git newer version on the cluster
```
#Git newer version
module load git/2.9.5
```
See a graph of git history with `gitgraph`
```
#use the fancy git log graph
alias gitgraph="git log --graph --oneline --decorate --all"
```
Add some useful paths so you can navigate to them with `cd $MACKEY_HOME`
```
MACKEY_HOME=/data/picsl/mackey_group/
URSULA_PROJ=/data/jux/mackey_group/Ursula/projects/in_progress
```
Add your specific Miniconda path if it's not working straight out the box
```
PATH=$PATH:/data/jux/mackey_group/Ursula/miniconda3
PATH=/data/jux/mackey_group/Ursula/miniconda3/bin:$PATH
```
Open FSLeyes with one word
```
FSLEYES=$CFNAPPS/fsleyes/5.0.10/fsleyes/bin
PATH=${FSLEYES}:${PATH}
alias fsleyes='/share/apps/fsleyes/5.0.10/fsleyes'
```
Using Singularity on the cluster
```
## fmriprep and singularity and docker
SINGULARITY_PATH=/share/apps/singularity/2.5.1/bin
DOCKER_PATH=/share/apps/docker/1.5-5
#PATH=${FMRIPREP_PATH}:${PATH}
PATH=${FMRIPREP_DOCKER_PATH}:${PATH}
PATH=${SINGULARITY_PATH}:${PATH}

## Singularity build environment
SINGULARITY_CACHEDIR=/data/picsl/mackey_group/singularity #keep Singularity from creating singularity .tar dirs in home dir
SINGULARITY_TMPDIR=${TMPDIR} #see if this works to use a local compute node tmp dir instead of home dir
export SINGULARITY_CACHEDIR 
export SINGULARITY_TMPDIR
```