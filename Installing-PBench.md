# Installing PBench

To install PBench, follow these steps. 

> **_NOTE:_**  
These steps were written using an Apple Silicon Mac running OS X. 

1. Download the latest release of the compiled executable PBench file from [PBench Releases](https://github.com/yzhang1991/pbench/releases/tag/v0.1.4). 

   For an Apple Silicon system, download `pbench_arm64`.

2. Make the file executable. 

   `chmod +x pbench_arm64`

3. (Optional) Rename the file for convenience. 

   `mv pbench_arm64 pbench`

4. (OS X only) Run the following command:  

   Run the following command before extracting the tar file:

   `xattr -d com.apple.quarantine pbench`

# Quickly Configuring PBench

To provide many default configuration files for pbench, use git to clone the pbench repository to your local system. Run the following command: 

`git clone https://github.com/yzhang1991/pbench.git`

> **_NOTE:_**  
Update link in git clone command before publishing. 
Delete this note before publishing.

To configure PBench for specific uses, see [Configuring PBench](https://github.com/prestodb/pbench/wiki/Configuring-PBench).