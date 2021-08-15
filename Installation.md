**Detailed instructions on installing BPP are available on the [GitHub site](https://github.com/bpp/bpp)**.

For this tutorial we will use **BPP v4.4.0**. You can either compile BPP from source, or download a pre-compiled binary distribution:

***

### Compiling BPP from source

You can download and compile the source distribution (smaller download size) or clone the whole repository:

**Source distribution** To download the source distribution from a [release](https://github.com/bpp/bpp/releases) and build the executable and documentation, use the following commands:

```
wget https://github.com/bpp/bpp/archive/v4.4.0.tar.gz
tar zxvf v4.4.0.tar.gz
cd bpp-4.4.0/src
make
```

**Cloning the repo** Instead of downloading the source distribution as a compressed archive, you could clone the repo and build it as shown below.

```
git clone https://github.com/bpp/bpp
cd bpp/src
make
```

***

### Pre-compiled BPP binaries

Binary distributions are provided for x86-64 systems running GNU/Linux, macOS and Windows.

* For **GNU/Linux**:
```bash
wget https://github.com/bpp/bpp/releases/download/v4.4.0/bpp-4.4.0-linux-x86_64.tar.gz
tar zxvf bpp-4.4.0-linux-x86_64.tar.gz
```

* For **Mac**:
```bash
wget https://github.com/bpp/bpp/releases/download/v4.4.0/bpp-4.4.0-macos-x86_64.tar.gz
tar zxvf bpp-4.4.0-macos-x86_64.tar.gz
```

* If you are using **Windows**, download and extract (unzip) the contents of this file:
```bash
https://github.com/bpp/bpp/releases/download/v4.4.0/bpp-4.4.0-win-x86_64.zip
```

**Linux and Mac**: You will now have the binary distribution in a folder called `bpp-4.4.0-linux-x86_64` or `bpp-4.4.0-macos-x86_64`. The binary file is located in the `bin` subfolder, i.e. `bin/bpp`. We recommend making a copy or a symbolic link to the binary in a folder included in your `$PATH`. 

**Windows**: You will now have the binary distribution in a folder called `bpp-4.4.0-win-x86_64`. The bpp executable is called `bpp.exe`.


Older versions are available in [releases](https://github.com/bpp/bpp/releases)

### Setting up the PATH variable - Linux example

```bash
mkdir -p $HOME/bin
cp bpp-4.4.0-linux-x86_64/bin/bpp $HOME/bin
export PATH=$PATH:$HOME/bin
```

### Obtaining the tutorial files

```bash
mkdir DEMO; cd DEMO
wget https://github.com/bpp/bpp-tutorial/raw/master/data/HornedLizardsData.tar.gz
tar zxvf HornedLizardsData.tar.gz
cd HornedLizardsData

# Create two folders for running two independent analysis
mkdir -p A11/R1
mkdir -p A11/R2

# Execute one run
cd A11/R1
bpp --cfile ../../lizards.bpp.A11.ctl
```

#### Next: [BPP Assumptions](https://github.com/bpp/bpp-tutorial/wiki/BPP-assumptions-models-and-input-files)