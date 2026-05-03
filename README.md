# Templated GitHub Files #
Template files to keep consistency across repos
v1.0.0

---

## Installation ##
### Windows ###
```powershell
curl.exe -L -o repo.zip "https://github.com/BPickering2108/Templated-GitHub-Files/archive/refs/heads/main.zip"
Expand-Archive -Path .\repo.zip -DestinationPath .\repo-files
Remove-Item .\repo.zip
```

### Mac/Linux ###
```bash
curl -L -o repo.zip "https://github.com/BPickering2108/Templated-GitHub-Files/archive/refs/heads/main.zip"
unzip repo.zip
rm repo.zip
```

## Usage ##
Copy out any necessary files and amend as required for project specific information such as license holder name, language, etc

## Security ##
To generate your PGP key if you do not have one, follow the below steps:

1. Install GPG  
    ### Windows ###
    ```powershell
    winget install GnuPG.Gpg4win
    ```  
    ### MacOS ###  
    ```bash
    brew install gnupg
    ```  
    ### Linux ###  
    ```bash
    sudo apt install gnupg       # Debian / Ubuntu
    sudo dnf install gnupg2      # RHEL / Rocky
    ```  

2. 
    Run the following commands:
    ```
    gpg --full-generate-key
    gpg --armor --export your@email.com
    ```
    This outputs an ASCII-armoured block that looks like:
    ```text
    -----BEGIN PGP PUBLIC KEY BLOCK-----
    [base64 encoded key data]
    -----END PGP PUBLIC KEY BLOCK-----
    ```
  
3.  
    Make sure to back up your private key so that you can decrypt anything sent to you.  
    Make sure to set an expiry date rather than leaving no expiry.

---

Software written by Bradley Pickering  
Licensed under MIT License