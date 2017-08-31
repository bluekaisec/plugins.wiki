# What is this?
This is a script which will add extra **UNSUPPORTED** functionality to the BlueKai UI. It will allow you to perform tasks such as:

_Hotkeys to the UI_
![](https://s3.postimg.org/o34wt7zs3/Screen_Shot_2016_08_17_at_09_58_40.png)
_Uploading 1,000s of rules at once_
![](https://s21.postimg.org/mgdn4wcxz/Screen_Shot_2016_11_09_at_15_53_58.png)
_Importing 1,000s of categories at once (with rules at the same time)_
![](https://s18.postimg.org/j3175ihkp/Screen_Shot_2016_11_03_at_12_50_37.png)
_Exporting all self-class category IDs if you need to import rules against categories_
![](http://s13.postimg.org/uaoqfrynb/Screen_Shot_2016_09_23_at_15_41_24.png)

It is being added to all of the time to give more functionality.

# How do I add?
First, install Tampermonkey for your browser:

[Install TamperMonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en)

Then, click to install the Tampermonkey script:

[BlueKai Extended Tampermonkey script](https://github.com/bluekaisec/plugins/raw/master/Tampermonkey%20Scripts/BlueKai%20Extender.user.js)

# How do I contribute?
If you want to contribute to script and add your own features to it, ask for access to this repo in the "SEC EMEA" HipChat room and we will give you access.

# Release notes
v1.57 (roshan.gonsalkorale@oracle.com)
- Adding better logging for API rule fails
- Will create new rule names if it fails because the rule name already exists

v1.56 (roshan.gonsalkorale@oracle.com)
- Adding Site ID filters for rules

v1.55 (roshan.gonsalkorale@oracle.com)
- Updating fix to rule/category updaters to force operators to lowercase and also only use partner ID once


v1.54 (roshan.gonsalkorale@oracle.com)
- Updating rule updater to use CSV

v1.53 (roshan.gonsalkorale@oracle.com)
- Updating logging call numbers to be accurate


v1.52 (roshan.gonsalkorale@oracle.com)
- Adding mutex, analytics and nav only flag ingest


v1.51 (roshan.gonsalkorale@oracle.com)
- Adding warning for bulk category importer


v1.5 (roshan.gonsalkorale@oracle.com)
- Added rule import too

v1.4 (roshan.gonsalkorale@oracle.com)
- Added note and description import to bulk category adder