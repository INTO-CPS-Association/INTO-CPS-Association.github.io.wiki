# Intro

The INTO-CPS project provides releases, which consists of a collection of compatible tools tagged with a common release number for the tool chain. These releases can be fetched using the INTO-CPS Application and the tools from each release can be downloaded, and/or installed individually.

This document concerns:
* Adding/updating/removing tools available via the INTO-CPS download manager of the INTO-CPS Application
* Adding/removing examples available via the INTO-CPS examples downloader of the INTO-CPS Application

For details on **Testing Procedures**, see [Testing Procedures](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/wiki/Testing-Procedures)

For details on **Integrating Functionality Into the INTO-CPS Application** see [INTO-CPS Application Wiki](https://github.com/INTO-CPS-Association/into-cps-application/wiki)

**Note: When you edit the JSON files, take care not to break them. Please run through a checker such as https://jsonlint.com/ before committing.**

# Release Process

## 1. Tool Releases

### To upgrade a tool in release do the following:
0. cd to download  
1. Add the new link to the JSON file with the **highest version number** located in **download directory** of the **`development` branch**.  [Link](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/tree/development/download).  
2. Update the md5sum for the new file
3. Test in the INTO-CPS Application using by selecting the development mode. 
4. Remove in case of failure. 

### To add a tool to release do the following:
0. cd to download  
1. Add the tool to the JSON file with the **highest version number** located in **download directory** of the **`development` branch**.  [Link](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/tree/development/download).  
  Please check the format at [Tools-JSON-Format](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/wiki/Tools-JSON-Format).
2. Test in the INTO-CPS Application using by selecting the development mode. 
3. Remove in case of failure.
>    The INTO-CPS Application has a setting (configurable on the UI) that allows it to operate in development mode. This will switch the  download manager to use the `development` branch for fetching releases so tools can be tested before an official release.
> *Note to tool providers: The download URLs are publicly available*




## 2. Activating the Release (AU)
This step makes the tools added to the x.x.x.JSON in the `development` branch available in the `release` branch. This means, that they are accessible within the INTO-CPS Application, when it is not in development mode.  

The process is:
0. cd to download
1. Check that `python2 testLatest.py --path versions.json` runs smoothly on the development branch
2. Checkout master `git checkout master`
3. Merge development into master: `git merge development`
4. Push master `git push`
5. Create a git tag corresponding to the bundle version: `git tag vx.x.x`
6. Push the tag: `git push origin vx.x.x`
7. Checkout development `git checkout development`
8. Create a new version by `cp 0.0.xx.json 0.0.xx+1.json` and update the version within the file.
9. Add it to `versions.json`. The `versions.json` file format is shown below. It lists all releases. (Remember to match the key with the file name) 
  ```
  {
    "0.0.6": "0.0.6.json",
    "0.0.5": "0.0.5.json"
  }
  ```
10. Commit and push new file and changes
11. Create a new milestone 
12. Test if the Donwload Manager in the app is updated with the development setting checkbox on and off!

### 3. Release examples

The procedure for releasing examples is very similar to the one for tools. Releasing an example means making it available for import via the app. The `examples/examples.json` file defines which examples are available for import. To add/remove an example from the import list, simply edit the file accordingly.

There are 2 relevant branches for `examples.json`:
* the `master` branch controls which examples are imported by the app when running in normal mode
* the `examples-dev` branch controls which examples are imported by the app when running in development mode

The procedure to add/remove an example is:

1. edit `examples.json` in the `examples-dev` branch and push it
2. run the app in development mode (can be turned on in the settings window) and make sure everything is working as expected
3. merge `examples-dev` into master

It is **very** important that `examples-dev` is not used for anything other than editing `examples.json`. Otherwise, there is a risk breaking things when it is merged into master.

### Sample 

```json
{
  "examples": [
    {
      "name": "Case Study: Three Tank",
      "git": "https:\/\/github.com\/into-cps\/case-study_three_tank.git"
    }   {
      "name": "Case Study: FCU",
      "git": "https:\/\/github.com\/into-cps\/case-study_fcu.git"
    }
  ]
}
```
