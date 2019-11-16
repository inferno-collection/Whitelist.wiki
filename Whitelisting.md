# Understanding whitelisting

### How to get a player's SteamHex
1. Go to [http://vacbanned.com/](http://vacbanned.com/)
2. Get their steam profile link (Looks something like `https://steamcommunity.com/id/There_Username_Is_Here/`)
3. Search the VacBanned website with their URL
4. Collect `Steam3 ID (64bit)` -> `RandomLettersAndNumbers (Hex)`
5. To use this in the whitelist, follow the instructions below; the entry will be:
```json
"steam:randomlettersandnumbersherebutinlowercase": 1,
```
***
### How to get a player's Discord ID
1. Open Discord
2. Go to your `User Settings`
3. Go to `Appearance`
4. Scroll to the bottom and enable `Developer Mode`
5. Find the user you want to get the ID of
6. Right-click on their profile, and at the bottom, click `Copy ID`
7. To use this in the whitelist, follow the instructions below; the entry will be:
```json
"discord:randomnumbershere": 1,
```
***

# Whitelist Entries
A whitelist entry looks like the following:
```json
"identifier:12345": 1,
```

The `1` on the end is required, as it is used by the code to quickly check for a whitelist entry when a user joins the server.

To add a new entry to the whitelist, simply add a new line in the Paste, and add the following:
```json
"": 1,
```
If the new entry is at the bottom of the JSON file, do not add a comma. Once you have done this, place the identifier inside the quotation marks; this can be a Steamhex, Discord ID, IP address, etc.

It is suggested that you add at least two different types of identifier per person (for example, Steam and Discord), so that if one service is unavailable, your players are still able to join your server.

Once you have added all your entries, I suggest [checking your data](https://jsonlint.com/) before saving it, to ensure it is error-free.

***
### Examples

##### Valid Example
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
This example is valid, as all the JSON is correct, and commas are in the correct place.

##### Invalid Example:
```json
{
    "- - - - - - - - - - - - - - - - - - - - - - ",
    "ALL WHITELIST ENTRIES SHOULD BE IN LOWERCASE",
    " - - - - - - - - - - - - - - - - - - - - - -",

    "steam:1100001076264e1",
    "license:ab4c03ae7d3e2757656218b824dd4505f9fa0780",
    "discord:159987825444388864"
}
```
This example is **not valid**, as the `1`s after the strings are missing.

##### Invalid Example:
```json
{
    "- - - - - - - - - - - - - - - - - - - - - - ": 1,
    "ALL WHITELIST ENTRIES SHOULD BE IN LOWERCASE": 1,
    " - - - - - - - - - - - - - - - - - - - - - -": 1,

    "steam:1100001076264e1": 1,
    "license:ab4c03ae7d3e2757656218b824dd4505f9fa0780": 1,
    "discord:159987825444388864": 1,
}
```
This example is **not valid**, as there is a trailing comma (a comma on the end when there should not be).

##### Invalid Example:
```json
{
    "- - - - - - - - - - - - - - - - - - - - - - ": 1
    "ALL WHITELIST ENTRIES SHOULD BE IN LOWERCASE": 1
    " - - - - - - - - - - - - - - - - - - - - - -": 1

    "steam:1100001076264e1": 1
    "license:ab4c03ae7d3e2757656218b824dd4505f9fa0780": 1
    "discord:159987825444388864": 1
}
```
This example is **not valid**, as there is are no commas.

##### Invalid Example:
```json
{
    "- - - - - - - - - - - - - - - - - - - - - - ": 1,
    "ALL WHITELIST ENTRIES SHOULD BE IN LOWERCASE": 1,
    " - - - - - - - - - - - - - - - - - - - - - -": 1,

    "steam:1100001076264e1": 1,
    "license:ab4c03ae7d3e2757656218b824dd4505f9fa0780": 1
    "discord:159987825444388864": 1
}
```
This example is **not valid**, as there is a comma missing on the second last entry.

***
If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Whitelist/wiki), [create a new issue](https://github.com/inferno-collection/Whitelist/issues/new/choose), and/or [contact us on Discord](https://discord.gg/5GZ3Jzt).