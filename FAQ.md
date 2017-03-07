1. Q: I need the fixes or features that have been provided in the latest download, but that version does not work with our older release of PaperCut and we can't upgrade at the moment. What options do I have?

  A: That's why this repository exists. Just copy down the [script](https://github.com/PaperCutSoftware/RaspberryPiReleaseStation/blob/master/runme) we use and your current PaperCut installer file to a standard Rasbian image. On the Pi you can then run the following command

    `$ runme -f <installerFile> -i <PaperCut server IP address> -n <PaperCut server Network IP name>`

