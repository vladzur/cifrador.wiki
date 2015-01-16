####Cifrador::clave
Key used for the encryption process

####Cifrador::iv
Initialization Vector

####Cifrador::encrypt(String $text, String $password)
(Alias for Cifrador::cifrar())

####Cifrador::cifrar(String $text, String $password)
Encrypts a string using the algorithm Rijndael_256 (AES)

* $text : String to be encrypted
* $password: Password to generate the encryption key

Return:
* Encrypted string

####Cifrador::decrypt(String $text, String $password)
(Alias for Cifrador::descifrar())

####Cifrador::descifrar(String $text, String $password)
Decrypts a string using the password

* $text : String to be decrypted
* $password : Password for decryption

Return
* Decrypted string

####Cifrador::generarPassword(Integer $length)
Generate a random password

* length : Length of password that will be generated

Return:
* Password string