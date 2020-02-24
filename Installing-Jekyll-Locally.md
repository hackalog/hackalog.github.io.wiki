WARNING: WORK IN PROGRESS. (CURRENTLY NOT-WORKING-IN-PROGRESS)

IN CentOS:

```
>>> sudo yum install centos-release-scl
>>> sudo yum install rh-ruby23
>>> sudo yum install rh-ruby23-ruby-devel   # so bundler can be configured
>>> scl enable rh-ruby23 bash
```
Then
```
gem install bundler
```

And finally, configure your project:
```
>>> cd path/to/your/project.github.io
>>> bundle config set path 'vendor/bundle'
>>> bundle init
>>> bundle add jekyll
```

and... well, that doesn't work on CentOS for me.

## References
* https://help.github.com/en/github/working-with-github-pages/testing-your-github-pages-site-locally-with-jekyll
* https://jekyllrb.com/tutorials/using-jekyll-with-bundler/
* https://stackoverflow.com/questions/23624890/bundle-commands-not-working-due-to-proxy-settings

## Common Problems
If you get a
```
ERROR:  While executing gem ... (URI::InvalidURIError)
    bad URI(is not URI?): http://proxy.name:8080/
```
It's because the gem proxy parser is **really** fragile. Lose the trailing slash (or other special characters that are valid, but cause the gem URI parser to break), and you'll be ok