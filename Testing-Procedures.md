# Introduction
This page describes the testing procedures related to tool releases of INTO-CPS.

Procedure 1 will be performed on every release of Maestro or the INTO-CPS Application.
For individual tool releases see the relevant procedure for the given tool(s).

A Release Candidate (RC) of the INTO-CPS Application will be created 1 week before the official release, if there are any changes to the INTO-CPS Application.
If a tool has been updated, then it is the responsibility of the tool provider to run the relevant procedure using the RC. If no new RC has been produced, then use the newest version of the INTO-CPS Application.

**Remember** to tick of `development` in the INTO-CPS Application Settings, so you download the tools listed in the development branch.

# Acronyms

**RC:** Release Candidate
**MM:** Multi-Model

**DSE:** Design Space Exploration

# Todo:
* Create tool to automatically perform Procedure 9
* Create standard Git project to use for testing
* Finish Procedure 8
* Finish Procedure 7
* Finish Procedure 6 

# Procedure 1: Essential Functionality (AU RESPONSIBLE)
1. Use Download Manager to download Maestro
2. Import [Git Project](https://github.com/INTO-CPS-Association/Testing-Project)
3. Create MM
4. Create Co-Simulation Configuration
5. Execute Co-Simulation

# Procedure 2: New Overture version or new Overture-FMU plugin, or new overture-fmu-cli (AU RESPONSIBLE)
* Run Procedure 1 with these changes:
   * Use download manager to download newest Overture, Overture-FMU plugin, and overture-fmu-cli 
   * Use Overture and Overture-FMU to export DE Tool-Wrapper FMU.
* Run Procedure 1 again with these changes:
   * Use Overture FMU CLI to export DE Tool-Wrapper FMU

# Procedure 3: New 20-sim: (CONTROLAB PRODUCTS RESPONSIBLE)
Run Procedure 1 with these changes:
* Use download manager to download newest 20-sim
* Use 20-sim to export CT FMU.

# Procedure 4: New Open Modelica: (LINKÖPING UNIVERSITY RESPONSIBLE)
Run Procedure 1 with these changes:
* Use download manager to download newest Open Modelica
* Use Open Modelica to export CT FMU

# Procedure 5: New Modelio or new Modelio INTO-CPS extension (SOFTEAM RESPONSIBLE)
Run Procedure 1 with these changes:
* Use download manager to download the newest Modelio and Modelio INTO-CPS extension
* Use Modelio to export a MM an use the exported MM to generate an INTO-CPS Application MM.

# Procedure 6: New VSI tools or new VSI tools dependencies bundle (VERIFIED SYSTEMS INT. RESPONSIBLE)
### Todo: Need input on test procedure

# Procedure 7: New Design Space Exploration (UNIVERSITY OF NEWCASTLE)
* Use download manager to download newest DSE scripts
### Todo: Need input on test procedure

# Procedure 8: New Neo4J (TWT RESPONSIBLE)
### Todo: Need input on test procedure

#Procedure 9: Verify JSON list of tools (AU RESPONSIBLE)
* Verify JSON parses
* Verify URL
* Verify md5sum


