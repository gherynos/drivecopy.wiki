## Command line options

Usage and command line options for Drive Copy:

```bash
usage: java -jar drivecopy.jar [OPTIONS] <MODE> <ENTRY>
Utility to download, replace and upload Google Drive binary files.

 -D,--delete             delete local file/directory after remote entry
                         uploaded/replaced.
 -d,--directory <path>   where path is the local directory to
                         upload/download/replace (it will be archived into
                         a single remote file).
 -f,--file <path>        where path is the file to
                         upload/download/replace.
 -L,--log <file>         where file is the log file to write
 -l,--level <num>        where num is the compression level from 0 to 9.
                         Used when uploading/replacing directories. The
                         default value is 0.

MODE can be download/replace/upload.
ENTRY is the name of the entry in Google Drive.
```

## Examples

### Download a file

```bash
$ java -jar drivecopy -f <local_file> download <drive_entry>
```
This command downloads the content of the entry `<drive_entry>` and stores it into the file `<local_file>`.

### Upload a file

```bash
$ java -jar drivecopy -f <local_file> upload <drive_entry>
```
This command uploads the content of the file `<local_file>` to the entry `<drive_entry>`.

### Replace a file

```bash
$ java -jar drivecopy -f <local_file> replace <drive_entry>
```
This command replaces the entry `<drive_entry>` with the content of the file `<local_file>`, creating a new revision.

### Backup a directory

```bash
$ java -jar drivecopy -d <local_directory> -l 9 upload <drive_entry>
```
This command creates a ZIP file with a compression level 9 containing all the files inside the directory `<local_directory>` and stores its content into the entry `<drive_entry>`.

### Restore a directory

```bash
$ java -jar drivecopy -d . download <drive_entry>
```
This command downloads the ZIP file contained into the entry `<drive_entry>` and extracts its content in the current folder.