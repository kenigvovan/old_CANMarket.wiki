There are two types of trade blocks available: onchest market block and stall

<details> 
<summary>onchest</summary>

<img src="https://github.com/kenigvovan/CANMarket/assets/37613808/72c869c9-c097-4c38-a26c-107f2381ea90.png"  width="600" height="300">
</details> 

<details> 
<summary>stall</summary>

<img src="https://github-production-user-asset-6210df.s3.amazonaws.com/37613808/258649428-4cd06a51-674a-40e9-98fc-2872af5771c7.png"  width="600" height="300">
</details> 

When you open onchest trade block GUI(right mouse click on block) you'll see price and goods slots. If you're owner of the onchest trade block
then price slots will be green for you othewise brown.
<details> 
<summary>owner</summary>

<img src="https://github.com/kenigvovan/CANMarket/assets/37613808/44ac549d-a0a5-48a0-87ae-9ef447680a84.png"  width="600" height="300">

</details> 

<details> 
<summary>customer</summary>

<img src="https://github.com/kenigvovan/CANMarket/assets/37613808/84f02a10-be2a-459e-85ef-de09393df700.png"  width="600" height="300">

</details>

# Set onchest trade block | slots content
Only owner of the trade block can set content of it's slot. To set content of the slot you need to have item/block you want to "clone" into
the slote with left click on the slot. If you click with right mouse button on the slot it will divide it's stacksize by 2.
If you click on slot with left mouse button it will empty it. 

Items/blocks in prices/goods slots are only "clones" and cannot be taken from it as normal once.
This slots also can contain food, which shouldn't rot, but because of the temperature around Fresh time can vary.
By default trade block should accept food with fresh time which is more than half of the maximum fresh time. You can change
PERISH_DIVIDER if you want to customize it, by default it has value 2. With value 4 it will accept with 25% of maximum fresh time or more.
Food which is stored in chest under the onchest trade block is not affected and will spoil in normal rate.

To set onchest trade block you just need chest and onchest trade block. Place trade block on the chest and it should work. If you use trunk then place
trade block on the left side of the trunk.
When you set content of the slots and placed goods in the chest under trade block you should see stocks numbers insted of zeroes on the right
of slots(as it's shown under owner/customer spoilers screenshots)
The chest under onchest block is not protected by in any way by mod. You need to reinforce and lock it or place it in a claim. Other players can open 
trade block GUI and buy even if use flag is not on for everyone in claim.

# Click to buy
With right click on Goods slots content you'll buy it. Trade block will search your inventory for price items/blocks and take it from you
and give you bought item to you. If you hold item in mouse slot, which is the same as in goods slot you clicked on, bought item will be first
placed in mouse slot if itemstack is not full, otherwise it will be placed in other slot of you inventory. If the mouse slot contains some different item/block then no trade will be made.
No wait time, no confirmation after right click on the goods slots. After the trade price item/block will be placed in the chest.

# Stall
Unlike onchest block stall has more slots for trades and can offer 2 slots for price(onchest has 1 for price and 1 for goods).
The way of setting content of slots is the same as for onchest block.

# Setup stall and warehouse
You need to craft warehouse, stall, warehouse book.

<details> 
<summary>Sign warehouse book in warehouse using button in it's GUI </summary>

<img src="https://github.com/kenigvovan/CANMarket/assets/37613808/17899109-eeaf-42b0-ae1d-8903f48972ae.png"  width="600" height="300">

</details>

Near placed warehouse you can set chest which will be used to contain goods/payments. By default warehouse will search in 3 block radius around it
(change SEARCH_CONTAINER_RADIUS if you make it different).
Now you can place the stall in some radius from warehouse, by default it is 10 (SEARCH_WAREHOUE_DISTANCE to change).
After that unlike onchest block which will set it's owner the player, who placed it, in stall you need to place warehouse in left bottom slot to become
it's owner.

<details> 
<summary>Set owner of the stall</summary>

<img src="https://github.com/kenigvovan/CANMarket/assets/37613808/e05cb68d-f697-45fc-b4db-e748e67f2a29.png"  width="600" height="300">
<img src="https://github.com/kenigvovan/CANMarket/assets/37613808/7b4e03d1-c5a3-45f9-b083-fa58d0d4885c.png"  width="600" height="300">

</details>

# Config values
PERISH_DIVIDER   - change a bottom border for perish items, 2 - only >= 50% of max duration time will be used by trade block in trades, 4 - >=25% ...<br>
MESHES_RENDER_DISTANCE - by default is 15, on which distance models on onchest trade blocks will be rendered<br>
SEARCH_CONTAINER_RADIUS - default is 3, radius in which warehouse will search for containers<br>
SEARCH_WAREHOUE_DISTANCE - default is 10, radius in which stalll can work with warehouse it is sign with<br>
IGNORED_STACK_ATTRIBTES_LIST - ignored attributes won't be checked on items<br>

# Admin commands(Require Privilege.controlserver to use)
Look at trade block and use commands below

canmarket 
     + cn PlayerName - to change owner of the trade block, can be used name of non-existent<br>
     + si on/off     - to set infinite stocks on/off. If "on" goods won't be taken from chest and be just spawn(for admin shop)<br>
     + sp on/off     - if "off" payment taken from player won't be stored in chest(for admin shop not to fill chests)<br>
     + as on/off     - won't let anyone to change slots content and set owner name to selected in lang file under "gui-adminshop-name",<br>
                       primaly added for admins who also play on their server, but canmarket cn Admin will make the same<br>






Need to be done:

* limits for buy/sell for every set trade
* select price item by id/code input
* timer after which trade block is closed

