When I inevitably mess up a commit by using `git add .` and not realizing that it doesn't add `../natlas-agent/*` until after I've committed, I'll want to amend that commit and then force push it back up. This is bad behavior and I should stop doing it, but until then, here's how to receive a forced push right after I pulled the bad push.

```
git fetch
git reset origin/<branch> --hard
```

Someone could probably teach me how to rebase correctly and fix most of my problems with git, but whatever.


Before releasing a new version, make sure html crap is valid. There are probably libraries for this, but lately I've just been pasting page source into https://validator.w3.org/nu/#textarea.

