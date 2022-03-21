In this section we're going to go through some of the basics of interacting with Singularity containers. 

## Pulling images with Singularity
Singularity can pull images from many registries, let's see what happens when we pull the debian image from Docker Hub.
```
$ singularity pull docker://debian
```
You will see that Singularity converts the debian Docker image into a .sif Singularity image file.

We can also pull images by their tag. Try running
```
$ singularity pull docker://debian:buster
```

## Running Singularity containers
To run a command in a Singularity container, we use the command `singularity exec`. 
```
$ singularity exec debian_latest.sif echo "hello from singularity"
```

## Singularity Shell
You can start a shell in your container, using the `singularity shell` command, like so
```
$ singularity shell debian_latest.sif
```
If we try running
```
$ ls
```
we can see the files in the current working directory that we launched the container shell from. If we try running 
```
$ cat /etc/os-release
``` 
this will show the OS of the container.

You can also create new files that will persist on your local filesystem. Try
```
$ touch myfile.txt
```
To exit the container run
```
$ exit
```
If you now run `ls`, you will see that the file `myfile.txt` has persisted.

So what's happening here? Singularity binds some of the directories from the host machine to the container, including the $HOME directory. This is why `myfile.txt` exists even after you have exited the container. For more information on how Singularity binds directories from the host system, take a look at [[2]](https://epcced.github.io/2021-07-29_Singularity_Online/aio/index.html)

## References
[1] https://sylabs.io/guides/3.0/user-guide/quick_start.html <br/>
[2] https://epcced.github.io/2021-07-29_Singularity_Online/aio/index.html
