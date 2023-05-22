In SonarLint for VS Code 3.14 and above, local detection of [Security Hotspots](https://docs.sonarqube.org/latest/user-guide/security-hotspots/) is enabled if you are using [Connected Mode](https://github.com/SonarSource/sonarlint-vscode/wiki/Connected-Mode) with a project on SonarQube 9.7 or above.
​
Security hotspots are shown under the **SECURITY HOTSPOTS** view located in the **SonarLint View Container** and are grouped by file.

## Reviewing hotspots

First, open a file while your project is running in Connected Mode with SonarQube 9.7+. SonarLint will automatically run an analysis to look for Security hotspots, then compares local results against those on the SonarQube server. The Security hotspot results will be automatically grouped by file and labeled as _Newly detected_ or _Already known_. 

Clicking on an issue in either category highlights the code in the explorer window. 

### Newly detected hotspots
_Newly detected_ security hotspots are those found during the analysis and exist only locally. _Newly detected_ hotspots can be fixed by modifying your code or by submitting your code to trigger a new analysis in SonarQube where you can mark it as **Fixed** or **Safe** on the server.

Right-clicking on a _Newly detected_ hotspot reveals 2 options to select:
- **Clear Highlighting** to remove the highlight over your code in the explorer window.
- **Show Rule Description** to open the rule in the SonarLint view window.

### Already known hotspots
Once the security hotspot analysis is complete, SonarLint will compare the local results against those found on the SonarQube server and sort them accordingly. _Already known_ security hotspots are those that exist locally _and_ in SonarQube. _Already known_ hotspots can be fixed by modifying your code in the IDE, or you can mark it as **Fixed** or **Safe** on the server.

Right-clicking on an _Already known_ hotspot gives you these 3 options to select:
- **Clear Highlighting** to remove the highlight over your code in the explorer window.
- **Review on Server** to open the issue in SonarQube where you can mark it as **Fixed** or **Safe**.
- **Show Rule Description** to open the rule in the SonarLint view window.

<img src='images/security-hotspots/vs-code-review_on_server.png' alt='Review your security hotspot on server' width='600'/>

## Reporting security hotspots In the Whole Folder

Place-holder text before new release.