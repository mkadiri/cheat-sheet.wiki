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

## String

    // Declare
    String str = "ex";

    // Get a character at an index
    str.charAt(0);