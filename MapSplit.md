    import java.util.*;

    public static <K, V> List<SortedMap<K, V>> splitMap(final Map<K, V> origin,int size) {
        TreeMap<K, V> map = new TreeMap<K, V>(origin);
        List<K> keys = new ArrayList<>(map.keySet());
        List<SortedMap<K, V>> parts = new ArrayList<>();
        final int listSize = map.size();
        for (int i = 0; i < listSize; i += size) {
            if (i + size < listSize) {
                parts.add(map.subMap(keys.get(i), keys.get(i + size)));
            } else {
                parts.add(map.tailMap(keys.get(i)));
            }
        }
        return parts;
    }

    public static <K> List<List<K>> splitList(final List<K> origin,int size) {
        List<List<K>> parts = new ArrayList<>();
        final int listSize = origin.size();
        for (int i = 0; i < listSize; i += size) {
            if (i + size < listSize) {
                parts.add(origin.subList(i, i + size));
            } else {
                parts.add(origin.subList(i, listSize));
            }
        }
        return parts;
    }
