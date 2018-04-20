# 1. Select source folders

You can select source folders by button **Add**. 
This folders you can view in table under this button.

You can delete individual source folders with the **Remove** button, or use the **Clear** button to delete all source folders.

## Set time shift for folders

It may happen that the time of each camera differs. Therefore, it is for each source folder to set the time shift of the photos. Just click the table in the **Time Shift** box and set how long it takes to move the photos in the folder.

The time shift format is as follows: _`hh:mm:ss`_.

# 2. Select destination folder

Use the button in the **Destination Folder** section to select the folder where the sorted photos are copied.

# 3. Set sorting settings
The program allows for the following options:

### Write shifted time to EXIF

### Set picture date from EXIF

Overwrite file creation time in file system by time from EXIF information.

### Clear destination folder before copy

Prior to copying, it will delete all files from the destination folder (any folders in the destination folder will not be deleted).

## Set mask for new files

The mask setting options are as follows:

**%i** - file index

**%i4** - file index with fixes number length (for example: **%i4** -> 0001)

**%N** - old file name

**%F** - parrent folder name

**%yyyy** - photo year (4 digits)

**%yy** - photo year (last 2 digits)

**%y** - photo year

**%MM** - photo month (2 digits)

**%M** - photo month

**%dd** - photo day (2 digits)

**%d** - photo day

**%hh** - photo hour (2 digits)

**%h** - photo hour

**%mm** - photo minutes (2 digits)

**%m** - photo minutes

**%ss** - photo seconds (2 digits)

**%s** - photo seconds

# 4. Start Sorting

You can start sorting by clicking on button **Start**. You can see sorting process in textbox (and warnings & errors).

![alt text](https://github.com/fialot/PhotoSort/blob/master/PhotoSort.png)