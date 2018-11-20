    import org.apache.commons.lang.StringUtils;
    import org.apache.poi.ss.usermodel.*;
    import org.apache.poi.xssf.usermodel.*;
    import java.io.*;
    import java.text.*;
    import java.util.*;

    private static Workbook wb;
    private static Sheet sheet;
    private static Row row;

    public static String IGNORE_COLUMN = "ignoreColumn";
    
    public ExcelReader(String filePath) {
        if (filePath == null) {
            return;
        }
        try {
            InputStream is = new FileInputStream(filePath);
            wb = new XSSFWorkbook(is);
        } catch (FileNotFoundException e) {
            System.out.println("FileNotFoundException" + e.getMessage());
        } catch (IOException e) {
            System.out.println("IOException" + e.getMessage());
        }
    }

    public Integer concatStartLine() {
        return null;
    }
    
    public List<String> concatItemList() {
        return null;
    }
    
    public List<Map> getContent() {
        if (wb == null) {
            return null;
        }
        sheet = wb.getSheetAt(0);
        int rowNum = sheet.getLastRowNum();
        row = sheet.getRow(0);
        List<Map> ansList = new ArrayList<Map>();
        List list = concatItemList();
        for (int i = concatStartLine(); i <= rowNum; i++) {
            Cell cell = sheet.getRow(i).getCell(0);
            Map rowMap = new HashMap();
            if (canBreakExcel(cell)) {
                // maybe next line is empty,and next line's next line is not empty
                continue;
            }
            for (int j = 0; j < list.size(); j++) {
                String fieldName = (String)list.get(j);
                if (IGNORE_COLUMN.equals(fieldName)) {
                    continue;
                }
                rowMap.put(list.get(j), getValueFromCell(sheet.getRow(i).getCell(j)));
            }
            ansList.add(rowMap);
        }
        return ansList;
    }

    public static Boolean canBreakExcel(Cell cell) {
        Boolean defaultFlag = false;
        if (cell == null || StringUtils.isEmpty(String.valueOf(cell))) {
            return true;
        }
        return defaultFlag;
    }

    public static String getValueFromCell(Cell cell) {
        String value = String.valueOf(cell);
        if (cell.getCellType() == 0 && !value.contains("-")) {
            value = new DecimalFormat("0").format(Double.valueOf(String.valueOf(cell.getNumericCellValue())));
        }
        return value;
    }

