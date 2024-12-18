Vintage Story ModDB has an upload limit of 48MB and VS Launcher Setup it's almost 100MB in size so I had to think about some alternatives to donwload the launcher.

# Windows
For now on you can only download the installer manually from the [GitHub Releases Page](https://github.com/XurxoMF/vs-launcher/releases).  

1. **Download the .exe** from the link above like in the image.  
![imagen](https://github.com/user-attachments/assets/7f9bad0f-8b15-4532-ad20-e170f74661c2)

2. **Execute the .exe** and VS Launcher will be installed and opened automatically.

# Linux
Linux is a complex operating system because it has many distributions with many differences, so to make it easier I created an .AppImage that can run on any Linux distribution (or should) and can be downloaded from the [GitHub Releases Page](https://github.com/XurxoMF/vs-launcher/releases).

1. **Download the `.AppImage`** from the link above like in the image.  
![imagen](https://github.com/user-attachments/assets/918f57be-647d-4ffb-9fe7-f95f81731ed7)

2. **Move the `.AppImage`** to an accessible location, such as the desktop.

3. **Add execution permissions** with this command:  
Make sure you're on the same folder as the `.AppImage`!
```sh
chmod +x ./vs-launcher-X.X.X.AppImage
```

4. **Open the `.AppImage`** and VS Launcher will be opened automatically.

> [!IMPORTANT]
> Using `AppImage Launcher` will disable/break autoupdates! Maybe not on every distro but for me it didn't worked.  

> [!IMPORTANT]
> When an update is available a new `.AppImage` will be downloaded. When you close VS Launcher, the `vs-launcher-X.X.X.AppImage` will be replaced with the new `vs-launcher-Y.Y.Y.AppImage`.  
> If after update you can't open VS Launcher, make sure to add execute permissions (point 3)  
> Also if you make a link to open it from the Linux menu make sure to rename after the update!  

## Dependencies!
VS Launcher does not need any dependecy to work but Vintage Story does. I wanted to make this process automátically when you run the game but Linux has a lot of distros and I can't personalize it to work on all of them so you'll have to do it manually.  
Here I'll explain how to do it on Debaian distros like Ubuntu, Linux Mint and so on. If you're using anotherone you'll have to check it you on Google, if you know how to do it on other distros you can let me know to update this post!

1. **Install .NET 7.0**  
```sh
wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh
```
```sh
chmod +x ./dotnet-install.sh
```
```sh
sudo ./dotnet-install.sh --channel 7.0 --install-dir /usr/lib/dotnet
```

2. **Install your graphics card driver**  
You'll have to look up how to do this for your graphics card and your Linux distribution as the combinations are almost endless!

3. **Install OpenAL**
```sh
sudo apt install libopenal-dev
```

4. **Install mono-complete** if you want to use a game version older than the 1.18.7 (this one included)
```sh
sudo apt install mono-complete
```

5. **Fix RAM limits**
```sh
sudo sysctl -w vm.max_map_count=262144
```

> If you have any issue let me know so I can check what's happening and help you!