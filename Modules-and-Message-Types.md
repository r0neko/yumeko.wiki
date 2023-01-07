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

Basically, these "modules" have some "observers" that allow to "watch" the client for specific Message Types and act accordingly. /
The following sections will describe the modules and the according message types registered within the module.

# Alerts Module (com.yahoo.ymsg.alerts)
This module handles alerts for mails, news.

## ReceivePersonalsAlert (0x0E)
Accepted Statuses - **SERVER_ACK** (1)

## ReceiveAlert (0xE2)
Accepted Statuses - **SERVER_ACK** (1)

## ReceiveNewsAlert (0x12C)
Accepted Statuses - **SERVER_ACK** (1)

## ReceiveAuctionAlert (0x3C)
Accepted Statuses - **SERVER_ACK** (1)

## ReceiveMailAlert (0x0B)
Accepted Statuses - **SERVER_ACK** (1) \
This shows an alert box when you receive mail messages, showing how many you got. \ 

Fields:
* 9: NUMBER_OF_RECEIVED_MAILS

## ReceiveCalendarAlert (0x0D)
Accepted Statuses - **SERVER_ACK** (1)
