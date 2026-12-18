# hello, custom arch!
**please consider reading this doc in its entirety before proceeding.**

## beginner's tips
**basic syntax**
- 90% of system commands follow this format: `[COMMAND] {FLAGS} {DIRECTORY}`
	- this format of listing commands is the common format. the `[brackets]` signify required fields, and the `{braces}` signify optional fields. manpages (which are covered below) usually use this bracket/brace format. 
	- most flags have a shorthand and a "longhand". the shorthand flags are things like `-a`, `-x`, etc. longhand is usually `--all`, `--executable`, etc. 
	- some commands also use dashless flags, like the firewall tool `ufw`, which lets you type things like `ufw allow in`. 
	- the directory field is only needed for commands where a directory must be specified. this is just the path you want the cmd to examine/affect/whatever. 

**basic navigation**
- moving between directories is done via the `cd` command (folders are case-sensitive in linux. this is not so in windows or ([technically](https://www.quora.com/Why-does-OS-X-choose-to-have-a-case-insensitive-file-system-instead-of-a-case-sensitive-one)) macOS). there are two types of file paths:
	+ relative, based off your current location. 
		* e.g. `cd Documents`   <-   this requres that your current location has a subfolder named "Documents"
	+ absolute, based from the root directory. 
		* e.g. `cd /mount/tailscale`   <-   this moves you to the tailscale mount folder no matter where you are. 
		* or `cd ~/Documents`   <-   this moves you to `/home/user/Documents` no matter where you are. 
			+ **the absolute command above makes use of `~`, which is representative of your home folder, `/home/user`, where "user" is your username. every user in a system has a `/home` folder, and each user's `~` points to their own home directory.**
- listing files in any directory is done using `ls`. plain and simple.
	+ using `ls -la` makes use of two flags, lowercase L, and lowercase A.
		* lowercase L is "long-listing format", which shows permissions, which user owns a file, filesize, and several other factors.
		* lowercase A is "all". this shows hidden files and directories, which are files and folders whose names lead with a dot. e.g. `.hidden-file.txt` is a hidden text file which can still be accessed, but is not seen when `ls` is used by itself.

**don't understand a command?**
- try running `[COMMAND] --help` or `[COMMAND] -h` (e.g. `cp --help` for help with copy command).
- try running `man [COMMAND]` (e.g. `man cp` for the copy command's manpages). manpages are available for a wide variety of commands, and the `man` command pulls up the **man**ual for that command.
- if all else fails, don't be afraid to google! i'd advise against googling literally everything. try to understand the commands with help flags or `man` before resorting to google. 

**afraid of breaking something?**
- *...on your thinkpad?* (this one's for you, J)
	+ it's extremely hard to break your thinkpad. since you are still running windows, you've got WSL (that's windows subsystem for linux, and ***not*** the Women's Soccer League).
	+ WSL is a virtual machine that spawns linux distros as containers within it. because it's launched by you, the user, it inherits your user permissions. so `C:/Program Files` can't be deleted even if you tried. 
	+ **BUT...** this does not mean you shouldn't be a little cautious. WSL auto-mounts your drives (C:, D:, whatever) under the `/mnt` folder, so some commands can potentially remove your user files. this will not corrupt your OS, but anything in your downloads, documents, desktop, etc (aka user files) can/will be deleted.
		* (I don't say all that to scare you. it's still difficult to accidentally delete your files even if you don't know what you're doing. don't sweat it.)
- *...on your linux machine?*
	+ I'm assuming the linux machine in question is for tinkering. I use linux as my daily driver, so I do have to have some precaution with what I download and run.
	+ but for you and your tinkering machine? go wild. remove the root directory. go nuts. at the end of the day, you'll know how to reinstall arch from the iso we're generating via this guide.
- *...on your daily-driver linux machine?*
	+ exercise the same precautions you would if you were on windows. don't try to delete files that aren't in your home directory (or some other `/usr/share` directory or whatever) until you've made sure (whether by research or exploration) those files aren't critical. most critical files are "ro" anyways (because they're owned by the root account), so your user won't be able to delete them
		* (rw means read-write, x means executable, ro means read-only, which means your user can't write to them... there are commands (like `ls -la`) to show what permissions your user has for listed files)



## getting started
first things first... installing archiso
```bash
sudo pacman -S archiso
```
- *explanation:* `pacman` is the default **pac**kage **man**ager for arch linux. there are other package managers for other distros (e.g. debian and ubuntu have `apt`), and even other package managers for arch (like `yay` or `paru`).
	+ this command installs (`-S`) archiso, which is the tool used for building the official arch isos you can find online.

secondly... copying `archiso` to your working directory:
```bash
cp -r /usr/share/archiso/configs/releng/ ~/Documents/WORK
```
- *explanation:* `cp` is the copy command, and `-r` specifies recursive (everything within the listed directory). general syntax is `cp [COPY FROM] [COPY TO]`, so here we copy from the `releng` folder, to your chosen `WORK` folder.

[releng](https://wiki.archlinux.org/title/Archiso#:~:text=releng%20is%20used%20to%20create%20the%20official%20monthly%20installation%20ISO.%20It%20can%20be%20used%20as%20a%20starting%20point%20for%20creating%20a%20customized%20ISO%20image.) is the "release engineering" profile for the official monthly installation iso. 
there is also a baseline profile, which has only the absolute necessary pkgs just to boot (wouldn't force this on my biggest haters).



## pacman
adding pkgs (to be preinstalled) can be done in the `WORK/packages.x86_64` file (one package per line).
- ***MIGHT BE* REQUIRED:** add `linux-headers` to this file. idk why it's not there by default...
	+  *why?* most custom/AUR (arch user repo) drivers are **DKMS** packages (often ending in `-dkms`). instead of shipping a pre-built driver, DKMS compiles the driver from source code during the iso build so it matches your exact kernel. it cannot compile without the matching kernel headers. if you leave them out, the build might still finish, but your driver won't actually be built or loaded when you boot the iso.
- also recommended: `zsh` (amazing shell), `tlp` (easy power management), `python`, `npm`, `docker`, `docker-compose`



## "offline" building
*please note:* this is only necessary if your build machine is offline. **this is usually not the case.**

**after adding your chosen pkgs, you can use pacman (assuming you have an arch machine that *is* online) to download the pkgs like so:**

first, make sure your online machine has a copy of your `packages.x86_64` and `pacman.conf` files (both in the root of your WORK folder).
next, make a folder for your "offline repo" and a temp folder to hold a db. the db isn't important.

edit the `pacman.conf` file to add a custom repo toward the bottom like so:
```txt
[customrepo]
SigLevel = Optional TrustAll
Server = file:///ABSOLUTE/PATH/TO/REPO
```
*please note the use of three backslashes after `file:`. this is vital. the name of the repo in the brackets is also important. pacman will throw an error if it doesn't *

make a blank db in `/tmp/blankdb`.

use the repo and db folders, and your `packages.x86_64` and `pacman.conf` files in this command **(don't forget the dash at the end of the cmd)**: 
```bash
grep -Ev '^\s*(#|$)' PATH/TO/packages.x86_64 | sudo pacman -Syw --noconfirm --cachedir PATH/TO/REPO --dbpath /tmp/blankdb --config PATH/TO/pacman.conf -
```
- *explanation:* grep is a utility for searching text. here, we're using it to parse through our `packages.x86_64` file. the flag `-E` allows for "pattern-matching", allowing for us to use the pattern "^\s*(#|$)" (explained further below). the second flag, `-v`, is the invert flag, which makes grep print all *non-matching* lines.
	+  **pattern explanation:**
		*  `^` - checking the start of each line
		*  `\s` - whitespace chars (such as tabs or spaces)
		*  `()` a grouping, and the `|` in the pattern is an OR
			-  this grouping looks for `#` (useful for selecting code comments) or the end-of-the-line signal (represented by `$`)
	+  the `|` between grep and sudo is called a pipe. we are piping the output from our grep (the non-empty / non-code-comment lines of text, aka our packages) to our pacman command, where `-Syw` does:
		* (S) - syncs/installs pkgs from our configured repos, which is determined via the `pacman.conf` file thanks to our `--config` flag.
		* (y) - refreshes pkg databases (downloads dbs, which in this case is to our blank db, thanks to the `--dbpath` flag).
		* (w) - downloads but **does not install** packages. in this case, it downloads to our `--cachedir`.

this will pull the files from pacman and download them as .tar.zst from the official arch repo.



## building repo db
first, make a folder to hold your custom repo.

next, we populate it via `repo-add` **(the customrepo.db.tar.gz files are generated when repo-add is run)**.

for the offline building method (if your iso-building machine doesn't have internet):
- `repo-add PATH/TO/REPO/customrepo.db.tar.gz PATH/TO/REPO/*.pkg.tar.zst`
	+ please be sure that your repo doesn't contain any non-.zst archives **(this does not include .sig files, those are signature files. don't mind them.)**. you can replace `*.pkg.tar.zst` with `*.pkg.tar.*` if there *are* non-.zst files
	
for the online building (this is probably you):
- `repo-add PATH/TO/REPO/customrepo.db.tar.gz PATH/TO/DRIVER.pkg.tar.zst`
- **make sure the driver you're adding is listed in `packages.x86_64`** 



## making the iso
point `pacman.conf` at your local repo by adding a new repo entry toward the bottom of the file **(if offline building, we already covered this)**:
```txt
[custom-repo]
SigLevel = Optional TrustAll
Server = file:///ABSOLUTE/PATH/TO/REPO
```
*please note the use of three forward-slashes after `file:`. this is vital.*

**build the iso!**
make a "building" folder. this folder is only used for temporary files made while the tool is building.
```bash
mkarchiso -v -w PATH/TO/TEMP/BUILDING -o PATH/TO/OUTPUT PATH/TO/WORK -r
```
- *explanation:* `mkarchiso` is a command installed alongside `archiso`. this is the actual building tool. **do not run this command as sudo. it causes issues down the line.**
	+ `-v` - verbose output. this means it tells you what it's doing, which is useful for catching errors.
	+ `-w` - working directory. this one is a little confusing, cause I called our archiso folder our "WORK" folder. this `-w` points to the temp building folder I was talking about.
	+ `-o` - output directory. where you'll find your `.iso` file when it's done building.
	+ `-r` - **you can set the command to auto-delete this folder by adding this flag.** I recommend this because the work folder ends up being about 4.5gb after everything is said and done. 
	


## miscellaneous
**got a few things to address here and I didn't know where to put them.**

consider `linux-lts` for older machines (like the macbook).
- change `linux`   ->   `linux-lts`
- change `linux-headers`   ->   `linux-lts-headers`
- change bootloader entry `WORK/efiboot/loader/entries/01-archiso-linux.conf`
	+ `vmlinuz-linux`   ->   `vmlinuz-linux-lts`
	+ `initramfs-linux.img`   ->   `initramfs-linux-lts.img`
- change syslinux bootloader entry(ies) `WORK/syslinux/{archiso_pxe-linux.cfg,archiso_sys-linux.cfg}`
	+ `vmlinuz-linux`   ->   `vmlinuz-linux-lts`
	+ `initramfs-linux.img`   ->   `initramfs-linux-lts.img`
- also check if there's a `WORK/grub/grub.cfg`. there may be another set of vmlinuz/initramfs to change to LTS.

if you know your machine won't have the drivers needed to use its wifi chip, it's best if you copy the driver `.pkg.tar.xz` files to `WORK/airootfs/root` so you can find them later while actually installing arch.

screw with the splash image at `WORK/syslinux/splash.png`.. it'll be funny.



## FINALLY... install!
last and certainly not least, navigate [here](https://wiki.archlinux.org/title/Installation_guide) to *actually* install arch on your machine. 

results may vary. good luck.
