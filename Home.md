
Welcome to the perl wiki!

```perl
my %stooges = (
        Moe => 'Howard',
        Larry => 'Fine',
        Curly => 'Howard',
        Iggy => 'Pop',
    );
```
## Tar directory
```bash
#!bash
tar -zcvf compressFileName folderToCompress

--files
for i in $( find $1 -type d -mtime +$2 -print )
do
        tar cpf "$i.tar"  "$i"
        gzip "$i.tar"
done
```