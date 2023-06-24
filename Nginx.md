### Nginx port
* Nginx는 default port 는 80이고, SSL secure connection은 443port에서 발생한다.

* Uncomplicated firewall정보로 서버의 open port 정보 확인하기

  * `
sudo ufw status
`

* 설정가능한 application list 확인하기

  * `
sudo ufw app list
`
  * output에 대한 해석
```
Available applications:

  Nginx Full       // 80(unencrypted traffic) 및 443(TLS/SSL) port 오픈
  Nginx HTTP       // 80 port만 오픈 
  Nginx HTTPS.     // 443 port만 오픈
```

* 80 port 오픈 후 상태 확인
  * `
sudo ufw allow 'Nginx HTTP'
`
  
  * `
sudo ufw status
`

### Nginx configuration 설정

`
sudo vim /etc/nginx/sites-available/example.com
`
  * configuration 파일 내용 

  ```
server {
       listen 80; 
       listen [::]:80;       // IPv6 addresses

       root /var/www/example.com/html;
        index index.html index.htm index.nginx-debian.html;

        server_name example.com www.example.com;

        location / {
                try_files $uri $uri/ =404;
        }
}
```
  * configuration 파일 syntax확인
    * `
sudo nginx -t
`
  * configuration 파일 수정 사항 적용을 위한 재기동
    * `
sudo systemctl restart nginx
`

### Nginx active 상태 확인하기

* `
systemctl status nginx
`

  * active상태의 output은 하위와 같다.

  * `
Active: active (running) since 시간 정보
`

  * inactive 상태 시 output

  * `
inactive (dead)...
`
### Nginx 기동 command

```
sudo systemctl start nginx

sudo systemctl reload nginx
```

### Nginx error 확인하기

  * `
sudo cat /var/log/nginx/error.log
`


Reference -> https://www.digitalocean.com/community/tutorials/common-nginx-connection-errors

