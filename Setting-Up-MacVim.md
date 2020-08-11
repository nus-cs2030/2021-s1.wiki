# Setting Up MacVim

<br>

This only applies to Mac Users. <br/>

You can get the recommended .vimrc file [here](https://github.com/nus-cs2030/2021-s1/blob/master/.vimrc)

For Windows Users, please refer to <a href="https://github.com/nus-cs2030/2021-s1/wiki/Setting-Up-Vim">here</a>!

1. Go to the homebrew website from [here](http://brew.sh) <br />

![mvim00](https://user-images.githubusercontent.com/42912708/89702142-3f501980-d970-11ea-8fa4-bfd966a68871.png)

<br />

2. Go to Terminal and paste this following command: <br />
   `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
3. Type in `export PATH=/usr/local/bin:$PATH`.
4. Type in `brew update`.
5. Type in `brew install vim && brew install macvim`.
6. Type in `brew link macvim`.
7. From there, you should be able to use MacVim via the command `mvim`.

<br />
