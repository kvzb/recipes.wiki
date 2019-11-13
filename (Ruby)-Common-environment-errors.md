### "readline not found" when starting console

Probably happening after a major macOS update. 

**Solution**: reinstall the required ruby version.

```
rbenv uninstall [version]
rbenv install [version]
gem update --system
gem install bundler
bundle install
```

Ref: https://github.com/rbenv/rbenv/issues/1138