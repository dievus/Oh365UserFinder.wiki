### Introduction

Historically I have copy and pasted the following URL to check if a domain is valid or not:

`https://login.microsoftonline.com/getuserrealm.srf?login=user@{domain_name}`

Replacing domain_name with the target domain would provide a return value of "NameSpaceType:Managed", suggesting that the domain is managed by a Microsoft service.  Oh365 User Finder automates this process as seen below:

<p align="center">
  <img src="https://github.com/dievus/Oh365UserFinder/blob/main/images/domainvalidation.png" />
</p>

### Command Examples

`python3 Oh365UserFinder.py -d mayorsec.com --verbose`

`python3 Oh365UserFinder.py -d mayorsec.com`