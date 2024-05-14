# Installing PBench

These steps were written using an Apple Silicon Mac running OS X. For other environments, download the appropriate file, and adapt the example commands shown to your environment. 

To install PBench, follow these steps. 

1. Download the latest release of the compiled executable PBench file from [PBench Releases](https://github.com/prestodb/pbench/releases). 

   For an Apple Silicon system, download `pbench_arm64`.

2. Make the file executable. 

   `chmod +x pbench_arm64`

3. (Optional) Rename the file for convenience. 

   `mv pbench_arm64 pbench`

4. (OS X only) Run the following command:  

   Run the following command before extracting the tar file:

   `xattr -d com.apple.quarantine pbench`

# Quickly Configuring PBench

To provide many default configuration files for pbench, use git to clone the [pbench](https://github.com/prestodb/pbench) repository to your local system. Run the following command: 

`git clone https://github.com/prestodb/pbench.git`

To configure PBench, see [Configuring PBench](Configuring-PBench).