**For Linux/Ubuntu**:
```
  wget https://github.com/mozilla/geckodriver/releases/download/v0.26.0/geckodriver-v0.26.0-linux64.tar.gz
  tar xvfz geckodriver*.tar.gz
  mv geckodriver ~/.local/bin
  rm geckodriver*.tar.gz
```

**For mac**:
```
>>> brew install geckodriver
...
>>> which geckodriver
/path/to/geckodriver (e.g. /usr/local/bin/geckodriver)
>>> export PATH=$PATH:/path/to/geckodriver
``` 

**For Windows 10**
Download the Geckodriver file from:
https://github.com/mozilla/geckodriver/releases

Unzip the folder then copy and paste the geckodriver.exe file directly into the "Scripts" folder of your virtual environment (most likely the mercury-venv folder)


**For RPM-based Linux**
```
  wget https://github.com/mozilla/geckodriver/releases/download/v0.26.0/geckodriver-v0.26.0-linux64.tar.gz
  tar xvfz geckodriver*.tar.gz
  mv geckodriver ~/.local/bin
  rm geckodriver*.tar.gz
```