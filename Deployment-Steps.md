## reher D8 Deployment Steps
1) Make a backup of the db only:
```
terminus backup:create reher.live --element=db --keep-for=60
```

2) Push code from Dev to Test/Live using the Pantheon Dashboard or `terminus env:deploy` command.
```
terminus env:deploy reher.test --note="add note here"
```
```
terminus remote:drush reher.test -- updb -y
```
```
terminus env:clear-cache reher.test
```
```
terminus remote:drush reher.test -- cim -y
```
```
terminus env:clear-cache reher.test
```

3) QA and verify on test server

4) Deploy steps on live server
```
terminus env:deploy reher.live --note="add note here"
```
```
terminus remote:drush reher.live -- updb -y
```
```
terminus env:clear-cache reher.live
```
```
terminus remote:drush reher.live -- cim -y
```
```
terminus env:clear-cache reher.live
```
