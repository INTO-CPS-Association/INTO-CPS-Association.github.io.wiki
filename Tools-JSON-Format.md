# Tools JSON Format

This page describes the format for the file fetched by the INTO-CPS App Download Manager. Tools are added to the `x.x.x.json` located in **download directory** of the **`master` branch** and **`development` branch** e.g.: [Link](https://github.com/INTO-CPS-Association/INTO-CPS-Association.github.io/tree/development/download).  
 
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


#### Example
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
