    import com.cisco.eds.art.dto.util.AuthUtil;
    import org.apache.http.HttpEntity;
    import org.apache.http.client.methods.CloseableHttpResponse;
    import org.apache.http.client.methods.HttpGet;
    import org.apache.http.client.methods.HttpPost;
    import org.apache.http.conn.ssl.SSLConnectionSocketFactory;
    import org.apache.http.conn.ssl.SSLContexts;
    import org.apache.http.entity.StringEntity;
    import org.apache.http.impl.client.CloseableHttpClient;
    import org.apache.http.impl.client.HttpClients;
    import org.apache.http.util.EntityUtils;
    import org.springframework.http.MediaType;
    import java.io.BufferedReader;
    import java.io.InputStreamReader;
    
    private static String doPost(String serviceUrl, String requestBody,String username, String encryptPassword) {
        int statusCode;
        try {
           
            serviceUrl = serviceUrl.replaceAll(" ", "%20");
            HttpPost httpPost = new HttpPost(serviceUrl);
            SSLConnectionSocketFactory e = new SSLConnectionSocketFactory(SSLContexts.custom().useTLS().build(),
                    new String[] {"TLSv1", "TLSv1.1", "TLSv1.2"}, null, null);
            CloseableHttpClient httpClient = HttpClients.custom().setSSLSocketFactory(e).build();
            httpPost.addHeader("Authorization", "Basic " + AuthUtil.encode(username, encryptPassword.toCharArray()));

            httpPost.addHeader("Accept", MediaType.APPLICATION_JSON_VALUE);
            httpPost.addHeader("Content-Type", MediaType.APPLICATION_JSON_VALUE);
            StringEntity entity = new StringEntity(requestBody, "UTF-8");
            httpPost.setEntity(entity);
            CloseableHttpResponse httpResponse = httpClient.execute(httpPost);
            statusCode = httpResponse.getStatusLine().getStatusCode();
            BufferedReader reader = new BufferedReader(new InputStreamReader(httpResponse.getEntity().getContent()));
            StringBuffer response = new StringBuffer("");
            String inputLine;
            while ((inputLine = reader.readLine()) != null) {
                response.append(inputLine);
            }
            reader.close();
            httpClient.close();
            if (statusCode != 200 && statusCode != 201) {}
            System.out.println("" + "\n" + serviceUrl + "\n" + requestBody + "\n" + response.toString() + "\n" + statusCode
                    + "\n" + "");
            return "" + statusCode;
        } catch (Exception e) {
            
            System.out.println("Exception in mydoPost");
        }
        return null;
    }
    
    public static String doGet(String serviceUrl, String username, String encryptPassword) {
        String responseString = "";
        int statusCode;
        try {
            SSLConnectionSocketFactory e = new SSLConnectionSocketFactory(SSLContexts.custom().useTLS().build(),
                    new String[] {"TLSv1", "TLSv1.1", "TLSv1.2"}, null, null);
            CloseableHttpClient httpclient = HttpClients.custom().setSSLSocketFactory(e).build();
            serviceUrl = serviceUrl.replaceAll(" ", "%20");
            HttpGet httpGet = new HttpGet(serviceUrl);

            httpGet.addHeader("Accept", "application/json");
            httpGet.addHeader("Content-Type", "application/json");
            httpGet.setHeader("Authorization", "Basic " + AuthUtil.encode(username, encryptPassword.toCharArray()));
            CloseableHttpResponse response = httpclient.execute(httpGet);
            HttpEntity entity = response.getEntity();
            statusCode = response.getStatusLine().getStatusCode();
            responseString = EntityUtils.toString(entity, "UTF-8");
            System.out.println("" + "\n" + serviceUrl + "\n" + responseString + "\n" + statusCode + "\n" + "");
            return responseString;
        } catch (Exception e) {
            System.out.println("Exception in mydoGet");
        }
        return null;
    }