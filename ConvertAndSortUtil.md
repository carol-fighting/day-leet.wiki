    import com.google.common.base.Function;
    import com.google.common.collect.Maps;
    import java.util.*;

    class NameUtil implements Comparator {
        @Override
        public int compare(Object o1, Object o2) {return RefineUtil.compareKey(o1,o2);}
    }

    public static<K> int compareKey(K s1, K s2) {return ((String)s1).compareTo((String)s2);}
 
    public static<K,V> Map<K, V> sortMap(Map<K, V> map) {
        List<Map.Entry<K, V>> list = convertMapEntry2List(map);
        sortList(list);
        return convertList2Map(list);
    }
    
    public TreeSet<String> convertedResource = new TreeSet(new NameUtil());


    private static<K, V> void sortList(List<Map.Entry<K, V>> list) {
        Collections.sort(list, new Comparator<Map.Entry<K, V>>() {
            public int compare(Map.Entry<K, V> o1, Map.Entry<K, V> o2) {
                return compareKey(o1.getValue(), o2.getValue());
            }
        });
    }

    //<String keyName,Map onrampDtoMap>
    private static<K,V> Map<K, V> convertList2Map(List mapList) {
        return Maps.uniqueIndex(mapList, new Function<V,K>() {
            public K apply(V map) {
                return (K)(map.toString());
            }
        });
    }

    //<List<Map> onrampDtoMapList>
    private static <K,V> List<V> convertMapValue2List(Map<K,V> map) {
        return new ArrayList<V>(map.values());
    }
    
    //List<String keyName,Map onrampDtoMap>
    private static<K,V> List convertMapEntry2List(Map<K,V> map) {
        List<Map.Entry<K, V>> list = new LinkedList<Map.Entry<K, V>>(map.entrySet());
        return list;
    