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
 private static void insertContent(String path,String content) {
        try {
            FileWriter fw = new FileWriter(path, true);
            BufferedWriter bw = new BufferedWriter(fw);
            bw.write(content);
            bw.write("\r\n");
            bw.close();
        } catch (Exception e) {
            System.out.println("Exception in insertContent" + e.getMessage());
        }
    }

    private static void insertContent(String path,String content) {
        try {
            FileWriter fw = new FileWriter(path, true);
            BufferedWriter bw = new BufferedWriter(fw);
            bw.write(content);
            bw.write("\r\n");
            bw.close();
        } catch (Exception e) {
            System.out.println("Exception in insertContent" + e.getMessage());
        }
    }