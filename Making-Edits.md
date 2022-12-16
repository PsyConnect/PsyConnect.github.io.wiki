# Branching

You may wish to refer to `17:02` in the [first video we mentioned](https://youtu.be/8Dd7KRpKeaE?t=1022) for a quick overview on what branching is. 

> ❗ Always create a new branch before making any new changes locally, do not commit directly to `main`. This is a best practice throughout software development.

Here are the steps to creating a branch in GitHub Desktop:

1. On GitHub Desktop, go to `Branch` and click `New branch`.

![Screenshot of new branch](https://user-images.githubusercontent.com/75234613/208065969-350e226d-5e16-4b1c-87cc-03744d14a410.png)

2. Create a name for your new branch. Try to keep them descriptive and relevant to the edits you would be making.

![Screenshot of naming new branch](https://user-images.githubusercontent.com/75234613/208065974-9e75dcaf-2888-4003-8a4b-1cca668b3681.png)

3. Your current branch should now reflect your chosen name for the new branch.

![Screenshot of created branch](https://user-images.githubusercontent.com/75234613/208065975-2a4cec52-59d9-46b9-97b1-adabf05c0f4a.png)

# Content-Specific Edits

If you are here as a member of the social media sub-committee, the following sections will be of relevance to you. It is also time for you to start up your code editor! You will also realise that you do not need to type everything from scratch; Most of what you have to do can be copied from existing files and templates.

## Visual Studio Code (VSCode / VSC) Extensions

The base installation of VSCode does not come with  functionalities specific to the programming language you use, this prevents unnecessary downloads for features you don't need. Consequently, you need to install these extensions yourself. Fear not for VSCode has a relatively quick and simple installation process for them.

Suggested extensions:

- bungcip.better-toml
  - Provides syntax highlighting for `.toml` (Tom's Obvious Minimal Language) files
- rusnasonov.vscode-hugo
  - Allows you to locally build and host a `hugo` server
  - i.e., locally view your changes to the website without affecting the live website
- budparr.language-hugo-vscode
  - Provides syntax highlighting and snippets for `hugo` websites
- yzhang.markdown-all-in-one
  - Provides auto preview and other shortcuts for `.md` (Markdown) files
- DavidAnson.vscode-markdownlint
  - Lint (a static code analysis tool used to flag programming errors, bugs, stylistic errors and suspicious constructs) for `.md` (Markdown) files
- natqe.reload
  - Provides a reload button on the bottom right of VSCode.
- tonybaloney.vscode-pets
  - Provides a virtual pet to keep you company when working in VSCode

Here are the steps for installing an extension in VSCode:

1. On the leftmost bar, select the extensions icon.

![Screenshot of vscode extensions](https://user-images.githubusercontent.com/75234613/208066100-09c05d9d-99f6-423a-99a2-d0d23b8213e8.png)

2. Input the extension ID of the aforementioned extensions. e.g., `DavidAnson.vscode-markdownlint`

![Screenshot of vscode extensions search bar](https://user-images.githubusercontent.com/75234613/208066103-13389d82-89a7-4f5a-ab26-e1460566bd5e.png)

3. Click on the install button.

![Screenshot of homepage of vscode extension](https://user-images.githubusercontent.com/75234613/208066107-46a7758b-e1e1-4e39-b50a-0db3f8c1c961.png)

4. Your `install` button should now be replaced with a `disable` and `uninstall` button.

![Screenshot of installed vscode extension](https://user-images.githubusercontent.com/75234613/208066111-c19b7758-4442-4f96-ba26-c1ee555f70c0.png)

5. Repeat this process for the remaining extensions

6. Reload VSCode to ensure changes take effect. If you have installed `natqe.reload`, there will be a reload button on the bottom right.

![Screenshot of reload button](https://user-images.githubusercontent.com/75234613/208066113-693b46cb-7090-44bd-a557-407b5bd5a7bd.png)

### Creating an event post

1. Navigate to `content/event`.

![Screenshot of event folder](https://user-images.githubusercontent.com/75234613/208065996-f1ee8e15-5938-48b1-9125-35f971f468b1.png)

2. You will notice that each individual event has their own folder. Right click any existing event folder (e.g., starred-up-psyconnect-movie) and copy them.

![Screenshot of event folder](https://user-images.githubusercontent.com/75234613/208066002-68e04406-977a-46c3-96f2-594df989ff23.png)

3. Right click the parent `event` folder and paste a copy of the existing event folder.

![Screenshot of event folder](https://user-images.githubusercontent.com/75234613/208066004-c5efb307-c443-43c6-b822-92b94bf27638.png)

4. Rename the folder to reflect your event (e.g., november-board-games).

> ❗ The folder's name determines the public URL of the page, so ensure that it does not contain anything unprofessional.
> Also note to follow the convention of using `-` in place of spaces.

![Screenshot of event post url](https://user-images.githubusercontent.com/75234613/208066008-bc46c357-532e-4950-8011-cb5832ef802e.png)

5. Open up the `index.md` file.

6. Replace the existing information. Minimally, the `Title`, `location`, `address`, `date`, `date_end`, and `publishDate` should be filled.

![Screenshot of event index](https://user-images.githubusercontent.com/75234613/208066005-dd586553-0c98-4ae5-a189-2e1c3812122d.png)

7. For the write-up of the event, place them under the second `---`.

![Screenshot of event index](https://user-images.githubusercontent.com/75234613/208065990-da1012e5-fa4b-47df-9bc5-5a9462d76191.png)

8. For the accompanying picture, replace `featured.jpg` with the image you wish to use. You can replace it with either VSCode's built-in file explorer OR your operating system's file explorer.

> ❗ You **must** use `featured.jpg` as the name of the picture, otherwise hugo will not know which picture to use.

![Screenshot of local repo in windows file explorer](https://user-images.githubusercontent.com/75234613/208066013-83d7874d-72f8-4abf-ae12-4d262a1176fe.png)

## Creating a resource

1. Navigate to `content/resources`.

![Screenshot of resources folder](https://user-images.githubusercontent.com/75234613/208066074-0942b5bd-13f9-456c-a780-df85dcd3d3f9.png)

1. Repeat steps 2 to 7 with any existing resource folder and its `index.md`.

> ❗ For resources, minimally `title`, `authors`, `date`, `publishDate`, and `publication_types` must be filled.

![Screenshot of resources index](https://user-images.githubusercontent.com/75234613/208066079-bfcd9543-342e-46b9-a8fa-65029a4bb8ee.png)

3. For the resource itself (e.g., the PDF file), upload it to the same folder **with the same name as its folder** (e.g., `resources/MTH220-summary-sheet` contains `MTH220-summary-sheet.pdf`). This allows hugo to automatically link the pdf or other files to the current resource post.

![Screenshot of resources pdf](https://user-images.githubusercontent.com/75234613/208066076-5b39fb42-2cc2-4c27-8421-5876276ad987.png)

# Checking Changes / Host Local Web Server

Congratulations! You've finished editing and can now view the fruits of your labour. In order to check if your code is workable and the possible visual changes on the website, you need to deploy a local webserver hosting your offline copy of our website.

To do this on VSCode:

1. Ensure all your changes in open editors are saved using the `File/Save` button on the top left or the `Ctrl+S` keyboard shortcut. You should see your edited file highlighted with either an `M` or a `U` for modified and uploaded respectively.

![Screenshot of modified file](https://user-images.githubusercontent.com/75234613/208066052-4c7e6df5-70d8-4685-a7e3-636111240874.png)

![Screenshot of uploaded file](https://user-images.githubusercontent.com/75234613/208066096-7962bf01-1f7c-4d05-bf75-1db15aeb0b1e.png)

2. Open up VSCode Terminal with the `Terminal` tab.

![Screenshot of terminal tab](https://user-images.githubusercontent.com/75234613/208066054-2f25746b-680b-4049-8a3b-b4fe9a9e9845.png)

3. A new terminal will show up at the bottom of VSCode.

![Screenshot of terminal](https://user-images.githubusercontent.com/75234613/208066058-793f746b-6a45-4b36-8144-613c2772f6ea.png)

4. Type in `hugo server` to deploy the website.

![Screenshot of terminal](https://user-images.githubusercontent.com/75234613/208066062-7ddad436-52ef-411d-84b7-2f74ade7615e.png)

5. The resulting response may be too large for your current window so expand it if you have to. You should receive something similar to the below picture.

![Screenshot of terminal](https://user-images.githubusercontent.com/75234613/208066064-f688db45-c155-4572-a8a3-c32b3d9e53d6.png)

6. Following the last line of the response, open up any web browser and type in `http://localhost:1313/` (or whatever url the response mentions). You should be able to interact with and view your local changes to the website.

![Screenshot of terminal](https://user-images.githubusercontent.com/75234613/208066042-c8969505-afd1-49c4-bff1-daa2325d0860.png)

7. Check your changes and ensure that nothing else is unintentionally affected. Use `Ctrl+C` in the same VSCode terminal to stop your web server and continue making edits if you have to. Redeploy the website locally to check your edits again.

Once you are satisfied with your changes, you can now move on to making a commit.