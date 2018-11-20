    import com.fasterxml.jackson.databind.ObjectMapper;
    import org.apache.http.client.utils.URLEncodedUtils;
    import org.apache.http.message.BasicNameValuePair;
    import java.util.*;

    class CommonException extends RuntimeException{
        public CommonException(String message, Throwable t) {
            super(message, t);
        }
    }

        public static String enCodeParam(String param, String value) {
            List<BasicNameValuePair> params = new LinkedList<BasicNameValuePair>();
            params.add(new BasicNameValuePair(param, value));
            return URLEncodedUtils.format(params, "utf-8");
        }

        public static <T> T parseJsonResult(Object obj, Class<T> tClass)  {
            Object ansObj = null;
            try {
                ansObj = new ObjectMapper().readValue((obj).toString(), tClass);
            } catch (Exception e) {
                throw new CommonException("Exception During parse json result in other action", e);
            }
            return (T)ansObj;
        }

        public static String parseToStr(Object object) {
            String ansStr = null;
            try {
                ansStr = new ObjectMapper().writeValueAsString(object);
            } catch (Exception e) {
                throw new CommonException("Exception During parse json result in other action",e);
            }
            return ansStr;
        }