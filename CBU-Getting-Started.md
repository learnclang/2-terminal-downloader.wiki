### Overview

libCurl is a library that allows us to perform URL requests, saving us the tedious configuration of the socket.
It allows us to work with any network protocol known and we can do it with most of the most popular languages.
Another reason why the choice fell on libcurl is that at first glance seemed simple configuration ..I say seemed because actually download the library has proved futile.
In short only using CMake we can compile the library for our system

### Installing libcurl

*A summary steps required to get an installation going*

### Compiling Hello World with libcurl

From Terminal:
> gcc -I "path to include folder" -o "application name" main.c "path to libcurl.a"

From IDE(CodeBlocks):
I used CodeBlocks so once installed we have to:

1. link library:
  - Project `>` Build Options `>` Linker Settings `>` Add `>` "Path to libcurl.a"
2. link "include" folder:
  - Project `>` Build Options `>` Search Directory `>` Compiler `>` Add `>` "Path to include folder"

**helloworld.c**

 ```c
    //curl_global_init : library loader
    //CURL_GLOBAL_ALL Initialize everything possible
    curl_global_init( CURL_GLOBAL_ALL );
	
    CURL * myHandle;//declaration of a curl session
    CURLcode result; 
    myHandle = curl_easy_init ( ) ; //session initialize
    
    curl_easy_setopt(myHandle, CURLOPT_URL, "http://example.com");//behaviour definition(session,option,url)
    
    result = curl_easy_perform( myHandle ); //execute the request and waits until a result
   
    curl_easy_cleanup( myHandle );  //close the session
	
    printf("\n");
    printf("End\n");
    return 0
  ```

### Summary

All in all it is a great library, the problem is that it takes more time to include it in that actually use its API