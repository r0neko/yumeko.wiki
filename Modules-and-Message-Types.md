# Notice

This document is still work in progress, so it may contain incomplete information. Please understand that documenting the protocol will take a while, as it sometimes implies that we fuzz packets in order to discover undocumented(?) reactions.

# Modules

In **Yahoo! Messenger**, the services are split into modules. Following a decompilation of the client, we have identified a big list of them, the most essentials and the main focus of this being:

* com.yahoo.ymsg.alerts
* com.yahoo.ymsg.buddymanagement
* com.yahoo.ymsg.chat
* com.yahoo.ymsg.conference
* com.yahoo.ymsg.ft
* com.yahoo.ymsg.filtering
* com.yahoo.ymsg.findandshare
* com.yahoo.ymsg.friendicon
* com.yahoo.ymsg.games
* com.yahoo.ymsg.ignorefiltering
* com.yahoo.ymsg.login
* com.yahoo.ymsg.messaging
* com.yahoo.ymsg.mingle
* com.yahoo.ymsg.p2p
* com.yahoo.ymsg.photosharing
* com.yahoo.ymsg.plugin
* com.yahoo.ymsg.presence
* com.yahoo.ymsg.profiles
* com.yahoo.ymsg.serversideconference
* com.yahoo.ymsg.sms
* com.yahoo.ymsg.spim
* com.yahoo.ymsg.stealth
* com.yahoo.ymsg.webcam.signaling
* com.yahoo.ymsg.yahooWidget

Basically, these "modules" have some "observers" that allow to "watch" the client for specific Message Types and act accordingly.

The following sections will describe the modules and the according message types registered within the module.

# Alerts Module (com.yahoo.ymsg.alerts)
This module handles alerts for mails, news.

## ReceivePersonalsAlert (0x0E)
Accepted Statuses - **SERVER_ACK** (1) \
This shows an alert box when you receive messages in the Personals inbox, indicating how many you have received.

![image](https://user-images.githubusercontent.com/23147725/211173295-311c9031-d3b2-4d91-962a-58f2f087bf57.png)

Fields:
* 39: NUMBER_OF_RECEIVED_MESSAGES(number)

Sample Payload for the Packet Injector:
```json
{
    "payload": {
        "command": 14,
        "status": 1,
        "fields": [
            {
                "key": 39,
                "value": "123"
            }
        ]
    }
}
```

## ReceiveAlert (0xE2)
Accepted Statuses - **SERVER_ACK** (1)

## ReceiveNewsAlert (0x12C)
Accepted Statuses - **SERVER_ACK** (1) \
Still experimenting, seems to show an alert box with custom text.

![image](https://user-images.githubusercontent.com/23147725/211174247-645ec86c-88d7-4016-b26f-6f14524c6289.png)

Fields:
* 14: MESSAGE(string)
* 133: ALERT_HEIGHT(number)

Sample Payload for the Packet Injector:
```json
{
    "payload": {
        "command": 300,
        "status": 1,
        "fields": [
            {
                "key": 14,
                "value": "HELLO WORLD"
            },
            {
                "key": 133,
                "value": "200"
            }
        ]
    }
}
```

## ReceiveAuctionAlert (0x3C)
Accepted Statuses - **SERVER_ACK** (1)

## ReceiveMailAlert (0x0B)
Accepted Statuses - **SERVER_ACK** (1) \
This shows an alert box when you receive mail messages, showing how many you have received and/or some basic information regarding the e-mail.

![image](https://user-images.githubusercontent.com/23147725/211173214-9615d697-1ec8-4f86-b4f5-41017c4b21b4.png)

Fields:
* 9: NUMBER_OF_RECEIVED_MAILS(number)
* 43: MAIL_FROM(string)
* 18: MAIL_SUBJECT(string)

Sample Payload for the Packet Injector:
```json
{
    "payload": {
        "command": 11,
        "status": 1,
        "fields": [
            {
                "key": 9,
                "value": "123"
            },
            {
                "key": 43,
                "value": "MAIL_FROM"
            },
            {
                "key": 18,
                "value": "MAIL_SUBJECT"
            }
        ]
    }
}
```

## ReceiveCalendarAlert (0x0D)
Accepted Statuses - **SERVER_ACK** (1)
