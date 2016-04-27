# Base_url: https://bot.moli.rocks/

## POST /messages
讓 MOLi Bot 傳送訊息到指定對話、群組、channel
### Parameter
```
{
  "chat_id": (string),
  "text": (string),
  "disable_notification": (boolean) Optional
}
```


## POST /photos
讓 MOLi Bot 傳送圖片到指定對話、群組、channel
### Parameter
```
{
  "chat_id": (string),
  "photo": (string) url or file,
  "disable_notification": (boolean) Optional
}
```


## POST /locations
讓 MOLi Bot 傳送定位到指定對話、群組、channel
### Parameter
```
{
  "chat_id": (string),
  "latitude": (double),
  "longitude": (double),
  "disable_notification": (boolean) Optional
}
```
