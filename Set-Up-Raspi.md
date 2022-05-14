## 定时检测网络状态
```
crontab -e
```

## 外部访问
### 内网穿透服务
[`ngrok`](https://dashboard.ngrok.com/get-started/setup) 英文、免费、速度较慢  
+ 查看配置目录  
```
ngrok config verify
```
+ 启动服务
```
ngrok config add-authtoken <authtoken>
ngrok tcp 22 --region [us|eu|au|ap|sa|jp|in]
```

`uulap` 中文、性价比较高、速度可观  