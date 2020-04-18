# Cameron:
Today we did a **Google Hangouts** video call to **brainstorm ideas** for what we wanted in our website. I took **notes** on the discussion as we **combined** ideas **from all our designs** and took the **key aspects** from each to form final design. Then, Hewitt taught me how to work on the **same code** using _Visual Studio Code_. This way, we could work together **without** going onto github.com and having to **upload or edit** our code **on the website each time**. What I did was **create a folder** downloaded **from GitHub**, which we then **linked** to the _GitHub Desktop_ app and _Visual Studio Code_ so that **whenever** I did something, I would just have to **click commit and push the code**, and Hewitt could get the new changes by **pulling** it. _Visual Studio Code_ also had an **extension** that allowed us to be **working on the same file together simultaneously** similar to a _Google Doc_. After becoming comfortable with this **new method of collaboration** we **created files** for the pages necessary for our website and coded a **functioning nav bar**.

# Hewitt:
* How to **easily access** GitHub with the use of the _GitHub Desktop_ app, which **manages and syncs** code **between hard drives and a common GitHub repo**, similar to the _Google Drive_ desktop app (you could also run git functions in _Terminal_, which is a bit more complicated - this [video](https://www.youtube.com/watch?v=0fKg7e37bQE) has a good basic tutorial on how to do so):
  * First, you have to install and set up the app if you don't already have.
    1. Use the **internet** to **go to the main** _GitHub Desktop_ [page](https://desktop.github.com/)
    2. **Click** the download **button**, which will **prompt** the download of a **zip file** onto your computer.
    3. **Open** the zip file, which will **unpack** the app itself, and **move** the app into your **"applications" folder**.
    4. Next, **open** the app and **sign in** with a **GitHub account**.
    5. Then, you can **add a project** by either: **creating** a new repo entirely **from scratch**; **selecting** a **local repository**; or by **cloning** a repository from GitHub into a **new folder on your machine**.
  * Once you make any local **changes** in the folder which your **repo is linked to**, _GitHub Desktop_ will **detect** them, and allow you to **discard** these changes, or "cement them in stone", by putting a title and message and creating a **commit**.
  * Then you must **push** the commits (suggested at least once a day) to github.com for it to be **viewed by others.**
  * Similarly, if **another collaborator** pushed commits **to GitHub**, there will be a **pop up in your** app to **pull** the commits, which **copies them onto your device** to be in sync.
* [How to](https://docs.microsoft.com/en-us/visualstudio/liveshare/use/vscode) **collaborate live** in Visual Studio Code:
  * **Install** the "[Live Share](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare)" **extension** in your VS Code app.
  * On the **left menu bar**, an **icon** for Live Share will appear; **click** on it.
  * **Press** on the "start collaboration session" button in the Live Share menu; it will a few seconds to **load**.
  * If you want to get the **full details** of your session, **click** the "more info button" in the **notification** you will get when **starting your collaboration session** (it pops up in the bottom right corner of your window).
  * **Click** "invite participants" under "participants" under "session details" in the Live Share menu, which should **copy the session link onto your clipboard**.
  * You can then send the link to whomever you wish to work with.
  * To **join** the session:
    * **Go** to the **link** in your **browser**, and **click** option to on the **alert** to open the session in your VS Code app.
    * **Alternatively**, you can just **press** "join collaboration session" after **clicking** the Live Share icon, and **paste** to url into the box at the top of your screen
  * **In order start or join a session**, you will need to **sign in** to either **Microsoft or GitHub** in the **VS Code app**
  * If you like, you can also **install** the "[Live Share Chat](https://marketplace.visualstudio.com/items?itemName=karigari.chat)" **extension**, to activate a chat between participants in the live session.