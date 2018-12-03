## HashMap

    // Declare
    HashMap<String, Integer> noteMap = new HashMap<>();

    // Add
    noteMap.put("ex", 1);
    noteMap.put("ex2", 2);

    // Loop through HashMap
    for (Map.Entry<String, Integer> entry : noteMap.entrySet()) {
       String key = entry.getKey();
       int value = entry.getValue();
    }

    // Get value from a key
    String value = noteMap.get("key-string"); 

    // Get value or default if not found
    String value = noteMap.getOrDefault("key-string", "ex");

## HashSet

Cannot add duplicates (they will be ignored)


    // Declare
    Set<String> ex = new HashSet<>();
  
    // Add
    ex.add("monday");
    ex.add("tuesday");

## String

    // Declare
    String str = "ex";

    // Get a character at an index
    str.charAt(0);

## ArrayList
```
List<MyType> myList = new ArrayList<>();
```