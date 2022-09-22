## Backup Database in MongoDB

To take backup or database dump, use the `mongodump` command line utility. This is a fast way of taking database backup as compared to `mongoimport`. Use the below command to create a database dump.

### Backing up entire database

```sh
mongodump -d <database_name> -o <backup_directory>
```
Replace `database_name` and `backup_directory` with your database name and the path where you want to store your database backup dump.

Note that this repository does not have `git-lfs` support enabled and therefore you won't be able to push a big zip or a json file to this repository. To ensure that `git-lfs` is not required, I have split the zip file of the database dump in multiple 10MB files using 7-Zip.

### Restore entire database

In the repository, you can find the database dump [here](https://github.com/prashantkhandelwal/Popcorn/tree/main/Database). But before you can restore it, you need to combines all the split zip files into one zip file. To do this, you can make use of 7-Zip utility. 

Open the database dump directory in 7-Zip and select first file in the list and right click to select `Combine files...`

![7-Zip-directory-view-of-split-dump-files](https://user-images.githubusercontent.com/1306711/191810145-67312d34-b13a-441d-8685-c1d689b8269d.png)

After you select `Combine files...`, the below dialog will show you the total files which will get combine.

![image](https://user-images.githubusercontent.com/1306711/191810536-f5362d48-184d-42a6-9f58-2436c5418078.png)

If you wish to change the directory of the combined zip file, then choose a different path or just click on `OK` to start the process. 

Once you have combined all the files successfully, a zip file will now be available for you to extract the entire database dump. Extract this zip file into an empty directory and then run the following command to restore or create the database.

```sh
mongorestore -d <database_name> <backup_directory>
```
Replace `database_name` and `backup_directory` with your database name and the path where your database dump is.
