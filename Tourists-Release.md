
![2024-01-27_02 30 50](https://github.com/Quackers29/CC-Towns/assets/11053436/2ef196bc-f92a-4671-bc4e-541f7292f51c)


# Overview

![2024-01-26_17 39 02](https://github.com/Quackers29/CC-Towns/assets/11053436/f1cc72f8-cf81-4d7d-8ddd-8f3f853a69c7)

* Chat messages from transporting Tourists to a town,
* History tab shows visitor list and time,
* Payment displayed in green for transport,
* Reward displayed in yellow for reaching milestones

# User Guide

## Follow standard installation guide to get a town placed:
https://github.com/Quackers29/CC-Towns/wiki/Installation-&-Setup

## Tourist tab on the Town home screen: 
* displays Settings, 
* Input Tourists Now, 
* Input Town's own Tourist Now 
* and Visitor History
![2024-01-26_17 25 17](https://github.com/Quackers29/CC-Towns/assets/11053436/65d7a8a0-9480-4f68-a8ec-cfaa9cf2b914)


## Tourists settings:
* Yellow/Grey toggle buttons to Auto Input/Output tourists, 
* Green buttons to set the position of Tourist IN/OUT
![2024-01-27_01 17 35](https://github.com/Quackers29/CC-Towns/assets/11053436/c55ca699-ec22-41b1-9c6e-47c6ccb4eed3)


## Tourist IN/OUT position
* Use on screen buttons to adjust X,Y,Z position identified with markers
![2024-01-26_17 33 00](https://github.com/Quackers29/CC-Towns/assets/11053436/13d41717-1b84-434d-b893-e7a271236f34)


## Resources IN/OUT 
* Toggle the output of items stored in the town and toggle "C" for continuous output toggled items (when available)
* Set the IN/OUT under Settings
![2024-01-27_01 15 55](https://github.com/Quackers29/CC-Towns/assets/11053436/75a64c32-9b8d-4e98-858b-55125777bb01)

## Review Admin Settings
* `edit AdminSettings.lua` to open the admin settings from any town computer (more info here https://github.com/Quackers29/CC-Towns/wiki/Settings), Check main Tourist related settings:

* "genCostEnabled": false, -- enable genCosts removed from the town per tourist generated
* "dropReward": false, -- drop the items at the tourist input location or store in the town
* "payEnabled": true, -- enable payment from tourists
* "payMinDist": 50, -- minimum distance tourist must travel before paying
* "payDistPerItem": 10, -- tourists pay distance per payment item
* "payItem": "minecraft:emerald", -- item used for tourists to pay for trip
* "milestonesEnabled": true, -- enable milestones
* "milestones": { -- "<Distance>" : [{ "item": <item>, "quantity": <quantity>, "weight": <weight (higher = more likely)> }]
* "50": [{ "item": "minecraft:cooked_beef", "quantity": 1 , "weight": 10 }],



## Transport Tourists

* Save settings and reboot towns, 'Command reboot' to reboot all towns

* Now start getting rewards for transporting tourists... by any means!
