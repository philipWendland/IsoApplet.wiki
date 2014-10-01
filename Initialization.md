Before the applet can be used, it must be initialized. OpenSC with the corresponding driver (https://github.com/philipWendland/OpenSC) must be installed to complete this procedure.

### Create the PKCS#15 file structure
This step cannot be skipped. Use 
```
pkcs15-init --create-pkcs15
```
to create the PKCS#15 file structure in the applet's filesystem. It will ask for a PIN and a PUK. If the PUK must be set (see [Configuration](https://github.com/philipWendland/IsoApplet/wiki/Configuration)), you can not skip by pressing enter.

### Generate keys

At the moment, 2048 Bit RSA keys and the ECC curves BrainpoolP192R1 ("ec/brainpoolP192r1") and Prime256v1 ("ec/prime256v1") are supported. Note however that ECC does not support decryption, only signing.
```
pkcs15-init --generate-key "rsa/2048" --auth-id "FF" --label "myKey" --id "1"
```
will generate a key with the label "myKey" and the ID 1. Use the additional parameter `-u decrypt` if you want to use the key for decryption. The generation may take some time. Also, the time may vary from key to key. Tests have shown results up to 2.5 minutes.

Check the existence of the key after the generation had been completed with
```
pkcs15-tool --dump
```

Finally, you may want to read the corresponding public key from the filesystem with 
```
pkcs15-tool --read-public-key "01" --output "publicKey.pem"
```
You can, of course, also generate more than one key pair!

### Uploading uninterpreted data
You may upload uninterpreted files, e.g. configuration files. If the data should be protected by the user PIN, use
```
pkcs15-init --store-data "file.txt" --auth-id "FF" --label "myFile"
```
If not, omit the `--auth-id "FF"` part. You can download the file again by invoking
```
pkcs15-tool --read-data-object "myFile" --output "welcomeBack.txt"
```
Delete the file with
```
pkcs15-init --delete-objects data --application-id "A000000063504B43532D3135" --label "myFile"
```

### Changing the PIN
There are two different options to change the PIN:
* Change it using the old PIN: 
```
pkcs15-tool --change-pin
```
* Change or unblock it using the PUK: 
```
pkcs15-tool --unblock-pin
```

### Reset the applet
There is no option to completely reset the applet to the pre-initialization state. You can easily [reinstall the applet](https://github.com/philipWendland/IsoApplet/wiki/Installation) to accomplish this.

