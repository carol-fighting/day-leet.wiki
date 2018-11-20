    import org.apache.poi.hssf.usermodel.*;
    import org.apache.poi.ss.usermodel.*;
    import java.lang.reflect.Field;
    import java.util.*;

    private static Map getAttributesFromDto() {
        Map ansMap = new HashMap();
        try {
            Class c = Class.forName(DTO_PATH);
            Field[] fields = c.getDeclaredFields();
            for (Field field : fields) {
                field.setAccessible(true);
                ansMap.put(field.getName(), field.getName());
            }
        } catch (Exception e) {
            System.out.println("Exception in getAttributesFromDto");
        }
        return ansMap;
    }

    static String SHEET_NAME = "Migration_";
    Map<String, String> headerColunm;
    public void setHeaderColunm(Map<String, String> headerColunm) {
        this.headerColunm = headerColunm;
    }

    public HSSFWorkbook exportObject2Excel(List<Map> object) {
        HSSFWorkbook workbook = new HSSFWorkbook();
        int sheetNum = 0;
        int maxRowNum = 5000;
        int start = 0;
        int end = Math.min(object.size(), maxRowNum);
        int dataSize = object.size();
        do {
            Map<String, Object> model = writeConvertible(object, String.valueOf(sheetNum), start, end);
            buildExcelDocument(model, workbook);
            sheetNum++;
            start = end;
            end = Math.min(object.size(), end + maxRowNum);
            dataSize -= maxRowNum;
        } while (dataSize > 0 && dataSize / maxRowNum != 0);
        return workbook;
    }
    
    private Map writeConvertible(List<Map> object, String sheetNum, int start, int end) {
        Map<String, Object> model = new HashMap<>();
        String sheetName = SHEET_NAME + sheetNum;
        List<String> headers = new ArrayList<String>(headerColunm.values());
        List<List<String>> datas = new ArrayList<>();
        for (int i = start; i < end; i++) {
            Map<String, String> obj = object.get(i);
            List<String> t = new ArrayList<>();
            for (String h : headers) {
                t.add(obj.get(h) != null ? obj.get(h) : "");
            }
            datas.add(t);
        }
        model.put("sheetName", sheetName);
        model.put("headers", new ArrayList<>(headerColunm.keySet()));
        model.put("datas", datas);
        return model;
    }
    
    private void buildExcelDocument(Map<String, Object> model, Workbook workbook) {
        int rowCount = 0;
        String sheetName = model.get("sheetName").toString();
        List<String> headers = (List<String>)model.get("headers");
        List<List<String>> datas = (List<List<String>>)model.get("datas");
        Sheet sheet = workbook.createSheet(sheetName);
        Row header = sheet.createRow(rowCount++);
        CellStyle style = headerCellStyle(workbook);
        for (int i = 0; i < headers.size(); i++) {
            Cell cell = header.createCell(i);
            cell.setCellStyle(style);
            cell.setCellValue(headers.get(i));
        }
        for (List<String> d : datas) {
            Row row = sheet.createRow(rowCount++);
            for (int column = 0; column < d.size(); column++) {
                row.createCell(column).setCellValue(d.get(column));
            }
        }
    }

    private static CellStyle headerCellStyle(Workbook workbook) {
        CellStyle cellStyle = workbook.createCellStyle();
        cellStyle.setFillBackgroundColor((short)60);
        Font font = workbook.createFont();
        font.setBoldweight((short)700);
        font.setColor((short)12);
        cellStyle.setFont(font);
        return cellStyle;
    }