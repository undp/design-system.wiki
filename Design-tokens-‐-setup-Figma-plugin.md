# Configuration of design tokens sync between Figma and Storybook

## **Purpose**

This documentation is intended for developers and designers who work with design tokens in Figma. It describes how to set up automatic transfer of tokens from Figma to the Storybook for easy access, updating and use of the design system.


## **Overview**

The process of automation of design tokens from Figma to Storybook allows:

- Keep styles and components consistent.

- Ensure consistency of tokens without manual intervention.

- Increase the efficiency and speed of the design and development workflows.


## **Requirements**

- Editor’s permissions in Figma.

- Access to the Design System file in Figma and permissions to edit in the respective branch\
  <https://www.figma.com/design/WJSRV3CbcHuVWRQApwvWIm/UNDP-Design-System> 

- Admin access to the Design system Github repository <https://github.com/undp/design-system> 

**Github configuration:**

**Create personal access token** (Not to be confused with anything to do with a Design _Token_, a Personal access Token is a passcode from GitHub you enter into the plugin that allows the connection to happen)

Token should have **Read** and **Write** access to the respective repository.

[Github documentation](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token)

**Figma setup:**

- Install [Tokens Studio for Figma](https://www.figma.com/community/plugin/843461159747178978/tokens-studio-for-figma) plugin if it isn’t installed already

- Open [UNDP Design System](https://www.figma.com/design/WJSRV3CbcHuVWRQApwvWIm/UNDP-Design-System) file in Figma and switch to the design tokens enabled branch (currently “995-add-variables-tokens”)

- Open the plugin interface and switch to Settings to configure Sync provider:

1\. **Name**

This is a nickname that shows up in the plugin settings page later on to identify this specific sync provider configuration.

Value (recommended): **UNDP - figma token files**

2\. [**Personal access token**](https://docs.tokens.studio/token-storage-and-sync/sync-provider-github?ref=addprovider#2-personal-access-token-1)

Value: The _Personal access token_ you saved from the steps above.

3\. [**Repository (owner/repo)**](https://docs.tokens.studio/token-storage-and-sync/sync-provider-github?ref=addprovider#3-repository-ownerrepo)

The URL from the repository from the steps above has the owner/repository in it after the GitHub.com/

Value: **undp/design-system**

4.[ **Branch**](https://docs.tokens.studio/token-storage-and-sync/sync-provider-github?ref=addprovider#4-branch)

The default repository branch where you will be pushing your Tokens.

Value: **update-figma-tokens**

5\. [**Token storage location (file/folder path)**](https://docs.tokens.studio/token-storage-and-sync/sync-provider-github?ref=addprovider#5-token-storage-location-filefolder-path)

Value: **figma-tokens/input/tokens.json**

6\. **Base URL (Optional)**

Base URL must be added to the GitHub credentials if your organization is running an enterprise server.

Value: leave blank

This is what should come out as a result:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcpNg_fzZBSU02vjMCpWbmNvGhk5wp81ILgBOzzGXlW94FoF3aZ6XzBVSgKcmwb6uO_plEhT-cKmPtxKhb03971Rt8GFOVJnGLLzaBcQM9I0aQRwCtIegu_VmF7V4FXxXLpn1EECw?key=-H9u9hCeDKcwkNEZz3UnwPmM)

- Click on the “Save” button to save the changes.


## **How to work with Tokens Studio for Figma**

- After switching to the "Tokens" tab, we find ourselves in the main working area of ​​the plugin

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdnnJbrDFpBP4lPwlkzz8rl9Q19yGU0JBcJDao4rGSWrjXTt18j58Mt6_p4tm8KY1CzsBfkfHE_OWxZvbqP2uhw-j6RM5DozjOfFdKxh35xifzORAmU2nh2zkkbRWj0GW_DBcCbLA?key=-H9u9hCeDKcwkNEZz3UnwPmM)

- After we have created, deleted, changed or conducted any other manipulations with tokens, we need to push these changes to Github. By clicking on the "Push to Github" button, we send the changes to Github.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfuJ0pXoQMILTO0AFdHZYIy6AkUST2bq2pkO0n7KGnk-tuzSu9HaP6a495XNemux20XZBrTxVgcwcIzMHsYo27l81aUt6RiswNpDoM3-1KE3JlWIYZZYNEc4AJooC7Vvq3W3a1Zyw?key=-H9u9hCeDKcwkNEZz3UnwPmM)

- In the popup window, you need to briefly describe the changes that were made (please be descriptive, but short, this message should explain to others the purpose of the change) and click the "Push Changes" button.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcdKTB37G-xSYtJnbyggAmOmEc1ejUFJEl7KPaRabuFM9idOROEauM8pBLFwhvKcitwBi3v154FS3Qt-cojSzBuiMKTgG_sj5BEjJ4SotlhctxH1YVYceU-VBvVFdy50rRK9l26Lw?key=-H9u9hCeDKcwkNEZz3UnwPmM)

After that, the data from Figma will be sent to the Github repository.

