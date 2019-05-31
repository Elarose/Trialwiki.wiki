# This table contains player account information


| Field  |
| ------------- |
| [Name](#name)  |
| [Password](#password)  |
| [CreationDate](#creationdate)  |
| [LastLogin](#lastlogin)  |
| [Realm](#realm)  |
| [PrivLevel](#privlevel)  |
| [Status](#status)  |
| [Mail](#mail)  |
| [LastLoginIP](#lastloginip)  |
| [LastClientVersion](#lastclientversion)  |
| [Language](#language)  |
| [IsMuted](#ismuted)  |
| [LastTimeRowUpdated](#lasttimerowupdated)  |
| [Account_ID](#account_id)  |

# Name 
The account login name 
# Password
The account login password encoded in MD5
# CreationDate
The date and time the account was created
# LastLogin
The date and time the account was last logged onto
# Realm
The realm faction of the account


| Realm#  | Faction |
| ------------- | ----------- |
| 1 | Albion |
| 2 | Midgard |
| 3 | Hibernia |

# PrivLevel
The account privilege level.


| Id#  | Privilege |
| ------------- | ----------- |
| 1 | Player |
| 2 | GM |
| 3 | Admin |

# Status
The status of this account TODO

# Mail
The account email address TODO

# LastLoginIP
The IP the account was last logged in from

# LastClientVersion
The last client version used to login to this account
# Language
The player language for this account
# IsMuted
The mute setting for this account which flags if the player can talk in public channels

| Id#  | Status |
| ---- | ------ |
| 0 | Unmuted |
| 1 | Muted  |

# LastTimeRowUpdated
The last time this database row was updated
# Account_ID
Auto generated number? TODO