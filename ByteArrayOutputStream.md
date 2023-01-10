* ایجاد یه نمونه از این کلاس
* *
` ByteArrayOutputStream byteArrayOutputStream = new ByteArrayOutputStream();`

`//write data to byteArrayOutputStream`

`byte[] bytes = byteArrayOutputStream.toByteArray();`

* متد نوشتن در این آبجکت
* * 
`write(int byteToWrite)`

`write(byte[] bytesToWrite, int offset, int length)`

* toByteArray()
* * متالش تو خط های بالا دیده میشه و تبدیل به byte[] می کند