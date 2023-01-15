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
* _**com.yahoo.ymsg.ignorefiltering**_
* _**com.yahoo.ymsg.login**_
* com.yahoo.ymsg.messaging
* com.yahoo.ymsg.mingle
* _**com.yahoo.ymsg.p2p**_
* com.yahoo.ymsg.photosharing
* com.yahoo.ymsg.plugin
* com.yahoo.ymsg.presence
* _**com.yahoo.ymsg.profiles**_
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

## YES_USER_PERSONAL_MESSAGE (0x0E)
Accepted Statuses - **YES_STATUS_NOTIFY** (1) \
This shows an alert box when you receive messages in the Personals inbox, indicating how many you have received.

![image](https://user-images.githubusercontent.com/23147725/211173295-311c9031-d3b2-4d91-962a-58f2f087bf57.png)

Fields:
* **YMSG_FLD_NUM_PERSONAL_MSGS** (39): Number of received messages (number)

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

## YES_ALERT (0xE2)
Accepted Statuses - **YES_STATUS_NOTIFY** (1)

## YES_NEWS_ALERTS (0x12C)
Accepted Statuses - **YES_STATUS_NOTIFY** (1) \
Still experimenting, seems to show an alert box with custom text.

![image](https://user-images.githubusercontent.com/23147725/211174247-645ec86c-88d7-4016-b26f-6f14524c6289.png)

Fields:
* **YMSG_FLD_MSG** (14): The message (string)
* **YMSG_FLD_ALERT_MIN_DIMENSION** (133): Seems to represent a minimum height? (number)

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

## YES_AUCTION_ALERT (0x3C)
Accepted Statuses - **YES_STATUS_NOTIFY** (1)

## YES_USER_HAS_MAIL (0x0B)
Accepted Statuses - **YES_STATUS_NOTIFY** (1) \
This shows an alert box when you receive mail messages, showing how many you have received and/or some basic information regarding the e-mail.

![image](https://user-images.githubusercontent.com/23147725/211173214-9615d697-1ec8-4f86-b4f5-41017c4b21b4.png)

Fields:
* **YMSG_FLD_NUM_EMAILS** (9): Represents the number of received e-mails in total (number)
* **YMSG_FLD_FROM_EMAIL** (42): The e-mail address of the sender (string)
* **YMSG_FLD_FROM_NAME** (43): The name of the sender (string) (optional, takes priority)
* **YMSG_FLD_MAIL_SUBJECT** (18): The subject of the mail (string)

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

## YES_CALENDAR_ALERT (0x0D)
Accepted Statuses - **YES_STATUS_NOTIFY** (1)

# Profiles Module (com.yahoo.ymsg.profiles)
This module handles profile activities.

## YES_ACTIVATE_ID (0x07)
Accepted Statuses - **YES_STATUS_NOTIFY** (1) \
No reaction from the client when sending this packet.

Fields:
- **YMSG_FLD_USER_ID** (3): the username of the target user (string)


## YES_DEACTIVATE_ID (0x08)
Accepted Statuses - **YES_STATUS_NOTIFY** (1) \
No reaction from the client when sending this packet.

Fields:
- **YMSG_FLD_USER_ID** (3): the username of the target user (string)

## YES_PRELOGIN_DATA (0x55)
Accepted Statuses - **YES_STATUS_OK** (0) \
Part of a series of packets that are sent when the login was successful.

Fields:
- **YMSG_FLD_IDENTITY_LIST** (89): A comma-separated list of usernames (probably the online users?) (string)


# Presence Module (com.yahoo.ymsg.presence)
This module manages the presence status of the users.

## YES_USER_LOGIN (0x01)
Accepted Statuses - **YES_STATUS_NOTIFY** (1)
This packet is sent to signal the fact that an user has connected. It will show an alert in the bottom right corner and play a sound by default.

![image](https://user-images.githubusercontent.com/23147725/211221519-14f4b502-18d0-422f-b471-24f4dcc494e8.png)

Fields:
- **YMSG_FLD_AWAY_STATUS** (10): away status (number)
- **YMSG_FLD_BUDDY** (7): username (string) (MUST BE LAST)

Unexplored fields at the time of writing(must go before the YMSG_FLD_BUDDY field):
- **YMSG_FLD_FLAG** (13) - location? (number)
- **YMSG_FLD_IDLE_TIME** (137) - idle time (number)
- **YMSG_FLD_AVATAR_HASH** (197) - avatar hash (string)
- **YMSG_FLD_STATUS_LINK_TYPE** (187) - custom status link type (number)
- **YMSG_FLD_STATUS_DATA** (184) - link data (string)
- **YMSG_FLD_ICON_CHECKSUM** (192) - icon checksum (binary?)
- **YMSG_FLD_AVATAR_MOOD_ID** (191) - avatar mood (string)
- **YMSG_FLD_AVATAR_ZOOM** (205) - avatar zoom (string)
- **YMSG_FLD_AVATAR_USER** (198) - avatar system ID (number)
- **YMSG_FLD_SHOW_MY_AVATAR_IN_FRIEND_TREE** (213) - show avatar in list? (number)
- **YMSG_FLD_CLOUD_ID** (241) - cloud(does that mean status of some sort?) (number)
- **YMSG_FLD_AWAY_MSG** (19) - status custom message (string)
- **YMSG_FLD_PORT** (17) - port? (number)
- **YMSG_FLD_DEVICE_TYPE** (60) - device type (number)
- **YMSG_FLD_CUSTOM_DND_STATUS** (47) - DND status (number)
- **YMSG_FLD_SESSION_ID** (11) - session ID (number)

Sample Payload for the Packet Injector:
```json
{
    "payload": {
        "command": 1,
        "status": 1,
        "fields": [
            {
                "key": 10,
                "value": "0"
            },
            {
                "key": 7,
                "value": "yumeko"
            }
        ]
    }
}
```

## YES_USER_LOGOFF (0x02)
Accepted Statuses - **YES_STATUS_NOTIFY** (1)
This packet is sent to signal the fact that an user has disconnected. It will show an alert in the bottom right corner and play a sound by default.

![image](https://user-images.githubusercontent.com/23147725/211221617-b2632d09-5010-4703-8a81-44d936d79c77.png)

Fields:
- **YMSG_FLD_BUDDY** (7): username (string)

Sample Payload for the Packet Injector:
```json
{
    "payload": {
        "command": 2,
        "status": 1,
        "fields": [
            {
                "key": 7,
                "value": "yumeko"
            }
        ]
    }
}
```

# Buddy Management Module (com.yahoo.ymsg.buddymanagement)
This module manages the buddies in a group and the friend requests.

## YES_ACCEPT_MSGR_INVITE (0xE5)
Accepted Statuses - **YES_STATUS_NOTIFY** (1) \
It will add the friend to the specified group. Seems to also open an IM session with them.

Fields:
- **YMSG_FLD_BUDDY_GRP_NAME** (65): the target group name (string)
- **YMSG_FLD_LASTNAME** (254): the last name of the user (optional) (string)
- **YMSG_FLD_FIRSTNAME** (216): the first name of the user (optional) (string)
- **YMSG_FLD_INVITEE_NAME** (51): the buddy's username (string)
- **YMSG_FLD_TARGET_USER** (5): target user (us) (string)

Unexplored fields:
- **YMSG_FLD_CLOUD_ID** (241): cloud? (number)
- **YMSG_FLD_FROM_EMAIL** (42): the buddy's email? (string)

Sample Payload for the Packet Injector:
```json
{
    "payload": {
        "command": 229,
        "status": 1,
        "fields": [
            {
                "key": 65,
                "value": "Friends"
            },
            {
                "key": 51,
                "value": "test"
            },
            {
                "key": 5,
                "value": "r0neko"
            }
        ]
    }
}
```

## YES_BUDDY_AUTHORIZE (0xD6)
Accepted Statuses - **YES_STATUS_NOTIFY** (1) or **YES_STATUS_NEW_BUDDYOF** (3) \
Sent in a friend invite request. Different situations may occur depending on the status of this message. \
If the status is **YES_STATUS_NOTIFY** (1), then if there was an invite pending for the specified user, it will remove the pending status. \
It means that the request was accepted successfully.

Fields:
- **YMSG_FLD_LASTNAME** (254): the last name of the user (optional) (string)
- **YMSG_FLD_FIRSTNAME** (216): the first name of the user (optional) (string)
- **YMSG_FLD_SENDER** (4): the buddy's username (string)
- **YMSG_FLD_TARGET_USER** (5): target user (us) (string)
- **YMSG_FLD_MSG** (14): the message that was attached to the invite (needs to be provided only if the request is rejected) (string)
- **YMSG_FLD_FLAG** (13): a flag that signals if it was accepted, which can be either 1 (successful) or 2 (denied) (number)

Unexplored fields:
- **YMSG_FLD_CLOUD_ID** (241): cloud? (number)

If the flag is set to 2 (denied), it will show the rejection message:

![image](https://user-images.githubusercontent.com/23147725/211665091-ce64c6d7-da85-40d5-b003-ede819c953e5.png)

Sample Payload for the Packet Injector:
```json
{
    "payload": {
        "command": 214,
        "status": 3,
        "fields": [
            {
                "key": 4,
                "value": "test"
            },
            {
                "key": 5,
                "value": "r0neko"
            },
            {
                "key": 14,
                "value": "Lorem ipsum sit dolor sit amet."
            },
            {
                "key": 13,
                "value": "2"
            }
        ]
    }
}
```

Otherwise, if the status is **YES_STATUS_NEW_BUDDYOF** (3), then a friend request alert box is shown.

![image](https://user-images.githubusercontent.com/23147725/211665683-686e0a35-7211-4556-b9cb-2edbb68c4d1a.png)

Fields:
- **YMSG_FLD_LASTNAME** (254): the last name of the user (optional) (string)
- **YMSG_FLD_FIRSTNAME** (216): the first name of the user (optional) (string)
- **YMSG_FLD_SENDER** (4): the buddy's username (string)
- **YMSG_FLD_TARGET_USER** (5): target user (us) (string)
- **YMSG_FLD_MSG** (14): the message that was attached to the invite (optional) (string)

Unexplored fields:
- **YMSG_FLD_CLOUD_ID** (241): cloud? (number)

Sample Payload for the Packet Injector:
```json
{
    "payload": {
        "command": 214,
        "status": 3,
        "fields": [
            {
                "key": 4,
                "value": "test"
            },
            {
                "key": 5,
                "value": "r0neko"
            },
            {
                "key": 14,
                "value": "Lorem ipsum sit dolor sit amet."
            }
        ]
    }
}
```

## YES_RENAME_GROUP (0x89)
Accepted Statuses - **YES_STATUS_NOTIFY** (1) \
It signals the fact that a group was renamed.

Fields:
- **YMSG_FLD_BUDDY_GRP_NAME** (65): the target group name (string)
- **YMSG_FLD_ERROR_CODE** (66): 0 if failed, 1 if success (number)
- **YMSG_FLD_NEWBUDDYGRP_NAME** (67): the new group name (string)
- **YMSG_FLD_CURRENT_ID** (1): our username (optional) (string)

Sample Payload for the Packet Injector:
```json
{
	"payload": {
		"command": 137,
		"status": 1,
		"fields": [
			{
				"key": 65,
				"value": "Friends"
			},
			{
				"key": 66,
				"value": "1"
			},
			{
				"key": 67,
				"value": "FriendsNewName"
			}
		]
	}
}

```

## YES_ADD_BUDDY (0x83)
Accepted Statuses - **YES_STATUS_NOTIFY** (1) \
It signals the fact that a friend was added in a group.

Fields:
- **YMSG_FLD_BUDDY_GRP_NAME** (65): the target group name (string)
- **YMSG_FLD_ERROR_CODE** (66): 1 if failed, 0 if success (number)
- **YMSG_FLD_CURRENT_ID** (1): our username (optional) (string)
- **YMSG_FLD_BUDDY** (7): target username (string)

Unexplored fields:
- **YMSG_FLD_CLOUD_ID** (241): cloud? (number)
- **YMSG_FLD_UNAUTH** (223): isUnauth (boolean as number)

Sample Payload for the Packet Injector:
```json
{
	"payload": {
		"command": 131,
		"status": 1,
		"fields": [
			{
				"key": 65,
				"value": "Friends"
			},
			{
				"key": 66,
				"value": "0"
			},
			{
				"key": 7,
				"value": "test"
			}
		]
	}
}
```

# Message Type Names

This is an enumeration of the message type names, as seen in the decompiled Yahoo! Messenger client, and can be found in **ymsglite.dll** (for Windows) and **libYMSG.dylib** (for MacOS)

```cpp
enum ymsg_message_type {
    YES_USER_LOGIN = 1,
    YES_USER_LOGOFF = 2,
    YES_USER_AWAY = 3,
    YES_USER_BACK = 4,
    YES_USER_GET_MSGS = 5,
    YES_USER_HAS_MSG = 6,
    YES_ACTIVATE_ID = 7,
    YES_DEACTIVATE_ID = 8,
    YES_GET_USER_STATUS = 10,
    YES_USER_HAS_MAIL = 11,
    YES_START_CONFERENCE = 12,
    YES_CALENDAR_ALERT = 13,
    YES_USER_PERSONAL_MESSAGE = 14,
    YES_UPDATE_BUDDY_LIST = 15,
    YES_UPDATE_ID_LIST = 16,
    YES_UPDATE_IGNORE_LIST = 17,
    YES_PING = 18,
    YES_UPDATE_GROUP = 19,
    YES_SYSTEM_MESSAGE = 20,
    YES_CLIENT_STATS = 21,
    YES_CLIENT_ALERT_STATS = 22,
    YES_GROUP_MESSAGE = 23,
    YES_HOST_CONFERENCE = 24,
    YES_JOIN_CONFERENCE = 25,
    YES_DECLINE_CONFERENCE = 26,
    YES_LEAVE_CONFERENCE = 27,
    YES_INVITE_CONFERENCE = 28,
    YES_SAY_CONFERENCE = 29,
    YES_CHAT_LOGIN = 30,
    YES_CHAT_LOGOFF = 31,
    YES_CHAT_MSG = 32,
    YES_GAMES_USER_LOGIN = 40,
    YES_GAMES_USER_LOGOFF = 41,
    YES_GAMES_USER_HAS_MSG = 42,
    YES_NET2PHONE_STATS = 44,
    YES_ADDRESSBOOK_ALERT = 51,
    YES_AUCTION_ALERT = 60,
    YES_USER_FT = 70,
    YES_USER_FT_REPLY = 71,
    YES_USER_CONVERSE = 72,
    YES_USER_WEBTOUR = 73,
    YES_IM_ENABLE_VOICE = 74,
    YES_USER_SEND_MESG = 75,
    YES_SEND_PORT_CHECK = 76,
    YES_SEND_DATA_THRU = 77,
    YES_P2P_START = 79,
    YES_MSGR_WEBCAM_TOKEN = 80,
    YES_STATS = 81,
    YES_USER_LOGIN_2 = 84,
    YES_PRELOGIN_DATA = 85,
    YES_GET_COOKIE_DATA = 86,
    YES_HELO = 87,
    YES_FEATURE_NOT_SUPPORTED = 88,
    YES_ADD_BUDDY = 131,
    YES_REMOVE_BUDDY = 132,
    YES_MODIFY_IGNORE_LIST = 133,
    YES_DENY_BUDDY_ADD = 134,
    YES_RENAME_GROUP = 137,
    YES_KEEP_ALIVE = 138,
    YES_YPC_ADD_FRIEND_APPROVAL = 139,
    YES_CHALLENGE = 140,
    YES_ADD_BUDDY_INSTANT_APPROVAL = 141,
    YES_CHAT_MSGR_USER_LOGIN = 150,
    YES_CHAT_GOTO_USER = 151,
    YES_CHAT_ROOM_JOIN = 152,
    YES_CHAT_ROOM_PART = 155,
    YES_CHAT_ROOM_INVITE = 157,
    YES_CHAT_MSGR_USER_LOGOFF = 160,
    YES_CHAT_PING = 161,
    YES_CHAT_WEBCAM_TOKEN = 167,
    YES_CHAT_PUBLIC_MSG = 168,
    YES_CHAT_ROOM_CREATE = 169,
    YES_GAMES_INVITE = 183,
    YES_GAMES_SEND_DATA = 184,
    YES_EDIT_INVISIBLE_TO_LIST = 185,
    YES_EDIT_VISIBLE_TO_LIST = 186,
    YES_ANTIBOT = 187,
    YES_AVATAR_CHANGED = 188,
    YES_FRIEND_ICON = 189,
    YES_FRIEND_ICON_DOWNLOAD = 190,
    YES_AVATAR_GET_FILE = 191,
    YES_AVATAR_GET_HASH = 192,
    YES_DISPLAY_TYPE_CHANGED = 193,
    YES_FRIEND_ICON_FT = 194,
    YES_GET_COOKIE = 195,
    YES_ADDRESS_BOOK_CHANGED = 196,
    YES_SET_VISIBILITY = 197,
    YES_SET_AWAY_STATUS = 198,
    YES_DISPLAY_IMAGE_PREFS = 199,
    YES_VERIFY_USER = 200,
    YES_AUDIBLE = 208,
    YES_IM_PANEL_FEATURE = 210,
    YES_SHARE_CONTACTS = 211,
    YES_IM_SESSION = 212,
    YES_SUBSCRIPTION = 213,
    YES_BUDDY_AUTHORIZE = 214,
    YES_PHOTO_ADD = 215,
    YES_PHOTO_SELECT = 216,
    YES_PHOTO_DELETE = 217,
    YES_PHOTO_FILE_REQUEST = 218,
    YES_PHOTO_POINTER = 219,
    YES_FXFER_INVITE = 220,
    YES_FXFER_SEND = 221,
    YES_FXFER_RECEIVE = 222,
    YES_UPDATE_CAPABILITY = 223,
    YES_REPORT_SPIM = 224,
    YES_MINGLE_DATA = 225,
    YES_ALERT = 226,
    YES_APP_REGISTRY = 227,
    YES_NEW_USER = 228,
    YES_ACCEPT_MSGR_INVITE = 229,
    YES_MSGR_USAGE = 230,
    YES_BUDDY_MOVE = 231,
    YES_GET_VOICE_CRUMB = 232,
    YES_PLUGIN_SESSION_INITIATION = 233,
    YES_APPLICATION_MESSAGE = 234,
    YES_APPLICATION_PRESENCE = 235,
    YES_FXFER_PLUGIN_INVITE = 236,
    YES_PC2MOBILE_FXFER = 237,
    YES_PREFERENCE = 239,
    YES_BUDDY_INFO = 240,
    YES_BUDDY_LIST = 241,
    YES_CHECK_PREMIUM_SMS_BALANCE = 242,
    YES_WIDGET_BUDDY_LIST = 252,
    YES_WIDGET_BUDDY_INFO = 253,
    YES_WIDGET_ACTION = 254,
    YES_NEWS_ALERTS = 300,
    YES_CORP_USER_LOGIN = 450,
    YES_MSGREE_LOGIN = 451,
    YES_CORP_ID_COPRP2PINIT = 452,
    YES_CORP_CHAT_MSG = 453,
    YES_CORP_GAMES_USER_HAS_MSG = 454,
    YES_SECURE_USER_LOGIN = 460,
    YES_SECURE_IM_MSG = 461,
    YES_SECURE_CHAT_SAY_MESG = 463,
    YES_SECURE_GAMES_USER_HAS_MSG = 464,
    YES_SYMANTEC_MSGS = 500,
    YES_MOBILE_SEND_SMS_MESSAGE = 746,
    YES_MOBILE_SMS_LOGIN = 748,
    YES_MOBILE_SMS_NUMBER = 749,
    YES_ANON_LOGOFF = 802,
    YES_ANON_HAS_MSG = 806,
    YES_CLIENT_NETSTAT = 1000,
    YES_P2P_USER = 1001,
    YES_P2P_STATE = 1002,
    YES_LWM_LOGIN = 1100,
    YES_LWM_LOGOFF = 1101,
    YES_OPI_LOGIN = 1102,
    YES_OPI_LOGOFF = 1103,
    YES_OPI_IM = 1104,
    YES_USER_HAS_OPI_MESSAGE = 1105,
    YES_LWMOPI_CHECKLOGIN = 1106,
    YES_LWMOPI_STARTOPI = 1107,
    YES_LWMOPI_STOPOPI = 1108
};
```

# Status Names

This is an enumeration of the status names, as seen in the decompiled Yahoo! Messenger client, and can be found in **ymsglite.dll** (for Windows) and **libYMSG.dylib** (for MacOS)

```cpp
enum ymsg_status {
	YES_STATUS_DUPLICATE = -3,
	YES_STATUS_ERR = -1,
	YES_STATUS_OK = 0,
	YES_STATUS_NOTIFY = 1,
	YES_STATUS_NOT_AVAILABLE = 2,
	YES_STATUS_NEW_BUDDYOF = 3,
	YES_STATUS_PARTIAL_LIST = 5,
	YES_STATUS_SAVED_MESG = 6,
	YES_STATUS_BUDDYOF_DENIED = 7,
	YES_STATUS_INVALID_USER = 8,
	YES_STATUS_CHUNKING = 9,
	YES_STATUS_INVITED = 11,
	YES_STATUS_DONT_DISTURB = 12,
	YES_STATUS_DISTURB_ME = 13,
	YES_STATUS_NEW_BUDDYOF_AUTH = 15,
	YES_STATUS_WEB_MESG = 16,
	YES_STATUS_ACK = 18,
	YES_STATUS_RELOGIN = 19,
	YES_STATUS_SPECIFIC_SNDR = 22,
	YES_STATUS_INCOMP_VERSION = 24,
	YES_STATUS_REQUEST = 26,
	YES_STATUS_SMS_CARRIER = 29,
	YES_STATUS_ISGROUP_IM = 33,
	STATUS_PRELOGIN_SUCCEEDED = 100,
	STATUS_SERVE = 101,
	STATUS_FD_CONNECT_SUCCESS = 102,
	YES_STATUS_CMD_SENT_ACK = 1000,
	YES_STATUS_KNOWN_USER = 0x5A55AA56,
	YES_STATUS_UNKNOWN_USER = 0x5A55AA55
};
```

# Field Names

This is an enumeration of the field names, as seen in the decompiled Yahoo! Messenger client, and can be found in **ymsglite.dll** (for Windows) and **libYMSG.dylib** (for MacOS)

```cpp
enum ymsg_fields {
    YMSG_FLD_USER_NAME = 0,
    YMSG_FLD_CURRENT_ID = 1,
    YMSG_FLD_ACTIVE_ID = 2,
    YMSG_FLD_USER_ID = 3,
    YMSG_FLD_SENDER = 4,
    YMSG_FLD_TARGET_USER = 5,
    YMSG_FLD_PASSWORD = 6,
    YMSG_FLD_BUDDY = 7,
    YMSG_FLD_NUM_BUDDIES = 8,
    YMSG_FLD_NUM_EMAILS = 9,
    YMSG_FLD_AWAY_STATUS = 10,
    YMSG_FLD_SESSION_ID = 11,
    YMSG_FLD_IP_ADDRESS = 12,
    YMSG_FLD_FLAG = 13,
    YMSG_FLD_MSG = 14,
    YMSG_FLD_TIME = 15,
    YMSG_FLD_ERR_MSG = 16,
    YMSG_FLD_PORT = 17,
    YMSG_FLD_MAIL_SUBJECT = 18,
    YMSG_FLD_AWAY_MSG = 19,
    YMSG_FLD_URL = 20,
    YMSG_FLD_ALERT_TIME = 21,
    YMSG_FLD_NEWS = 22,
    YMSG_FLD_DEV_SPEED = 23,
    YMSG_FLD_WEB_ID = 24,
    YMSG_FLD_USER_ALERT_STATS = 25,
    YMSG_FLD_STATS_DATA = 26,
    YMSG_FLD_FILE_NAME = 27,
    YMSG_FLD_FILE_SIZE = 28,
    YMSG_FLD_FILE_DATA = 29,
    YMSG_FLD_SYMANTEC_IPADDR = 30,
    YMSG_FLD_COMMAND = 31,
    YMSG_FLD_STATUS = 32,
    YMSG_FLD_NUM_NEWS = 33,
    YMSG_FLD_NUM_MSGS = 34,
    YMSG_FLD_ITEM = 35,
    YMSG_FLD_OLD_GRP_NAME = 36,
    YMSG_FLD_NEW_GRP_NAME = 37,
    YMSG_FLD_EXPIRATION_TIME = 38,
    YMSG_FLD_NUM_PERSONAL_MSGS = 39,
    YMSG_FLD_SYS_MSG_CODE = 40,
    YMSG_FLD_MSG_NUM_DUMMY = 41,
    YMSG_FLD_FROM_EMAIL = 42,
    YMSG_FLD_FROM_NAME = 43,
    YMSG_FLD_ADD_ID = 44,
    YMSG_FLD_DELETE_ID = 45,
    YMSG_FLD_DEBUG_INFO = 46,
    YMSG_FLD_CUSTOM_DND_STATUS = 47,
    YMSG_FLD_CONTAINS_TAGS = 48,
    YMSG_FLD_APPNAME = 49,
    YMSG_FLD_INVITOR_NAME = 50,
    YMSG_FLD_NET2PHONE_CALL_LEN = 50,
    YMSG_FLD_INVITEE_NAME = 51,
    YMSG_FLD_AD_SPACE_ID = 51,
    YMSG_FLD_INVITED_USER = 52,
    YMSG_FLD_USES_IMIP_CLIENT = 52,
    YMSG_FLD_JOINED_USER = 53,
    YMSG_FLD_SHORTCUT = 53,
    YMSG_FLD_DECLINED_USER = 54,
    YMSG_FLD_FEED_VER = 54,
    YMSG_FLD_UNAVAILABLE_USER = 55,
    YMSG_FLD_LEFT_USER = 56,
    YMSG_FLD_ROOM_NAME = 57,
    YMSG_FLD_CONF_TOPIC = 58,
    YMSG_FLD_COOKIE = 59,
    YMSG_FLD_DEVICE_TYPE = 60,
    YMSG_FLD_USER_TYPE = 60,
    YMSG_FLD_WEBCAM_TOKEN = 61,
    YMSG_FLD_TIMED_P2P_CONN_FLG = 61,
    YMSG_FLD_WEBCAM_STATUS = 62,
    YMSG_FLD_IMV_ID = 63,
    YMSG_FLD_IMV_FLAG = 64,
    YMSG_FLD_BUDDY_GRP_NAME = 65,
    YMSG_FLD_ERROR_CODE = 66,
    YMSG_FLD_NEWBUDDYGRP_NAME = 67,
    YMSG_FLD_PHONE_CARRIER_CODE = 68,
    YMSG_FLD_SCREEN_NAME = 69,
    YMSG_FLD_CONVERSE_COMMAND = 70,
    YMSG_FLD_SMS_PHONE = 70,
    YMSG_FLD_CONVERSE_IDENTITY = 71,
    YMSG_FLD_CONVERSE_OTHERGUY = 72,
    YMSG_FLD_CONVERSE_TOPIC = 73,
    YMSG_FLD_CONVERSE_COMMENT = 74,
    YMSG_FLAG_CONVERSE_MAX = 75,
    YMSG_FLAG_CONVERSE_URL = 76,
    YMSG_FLAG_CONVERSE_YOURCOMMENT = 77,
    YMSG_FLD_STAT_TYPE = 78,
    YMSG_FLD_IMIP_SERVICE = 79,
    YMSG_FLD_IMIP_LOGIN = 80,
    YMSG_FLD_ALERT_TYPEID = 81,
    YMSG_FLD_ALERT_SUBTYPEID = 82,
    YMSG_FLD_ALERT_DOC_TITLE = 83,
    YMSG_FLD_ALERT_PRIO_LEVEL = 84,
    YMSG_FLD_ALERT_TYPE = 85,
    YMSG_FLD_ALERT_COUNTRY = 86,
    YMSG_FLD_BUDDY_LIST = 87,
    YMSG_FLD_IGNORE_LIST = 88,
    YMSG_FLD_IDENTITY_LIST = 89,
    YMSG_FLD_HAS_MAIL = 90,
    YMSG_FLD_CONVERSE_CMD_DECTEXT = 90,
    YMSG_FLD_ANON_NAME = 91,
    YMSG_FLD_ANON_ID = 92,
    YMSG_T_COOKIE_EXPIRE = 93,
    YMSG_FLD_CHALLENGE = 94,
    YMSG_FLD_OLD_PASSWORD = 96,
    YMSG_FLD_UTF8_FLAG = 97,
    YMSG_FLD_COUNTRY_CODE = 98,
    YMSG_FLD_COBRAND_CODE = 99,
    YMSG_FLD_DATE = 100,
    YMSG_FLD_IMV_DATA = 101,
    YMSG_FLD_WEBCAM_FARM = 102,
    YMSG_FLD_CHAT_IGNORE_USER = 103,
    YMSG_FLD_CHAT_ROOM_NAME = 104,
    YMSG_FLD_CHAT_ROOM_TOPIC = 105,
    YMSG_FLD_CHAT_ROOM_URL = 106,
    YMSG_FLD_CHAT_ROOM_PARAMETER = 107,
    YMSG_FLD_CHAT_NUM_USERS = 108,
    YMSG_FLD_CHAT_ROOM_USER_NAME = 109,
    YMSG_FLD_CHAT_ROOM_USER_AGE = 110,
    YMSG_FLD_CHAT_ROOM_USER_GENDER = 111,
    YMSG_FLD_CHAT_ROOM_USER_TIMESTAMP = 112,
    YMSG_FLD_CHAT_ROOM_USER_FLAG = 113,
    YMSG_FLD_CHAT_ERR_NO = 114,
    YMSG_FLD_CHAT_SIMILAR_ROOM = 115,
    YMSG_FLD_CHAT_EMOT_MSG = 116,
    YMSG_FLD_CHAT_MSG = 117,
    YMSG_FLD_CHAT_INVITED_USER = 118,
    YMSG_FLD_CHAT_INVITER = 119,
    YMSG_FLD_CHAT_EXTENDED_DATA_ID = 120,
    YMSG_FLD_CHAT_EXTENDED_DATA = 121,
    YMSG_FLD_CHAT_USER_SETTINGS = 122,
    YMSG_FLD_CHAT_LOGOFF_MSG = 123,
    YMSG_FLD_CHAT_MSG_TYPE = 124,
    YMSG_FLD_CHAT_FRAME_NAME = 125,
    YMSG_FLD_CHAT_FLG = 126,
    YMSG_FLD_CHAT_ROOM_TYPE = 127,
    YMSG_FLD_CHAT_ROOM_CATEGORY = 128,
    YMSG_FLD_CHAT_ROOM_SPACEID = 129,
    YMSG_FLD_CHAT_VOICE_AUTH = 130,
    YMSG_FLD_ALERT_BUTTONLABEL = 131,
    YMSG_FLD_ALERT_BUTTONLINK = 132,
    YMSG_FLD_ALERT_MIN_DIMENSION = 133,
    YMSG_FLD_BIZ_MAIL_TEXT = 134,
    YMSG_FLD_VERSION = 135,
    YMSG_FLD_COBRAND_ROOM_INFO = 136,
    YMSG_FLD_IDLE_TIME = 137,
    YMSG_FLD_NO_IDLE_TIME = 138,
    YMSG_FLD_CHAT_USER_NICKNAME = 141,
    YMSG_FLD_CHAT_USER_LOCATION = 142,
    YMSG_FLD_PING_INTERVAL = 143,
    YMSG_FLD_KEEP_ALIVE_INTERVAL = 144,
    YMSG_FLD_CPU_TYPE = 145,
    YMSG_FLD_OS_VERSION = 146,
    YMSG_FLD_TIME_ZONE = 147,
    YMSG_FLD_TIME_BIAS = 148,
    YMSG_FLD_BLINDED_USERID = 149,
    YMSG_FLD_CACHE_CRYPTO_KEY = 150,
    YMSG_FLD_LOCAL_CRYPTO_KEY = 151,
    YMSG_FLD_YPC_PREFS = 153,
    YMSG_FLD_PARENT_ID = 154,
    YMSG_FLD_MSG_NUM = 159,
    YMSG_FLD_EE_CONFIRM_DELIVERY = 160,
    YMSG_FLD_EE_SENDER = 161,
    YMSG_FLD_EE_NONCE = 162,
    YMSG_FLD_GAME_ID = 180,
    YMSG_FLD_GAME_NAME = 181,
    YMSG_FLD_GAME_DATA = 182,
    YMSG_FLD_GAME_URL = 183,
    YMSG_FLD_STATUS_DATA = 184,
    YMSG_FLD_INVISIBLE_TO = 185,
    YMSG_FLD_VISIBLE_TO = 186,
    YMSG_FLD_STATUS_LINK_TYPE = 187,
    YMSG_FLD_AVATAR_FLAG = 190,
    YMSG_FLD_AVATAR_MOOD_ID = 191,
    YMSG_FLD_ICON_CHECKSUM = 192,
    YMSG_FLD_ICON_DATA = 193,
    YMSG_FLD_SEQUENCE_NO = 194,
    YMSG_FLD_MAX_SEQUENCE_NO = 195,
    YMSG_FLD_ANTIBOT_TEXT = 196,
    YMSG_FLD_AVATAR_HASH = 197,
    YMSG_FLD_AVATAR_USER = 198,
    YMSG_FLD_WIDTH = 199,
    YMSG_FLD_HEIGHT = 200,
    YMSG_FLD_ALERT_DATA = 203,
    YMSG_FLD_AVATAR_DEFMOOD = 204,
    YMSG_FLD_AVATAR_ZOOM = 205,
    YMSG_FLD_DISPLAY_TYPE = 206,
    YMSG_FLD_BTUSER_ID = 207,
    YMSG_FLD_T_COOKIE = 208,
    YMSG_FLD_STATS_BUFFER = 211,
    YMSG_FLD_APPLY_TO_ALL = 212,
    YMSG_FLD_SHOW_MY_AVATAR_IN_FRIEND_TREE = 213,
    YMSG_FLD_GAME_PROWLER_PREF = 214,
    YMSG_FLD_VAS_USER = 215,
    YMSG_FLD_FIRSTNAME = 216,
    YMSG_FLD_YPM_KEY = 217,
    YMSG_FLD_FEATURE_ID = 221,
    YMSG_FLD_ACTION_TYPE = 222,
    YMSG_FLD_UNAUTH = 223,
    YMSG_FLD_GROUP = 224,
    YMSG_FLD_ANTIBOT_URL = 225,
    YMSG_FLD_ANTIBOT_SECRET = 226,
    YMSG_FLD_ANTIBOT_RESPONSE = 227,
    YMSG_FLD_AUDIBLE_ID = 230,
    YMSG_FLD_AUDIBLE_TEXT = 231,
    YMSG_FLD_AUDIBLE_HASH = 232,
    YMSG_FLD_IGNORED_USER = 236,
    YMSG_FLD_PROFILE_ID = 237,
    YMSG_FLD_INVISIBLE_TO_FRIEND = 238,
    YMSG_FLD_VISIBLE_TO_FRIEND = 239,
    YMSG_FLD_CONTACT_INFO = 240,
    YMSG_FLD_CLOUD_ID = 241,
    YMSG_FLD_BRANDING_ID = 242,
    YMSG_FLD_NUM_ATTRIBUTED_BUDDIES = 243,
    YMSG_FLD_CAPABILITY_MATRIX = 244,
    YMSG_FLD_OBJECT_ID = 245,
    YMSG_FLD_OBJECT_NAME = 246,
    YMSG_FLD_META_DATA = 247,
    YMSG_FLD_OBJECT_SIZE = 248,
    YMSG_FLD_TRANSFER_TYPE = 249,
    YMSG_FLD_TRANSFER_TAG = 250,
    YMSG_FLD_TOKEN = 251,
    YMSG_FLD_HASH = 252,
    YMSG_FLD_CHECKSUM = 253,
    YMSG_FLD_LASTNAME = 254,
    YMSG_FLD_DATA = 257,
    YMSG_FLD_APP_ID = 258,
    YMSG_FLD_INSTANCE_ID = 259,
    YMSG_FLD_ALERT_ID = 260,
    YMSG_FLD_OPI_STATUS = 261,
    YMSG_FLD_APP_REGISTER = 262,
    YMSG_FLD_CHECKLOGIN_STATUS = 263,
    YMSG_FLD_TARGET_GROUP = 264,
    YMSG_FLD_FT_SESSION_ID = 265,
    YMSG_FLD_TOTAL_FILE_COUNT = 266,
    YMSG_FLD_THUMBNAIL = 267,
    YMSG_FLD_FILE_INFO = 268,
    YMSG_FLD_SPAMMER_ID = 269,
    YMSG_FLD_INITIATOR = 270,
    YMSG_FLD_FT_ONE_FILE_DONE = 271,
    YMSG_FLD_XPOS = 272,
    YMSG_FLD_YPOS = 273,
    YMSG_FLD_MSG_RECORD = 274,
    YMSG_FLD_FLAG_MINGLE_USER = 275,
    YMSG_FLD_ABUSE_SIGNATURE = 276,
    YMSG_FLD_LOGIN_Y_COOKIE = 277,
    YMSG_FLD_LOGIN_T_COOKIE = 278,
    YMSG_FLD_LOGIN_CRUMB = 279,
    YMSG_FLD_BUDDY_DETAIL = 280,
    YMSG_FLD_VALID_CLIENT_COOKIES = 281,
    YMSG_FLD_NUM_LCS_BUDDIES = 282,
    YMSG_FLD_IS_RELOGIN = 283,
    YMSG_FLD_START_OF_RECORD = 300,
    YMSG_FLD_END_OF_RECORD = 301,
    YMSG_FLD_START_OF_LIST = 302,
    YMSG_FLD_END_OF_LIST = 303,
    YMSG_FLD_COUNTRYCODE = 304,
    YMSG_FLD_PSTN_DID = 305,
    YMSG_FLD_PSTN_PREMIUM_FLAG = 306,
    YMSG_FLD_CRUMB_HASH = 307,
    YMSG_FLD_LOCALE = 310,
    YMSG_FLD_PREFERENCES = 312,
    YMSG_FLD_PREF_CATEGORY = 313,
    YMSG_FLD_PREF_MASK = 314,
    YMSG_FLD_BUDDY_INFO = 315,
    YMSG_FLD_PLUGIN_INFO = 316,
    YMSG_FLD_VISIBILITY_FLAG = 317,
    YMSG_FLD_GROUPS_RECORD_LIST = 318,
    YMSG_FLD_BUDDIES_RECORD_LIST = 319,
    YMSG_FLD_IGNORED_BUDDIES_RECORD_LIST = 320,
    YMSG_FLD_PREMIUM_SMS_RATE = 321,
    YMSG_FLD_PREMIUM_SMS_BALANCE = 322,
    YMSG_FLD_PREMIUM_SMS_SYMBOL = 323,
    YMSG_FLD_PREMIUM_SMS_SYMBOL_POS = 324,
    YMSG_FLD_PREMIUM_SMS_MAX_MSGS = 325,
    YMSG_FLD_NETSTAT_MSG = 1000,
    YMSG_FLD_SERVER_TYPE = 1001,
    YMSG_FLD_TRY_P2P = 1002,
    YMSG_FLD_P2P_CONN_STATE = 1003,
    YMSG_FLD_INTERNET_CONN_TYPE = 1004,
    YMSG_NEED_CMD_RETURN = 1005
};
```
