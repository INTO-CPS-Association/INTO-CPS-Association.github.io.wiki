The INTO-CPS project provides releases, which consists of a collection of compatible tools tagged with a common release number for the tool chain. These releases can be fetched using the INTO-CPS Application and the tools from each release can be downloaded, and/or installed individually.

This document concerns:
* Adding/updating/removing tools available via the INTO-CPS download manager of the INTO-CPS Application
* Adding/removing examples available via the INTO-CPS examples downloader of the INTO-CPS Application

For details on **Testing Procedures**, see [Testing Procedures](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/wiki/Testing-Procedures)

For details on **Integrating Functionality Into the INTO-CPS Application** see [INTO-CPS Application Wiki](https://github.com/INTO-CPS-Association/into-cps-application/wiki)

**Note: When you edit the JSON files, take care not to break them. Please run through a checker such as https://jsonlint.com/ before committing.**

# Tool Releases

To add a tool to release do the following:
  
1. Add the tool to the JSON file with the **highest version number** located in **download directory** of the **`development` branch**.  [Link](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/tree/development/download).  
2. Test in the INTO-CPS Application
 
>    The INTO-CPS Application has a setting (configurable on the UI) that allows it to operate in development mode. This will switch the  download manager to use the `development` branch for fetching releases so tools can be tested before an official release.
> *Note to tool providers: The download URLs are publicly available*
3. Activate the release or open an issue requesting to do so [Activate Process](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/wiki/Release-Process/_edit#activating-the-release-au).

## JSON format

### versions.json (AU RESPONSIBLE)
The `versions.json` file format is shown below. It lists all releases. (Remember to match the key with the file name) 

```
{
    "0.0.6": "0.0.6.json",
    "0.0.5": "0.0.5.json"
}
```
### x.x.x.json (TOOL PROVIDER RESPONSIBLE)
Each specific release `x.x.x.json` JSON contains all the relevant information about each tool, and has the following format:

```
{
    "version": "<INTO_CPS_VERSION>",
    "tools": {
        "<SHORT_TOOL_NAME>": {
            "name": "<FULL_TOOL_NAME>",
            "version": "<TOOL_VERSION>",
            "description": "<TOOL_DESCRIPTION>",
            "platforms": {
                "PLATFORM": {
                    "url": "<TOOL_DOWNLOAD_URL>",
                    "filename": "<FILE_NAME>",
                    "md5sum": "<MD5_SUM>",
                    "action": "<INSTALLATION_ACTION>"
                },
                ...
            }
        },
        ...
    }
}
```

* INTO_CPS_VERSION: The INTO-CPS release version.
* SHORT_TOOL_NAME: A short form of the tool name.
* FULL_TOOL_NAME: The full name of the tool.
* TOOL_VERSION: The tool version.
* PLATFORM: One of: linux32, linux64, windows32, windows64, osx64
* TOOL_DOWNLOAD_URL: The tool download URL
* FILE_NAME: The file name of the file the TOOL_DOWNLOAD_URL points to. The file name is not necessarily part of the URL and badly configured sites might not include the name in the header.
* MD5_SUM: The md5sum of the tool installation file.
* INSTALLATION_ACTION: One of: unpack, launch, or show. *unpack* means that file being downloaded is expected to be a zip-file and it well get unpacked into a selected installation directory. *launch* means that the file being downloaded is an executable that simple needs to be launched in order to start the installation. *show* means the file being downloaded with be shown in a file explorer after successful download.


### Example
```
{
  "version": "0.0.7",
  "tools": {
    "20sim": {
      "name": "20-sim",
      "version": "4.5.4b6171-2015-09-28",
      "description": "Modeling and simulation tool",
      "platforms": {
        "windows32": {
          "url": "https:\/\/dl.dropboxusercontent.com\/u\/7249985\/controllab\/20sim\/20-sim-4.6.1.6846-intocps-win32.exe",
          "filename": "20-sim-4.6.1.6846-intocps-win32.exe",
          "md5sum": "3dbfd82ebf80499ac9ca5d5ffb53a06b",
          "action": "launch"
        },
        "windows64": {
          "url": "https:\/\/dl.dropboxusercontent.com\/u\/7249985\/controllab\/20sim\/20-sim-4.6.1.6846-intocps-win32.exe",
          "filename": "20-sim-4.6.1.6846-intocps-win32.exe",
          "md5sum": "3dbfd82ebf80499ac9ca5d5ffb53a06b",
          "action": "launch"
        }
      }
    },
    "coe": {
      "name": "Co-simulation Orchestration Engine",
      "description": "Co-simulation Orchestration Engine",
      "version": "0.0.6",
      "platforms": {
        "linux32": {
          "url": "http:\/\/overture.au.dk\/artifactory\/simple\/into-cps\/org\/intocps\/orchestration\/coe\/0.0.6\/coe-0.0.6-jar-with-dependencies.jar",
          "filename": "coe.jar",
          "md5sum": "69dfb95e35e5368dc25451df21670c12",
          "action": "none"
        },
        "linux64": {
          "url": "http:\/\/overture.au.dk\/artifactory\/simple\/into-cps\/org\/intocps\/orchestration\/coe\/0.0.6\/coe-0.0.6-jar-with-dependencies.jar",
          "filename": "coe.jar",
          "md5sum": "69dfb95e35e5368dc25451df21670c12",
          "action": "none"
        },
        "windows32": {
          "url": "http:\/\/overture.au.dk\/artifactory\/simple\/into-cps\/org\/intocps\/orchestration\/coe\/0.0.6\/coe-0.0.6-jar-with-dependencies.jar",
          "filename": "coe.jar",
          "md5sum": "69dfb95e35e5368dc25451df21670c12",
          "action": "none"
        },
        "windows64": {
          "url": "http:\/\/overture.au.dk\/artifactory\/simple\/into-cps\/org\/intocps\/orchestration\/coe\/0.0.6\/coe-0.0.6-jar-with-dependencies.jar",
          "filename": "coe.jar",
          "md5sum": "69dfb95e35e5368dc25451df21670c12",
          "action": "none"
        },
        "osx64": {
          "url": "http:\/\/overture.au.dk\/artifactory\/simple\/into-cps\/org\/intocps\/orchestration\/coe\/0.0.6\/coe-0.0.6-jar-with-dependencies.jar",
          "filename": "coe.jar",
          "md5sum": "69dfb95e35e5368dc25451df21670c12",
          "action": "none"
        }
      }
    }
  }
}
```


# Activating the Release (AU)
This step makes the tools added to the x.x.x.JSON in the `development` branch available in the `release` branch. This means, that they are accessible within the INTO-CPS Application, when it is not in development mode.  

The release will be activated by a merge of `development` into `master`. This will be carried out by **AU** at scheduled dates. See [Milestones](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/milestones). 
The process is:
* Check that `python2 testLatest.py --path versions.json` runs smoothly on the development branch
* Checkout master `git checkout master`
* Merge development into master: `git merge development`
* Push master `git push`
* Create a git tag corresponding to the bundle version: `git tag tool-bundle-x.x.xx`
* Push the tag: `git push origin tool-bundle-x.x.xx`
* Checkout development `git checkout development`
* Create a new version by `cp 0.0.xx.json 0.0.xx+1.json` and update the version within the file
* Add it to `versions.json`

# Examples Releases

The procedure for releasing examples is very similar to the one for tools. Releasing an example means making it available for import via the app. The `examples/examples.json` file defines which examples are available for import. To add/remove an example from the import list, simply edit the file accordingly.

There are 2 relevant branches for `examples.json`:
* the `master` branch controls which examples are imported by the app when running in normal mode
* the `examples-dev` branch controls which examples are imported by the app when running in development mode

The procedure to add/remove an example is:

1. edit `examples.json` in the `examples-dev` branch and push it
2. run the app in development mode (can be turned on in the settings window) and make sure everything is working as expected
3. merge `examples-dev` into master

It is **very** important that `examples-dev` is not used for anything other than editing `examples.json`. Otherwise, there is a risk breaking things when it is merged into master.

## Sample 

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
