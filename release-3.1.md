# release 3.1
JmoordbUtilsBlake3.encripter(String textToEncripter, Integer... numberOfBytes)

String encriptado = JmoordbUtilsBlake3.encripter("Hola mundo"); //256

String encriptado256 = JmoordbUtilsBlake3.encripter("Hola mundo",256); //256 bytes

String encriptado128 = JmoordbUtilsBlake3.encripter("Hola mundo",128); //128 bytes