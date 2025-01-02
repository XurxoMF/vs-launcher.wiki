VS Launcher is developed using i18next which makes it translatable to any language.  
In this guide you will see the 2 ways to translate VS Launcher.

The first one is easier but you won't have a visual interface, comments, automatic translations or many other advantages of option 2. If you only want to translate VS Launcher once and you don't plan to update the translation with new versions of the launcher or you don't want to break your head too much and you don't mind editing a `.json` by hand then this is your option.

The second option is a bit more tedious the first time since you have to install an application (Visual Studio Code), create an account on GitHub and configure a few things. In 10 minutes you have everything ready. The advantage of this option is that you will have a visual interface where you can easily see what new keys you have that are not translated, automatically translate keys with one click, leave notes about translations for other people, synchronize new changes with one click, add translations directly to the VS Launcher repository... when you have the first setup ready you'll only need to make a few clicks and you'll be able to translate new things, the tedious part it only the first time.

With this said, let's start with the guide!

# Option 1: Easy to setup, hard to translate.
If you've decided to use this option you'll only have to do this 3 steps:  

1. **Download the en-US.json**  
You can download this file from this link: [en-US.json](https://github.com/XurxoMF/vs-launcher/blob/main/src/renderer/src/locales/en-US.json).  
This one is the base language so it'll contain all the keys.  

2. **Translate it**  
Open the file with [Visual Studio Code](https://code.visualstudio.com/) or any other editor, like Notepad++ or Windows file editor, and translate the keys as you need.  
> [!IMPORTANT]
> You can only change the right part. The left one is the key, that's the one used to reference the sentence so don't touch it.  

3. **Send it on Discord**  
Once you've finished the translation just sen it to me on the mod forum post on the [official Vintage Story Discord server](https://discordapp.com/channels/302152934249070593/1314991001571557488) with this info:  
```
<@556249326951727115> <- Don't delete this line, it's a mention to me.
Name for credits: Your Name or Anonymous
Lang code: es-ES, en-US, fr-FR...
Lang name: Español, English, Français...
File: Translated file with the same name as the lang code: es-ES.json, en-US.json...
```

And that's it! I'll download and add the file on the next update.

# Option 2: Tedious to setup, easier to translate.
As I said before this option is a bit more tedious to setup but it's much easier to translate and keep translations updated. Let's see how to do it:  

## Download the apps and create a GitHub account

1. **Donwload and install VSCode**  
The first thing you need is to install Visual Studio Code. This is a text editor made by Microsoft and it's compatible with Windows, Linux and MAcOS. It's used by most developers around the world and it counts with a lot of plugins to improve the experience, one of those is i18n Ally, the one we'll use.  
You can download it from here: [VSCode official website](https://code.visualstudio.com/)  
Just download it and install it like any other app.  

2. **Download and install GIT**  
Git is the version control system used by most devs around the world. It's the "app" used to download and upload code changed to GitHub to explain it the easy way ^^  
You can download it from here: [Git official website](https://git-scm.com/)  
Just download it and install it like any other app.  
> [!NOTE]
> During the installation you'll see a lot of options with checks and so on. Ignore them, just press next, next, next, next, install...  

3. **Install i18n Ally**  
This is the Visual Studio Code Plugin I've mentioned before. To install it just go to the left panel, to the 4 cubes icon, and search `i18n Ally` on the search bar and install it like in the image:  
![install-i18n-ally-EDITED](https://github.com/user-attachments/assets/b18f8a54-863a-4913-a3bb-d91a2b406f8a)  

4. **Create a GitHub account**
GitHub is used for storing code, collaboration on coding projects, and is also used as a version control system, among other things. It's used by most devs and companies around the world.  
You can create an account here: [GitHub page](https://github.com/)  
Just press the Sign In button and follow the steps.  

## Configure everything

1. **Configure GitHub username and gmail** on your computer  
You've installed Git on your PC but now you have to configure the account to use. To do this just copy-paste the next commands one by one and execute them on your CMD, if you're using Windows, or Console, if you're using Linux, replacing `<username>` with your GitHub username and `<gmail>` with the mail you've used to create your GitHub account (step 4 of the previous part).  
```
git config --global user.email <gmail>
git config --global user.name <username>
```

2. **Fork the VS Launcher repository**  
You can't directly make changes on another user repository on GitHub, to do this you've to "copy" that repository to your account and edit it there. That's what a fork is, a copy of the original repository.  
To do this just go to the [VS Launcher repository](https://github.com/XurxoMF/vs-launcher) and press the `fork` button ad the top, like in the image:  
![fork-EDITED](https://github.com/user-attachments/assets/c93159d0-b3c5-48e4-91b3-7e85521c1c10)  
Now change the name to `vs-launcher-xx-XX` depending on the language you'll translate to. For Spanish is `vs-launcher-es-ES` and for English is `vs-launcher-en-US` for example. You can also add a description but this is optional:  
![new-fork-EDITED](https://github.com/user-attachments/assets/ea5434e2-7fc7-42cf-96e2-0e42939d62cb)  

3. **Clone the repository and "link" it to the original repository**  
Now you've a copy of the vs-launcher repository on your account but, you've to download it to your computer.  
To do this just go the your repository on `profile` (top right corner) > `repositories` > `vs-launcher-xx-XX`, click on the green `Code` button and copy the link like in the image:  
![copy-clone-EDITED](https://github.com/user-attachments/assets/591715f8-1e2f-46bf-9007-0ab8b97ec007)  
Now open your CMD, if you're using Windows, or Console, if you're using Linux, and execute the next commands one by one replacing `<repository>` with the link you copied before and `xx-XX` with the ones used on your repository name: 
```
git clone <repository>
cd vs-launcher-xx-XX
git remote add upstream https://github.com/XurxoMF/vs-launcher
```

4. **Open the cloned folder on Visual Studio Code**  
Open Visual Studio Code and open the folder you've cloned, it should be on your user folder like `C:/Users/YourUsername/vs-launcher-xx-XX` on Windows and `/home/YourUsername/vs-launcher-xx-XX` on Linux, if you cloned it elsewhere just select that folder:  
![open-on-vscode-EDITED](https://github.com/user-attachments/assets/a30eaf32-5ca8-4ec9-b58b-95fe76dc8ffe)  
Sometimes it'll ask you to trust the author of that folder, you in this case, just press yes like in the image:  
![trust-authors-EDITED](https://github.com/user-attachments/assets/0d309627-9c5c-4040-866c-820f2047cb8a)  

5. **Select the main language to use**  
i18n Ally doesn't know by default which language to use as default, you've to specify it. For that just click the bottom right 🌐 button and select `en-US` like in the image:  
![change-main-lang-EDITED](https://github.com/user-attachments/assets/fca34b57-32cd-4638-97e9-a289263c89ef)  

## Translate and upload changes

1. **Open the editor and translate**  
On the left menu you'll see a localization icon, if this one does not appear just click to open a few files from the left menu and wait a few seconds/a minute and it'll appear, it'll search for the lang files and do everything itself.  
Here you've a little video showing how to translate:  

https://github.com/user-attachments/assets/afe035da-6ea1-4cd2-be2b-dca10a5618c7


2. **Commit and push changes** (upload changes to your repository on GitHub)  
Now that you've translated everything you needed you just have to upload changes to you repository to later sync then with vs-launcher oficial repository.  
To do this just go to the Git icon on the left menu, press stage files (➕ button), write a little text with the changes you've made (it can be "Translated" or "Updated translations") and commit:  
![commit-1-EDITED](https://github.com/user-attachments/assets/1dab37fe-cfd5-4645-a901-b45cc02c8fe0)  
And now just push the changes to your repository (upload them)  
![commit-2-EDITED](https://github.com/user-attachments/assets/3ff94f9b-06da-47a3-b803-48431c93fbd3)  
the first time it'll ask you to login with your GitHub account. Just press yes on the popup, login on your browser, and press allow this link to be opened on VSCode:  
![allow-login-EDITED](https://github.com/user-attachments/assets/f895fae7-1a92-43ef-8a13-93378e2a3452)  

3. **Send changes to the VS Launcher official repository | Pull Request**  
Now you've translated and uploaded the translations to your repository but you've to send them to the official repository.  
To do this just go to your GitHub account, open your repository and you'll see a `Contribute` button! Just click it and then click `Open pull request`:  
![pr-EDITED](https://github.com/user-attachments/assets/ed80c374-1e5c-4b47-9b80-af3bf917e7cf)  
Now change the title of the Pull Request and add a little description. Then just press `Create pull request`:  
![create-pr-EDITED](https://github.com/user-attachments/assets/6dcb15f4-e7b9-4dc2-badb-ef4fff2bd7b3)  

## Sync new updates and translate new keys

1. **Sync the official repository with yours**  
When changes are uploaded to the official repository you have to "copy" them to your repository. This can be done on GitHub. Go to your account, enter your repository and press `Sync fork` and then the green button:  
![sync-new-changes-EDITED](https://github.com/user-attachments/assets/3f4e2990-3a17-46f0-9ee2-24bd04ee3239)  
> There is no button on the image because I could not make changes to take the ss xD  

2. **Download the changes from GitHub to your pc**  
Now, the new changes are synced with your repository on GitHub but not on your computes, you've to download them.  
To do this just press the sync button on the bottom left corner of Visual Studio Code:  
![sync-on-vscode-EDITED](https://github.com/user-attachments/assets/50fb04c6-cbc4-4136-9095-7ed0314b8dd2)  

3. **Translate, commit, push and make a Pull Request again**  
Now you just have to repeat the same process to translate and send your changes.  
This ones are steps 1, 2 and 3 from the **Translate and upload changes** part explained before.  
When new keys are ready I'll ping you on Discord or GitHub to let you know so you can repeat the sync > download > translate > upload process and that's it!

## Add a new language

1. **Create the lang file**  
To add a new language you just need to add a new `.json` and link it with the app.  
Go to the folder `src\renderer\src\locales` and create a new `xx-XX.json` with the language-location locales:  
![imagen](https://github.com/user-attachments/assets/67776ab1-f714-492f-aca8-3dc0ea59ee29)  

2. **Add it to the languages menu**  
On the `src\renderer\src\` folder there is a `i18n.ts` file.  
If you open it you'll see how the other languages are set up, just add the import of your language at the bottom of the others and add a new item on the languages array like in the image:  
![imagen](https://github.com/user-attachments/assets/ef470943-8504-4794-b757-69638b417a4b)  

3. **Translate**  
Now just close those files, go to the translation menu on the left bar and you'll see the new language you've added!  
Translate, commit, push and make a pull request... like if the language already existed.