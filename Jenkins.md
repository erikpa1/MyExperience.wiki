
# Instalation

## Mac OS installation

You can find tutorial on:

https://www.jenkins.io/download/lts/macos/

```
1. brew install jenkins-lts
2. brew services start jenkins-lts # Start runs jenkins permanently
3. brew services restart jenkins-lts
```


`brew services run jenkins-lts` //Should run jenkins one time
Jenkins intial password - **DONT CHANGE IT, USE IT!**

/Users/<your.name>/.jenkins/secrets/initialAdminPassword

For login without password:

<img width="888" height="409" alt="image" src="https://github.com/user-attachments/assets/84b09960-4659-466f-91aa-3c64108d7ae5" />

Golang not found in build:
- you have to add golang path because app is installed via BREW


`PATH=/usr/local/go/bin:/opt/homebrew/bin:$PATH`

<img width="892" height="321" alt="image" src="https://github.com/user-attachments/assets/d8bb6264-0db5-4395-b9be-a9b53d86c8ee" />




