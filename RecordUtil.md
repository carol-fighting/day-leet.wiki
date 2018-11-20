    import java.lang.reflect.ParameterizedType;
    import java.io.*;
    import java.util.*;

    public <T> List<T> readFullContent(String path) {
        List ansList=new ArrayList<>();
        BufferedReader br = null;
        try {
            br =new BufferedReader(new FileReader(path));
            String sCurrentLine;
            while ((sCurrentLine = br.readLine()) != null) {
                ansList.add(parseJsonResult(sCurrentLine,(Class<T>)((ParameterizedType)getClass().getGenericSuperclass()).getActualTypeArguments()[0]));
            }
        } catch (Exception e) {
            System.out.println("Exception in readUuid" + e.getMessage());
        }
        return ansList;
    }