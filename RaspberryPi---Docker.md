# Docker

``` 
sudo apt update //checks packages
sudo apt upgrade //updates them

curl -ssl https://get.docker.com | sh
```


# Raw Nginx

```
sudo apt install nginx

systemctl status nginx // see status
// to exit press q

sudo systemctl stop nginx
sudo systemctl start nginx
sudo systemctl restart nginx // hard reset
sudo systemctl reload nginx // graceful reset
sudo systemctl disable nginx // disable on startup


```