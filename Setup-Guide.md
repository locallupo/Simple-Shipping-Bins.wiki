# **Installation**

The mod can be downloaded for free from Curseforge
It is currently available for Forge for the game version 1.20.1


# **Config**

The file can be found in the config folder of the Modded instance:

![image](https://github.com/user-attachments/assets/3f45d174-ae76-4608-9cfd-bbf7b4f752f1)



![image](https://github.com/user-attachments/assets/3daf7814-9219-40a7-b981-c135821f6720)



### **Changing Currency**

![image](https://github.com/user-attachments/assets/5dae87f9-ae79-4bee-b105-0273b0aff564)

To change the currency given by sold items, simply change the value inside of the quotation marks.

![image](https://github.com/user-attachments/assets/a0ed663e-3b26-4f61-b646-f9a07327d60d)

There are two parts to change. If you are using a vanilla item, keep "minecraft:" and replace the second part with the namespace of the item.
For example, if you want your currency to be Gold Ingots, change it to "minecraft:gold_ingot"

![image](https://github.com/user-attachments/assets/65c9d752-cfb9-4d70-8ce5-0edf3720e8fd)

To find the identifier for modded currencies, such as if coins are being used, use the /give command to find the name of the item. The identifier is usually some variation of the name of the mod.

![2025-02-19_17 15 39](https://github.com/user-attachments/assets/6ec17a48-65f5-42bb-83a2-67a73857da4a)

In this case, the identifier is simple_shipping_bins:



***


### **Changing Multipliers**

![image](https://github.com/user-attachments/assets/2e133996-abe0-4764-9a20-970fac65795a)

The sell value of every item is controlled by Minecraft's built in item rarities. Common items sell for 1 emerald, uncommon for 2, rare for 3 and epic for 4 - all as the default mod values.

Each of these can be changed, however they should only be set to whole number values, despite the ability to set them as float values. (The multiplier value for each rarity is how many items of the set currency should be given when the item is sold - not how many times more compared to common)
If you want epic items to sell for 50 emeralds, set the multiplier to 50.0