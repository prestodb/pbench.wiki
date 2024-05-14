# Installing PBench

These steps were written using an Apple Silicon Mac running OS X. For other environments, download the appropriate file, and adapt the example commands shown to your environment. 

To install PBench, follow these steps. 

1. Download the latest release of the compiled executable PBench file from [PBench Releases](https://github.com/prestodb/pbench/releases). 

   For an Apple Silicon system, download `pbench_darwin_arm64.tar.gz`.

2. (OS X only) Run the following command:  

   `xattr -d com.apple.quarantine pbench_darwin_arm64.tar.gz`

2. Extract the file from the tarball. 

   `tar -xf pbench_darwin_arm64.tar.gz`

3. (Optional) Rename the file for convenience. 

   `mv pbench_darwin_arm64 pbench`

To configure PBench, see [Configuring PBench](Configuring-PBench).