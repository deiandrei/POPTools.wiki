### File structure:
The bin file is made up of many entries. No count is written inside the files, you read the file until the end to count the entries.
The entry structure is:
* int32: Entry Size
* int32: Entry Magic (??)
* int32: File ID
* byte1[Entry Size]: Entry Data