# File I/O

## Read
Read a file from disk to an `str` object.

- `Definition` read(path : str) : str
- `Input`
  - `path` path to the file to read.
- `Output` complete content of the file.

### Example

    const s = read('foo/bar.txt');

## Write
Writes data stored in an `str` object to a file on disk.

- `Definition` write(path : str, data : str) : void
- `Input`
  - `path` path to the file to write.
  - `data` string to write.
- `Output` None.

### Example

    write('foo/bar.txt', '123\n456');
