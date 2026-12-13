
This is a simple notes app that i practice devops principle with docker and github action ci.
the original project is not mine i only did docker deployment and ci/cd in it.
## Requirements
1. Python 3.9
2. Node.js
3. React

## Installation
1. Clone the repository
```
git clone https://github.com/devmahesh-5/three-tier-notes-deployment.git
```

2. Build the app
```
docker build -t notes-app .
```

3. Run the app
```
docker run -d -p 8000:8000 notes-app:latest
```

## Nginx

Install Nginx reverse proxy to make this application available

`sudo apt-get update`
`sudo apt install nginx`
