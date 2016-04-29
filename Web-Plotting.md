HarryPlotter can publish plots in a web gallery.

First you need to make sure to have write access via ssh/scp to a webspace. CERN users can for example create a CERN web site [here](https://webservices.web.cern.ch/webservices/Services/CreateNewSite/Default.aspx) (choose *AFS folder* as *Site type*).

This functionallity is configured by a set of environment variables. Below is an example of how to configure them for the CERN web site:
```bash
export HARRY_REMOTE_USER=${USER}
export HARRY_SSHPC=lxplus.cern.ch
export HARRY_REMOTE_PATH=/afs/cern.ch/user/${USER:0:1}/${USER}/www
export HARRY_REMOTE_DIR=plots_archive
export HARRY_URL=http://${USER}.web.cern.ch/${USER}
```