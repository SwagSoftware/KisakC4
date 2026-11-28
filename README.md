![licimg](./GPLv3_Logo.png)

```
Why was the repo Renamed?

On Nov 13th, we received a DMCA takedown on GitHub from Microsoft/Activision - in reality this was from an automated bot service called tracer.ai.

We felt the DMCA was wrong, but didn't want to file an official counter-notice, seeing as that would technically be a declaration of lawfare.

Instead, I wrote to someone at MS who I thought would be a good point-of-contact. No response.
After a couple days, I wrote to the official legalaffairs@activision email briefly explaining the situation. A week passed, no response.
I sent another followup email to legalaffairs explaining that I would be re-uploading the repo at the end of the week unless they gave a response, even just a "standby". No response.

I am now reuploading the repo without any obvious mention of the IP. I don't see any evidence of a real entity pursuing takedown of the project, and am going to chalk it up to a rogue bot with DMCA powers.
```

### Development Blog
Learn about the Development here: [https://lwss.github.io/Duty-Of-Kisak/](https://lwss.github.io/Duty-Of-Kisak/)

## Current Requirements
- Windows OS
- Visual Studio 2022
- CMake >= 3.16
- [DirectX SDK 2010](https://www.microsoft.com/en-us/download/details.aspx?id=6812)
- Steam


## How to build
1) Install the above requirements and Clone repo
2) Open a terminal and run `generate-project.bat`
3) Open .sln projects that are generated in `build-sp`, `build-mp`, and `build-dedi` respectively. 
4) Copy Game files to `bin/(BUILD_TYPE)/*` (Don't try to cherry-pick them, small files like localization.txt are needed)
5) Copy `deps/binklib/binkw32.dll` as well ^^
6) Copy all files in `deps/msslib/dlls/*` ^^ 
7) Copy `deps/steamsdk/steam_api.dll`  ^^
8) Run the game via Visual Studio play button or just the .exe


```
Keep in Mind: This is a ~20 year old game with some known exploits. We will try to fix these as we become aware of them.
However, there is a non-zero chance of some type of binary exploitation when playing online. Use a sandbox (Sandboxie?) for peace of mind. 
```

## Known Issues
(Use the **[issues](https://github.com/SwagSoftware/KisakC4/issues)** section)

## Troubleshooting
- ***Can't Connect to Dedicated Server*** :
  -  Check `net_ip` and `net_port`, the server will increment the port if the preferred one isn't available but the client won't sweep upwards.
 - ***DLL Error upon launch*** :
   - You didn't copy over the necessary runtime DLL's

## FAQ
- Can we use AI in this project?
  - Yes you can, but you're still responsible for whatever you commit. In general, you should have the AI be assisting you, and not carrying you. We have started using AI to help de-bug, and it's been extremely helpful.

## Credits and Special Thanks
- ***All Original Developers (for creating one of the best games of all time)***
- https://github.com/PJayB/jk3src (Jedi Academy fork with .sln)
- https://github.com/voron00/ - Useful yacc code for the gsc scripting here
- https://github.com/shiversoftdev/BO3Enhanced - Viewed as reference code for some of the Steam API Auth
- [RAD Game Tools](https://www.radgametools.com/) for their Bink and Miles Sound System libraries.
- [ODE Physics](https://www.ode.org/) this game uses a modified version of this physics engine.


## Discord
[Join the Discord](https://discord.gg/9uqntRWMA3)
