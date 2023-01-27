# Welcome to the environment_setup wiki!
Here I'll detail how I setup my environment because I often forget how I do it and it's a pain in the ass to figure it out every time. The repo contains all the files I use that are related to my setup. Some depend on installed packages so make sure you install things first, then copy the files.

## Things to install
Here is a list of packages that are good to have. I like to use Ubuntu 18, so this command works there. Note: this will install the default versions of everything. If you want a specific version just replace the package.
```
sudo apt install gcc g++ gfortran \
                 gdb git autoconf \
                 libopenblas-dev liblapack-dev \
                 libhdf5-dev hdf5-tools \
                 libgsl-dev \
                 clang-10 clang-format clang-tidy \
                 libjemalloc1 libjemalloc-dev \
                 wget lcov vim figlet ffmpeg \
                 libboost-dev libboost-program-options-dev \
                 libboost-thread-dev libboost-tools-dev libssl-dev \
                 python3-pip python3-numpy \
                 python3-ipython python3-scipy python3-h5py \
                 python3-matplotlib python3-pandas \
                 ccache doxygen gnome-tweaks \
```
Notes:
- `libjemalloc1` is on Ubuntu 18, but `libjemalloc2` is on Ubuntu 20.
- When installing `clang-10` it probably won't make a link to just `clang` so trying the command `clang --version` will fail even if you have `clang-10` installed. Fix this by going into `/usr/bin`, doing `ls -l clang-10` and `ls -l clang-10++` to see where `clang-10` and `clang-10++` point to, then making new links with `ln -s link/from/previous/clang-10 clang-10` and `ln -s link/from/previous/clang-10++ clang-10++`.
- If you want to `ssh` into your machine, you'll need to `sudo apt install openssh-server`. I don't have this in the long list just for security reasons.
- Want a fun command? `sudo apt install sl`

#### CMake
You can include `cmake` in the above command, but sometimes that version is too old. Here is how to install a newer version from source:
```
wget https://cmake.org/files/v3.18/cmake-3.18.2.tar.gz && \
tar -xf  cmake-3.18.2.tar.gz && \
cd cmake-3.18.2 && \
./bootstrap && \
make -j4 # change the number of threads to whatever you want here to make it go quicker
sudo make install
```

#### $\LaTeX$

For some reason this took me a while to figure out. You need both of these packages otherwise bad things will happen.
```
sudo apt install texlive-latex-base
sudo apt install texlive-latex-extra
```

### SSH Keys
To generate a new ssh key, follow the simple instructions [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

## Personalized settings
### GNOME tweaks extension: Workspace Matrix.
This makes my virtual desktops into a nice grid that you can switch between using  `Ctl+Alt+` arrow keys.
```
sudo apt install gnome-shell-extensions
sudo apt install chrome-gnome-shell
```
Then go here (https://extensions.gnome.org/extension/1485/workspace-matrix/) and toggle it on. You may need to give some permissions.

### Keyboard shortcuts
- Launch terminal: `F1`
- Move window one monitor to the left: `Ctrl+Alt+Super+Left`
- Move window one monitor to the right: `Ctrl+Alt+Super+Right`
- Move window one monitor to the up: `Ctrl+Alt+Super+Up`
- Move window one monitor to the down: `Ctrl+Alt+Super+Down`
- Move window one workspace down: `Shift+Ctrl+Alt+Down`
- Move window one workspace up: `Shift+Ctrl+Alt+Up`
- Maximize window: `Ctrl+Super+Up`
- Restore window: `Ctrl+Super+Down`
- View split on left: `Ctrl+Super+Left`
- View split on right: `Ctrl+Super+Right`

### Color themes
Always dark themes ;)


## More software/packages

### VSCode
Go [here](https://code.visualstudio.com/) and download the .deb

### Slack
Use ubuntu software manager

### Discord
Go [here](https://discord.com/) and download the .deb

### Messenger
Facebook doesn't have an official option for downloading messenger on unix systems, so I just try one from the software manager. It works ok, but it's not the greatest.

### Paraview
If you need to do visualization
`sudo apt install paraview` will do the trick. Or you could go to their [website](https://www.paraview.org/download/) and download it from there.

### SpECTRE
If you're going to be developing [SpECTRE](https://github.com/sxs-collaboration/spectre), you'll need some additional packages that need to be installed from source and included in your native environment. (Unless you want to use a container, then just use one of those). Sending everything to `/usr/local` makes it so everything is included in your path automatically.
- clang: If you choose to use clang as your compiler, the version that is downloaded using `sudo apt install` isn't sufficient for SpECTRE. I like to use clang-10 which is downloaded simply by `sudo apt install clang-10`

- cmake: I explicitly don't have cmake in that first long list of packages to install because again the version from `sudo apt install` isn't sufficient for SpECTRE. Follow the instructions in the cmake section above.

- [LIBXSMM](https://github.com/hfp/libxsmm/)
```
git clone https://github.com/hfp/libxsmm/ && \
cd libxsmm && \
git checkout 1.16.2 && \
sudo make install PREFIX=/usr/local -j4
```
- [Catch](https://github.com/catchorg/Catch2) (Header only libraries are nice :) but make sure you use `single_include/catch2/catch.hpp` here otherwise you'll get errors that it can't find other files.)
```
git clone https://github.com/catchorg/Catch2 && \
cd Catch2 && \
git checkout v2.13.7 && \
sudo mv single_include/catch2/catch.hpp /usr/local/include
```

- [Blaze](https://bitbucket.org/blaze-lib/blaze/) (Header only libraries are nice :). Note that the docs currently say that SpECTRE needs v3.7, but that's wrong. It needs v3.8 )
```
wget https://bitbucket.org/blaze-lib/blaze/downloads/blaze-3.8.tar.gz && \
tar -xf blaze-3.8.tar.gz && \
cd blaze-3.8 && \
cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ && \
sudo make install && \
sudo mv blaze /usr/local/include
```

- [libsharp](https://github.com/Libsharp/libsharp)
```
git clone https://github.com/Libsharp/libsharp && \
cd libsharp && \
autoconf && \
./configure --enable-pic --disable-openmp && \
make -j4 && \
sudo mv ./auto/lib/* /usr/local/lib && \
sudo mv ./auto/include/* /usr/local/include
```

- [brigand](https://github.com/edouarda/brigand) (Header only libraries are nice :) )
```
git clone https://github.com/edouarda/brigand && \
cd brigand && \
sudo mv include/brigand /usr/local/include
```

- [yamlcpp](https://github.com/jbeder/yaml-cpp) (install 0.6.3 since the latest develop causes a test to fail in SpECTRE)
```
wget https://github.com/jbeder/yaml-cpp/archive/yaml-cpp-0.6.3.tar.gz && \
tar xf yaml-cpp-0.6.3.tar.gz && \
cd yaml-cpp-yaml-cpp-0.6.3 && \
mkdir build && \
cd ./build && \
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DYAML_BUILD_SHARED_LIBS=ON .. && \
make -j6 && \
sudo make install
```

- [charm++](https://github.com/UIUC-PPL/charm)
Since we use charm v7 now, you will need to apply the patch in the `spectre/support/Charm` directory.
This is for a multicore build of charm on Ubuntu 20.04 LTS
```
git clone https://github.com/UIUC-PPL/charm && \
cd charm && \
git checkout v7.0.0 && \
./build LIBS multicore-linux-x86_64 --with-production --build-shared -j4
```

However, if you want an mpi-smp build of charm on Ubuntu 20.04 LTS, you'll need to do
```
export LDFLAGS="-lopen-pal"
git clone https://github.com/UIUC-PPL/charm && \
cd charm && \
git checkout v7.0.0 && \
./build LIBS mpi-linux-x86_64-smp --with-production --build-shared -j4
```

The `export LDFLAGS="-lopen-pal"` is related to [this](https://bugs.launchpad.net/ubuntu/+source/openmpi/+bug/1941786) issue

- Python stuff
```
pip3 install beautifulsoup4 pybtex coverxygen yapf
```


(This page is modeled after https://github.com/nilsdeppe/MyEnvironment/wiki. Thanks nils :) )