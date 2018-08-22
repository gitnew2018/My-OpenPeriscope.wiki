1. Download NW.js v0.12.3: http://dl.nwjs.io/v0.12.3/
2. Unpack it.
3. Delete unnecessary files, you need only: `icudtl.dat`, `nw.pack` and `nw.exe`

To verify it's working open nw.exe(nw on linux)
You should see something like this:
![screenshot](https://user-images.githubusercontent.com/37026885/42738082-287664a2-887e-11e8-80a6-1be9aae32cea.png)

3. Download and install NPM (bundled with node.js): https://nodejs.org/download/release/latest/

4. Download all source files from this github repository, unpack it and run in this unpacked directory.

```
npm install
```
result:<br />
![result](https://user-images.githubusercontent.com/37026885/42737947-e638bf88-887b-11e8-8c18-17edb78b99cd.png)<br />
or this:<br />
![result](https://user-images.githubusercontent.com/37026885/44466633-07cff180-a621-11e8-939f-fa9146b3ef0a.jpg)

tip.  you can type ```cmd``` in folder location path and press enter to start command prompt in this directory.
![screenshot](https://user-images.githubusercontent.com/37026885/42737915-4dad9be4-887b-11e8-8738-71b1220e4b43.png)

# Option 1

Just move all files from source folder to unpacked nwjs folder and it should work(except chat, you need to install ws from step 4). You can also paste there your old `userdata` folder from previous instalations.

Before web socket installaton:<br />
![folder](https://user-images.githubusercontent.com/37026885/44465622-63e54680-a61e-11e8-86b9-44ea0b576452.jpg)

After web socket installaton:<br />
![clipboard04](https://user-images.githubusercontent.com/37026885/44466868-9d6b8100-a621-11e8-96f1-686073552a46.jpg)
<br />
![clipboard05](https://user-images.githubusercontent.com/37026885/44466962-ef140b80-a621-11e8-9359-db3862b1b6ab.jpg)

It's easier to edit files and update this way, just replace file with updated version of it.

# Option 2
Merge all files into executable.
1. Compress source files from github including everything npm added. rename it from `app.zip` to `app.nw`.

You can exclude some files like readme.md or license but it will work even if you don't.

2. Move app.nw to unpacked nwjs folder.
3. Run this there:

```copy /b nw.exe+app.nw app.exe```

or on linux

```cat nw app.nw > app && chmod +x app```



4. Delete nw.exe(nw) and app.nw, rename resulting app.exe to `OpenPeriscope.exe` if you want.

You can also paste there your old `userdata` folder from previous installations.


Link to more general instructions.
http://docs.nwjs.io/en/latest/For%20Users/Package%20and%20Distribute/
