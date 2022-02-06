
Editing the API
------------------------------

### Prerequisites

You're going to need:

 - **Linux or OS X** — Windows may work, but is unsupported.
 - **Ruby, version 2.3.1 or newer**
 - **Bundler** — If Ruby is already installed, but the `bundle` command doesn't work, just run `gem install bundler` in a terminal.

### Getting Set Up

open terminal

```
git clone git@github.com:genvagula/api-nextgen.git
```

```
cd api-nextgen/
```

```
bundle exec middleman server
```

go to browser:
http://localhost:4567

Edit MD files from folder: `/home/ampron/api-nextgen/source`

Hit refresh in browser after editing, to see changes

to stop middleman server, use shortcut `ctrl+C` in terminal

# Publishing

1. Make sure you're working on a fork in your own account, not our original repo: 
```
git remote show origin
```
2. Commit your changes to the markdown source:
```
git commit -a -m "Updates to API"
```
3. Push the markdown source changes to GitHub: 
```
git push
```
4. Run 
```
./deploy.sh
```

5. Update domain settings

[api-nextgen GitHub Pages settings](https://github.com/genvagula/api-nextgen/settings/pages) 



**If all is good, then delete api-nextgen folder**

# Links
[Editing Slate markdown](https://github.com/lord/slate/wiki/Markdown-Syntax)   

[How to publish your docs](https://github.com/lord/slate/wiki/Deploying-Slate)

