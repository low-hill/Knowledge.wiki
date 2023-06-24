### Nginx error 확인하기

`
sudo cat /var/log/nginx/error.log
`

### Nginx active 상태 확인하기

`
systemctl status nginx
`

* active상태면 하위 output을 확인 가능하다.

`
Active: active (running) since 시간 정보
`

* inactive 상태 시 output

`
inactive (dead)...
`
### Nginx 기동 command

```
sudo systemctl start nginx

sudo systemctl reload nginx
```


