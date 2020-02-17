**# Notifications how-to**

This is a how-to to get you any type of notifications to your android phone:

Note: This project is work-in-progress and you might discover plenty of bugs/errors.

If you are still interested and want to give me feedback, follow these steps:

## Step 1:

Download the android app from here.

Note: I haven't bothered to put it in the play store yet.
So you have to install it manually by downloading + installing it on your android phone.

Depending on your version of android you have to allow installing from "Unknown sources" somewhere in the settings.

## Step 2:

When installed upon first start the app will prompt you for an username.

Type in whatever username you like and click on "CONNECT"

This should register you.

## Step 3:

Leave me a email at gsoft.gchat@gmail.com with your username so I can unlock your account for the api.
I'll respond with your generated password for the api as soon as I can.

Create a chat by clicking on the 3 dots in the right upperhand corner und choose "new chat"

Type in your desired name and click on "create"

Note down the chatname "chatid"

## Step 4:

When you have received my message, try to curl the api endpoint like this:

Parameters:


username: the username you registered in the app

password: the password you received from me

message: the message you want to send


chatid: the name of your room

e.g

`curl -X POST "gchat.ddns.net:5002/gchat?username=<USERNAME>&password=<PASSWORD>&message=test&chatid=<CHATID>"`

Afterwards your android phone should give you a notification everytime you run the command.

Now if you want to get notified about some pihole statistic, create a python script like this:

```
#!/usr/bin/python3.5

import json
from urllib.request import urlopen
import requests

url='http://localhost:80/admin/api.php' #The url of you pihole installation, change as needed

data=urlopen(url)

outputdata=data.read().decode('utf-8')
parsed_json=json.loads(outputdata)

posturl='http://gchat.ddns.net:5002/gchat?username=<username>&password=<PW>&message={}{}&chatid=testchat'.format('ads_percentage_today: ', parsed_json['ads_percentage_today'])

r = requests.post(posturl)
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