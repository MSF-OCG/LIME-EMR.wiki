### Docker MySQL Container not running because of port conflict 3306 already used
<img width="1672" alt="Screenshot 2025-04-24 at 2 43 43 PM" src="https://github.com/user-attachments/assets/93a71591-a647-46f3-aeed-c6dd64f016ee" />

> **Solution**   
` sudo systemctl stop mysql `  
`sudo lsof -i :3306 `