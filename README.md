
# zyrx-notify

A modern, lightweight and fully customizable notification system for FiveM.

Supports:

- QB-Core
- Qbox
- ESX
- Custom Frameworks

---

# Installation

1. Place the resource inside your resources folder.

2. Rename the folder to:

```
zyrx-notify
```

3. Add the resource to your server.cfg

```
ensure zyrx-notify
```

4. Configure your preferred framework inside:

```
config.lua
```

Example:

```lua
Config.Framework = "qb"      -- qb
Config.Framework = "esx"     -- esx
Config.Framework = "qbx"     -- qbx
Config.Framework = "custom"  -- custom
```

Restart your server.

---

# Export Usage

Basic Notification

```lua
exports['zyrx-notify']:Notify({
    title = "Garage",
    description = "Vehicle Stored Successfully",
    type = "success",
    duration = 5000
})
```

Complete Example

```lua
exports['zyrx-notify']:Notify({
    title = "Police",
    description = "Backup Requested",
    type = "info",
    duration = 7000,
    icon = "shield"
})
```

Legacy Support

```lua
exports['zyrx-notify']:Alert(
    "SUCCESS",
    "Vehicle Stored!",
    5000,
    "success"
)
```

---

# Notification Types

Available notification types:

```
success
error
warning
info
primary
phone
bank
police
ambulance
admin
money
vehicle
item
weapon
system
```

---

# Framework Installation

## QB-Core

Open:

```
qb-core/client/functions.lua
```

Find:

```lua
function QBCore.Functions.Notify(text, texttype, length, icon)
```

Replace the entire function with:

```lua
function QBCore.Functions.Notify(text, texttype, length, icon)
    exports['zyrx-notify']:Notify({
        description = text,
        type = texttype or "info",
        duration = length or 5000
    })
end
```

Done.

Every QB notification will now automatically use zyrx-notify.

---

## ESX

Open:

```
es_extended/client/functions.lua
```

Find:

```lua
ESX.ShowNotification
```

Replace it with:

```lua
function ESX.ShowNotification(message, notifyType, length)
    exports['zyrx-notify']:Notify({
        description = message,
        type = notifyType or "info",
        duration = length or 5000
    })
end
```

Done.

Every ESX notification now uses zyrx-notify.

---

## QBOX

Open:

```
qbx_core/client/functions.lua
```

Replace:

```lua
QBX.Functions.Notify(...)
```

with

```lua
function QBX.Functions.Notify(message, notifyType, length)
    exports['zyrx-notify']:Notify({
        description = message,
        type = notifyType or "info",
        duration = length or 5000
    })
end
```

Done.

All QBX notifications now use zyrx-notify.

---

# Custom Framework

Example

```lua
exports['zyrx-notify']:Notify({
    title = "Notification",
    description = "Hello World!",
    type = "success",
    duration = 5000
})
```

---

# Trigger Events

Server

```lua
TriggerClientEvent(
    "zyrx-notify:client:Notify",
    source,
    {
        title = "Bank",
        description = "Money Deposited",
        type = "success",
        duration = 5000
    }
)
```

Client

```lua
TriggerEvent(
    "zyrx-notify:client:Notify",
    {
        title = "Garage",
        description = "Vehicle Stored",
        type = "success",
        duration = 5000
    }
)
```

Legacy Event

```lua
TriggerEvent(
    "zyrx-notify:Alert",
    "SUCCESS",
    "Vehicle Stored",
    5000,
    "success"
)
```

---

# Configuration

Everything can be configured inside:

```
config.lua
```

Example options:

```lua
Config.Position = "top-right"

Config.DefaultDuration = 5000

Config.Sound = true

Config.MaxNotifications = 5

Config.Theme = "modern"

Config.Framework = "auto"

Config.UseBlur = true

Config.ProgressBar = true

Config.StackNotifications = true
```

---

# Features

✔ Modern UI

✔ Smooth Animations

✔ SVG Icons

✔ Glassmorphism Design

✔ Queue System

✔ Notification Stacking

✔ Progress Bar

✔ Sounds

✔ Multiple Notification Types

✔ Fully Configurable

✔ Framework Auto Detection

✔ Legacy Export Support

✔ Optimized (0.00ms Idle)

---

# Support

If you encounter any issues, make sure:

- The folder is named **zyrx-notify**
- The resource is started before dependent resources
- Your framework is correctly selected in **config.lua**

---

# Credits

Resource Name

```
zyrx-notify
```

Created by

```
Zyrex Scripts
```








https://media.discordapp.net/attachments/1215666004609470547/1526111145407025213/content.png?ex=6a5726c2&is=6a55d542&hm=377dd01b4a1173f5857dae8cae6dcc637a16c36c7a1993384c933a3e277ff581&=&format=webp&quality=lossless&width=525&height=350
