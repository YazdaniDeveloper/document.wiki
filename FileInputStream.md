* ایجاد
* *
String path = "C:\\user\\data\\thefile.txt";

FileInputStream fileInputStream = new FileInputStream(path);

* خواندن
* * read(), read(byte[])

اولین متد دونه دونه بایتها رو می خونه ولی متد دوم به اندازه آرایه بایت می خونه هر بار و همین امر باعث رشد کارایی می شود.

* using BufferedInputStream
* * 
`InputStream input = new BufferedInputStream(`
                      `new FileInputStream("c:\\data\\input-file.txt"),`
                        `1024 * 1024        /* buffer size */`
    `);`

* Convert FileInputStream to Reader
* * 
InputStream inputStream       = new FileInputStream("c:\\data\\input.txt");

Reader      inputStreamReader = new InputStreamReader(inputStream);