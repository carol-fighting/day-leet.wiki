    import com.google.common.base.Function;
    import com.google.common.collect.Maps;
    import java.util.*;
    
    public static Map<String, Map> convertList2Map(List mapList) {
        Map<String, Map> ansMap = Maps.uniqueIndex(mapList, new Function<Map, String>() {
            public String apply(Map map) {
                return map.toString();
            }
        });
        return ansMap;
    }
    
    public static List<Map> convertMap2List(Map map) {
        return new ArrayList<Map>(map.values());
    }
