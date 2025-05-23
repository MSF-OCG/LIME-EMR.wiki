
### FormGen error message - '<' not supported between instances of 'int' and 'str'
<img width="833" alt="Screenshot 2025-05-23 at 5 09 36 PM" src="https://github.com/user-attachments/assets/2494566b-cc70-4da6-a8e8-70b2540abe5e" />
Removing optionSet from that specific form solves the issue.
**Cause**
Int are not supported as optionSet answers:
<img width="907" alt="Screenshot 2025-05-23 at 5 19 18 PM" src="https://github.com/user-attachments/assets/1e8a0747-4c1b-4aec-829a-29fdfcf0dae1" />

> **Solution**  
Adding integer support for optionSet answers in FormGen

### Docker project shorthand -p error 

<img width="532" alt="Screenshot 2025-04-24 at 2 44 15 PM" src="https://github.com/user-attachments/assets/c8aff01c-4955-4c5d-9b77-285b4bd865c7" />

> **Solution**   
Upgrade Docker and Docker Compose on the VM 
`
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release

sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
`

### Docker MySQL Container not running because of port conflict 3306 already used
<img width="1672" alt="Screenshot 2025-04-24 at 2 43 43 PM" src="https://github.com/user-attachments/assets/93a71591-a647-46f3-aeed-c6dd64f016ee" />

> **Solution**  
```
services:  
  mysql:  
    image: mysql:5.7  
    ports:  
      - "3306:3306" 
```   
` sudo systemctl stop mysql `  
`sudo lsof -i :3306 `

### Failing to download latest LIME version using `get_lime.sh` script from tooling  
<img width="1173" alt="Screenshot 2025-04-28 at 4 30 57 PM" src="https://github.com/user-attachments/assets/666ecf5a-43fd-4d64-9d3a-af20ce3660dd" />

> **Solution**
Set your Github fine grained token for public repositories in local env  
`export GITHUB_AUTH_TOKEN=your_github_token_here`