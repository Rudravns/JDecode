# JDecode

JDecode is a lightweight JSON parser and serializer for Java 11+. It provides a small object-oriented API for loading JSON files, storing values in a dictionary, formatting JSON, and saving it back to disk.

The library supports JSON objects and arrays, nested objects, strings, escaped characters, numbers, booleans, and `null`.

## Features

- Parse JSON text or UTF-8 JSON files
- Add and retrieve typed values by name
- Work with nested dictionaries, maps, lists, and arrays
- Serialize dictionaries as compact or indented JSON
- Read and write UTF-8 files
- Use the library as a dependency or run it as a command-line program
- No third-party runtime dependencies

## Requirements

- Java 11 or newer
- Maven 3.6+ or Gradle 8+ for building

## Building from Source

Clone the repository and enter the project directory:

```bash
git clone https://github.com/Rudravns/JDecode.git
cd JDecode
```

### Maven

```bash
mvn package
```

The executable JAR will be created at:

```text
target/JDecode-1.0.0.jar
```

### Gradle

```bash
gradle build
```

The executable JAR will be created at:

```text
build/libs/JDecode-1.0.0.jar
```

### Compile directly with `javac`

```bash
javac -d build/classes src/main/java/JDecode/*.java
```

## Using the JAR from the Command Line

Run JDecode with the example file:

```bash
java -jar target/JDecode-1.0.0.jar test_data/settings.json
```

For a Gradle-built JAR:

```bash
java -jar build/libs/JDecode-1.0.0.jar test_data/settings.json
```

If no file is specified, JDecode attempts to use `test_data/settings.json`:

```bash
java -jar target/JDecode-1.0.0.jar
```

Gradle can also start the application directly:

```bash
gradle run --args="test_data/settings.json"
```

## Library Usage

All public library classes are in the `JDecode` package.

```java
import JDecode.LoadFile;
import JDecode.Parser;
import JDecode.dictionary;
import JDecode.saver;
```

### Parse a JSON File

```java
import JDecode.LoadFile;
import JDecode.Parser;
import JDecode.dictionary;

String json = LoadFile.load("test_data/settings.json");

dictionary values = new dictionary();
new Parser(json, values).parse();

System.out.println(values.get("random_seed"));
System.out.println(values.get("enable_logging"));
System.out.println(values.get("metadata_map"));
```

`Parser.parse()` accepts and parses one complete top-level JSON object. A JSON array cannot be the top-level input.

To parse text directly:

```java
String json = """
        {
          "name": "JDecode",
          "enabled": true,
          "version": 1
        }
        """;

dictionary values = new dictionary();
new Parser(json, values).parse();
```

Java 11 supports text blocks through preview; Java 15 or later is required for the standard text block syntax. For Java 11, use a regular string instead.

### Remembered File Path

`LoadFile.lastPath` keeps track of the last successfully loaded path.

```java
String json = LoadFile.load("config.json");
String sameJson = LoadFile.load();
```

The no-argument overload reads `LoadFile.lastPath`. Its initial value is `null.json`.

## Creating a Dictionary

Create an empty dictionary and add values with `add()`:

```java
import JDecode.dictionary;

dictionary data = new dictionary();

data.add("name", "JDecode");
data.add("version", 1);
data.add("active", true);
data.add("description", null);
```

Replacing an existing key replaces its previous value:

```java
data.add("version", 1);
data.add("version", 2); // Keeps only the latest value
```

Removing a key:

```java
data.remove("description");
```

Retrieving a key:

```java
Object value = data.get("name");
```

`get()` returns `null` both for a missing key and for a key explicitly containing JSON `null`. Use `toHashMap()` if you need to inspect dictionary entries as a map.

### Create from a Map

```java
import java.util.Map;
import JDecode.dictionary;

Map<String, Object> source = Map.of(
    "name", "JDecode",
    "enabled", true,
    "version", 1
);

dictionary data = new dictionary(source);
```

The map constructor and `putAll()` require string keys.

```java
data.putAll(Map.of("language", "Java", "edition", "1.0"));
```

## Supported Values

A dictionary can store these value types:

| Java value | JSON output |
|---|---|
| `String` | String |
| `Character` | String containing one character |
| `byte`, `short`, `int`, `long`, `BigInteger` | Number |
| `float`, `double`, `BigDecimal` | Number |
| `Boolean` | Boolean |
| `List<?>` | Array |
| Arrays, including primitive arrays | Array |
| `Map<?, ?>` with string keys | Nested JSON object |
| `dictionary` | Nested JSON object |
| `null` | `null` |

Example:

```java
import java.util.List;
import java.util.Map;
import JDecode.dictionary;

dictionary data = new dictionary();

data.add("integer", 12345);
data.add("largeNumber", 9876543210L);
data.add("decimal", 0.001);
data.add("enabled", true);
data.add("letter", 'u');
data.add("tags", List.of("java", "json", "library"));
data.add("primeNumbers", new int[]{2, 3, 5, 7, 11});
data.add("metadata", Map.of("author", "Rudransh", "version", "1.0"));
data.add("optionalValue", null);
```

## Parsing Nested Objects and Arrays

Nested JSON values are normalized into Java collections and dictionaries:

```java
String json = """
{
  "name": "demo",
  "numbers": [1, 2, 3],
  "settings": {
    "enabled": true,
    "tags": ["one", "two"]
  }
}
""";

dictionary data = new dictionary();
new Parser(json, data).parse();

Object numbers = data.get("numbers");
Object settings = data.get("settings");
```

Nested JSON objects are returned as `dictionary` objects. Nested arrays are returned as `ArrayList<Object>` values.

## Serializing to JSON

`toString()` produces compact JSON:

```java
String compactJson = data.toString();
```

`toString(int spacing)` produces an indented JSON object. The argument is the number of spaces used for each indentation level:

```java
String twoSpaceJson = data.toString(2);
System.out.println(twoSpaceJson);
```

Example output:

```json
{
  "name": "JDecode",
  "enabled": true,
  "tags": ["java", "json"]
}
```

Serialize to UTF-8 bytes:

```java
byte[] compactBytes = data.toBytes();
byte[] formattedBytes = data.toBytes(2);
```

Convert the dictionary to a Java map:

```java
import java.util.HashMap;

HashMap<String, Object> map = data.toHashMap();
```

## Saving to a File

Save compact JSON:

```java
import JDecode.saver;

saver.Save("output.json", data);
```

Save indented JSON:

```java
saver.Save("output.json", data, 2);
```

The file is written as UTF-8. Existing files are overwritten. `saver.lastPath` contains the last requested save path.

```java
System.out.println(saver.lastPath);
```

## Complete Example

```java
import java.util.List;
import java.util.Map;
import JDecode.LoadFile;
import JDecode.Parser;
import JDecode.dictionary;
import JDecode.saver;

public class Example {
    public static void main(String[] args) {
        dictionary settings = new dictionary();

        try {
            String json = LoadFile.load("test_data/settings.json");
            new Parser(json, settings).parse();

            Object rate = settings.get("learning_rate");
            System.out.println("Learning rate: " + rate);
        } catch (RuntimeException exception) {
            System.err.println(exception.getMessage());
        }

        dictionary result = new dictionary();
        result.add("project", "JDecode");
        result.add("working", true);
        result.add("languages", List.of("Java"));
        result.add("configuration", Map.of("version", "1.0", "enabled", true));

        saver.Save("output.json", result, 2);
        System.out.println(result.toString(2));
    }
}
```

## Error Handling

JDecode uses Java exceptions to report invalid input and file operations:

- `IllegalArgumentException` is thrown for invalid JSON, `null` parser arguments, and invalid dictionary-map keys.
- `UncheckedIOException` is thrown when a file cannot be read or written.

Example:

```java
try {
    String json = LoadFile.load("missing.json");
    new Parser(json).parse();
} catch (java.io.UncheckedIOException exception) {
    System.err.println("File error: " + exception.getMessage());
} catch (IllegalArgumentException exception) {
    System.err.println("Invalid JSON: " + exception.getMessage());
}
```

Parse exceptions include the approximate character position where parsing failed:

```text
Invalid escape sequence at position 42
```

## API Reference

### `dictionary`

| Method | Description |
|---|---|
| `dictionary()` | Creates an empty dictionary |
| `dictionary(Map<?, ?>)` | Creates a dictionary from a string-keyed map |
| `add(String, Object)` | Adds or replaces a value |
| `putAll(Map<String, ?>)` | Adds or replaces values from a map |
| `get(String)` | Retrieves a value |
| `remove(String)` | Removes a value |
| `toString()` | Returns compact JSON |
| `toString(int)` | Returns JSON with the requested indentation width |
| `toBytes()` | Returns compact JSON as UTF-8 bytes |
| `toBytes(int)` | Returns indented JSON as UTF-8 bytes |
| `toHashMap()` | Returns dictionary entries as a `HashMap` |

### `Parser`

| Method | Description |
|---|---|
| `Parser(String)` | Parses into a new dictionary |
| `Parser(String, dictionary)` | Parses into a supplied dictionary |
| `parse()` | Parses the input JSON object and prints it formatted with 3-space indentation |

### `LoadFile`

| Method | Description |
|---|---|
| `load(String)` | Reads a UTF-8 file and remembers the path |
| `load()` | Reads `LoadFile.lastPath` |

### `saver`

| Method | Description |
|---|---|
| `Save(String, dictionary)` | Saves compact UTF-8 JSON |
| `Save(String, dictionary, int)` | Saves UTF-8 JSON with the requested indentation width |

## Parser Behavior

JDecode validates the following JSON syntax:

- Object keys must be double-quoted strings
- Objects and arrays must use matching closing delimiters
- Strings support `"`, `\\`, `/`, `b`, `f`, `n`, `r`, `t`, and `\uXXXX` escapes
- Numbers support integers, decimals, negative values, and exponent notation
- Integer values use `Integer`, `Long`, or `BigInteger` based on size
- Decimal values use `BigDecimal`
- Literal values must be `true`, `false`, or `null`
- Leading zeroes in numbers are rejected
- Unescaped control characters in strings are rejected
- A single top-level JSON object is required

## Project Structure

```text
JDecode/
├── src/main/java/JDecode/
│   ├── Main.java
│   ├── LoadFile.java
│   ├── Parser.java
│   ├── dictionary.java
│   ├── saver.java
│   └── package-info.java
├── test_data/
│   └── settings.json
├── build.gradle
├── pom.xml
└── README.md
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Contributing

Contributions are welcome. You can contribute by:

1. Forking the repository
2. Creating a feature branch
3. Adding tests or improving documentation
4. Submitting a pull request
