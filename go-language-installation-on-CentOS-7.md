## Prerequisites

Before you start to install Go on CentOS 7. You must have the root user account credentials of your system.

## Download and Extract Go on CentOS

The current latest version of Golang available on the official website is 1.11.5 at the time writing this tutorial. You can get the current latest version URL by visiting their [ download page](https://golang.org/dl/).    

    cd ~ && curl -O https://dl.google.com/go/go1.12.6.linux-amd64.tar.gz    

verify the downloaded tarball by using the following command:

    sha256sum go1.12.6.linux-amd64.tar.gz    
    dbcf71a3c1ea53b8d54ef1b48c85a39a6c9a935d01fc8291ff2b92028e59913c  go1.12.6.linux-amd64.tar.gz    

Now extract the downloaded tarball using following command inside /usr/local directory.

    sudo tar -C /usr/local -xzf go1.12.6.linux-amd64.tar.gz      

## Set Go Path

    sudo vim ~/.bash_profile    

And paste following lines inside it:

    export GOPATH=$HOME/work    
    export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin    

Now save and exit the file then reload the profile running below command:    

    source ~/.bash_profile    

## Build Hello world Program in Go

Here we will build a simple Hello World program in Golang. Use following steps to build the program.

Create a new directory for go workspace by using following command, to learn more about go workspace directory visit this page:

    mkdir $HOME/work    

Now create src directory inside it typing below command:

    mkdir -p $HOME/work/src/hello    

Now create hello.go file inside src/hello directory using below command:

    sudo vim ~/work/src/hello/hello.go    

With following content:    

    package main    
     
    import "fmt"    

    func main() {    
        fmt.Printf("Hello, World\n")    
    }    

Now go to the `/work/src/hello` directory:    

    cd ~/work/src/hello     

And build the program using typing:     

    go build    

You can run the program using following command:

    ./hello    

The output should be:    

    Hello, World    