# Main configuration

Put this on `$USER_HOME/.automator/configuration.groovy`

```groovy
development {
  mail{
    username = ""
    password = ""
    recipient = ""
    url = "imaps://imap.gmail.com?username=${username}&password=${password}&delete=false&unseen=true&searchTerm.to=${recipient}&delay=5000"
  }
  file {
    localPath = "/Users/makingdevs/.automator/facturas"
  }
  dropbox {
    clientIdentifier = ""
    accessToken = ""
  }
  aws {
    bucketName = ""
    accessKey = ""
    secretKey = ""
  }
  telegram {
    token = ""
    chatId = ""
  }
}

test {
  mail {
    url = "direct:mail"
  }
  file {
  }
  dropbox {
  }
}

production {
  mail{
    username = ""
    password = ""
    recipient = ""
    url = "imaps://imap.gmail.com?username=${username}&password=${password}&delete=false&unseen=true&searchTerm.to=${recipient}"
  }
  file {
    localPath = "/home/ec2-user/.automator/facturas"
  }
  dropbox {
    clientIdentifier = "Invoice_Automator"
    accessToken = ""
  }
}
```