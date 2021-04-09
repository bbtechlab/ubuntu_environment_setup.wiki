# Objectives
Using VIM as programming IDE (such as Sublime, Visual Studio Code, ...)
As we know well, we always leave lots of typo errors of coding, such as forgetting to add headers and didn't quote namespaces, etc.. And we added many parameters or change functions name, so we need to shifts rest of codes in same line to make it align.

To fix those issues, I chose [YouCompleteMe](https://github.com/ycm-core/YouCompleteMe/blob/master/README.md) to make VIM a little bit smart.

# Prerequisite 
## Host Machine - Ubuntu 16.04.LTS
```
bamboo@bbtechlab:~/workspace/study$ uname -a
Linux bbtechlab 4.15.0-136-generic #140~16.04.1-Ubuntu SMP Wed Feb 3 18:51:03 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux
```
## Install Pathogen
```
$ mkdir -p ~/.vim/autoload ~/.vim/bundle && \
$ curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim
```
## Install python3.6 && gcc-8
```
$ sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y && \
sudo add-apt-repository ppa:deadsnakes/ppa && sudo apt-get update -y
$ sudo apt-get upgrade -y && \
sudo apt-get dist-upgrade -y && \
sudo apt-get install build-essential software-properties-common -y && \
sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y && \
sudo apt-get update -y && \
sudo apt-get install gcc-9 g++-9 -y && \
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 60 --slave /usr/bin/g++ g++ /usr/bin/g++-9 && \
sudo update-alternatives --config gcc \
sudo apt-get install python3.6-dev
$ python3.6 --version
Python 3.6.13
$ gcc --version
gcc (Ubuntu 9.3.0-23ubuntu1~16.04) 9.3.0
Copyright (C) 2019 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
```
## Upgrade Vim 8.3 or higher
```
$ sudo apt-get remove --purge vim vim-runtime vim-gnome vim-tiny vim-common vim-gui-common
$ sudo rm -rf /usr/local/share/vim && sudo rm /usr/bin/vim
$ git clone https://github.com/vim/vim.git
$ cd vim/src 
$ export PREFIX='/usr/local'
$ ./configure --with-features=huge \
--enable-multibyte \
--enable-rubyinterp=yes \
--enable-python3interp=yes \
--with-python3-config-dir=/usr/lib/python3.6/config-3.6m-x86_64-linux-gnu \
--enable-perlinterp=yes \
--enable-luainterp=yes \
--enable-gui=auto \
--enable-gtk2-check \
--with-python3-command=python3.6 \
--enable-cscope \
-prefix=$PREFIX
$ make WITHOUT_X11=yes
$ sudo make install
$ sudo cp -r vim /usr/bin
```
# Download & Install YouCompleteMe for VIM
## Download & Install YouCompleteMe
```
$ mkdir -p ~/workspace/.vim/bundle
$ cd  ~/workspace/.vim/bundle
$ git clone https://github.com/Valloric/YouCompleteMe.git
$ cd YouCompleteMe && git submodule update --init --recursive
```
## Prepare .ycm_extra_conf.py 
$ cd ~/workspace/.vim
$ wget  https://raw.githubusercontent.com/rasendubi/dotfiles/master/.vim/.ycm_extra_conf.py

## Add following lines to your .vimrc
```
" YouCompleteMe
execute pathogen#infect('~/workspace/.vim/bundle/{}')
filetype plugin indent on
syntax on
set g:ycm_global_ycm_extra_conf = "~/workspace/.vim/.ycm_extra_conf.py"
:set backspace=indent,eol,start
" ~YouCompleteMe
```
# Show the result
