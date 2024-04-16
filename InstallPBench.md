# Install PBench

To install PBench, follow these steps. 

> **_NOTE:_**  
These steps were written using an Apple Silicon Mac running OS X. 

1. Download the compiled executable from the latest release on [PBench Releases](https://github.com/yzhang1991/pbench/releases/tag/v0.1.4). 

   For an Apple Silicon system, download `pbench_arm64`.

2. Make the file executable. 

   `chmod +x pbench_arm64`

3. (Optional) Rename the file for convenience. 

   `mv pbench_arm64 pbench`

4. (OS X only) On OS X when PBench is first run, a message may be displayed similar to the following: 
`“pbench_arm64” can’t be opened because Apple cannot check it for malicious software.”`

   To permit PBench to run, follow the steps in [Open a Mac app from an unidentified developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac).

# Quick Configure PBench

A simple way to provide many default configuration files for pbench is to clone the pbench repository to have the JSON files on your local system. 
For example, open a terminal and run the following command: 

`git clone https://github.com/yzhang1991/pbench.git`

> **_NOTE:_**  
Update link in git clone command before publishing. 
Delete this note before publishing.

To configure PBench for specific uses, see [Configure PBench](ConfigurePBench).