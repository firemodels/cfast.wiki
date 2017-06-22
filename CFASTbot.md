CFASTbot is a script that automatically compiles CFAST, runs its verification and validation cases, and compiles its manuals. It runs either under Windows or linux.

### Preliminaries for running CFASTbot under Windows

* CFASTbot uses several unix/linux commands.  You'll need to install software for (at least) the following Unix commands on your machine:

```
cat.exe
curl.exe
cut.exe
gawk.exe
grep.exe
head.exe
make.exe
sed.exe
tail.exe
wc.exe
```
 To install Unix commands for Windows go [here](http://gnuwin32.sourceforge.net). These don't have to be in a particular location, just somewhere in your path so that they are accessible from the command line.

* [Clone the cfast and bot repos](https://github.com/firemodels/fds/wiki/Git-Notes-Getting-Started)

### Running CFASTbot under Windows

* cd bot\Cfastbot

  To see usageinfo on the cfastebot script type: `run_cfastbot -help`

### Running CFASTbot under Linux or OSX (the mac)