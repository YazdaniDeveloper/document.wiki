* FileOutputStream Constructors

 String path = "C:\\users\\jakobjenkov\\data\\datafile.txt";
* * 
1. FileOutputStream output = new FileOutputStream(path);

* *
2. File   file = new File(path);

   FileOutputStream output = new FileOutputStream(file);

* Overwriting vs. Appending the File

* * OutputStream output = new FileOutputStream("c:\\data\\output-text.txt", true); //append

* * OutputStream output = new FileOutputStream("c:\\data\\output-text.txt", false); //overwrite