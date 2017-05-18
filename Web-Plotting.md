HarryPlotter can publish plots in a web gallery.

First you need to make sure to have write access via ssh/scp to a webspace. Before you can create the website go on lxplus and make sure you have created a directory called `www` in /afs/cern.ch/user/initial/username/. This directory has to be made readable with a browser which also has to be done on lxplus. Follow the steps outlined [here](https://espace.cern.ch/webservices-help/websitemanagement/ConfiguringAFSSites/Pages/PermissionsforyourAFSfolder.aspx). `webDirectoryRoot` refers to the top folder of your webspace which is `www` in this case. If you also want people (including yourself) to be able to browse the directory within the browser, do what's written [here](https://espace.cern.ch/webservices-help/websitemanagement/ConfiguringAFSSites/Pages/DirectoryBrowsingforAFSsites.aspx) as well. Now, you can create your website.
CERN users can for example create a CERN web site [here](https://webservices.web.cern.ch/webservices/Services/CreateNewSite/Default.aspx) (choose *AFS folder* as *Site type*). Supply the link of your `www` folder for creating your website.

This functionallity is configured by a set of environment variables or via the `--www-...` arguments of HarryPlotter. The defaults defined in [ini_harry_cmssw.sh](https://github.com/artus-analysis/Artus/blob/master/HarryPlotter/scripts/ini_harry_cmssw.sh) should already work for most users.

The functionallity is used via the `--www` argument of HarryPlotter. The link to the created gallery is printed after all files are copied.

**Note 1**: If your CERN username is different from the username in your working environment (NAF, RWTH, EKP...), then you need to set the variable `HARRY_REMOTE_USER` to be your CERN user name:
```bash
export HARRY_REMOTE_USER=your-cern-username
```
Do it before running the [ini_KITHiggsToTauTauAnalysis.sh](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/scripts/ini_KITHiggsToTauTauAnalysis.sh) script to setup your working environment.

**Note 2**: If you work in Aachen, also set the variable `HARRY_USERPC` manually:
```bash
export HARRY_USERPC=your-machine.rwth-aachen.de
```
As for the `HARRY_REMOTE_USER`, do it before running the [ini_KITHiggsToTauTauAnalysis.sh](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/scripts/ini_KITHiggsToTauTauAnalysis.sh) script.

Don't forget for each shell to call 
```
web_plotting_no_passwd
```
and enter the cern password