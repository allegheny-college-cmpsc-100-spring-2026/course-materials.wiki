## Github

Github is both an _upload_ and _download_ site. We will use different words during the semester to refer to these operations:

|Regular word|Nerd words|
|:-----------|:------------------|
|Download    |`clone`, `pull`    |
|Upload      |`add`, `commit`, `push`   |

### `clone`

#### On Github

To first get content, we have to create a "tunnel" between Github and our PCs. To do so, we'll use VSCode to `clone` a repository. First, head to the link given to you by your instructor to `clone` the content. There may be a short step that Github has to complete the first time you click the link, but eventually you'll arrive at your own copy of content.

For example, let's use the [`Activities` Repository](https://classroom.github.com/a/DXL2vkum). Clicking this link eventually takes you to a page where you can obtain the link you need to create the "tunnel" discussed in the last paragraph.

<img width="904" height="324" alt="image" src="https://github.com/user-attachments/assets/dda28359-1187-46ba-9ceb-a54710c3cc61" />

Notice a few things about the above example:

1. We've clicked the `< > Code` button
2. We've selected the `SSH` option

If we click the `⧉` button, we copy the link in the box.

#### In VSCode

Heading to VSCode, locate the `Source Control` menu. It's located on the sidebar of the program and looks like this:

<img width="342" height="147" alt="image" src="https://github.com/user-attachments/assets/3f759dc4-1c28-42fa-be3b-dc297d26ef0c" />

Click `Clone Repository` and provide the link the in field that pops up at the top of the VSCode window.

<img width="620" height="101" alt="image" src="https://github.com/user-attachments/assets/13140958-751d-4282-bf36-ab546e0b3e4f" />

Press the `Enter` key, provide the password used when setting up an SSH key, and the content will download for the first time!

### `add`, `commit`, `push`

The work of sending content _back_ to Github is a three-step process: `add`, `commit`, and `push`. We can think of these three steps this way:

<img width="960" height="540" alt="CMPSC 100 - Introduction" src="https://github.com/user-attachments/assets/ad5401ff-44d3-4a17-a914-cb66085adfaa" />

Like anything in this course there are at least two ways to do this. We will show the visual one in class, though the instructor (and others) may use text-based methods to do this. Regardless of the method, you'll need to remember the password that you associate with your SSH key (created in previous steps) each time you do this: that's a way that Github can verify that it's _you_, and not anyone else.

#### CLI commands

For some folks, it's easier/better to use text commands in the terminal. Here're the equivalents for `stage`, `commit`, and `push`:

|Command | Purpose|
|:-------|:-------|
|`git add -A`| Stages all changes |
|`git commit -m "YOUR_COMMIT_MESSAGE"`| Adds a `commit` message |
|`git push origin main`| Sends/sync changes to Github |

>[!NOTE]
> You need to be in the assignment's `parent` folder to perform the 
> above commands.