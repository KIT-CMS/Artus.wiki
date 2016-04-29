HarryPlotter can publish plots in a web gallery.

First you need to make sure to have write access via ssh/scp to a webspace. CERN users can for example create a CERN web site [here](https://webservices.web.cern.ch/webservices/Services/CreateNewSite/Default.aspx) (choose *AFS folder* as *Site type*).

This functionallity is configured by a set of environment variables:
```bash
$HARRY_REMOTE_DIR
$HARRY_REMOTE_PATH
$HARRY_REMOTE_USER
$HARRY_SSHPC
$HARRY_URL
```