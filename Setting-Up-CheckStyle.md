# Setting Up Checkstyle

<br />

![checkstyle_files](https://user-images.githubusercontent.com/42912708/89979082-76406b00-dca1-11ea-8102-52340a924c4a.png)

<br />

1. Go to our [Main Repository](https://github.com/nus-cs2030/2021-s1/) and download these 2 files under the `Miscellaneous` folder. 

- `checkstyle-8.2-all.jar` - this provides the actual checkstyle program
- `cs2030_checks.xml` - this provides the configuration file specifically for CS2030 for checkstyle

2. Make sure you place these 2 files in the **same directory** as your java files. 

3. To run the checkstyle command, execute the following command: 

```
java -jar ./checkstyle-8.2-all.jar -c ./cs2030_checks.xml *.java 
```

4. To run the checkstyle on specific files, execute the following command: 

```
java -jar ./checkstyle-8.2-all.jar -c ./cs2030_checks.xml [YOUR_JAVA_FILES]
```

For example: 

```
java -jar ./checkstyle-8.35-all.jar -c ./cs2030_checks.xml Point.java Circle.java Square.java 
```