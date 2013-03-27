The RenderToolbox3 team has access to a computing cluster called Rhino, which is based on the [CentOS](http://en.wikipedia.org/wiki/CentOS) Linux distribution.  We were able to build PBRT on Rhino, but it took some extra steps because we don't have root privileges on Rhino, which means we can't install and update RPM packages normally.

Here are the steps we took to build PBRT and its dependencies.  These are specific to our situation, but we hope they will be helpful if you find yourself in a similar situation.

#### Bison
PBRT uses [Bison](http://www.gnu.org/software/bison/) to parse scene files.  We installed Bision like so:
```
cd /home2/brainard/src
wget 'http://ftp.gnu.org/gnu/bison/bison-2.7.tar.gz'
tar xzf bison-2.7.tar.gz
cd bison-2.7
./configure --prefix=/home2/brainard/dependencies/bison-2.7 2>&1 | tee log.configure
make 2>&1 | tee log.build
make install 2>&1 | tee log.install
ln -s /home2/brainard/dependencies/bison-2.7/ /home2/brainard/dependencies/bison
```

