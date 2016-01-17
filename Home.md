Memo

* HttpURLConnection をつかったPOST通信のサンプル(okhttpに替える前)

```java
HashMap<String, String> send = new HashMap<>();
send.put("username", user.username);
send.put("password", user.password);

・・・
URL url = new URL(SERVER_ADDRESS + "/registers/fetch");
HttpURLConnection urlCon = (HttpURLConnection) url.openConnection();
urlCon.setConnectTimeout(CONNECTION_TIMEOUT);
urlCon.setReadTimeout(CONNECTION_TIMEOUT);
urlCon.setRequestMethod("POST");
urlCon.setDoOutput(true);

OutputStream os = urlCon.getOutputStream();
PrintStream ps = new PrintStream(os);
ps.print(send);
ps.close();

BufferedReader br = new BufferedReader(new InputStreamReader(urlCon.getInputStream()));
StringBuffer bufStr = new StringBuffer();
String tmp = null;

while((tmp = br.readLine()) != null){
    bufStr.append(tmp);
}

try{
    post.setEntity(new UrlEncodedFormEntity(dataToSend));
    HttpResponse httpResponse = client.execute(post);

    HttpEntity entity = httpResponse.getEntity();
    String result = EntityUtils.toString(entity);
    JSONObject jObject = new JSONObject(result);

    if(jObject.length() == 0){
        user = null;
    }else{
        String name = jObject.getString("name");
        int age = jObject.getInt("age");
        returnedUser = new User(user.username, user.password, name, age);
    }
}catch (Exception e){
    e.printStackTrace();
}

```


