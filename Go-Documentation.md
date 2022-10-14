### Installing GO
`sudo apt update`    
`sudo apt upgrade`    
`sudo apt-get install golang-go`

###### Set Go Paths
Add the following lines to the file `~/.bash_profile`:  
`export GOPATH=$HOME/go`    
`export PATH=$PATH:/usr/localgo/bin:$GOPATH/bin`  

###### Running and Building a GO program 
To run the program 'hello.go' use the command `go run hello.go`. To build and then run the program use the commands `go build hello.go` than `./hello`.

Source: https://www.cyberciti.biz/faq/how-to-install-gol-ang-on-ubuntu-linux/
### Creating SSH Session
For my first task I needed to create an SSH session with a remote machine. The following code is how that was completed. 
### Execute Remote Commands through SSH session
My second task was to create execute commands on the remote machine through the SSH session that was created in the first task. The following code is how that was completed. 