# How to install Whitelist

1. [Download the latest version of the resource](https://github.com/inferno-collection/Whitelist/releases).
2. Open the top level folder "Inferno-Whitelist-master".
3. Move the "[inferno collection]" folder into your resources folder.
4. Add the following to your `server.cfg` file (near the top, so it loads faster):
```
start inferno-whitelist
```

5. [Create a new PasteBin account](https://pastebin.com/signup), using details **that you will share with the people you plan to give access to the whitelist**. Using a throwaway E-Mail, and randomly generated password is suggested.

NOTE: If you create an account using a Google Account (not suggested), make sure to [set a password](https://pastebin.com/password).

6. [Create a new Paste](https://pastebin.com/), with this as the contents (we will edit them later):
```json
{
    "- - - - - - - - - - - - - - - - - - - - - - ": 1,
    "ALL WHITELIST ENTRIES SHOULD BE IN LOWERCASE": 1,
    " - - - - - - - - - - - - - - - - - - - - - -": 1,

    "steam:1100001076264e1": 1,
    "license:ab4c03ae7d3e2757656218b824dd4505f9fa0780": 1,
    "discord:159987825444388864": 1
}
```
Then these as the Paste settings:

![](https://i.imgur.com/2UHp65C.png)

7. Open `[inferno-collection]/inferno-whitelist/server.lua`.
8. Set `Config.RefreshTime` to your liking (less than 10 minutes is not suggested for rate limiting purposes).
9. Copy the URL of the Paste you just created and place it in `Config.PasteBinURL`.
10. Open `https://pastebin.com/doc_api` in your browser, and copy "Your Unique Developer API Key":

![](https://i.imgur.com/fkywpVC.png)

11. Paste your Key in `Config.APIDevKey`.
12. Getting the APIUserKey is more complex, you'll need to send a POST request through a program such as PostMan to PasteBin's API. [See Here](https://i.imgur.com/vpplhiv.png) for more information.
13. Copy the key it provides you and place it in `Config.APIUserKey`.
14. Save and close the server file, you don't need to touch this file ever again!
15. For information on how to add people to the whitelist, see this [whitelisting guide](https://github.com/inferno-collection/Whitelist/wiki).

***

Note: Please note that all Inferno Collection resources are stored in the "[inferno collection]" folder, and as you add more Inferno Collection resources, you can just merge the new resources with the old ones.

If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Whitelist/wiki), [create a new issue](https://github.com/inferno-collection/Whitelist/issues/new/choose), and/or [contact us on Discord](https://discord.gg/5GZ3Jzt).