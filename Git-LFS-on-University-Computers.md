Using Git LFS on University computers requires setup, explained below.

# Great Lakes Cluster

Create a `bin/` directory in your user directory (if not already created)
```
mkdir ~/bin
```

The path to this directory should be in `$PATH` by default. Verify this:
```
echo $PATH
```

Download and extract the Github AMD64 binary from the releases page, then move the to `bin/` directory
```
mkdir git-lfs-temp
cd git-lfs-temp
wget https://github.com/git-lfs/git-lfs/releases/download/v3.1.2/git-lfs-linux-amd64-v3.1.2.tar.gz
tar -xvzf git-lfs-linux-amd64-v3.1.2.tar.gz
mv git-lfs ~/bin
cd ..
rm -r git-lfs-temp
```

Note: The above script is for version Git-LFS 3.1.2, but can be modified to support future versions.

# CAEN

Follow all steps for the Great Lakes setup above. Then, add the following line to your `~/.bash_profile` file to add the bin folder to your `$PATH`.
```
export PATH="/home/<your username>/bin:$PATH"
```

Finally, simply run the following command (or just log out and back in)
```
source ~/.bash_profile
```