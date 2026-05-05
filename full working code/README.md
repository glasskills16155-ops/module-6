welcom to the read me file for this file sorter

this program is used to downlowd files from an FTP server
and sort them based on if they are valid or not 

once the system is containerized the system will ask you to enter a host number, port number, username, password (note that they must be entered together separated by comas and in the order previously mentioned)
Once you have entered all valid credentials the system will prompt you to 
input 3 different folder paths: 

a folder path containing the mixed csv files
a folder path for the good files to be put in 
a folder path for the bad files to be put in

now there is a few things i should note about contanarizing the system:

docker run -it --rm -v "add your own file path:/placeholder foldername/foldername" -v "add your own file path:/placeholder foldername/foldername" -v "add your own file path:/placeholder foldername/foldername" python-module_6_task_1.py:v1

"docker run -it" this starts the container

"--rm" this remove the contianer after the program finishes running this ensures there is no error when the program ends

"-v" this tell docker to mount the file

":" this is vital to tell docker to create a path within the container, without it the file paths will not have anywhere to go inside the docker

"/placeholder foldername" this is the main folder inside the docker that will hold all the other folders (i.e. /foldername)

"/foldername" this is the path for each specific folder, for example is the first mounted file path is for vaild data then i would name the folder "/vaild_data"
