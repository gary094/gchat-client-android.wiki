**# Notifications how-to**

This is a how-to to get you any type of notifications to your android phone:

Note: This project is work-in-progress and you might discover plenty of bugs/errors.

If you are still interested and want to give me feedback contact me at gsoft.gchat@gmail.com

Steps to take for setup:

## Step 1:

Download the [android app](https://play.google.com/store/apps/details?id=com.gerhard.android.gchat&hl=de) from the appstore

## Step 2:

When installed upon first start the app will prompt you for username and password.

Type in whatever username you like and click on "CONNECT"

## Step 3:

Create a chat by clicking on the 3 dots in the right upperhand corner und choose "new chat".

A dialog will popup where you can enter your desired chatname.

You can leave the second line empty. It can be utilized to add more members to a chatroom later on.

Note down the chatname **"chatid"**

## Step 4:

Try to curl the api endpoint like this:

Parameters:

**username**: the username you registered in the app

**password**: the password you entered

**message**: the message you want to send

**chatid**: the name of your room

e.g

Create a json file named like this: post-request.json

```
{
  "username":"your username",
  "password":"your password",
  "chatid":"your chat id",
  "message":"your message"
}
```

and then use cURL to post to the chat endpoint

`curl -d '@post-request.json' "gchat.ddns.net:5002/gchat"`

You can also do this in a single line:

`curl -d '{ "username":"your username", "password":"your password", "chatid":"your chat id", "message":"your message" }' "http://gchat.ddns.net:5002/gchat"`

Afterwards your android phone should receive a notification everytime you run the command.

## Optional:

Now if you want to get notified about some pihole statistic, create a python script like this:

```
#!/usr/bin/python3.6

import json
from urllib.request import urlopen
import requests

url='http://localhost:80/admin/api.php'

data=urlopen(url)

outputdata=data.read().decode('utf-8')
parsed_json=json.loads(outputdata)

header = {'Content-Type': 'application/json'}
message = {'username': 'your username', 'message': parsed_json['ads_percentage_today'], 'your chat id': 'testchat', 'password': 'your password', 'notifyself': 'true'}

posturl = ('http://gchat.ddns.net:5002/gchat')

r = requests.post(posturl, data=json.dumps(message).encode(), headers=header)
```

This will give you the "ads_percentage_today" as a notification.

Discover the summary at:
`http://localhost:80/admin/api.php?summary`
to get the json object you want and change the script as needed.

Now this should already give you an idea how to use the notification endpoint.

If you want to get notified regularly at specific times, just put above python script in a crontab like this:

On your linux machine:
`crontab -e`

and add a new crontab with the python script:

`0 18 * * * /path/to/python/script/pihole-notification.py`

save and exit the crontab editor.
This crontab is now scheduled to run the python script everyday at 18 o'clock

If you have any more question please do not hesitate to contact me.