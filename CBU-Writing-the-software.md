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

### Conclusion

All in all it is a great library, the problem is that it takes more time to include it in that actually use its API