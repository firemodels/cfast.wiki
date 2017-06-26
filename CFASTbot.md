CFASTbot is a script that automatically compiles CFAST, runs its verification and validation cases, and compiles its manuals. It runs either under Windows or linux.

### Preliminaries for running CFASTbot under Windows

* CFASTbot uses several unix/linux commands.  You'll need to install software for (at least) the following Unix commands on your machine:

```
cat.exe
curl.exe
cut.exe
gawk.exe
get_time.exe
grep.exe
head.exe
make.exe
sed.exe
tail.exe
wc.exe
pdflatex
```
 To install Unix commands for Windows go [here](https://sourceforge.net/projects/unxutils/) and click on the Download link.  After unzipping the downloaded file, locate the directory usr/local/wbin and add it your path.

To install pdflatex go [here](https://miktex.org/download) and click on the 64 bit Basic Installer button.

* [Clone the cfast and bot repos](https://github.com/firemodels/fds/wiki/Git-Notes-Getting-Started)

### Running CFASTbot under Windows

* cd bot\Cfastbot

  To see usage info on the cfastbot script type: `run_cfastbot -help`

* Running Cfastbot

The typical way to run cfastbot is to type

```
run_cfastbot -bot
```

This will clean and update your repo.  If you don't want to do this then just type

```
run_cfastbot
```

### Running CFASTbot under Linux or OSX (the Mac)

* cd bot/Cfastbot

  To see usage info on the cfastbot script type: `run_cfastbot -h`

* Running Cfastbot

The typical way to run cfastbot is to type

```
run_cfastbot -c -u
```

This will clean and update your repo.  If you don't want to do this then just type

```
run_cfastbot
```