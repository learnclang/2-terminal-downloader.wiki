The following pages will take you through creating our awesome terminal download application using **GCC** and **CodeBlocks** running under **Ubuntu**.

If you aren't familiar with [CodeBlocks][], head on over to the [Getting setup with CodeBlocks guide][guide] to get up and running.

[guide]: https://github.com/learnclang/1-helloworld/wiki/Getting-setup-with-CodeBlocks
[CodeBlocks]: https://www.google.co.uk/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=codeblocks

#### [`Setting up your environment ->`](CBU Setting up your environment)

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