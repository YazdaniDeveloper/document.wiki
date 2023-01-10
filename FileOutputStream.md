* ## FileOutputStream Constructors

 String path = "C:\\users\\jakobjenkov\\data\\datafile.txt";
* * 
1. FileOutputStream output = new FileOutputStream(path);

* *
2. File   file = new File(path);

   FileOutputStream output = new FileOutputStream(file);

* ## Overwriting vs. Appending the File

* * OutputStream output = new FileOutputStream("c:\\data\\output-text.txt", true); //append

* * OutputStream output = new FileOutputStream("c:\\data\\output-text.txt", false); //overwrite

* ## write

* *
   OutputStream outputStream = new FileOutputStream("c:\\data\\output-text.txt");

   byte bytes =  new byte[]{1,2,3,4,5};

   outputStream.write(bytes);

* ## Convert FileOutputStream to Writer
* * 
   FileOutputStream outputStream       = new FileOutputStream("c:\\data\\output.txt");

   Writer       outputStreamWriter = new OutputStreamWriter(outputStream);

   outputStreamWriter.write("Hello World");