There are 2 commands that can be used to create, delete, modify and play playlists: /cplaylist and /playtracks. They are also aliases of the same command and can be used interchangeably.  
There are 4 subcommands:  
I. Create Command  
```text
/playtracks create <name>
```  
Used to create a playlist that doesn't exist yet.  
Arguments:  
```text
<name>
Required argument. The name of your new created playlist. Cannot match the existing one, only accepts numbers, letters and underscores.
```
II. Delete Command  
```text
/playtracks delete <name>
```
Used to delete an existing playlist.  
Arguments:  
```text
<name>
Required argument. Name of the playlist you want to delete. Must exist and only include numbers, letters and underscores.
```
III. Modify Command
```text
/playtracks modify <name>
```
Used to open a gui editor for existing playlist.  
Arguments:
```text
<name>
Required argument. Name of the playlist you want to modify. Only accepts numbers, letters and underscores.
```
IV. Play Command  
```text
/playtracks play <name> [loop] [start index]
```
Used to play a playlist that is not empty. 
Arguments:  
```text
<name>
Required argument. Name of the playlist you want to play, must exists and only contains numbers, letters and underscores.  
[loop]
Optional argument. Whether you want to play this playlist with loop mode on. Accepted values: true, false. Default is false.  
[start index]  
Optional argument. The index of the song you want to start with. Index starts with 1, you can only choose from 1 to the total number of tracks in your playlist. Deafult is 1.  
```
Example:  
<img width="854" height="480" alt="2026-05-21_19 21 06" src="https://github.com/user-attachments/assets/b6521b85-4ca4-43c1-bcd9-cce258cc7a51" />

