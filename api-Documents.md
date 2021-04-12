# 1. verification code  
   + 1.0  type: GET 
   + 1.1  url : https://api.sz01.wang/api_code  
   + 1.2  params  : `code=`code`&appid=`content`&app_secret=`content`&referrer=`referrer
   - 1.2.1  content : api in [m.sz01.wang](https://m.sz01.wang)  
   - 1.2.2  code    : Web Redirection `redirect_uri`. `redirect_uri` seeting in  [m.sz01.wang](https://m.sz01.wang)
   - 1.2.3  referrer: Source of the request domain name.  Browser Optional(document.referrer acquire). Regular expression: (https|http):\/\/[\.a-zA-Z0-9_-]+.[a-zA-Z]{2,7}
  + 1.3  response success:`{"status":"success", "access_token":oauth2_token, "expires_in":time, "user_id":user_id}`
  + 1.4  response fail: `{"status":"fail", "reason":"The number of server access requests is excessive, Please let the user access it later"} `            
       
# 2. verification access_token
   + 2.0   type:GET
   + 2.1   url :https://api.sz01.wang/access_token
   + 2.2   params: `code=`access_token`&appid=`content`&app_secret=`content  
   * 2.2.1  content: api in [m.sz01.wang](https://m.sz01.wang)  
   * 2.2.2  code: Web Redirection `redirect_uri`. `redirect_uri` seeting in  [m.sz01.wang](https://m.sz01.wang)  
   + 2.3  response success: `{"status":"success"}`
   + 2.4  response fail 1: `{"status":"fail", "reason":"verification failed"}`
   + 2.5  response fail 2: `{"status":"fail", "reason":"verification IP failed"}`
# 3. delete access_token
   + 3.0   type:GET
   + 3.1   url :https://api.sz01.wang/delete_access_token
   + 3.2   params: `code=`access_token`&appid=`content`&app_secret=`content  
   * 3.2.1  content: api in [m.sz01.wang](https://m.sz01.wang)  
   * 3.2.2  code: Web Redirection `redirect_uri`. `redirect_uri` seeting in  [m.sz01.wang](https://m.sz01.wang) 
   + 3.3  response success:`{"status":"success"}`
   + 3.4  response fail 1: `{"status":"fail", "reason":"verification failed"}`
   + 3.5  response fail 2: `{"status":"fail", "reason":"verification IP failed"}`
