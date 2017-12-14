### sed

```bash
#replace 0 by dot ( . )
sed 's/\ 0/\ ./g' file
```

### zip
```bash
#zip(package) a directory
zip -r myZip.zip Hao/myDirectory
```

### link
```
#symbolic link
ln -s oriFile destFile
ln -s ori/* . #link all files in one directory to another

#find th eoriginal file of a sybolic link
ls -l file
readlink file
Raw
```