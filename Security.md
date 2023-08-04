All the ways we try to secure the api and the data

# JWT Tokens
Extra Layer of security that was needed. Used the auth after a successful login so that we dont need to create a token system.

I used cuz of lack good documentation microsoft Videos:
https://www.youtube.com/watch?v=mgeuh8k3I4g&t=421s and https://www.youtube.com/watch?v=UwruwHl3BlU
https://ppolyzos.com/2017/10/30/add-jwt-bearer-authorization-to-swagger-and-asp-net-core/

Documentation:
https://learn.microsoft.com/en-us/dotnet/api/system.identitymodel.tokens.jwt.jwtsecuritytoken?view=msal-web-dotnet-latest

# Hash + salt

For Password encryption we use hash512 with a salt applied to it. You can find all the code for password verify and Hash512 encryption in the encryption handler.

How to use the Hash and salt function

```csharp
string[] Results = EncryptionHandler.HashAndSaltData("I am a password");

// Result 0 is always the salt
string salt = Results[0];

// Result 1 is always the hashed password
string hashedData = Results[1];
```

# AES

Used standard AES encryption
```csharp

       public static AESObject EncryptAES(string data)
        {
            AESObject AESEncrypted = new AESObject();

            using (Aes aes = Aes.Create())
            {
                AESEncrypted.Iv = Convert.ToBase64String(aes.IV);
                AESEncrypted.Key = Convert.ToBase64String(aes.Key);

                ICryptoTransform encryptor = aes.CreateEncryptor();

                using (MemoryStream msEncrypt = new MemoryStream())
                {
                    using (CryptoStream csEncrypt = new CryptoStream(msEncrypt, encryptor, CryptoStreamMode.Write))
                    {
                        using (StreamWriter swEncrypt = new StreamWriter(csEncrypt))
                        {
                            swEncrypt.Write(data);
                        }
                        AESEncrypted.CipherText = Convert.ToBase64String(msEncrypt.ToArray());
                    }
                }
            }

            return AESEncrypted;
        }
        public static string DeCrypteAES(AESObject AesObject)
        {
            using (Aes aes = Aes.Create())
            {
                aes.Key = Encoding.UTF8.GetBytes(AesObject.Key!);
                aes.IV = Encoding.UTF8.GetBytes(AesObject.Iv!);
                byte[] encryptedText = Encoding.UTF8.GetBytes(AesObject.CipherText!);

                ICryptoTransform decryptor = aes.CreateDecryptor(aes.Key, aes.IV);

                using (MemoryStream msDecrypt = new MemoryStream())
                {
                    using (CryptoStream csDecrypt = new CryptoStream(msDecrypt, decryptor, CryptoStreamMode.Read))
                    {
                        using (StreamReader srDecrypt = new StreamReader(csDecrypt))
                        {

                            return srDecrypt.ReadToEnd();
                        }
                    }
                }
            }
        }

```
Documentation: https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.aes?view=net-7.0

# Usefull encryption for the future.

If we ever want to change the encryption these are good options. for hash:
- Bcrypt
- Argon2

for cipher text
- s-AES
- Xchacha2
