[Back to Sigmakee repository](https://github.com/ontologyportal/sigmakee/tree/master)

[Other ways to install Sigmakee](https://github.com/ontologyportal/sigmakee/wiki)

# Vampire

If you want to use Vampire instead of or in addition to E, follow these
[instructions](https://github.com/vprover/vampire/wiki/Source-Build-for-Users).
Please note that the command:
```sh
ant install
```
will also install Vampire w/ matched z3


## Legacy Vampire instructions
You may need to install the Zlib library if you don't have it already installed
```sh
sudo apt-get install libz-dev
```
and also possibly

```sh
sudo apt-get install g++
```
then execute the following:

```sh
mkdir ~/Programs && cd ~/Programs
git clone https://github.com/vprover/vampire
cd vampire
make vampire_rel
mv vampire_rel_master* vampire
```

You'll then need to edit your config.xml file to point to the vampire executable. Add the line

```xml
  <preference name="vampire" value="/home/theuser/workspace/vampire/vampire" />
```
editing the path to conform to your system

If you want to use Vampire with options different from Avatar or the latest CASC strategy, for
example, an older CASC strategy, you can set an environment variable, as in the assignment below,
being sure to terminate with -t for the timeout

```aidl
VAMPIRE_OPTS="--mode portfolio --avatar off -qa answer_literal --schedule casc_2019 --proof tptp -t"
```

# Compiling Higher Order Vampire

The HOL branch of Vampire is in the process of being merged into the master branch but for now
you have to do the following:

```
git clone https://github.com/vprover/vampire <https://github.com/ vprover/vampire> vampire-hol
cd vampire-hol
git checkout ahmed-new-hol
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_BUILD_HOL=ON -DCMAKE_DISABLE_FIND_PACKAGE_Z3=ON
make vampire   
```

and not just make