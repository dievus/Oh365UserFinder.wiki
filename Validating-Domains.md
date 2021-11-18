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

### Under the Hood

    elif args.domain is not None:

        domain_name = args.domain

        print(f"[info] Checking if the {domain_name} exists...\n")

        url = (
            f"https://login.microsoftonline.com/getuserrealm.srf?login=user@{domain_name}")

        request = o365request.get(url)

        response = request.text

        valid_response = re.search('"NameSpaceType":"Managed",', response)

        if args.verbose:
            print(domain_name, request, response, valid_response)

        if valid_response:
            print(f"[success] The listed domain {domain_name} exists.")

        else:
            print(f"[info] The listed domain {domain_name} does not exist.")

        print(f'[info] Scan completed at {time.ctime()}')

    else:

        sys.exit()

* `elif args.domain is not None:` - This 