This file is based on https://github.com/fantastic-packages/packages/blob/master/ForkTheProject.md. 

#Prerequisites

.host/x86_64/bin/usign is a compiled version of the source code at https://github.com/openwrt/usign.  Usign is so you can create usign keys

#Procedure
1. execute `gen_new_usign_key.sh` generate usign key. The following files are generated
   + `./keys/usign/*.pub`    public file
   + `./keys/usign/*.sec`    secret file
   cd ./keys/usign
   rar a -p<PASSWORD> keys.rar *.sec
   <PASSWORD> is the password that blackbike used. it is not saved in this repository
   to get the missing sec back
   unrar x -p<PASSWORD> keys.rar
   
2. execute  `gen_new_gpg_key.sh` generate gpg key. This is based on https://github.com/fantastic-packages/packages/blob/master/ForkTheProject.md. 
   + `./keys/gpg/*.finger` fingerprint
   + `./keys/gpg/*.pub`    public key
   + `./keys/gpg/*.rev`    revocation
   + `./keys/gpg/*.sec`    secret
   + `./keys/gpg/*.pw`     a random number generated 
   cd ./keys/gpg
   rar a -p<PASSWORD> keys.rar *.sec *.pw *.rev
   <PASSWORD> is the password that blackbike used. it is not saved in this repository
   to get the missing sec back
   unrar x -p<PASSWORD> keys.rar
