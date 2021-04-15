# How to deploy the bot to PCF

First make sure to be authenticated with pcfone (logging off if necessary from other foundations):
```
cf logout
cf login --sso -a https://api.run.pcfone.io
```

Then make sure to be on the `pcf` branch, and cf push:
```
git checkout pcf
cf push
```