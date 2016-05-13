HarryPlotter can publish plots in a web gallery.

First you need to make sure to have write access via ssh/scp to a webspace. CERN users can for example create a CERN web site [here](https://webservices.web.cern.ch/webservices/Services/CreateNewSite/Default.aspx) (choose *AFS folder* as *Site type*). Make sure you have created a directory called www (and only that) in /afs/cern.ch/user/initial/username/ and supply this path in the link above.
To make your directory readable with a browser, you then need to follow the steps outlined [here](https://espace.cern.ch/webservices-help/websitemanagement/ConfiguringAFSSites/Pages/PermissionsforyourAFSfolder.aspx). If you also want people (including yourself) to be able to browse the directory within the browser, do what's written [here](https://espace.cern.ch/webservices-help/websitemanagement/ConfiguringAFSSites/Pages/DirectoryBrowsingforAFSsites.aspx) as well.

This functionallity is configured by a set of environment variables or via the `--www-...` arguments of HarryPlotter. The defaults defined in [ini_harry_cmssw.sh](https://github.com/artus-analysis/Artus/blob/master/HarryPlotter/scripts/ini_harry_cmssw.sh) should already work for most users.

The functionallity is used via the `--www` argument of HarryPlotter. The link to the created gallery is printed after all files are copied.