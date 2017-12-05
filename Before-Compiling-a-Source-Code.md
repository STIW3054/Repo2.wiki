Source code package is the things we need to consider before compiling Java Source Code:

If the code is does not belong to specific page (in default package), just run:

```
javac <JavaSourceCode.java>
```
If the code belong to specific page, it needs to be compiled altogether with their relatives. It needs:

```
javac -d . <JavaSourceCode.java>
```
To achieve this programmatically:

1. Read the file using FileRader, BufferReader.
2. Check every line until found "package" word.
3. Take note the package name. You can use any techniques. Example below is using explode techniques which separate the every words with space and place it in arrays of String.
4. Replace all dot "." with "/"
5. Take the relative directory path and concatenate it with (4)
6. Try to compile

```java
try (BufferedReader br = new BufferedReader(new FileReader(b))) {
  String line = "";
  while ((line = br.readLine()) != null) {
    if (line.contains("package ")) {
      System.out.println(line);
      String[] items = line.split(" ");
      int dotIndex = items[1].lastIndexOf(';');
      String packagename = items[1].substring(0,dotIndex);
      String packageDir = packagename.replace(".", File.separator);
      System.out.println(packageDir);
                    
      String buangdir = a.replace(packageDir + File.separator, "");
      System.out.println( buangdir);
      System.exit(0);
    }
  }
} catch (Exception e) {
  e.printStackTrace();
}
```

**Compiling a maven-based source code?**

Please refer to: https://github.com/STIW3054/Repo2/wiki/Before-Running-a-Bytecode

Not considering maven-based source code will lead to compile error because unavailability of certain packages.