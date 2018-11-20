    import com.cisco.art.util.domain.ClientDto;
    import java.lang.reflect.Method;
    import java.util.*;

    public static void filterChildMap(Map childMap ) {
        Iterator it = childMap.entrySet().iterator();
        while (it.hasNext()) {
            Map.Entry pair = (Map.Entry)it.next();
            String keyName = (String)pair.getKey();
            if (keyName.split(":").length >=3) {
                it.remove();
            }
        }
    }

    public static List orderList = new ArrayList<Class>(Arrays.asList(String.class));

    private static void filterAreadyDone(List<ClientDto> dtos, Class iClass) {
        List<Class> tClassList = orderList;
        Set<String> doneSet = new HashSet<>();
        if (tClassList == null || iClass == null) {
            return;
        }
        for (Class tClass : tClassList) {
            if (tClass.getName().equals(iClass.getName())) {
                break;
            }
            try {
                Method m = tClass.getMethod("getDtoList", null);
                doneSet.addAll(getIdSet((List) m.invoke(tClass, null)));
            } catch (Exception e) {
                System.out.println("Exception in filter");
            }
        }

        Iterator it = dtos.iterator();
        while (it.hasNext()) {
            ClientDto dto = (ClientDto)it.next();
            if (doneSet.contains(dto.getAdoptionId())) {
                it.remove();
            }
        }
    }

    private static Set<String> getIdSet(List<ClientDto> dtos) {
        Set<String> idSet = new HashSet<>();
        for (ClientDto dto : dtos) {
            idSet.add(dto.getAdoptionId());
        }
        return idSet;
    }
