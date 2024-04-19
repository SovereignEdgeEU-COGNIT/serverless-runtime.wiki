It's recommended to keep SR images which users' SR instantiated from up to date. There are two possible ways to do that in case of non-persistent images: either keep the same SR template (Solution 1) or create a new one (Solution 2).

## Solution 1: Updating SR template image keeping the same SR template

That solution is valid only if there are no SRs using the image, i.e. the image status is "**READY**".

### Step 1: Check image ID which SR template based on and what needs to be updated.

For that purpose one needs to open FireEdge Sunstone menu and go to "**Templates**" -> "**VM templates**" as shown on the picture below (``test-sr-image-update`` template is used in that article as an example):

![Screenshot_20240415_160129](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/84ecd2f0-48fb-44f5-96fa-92e5098120c6)

Click on required template within the list:

![Screenshot_20240419_044749](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/6b468800-5382-4a10-a4bf-dccdddbbcf03)

Press "**Template**" tab:

![Screenshot_20240419_045239](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/a8ff065d-a8ef-41be-a5c1-80699d5e2f2c)

and scroll down to the DISK attribute and noticed **IMAGE_ID** value (it's "**58**" in our example).


### Step 2. Make image persistent

Go to "**Storage**" -> "**Images**

![Screenshot_20240418_161601](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/fc0a1d5e-7d84-4180-8278-dd9fcc62035f)

and click on the image with corresponding IMAGE_ID value (it's "**58**" in our example):

![Screenshot_20240418_162214](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/e02513b1-bff0-4b72-89a6-a1e07f650523)

Scroll down the page and check the image persistence in the "**Info**" tab:

![Screenshot_20240418_162706](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/bdc9ce69-6286-4b2e-a27c-a5319eb3b10a)


To make image persistent one needs to click on the blue button with 3 vertical dots and select "**Persistent**" item in the drop-down menu:

![Screenshot_20240418_163054](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/3393bc02-fc74-46c3-944d-1288acd6c232)

Press "**Accept**" button on popped up message asking for your confirmation if you want proceed.


### Step 3. Instantiate new SR

Now one needs to instantiate new SR from the corresponding VM template as shown on the picture below:

![Screenshot_20240418_163549](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/8ccdf452-01d8-4dd4-a5d5-2a2b95059e94)

Set values for instantiating SR according to your needs and press "Next" button:

![Screenshot_20240419_042931](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/0af7374f-ccc6-4666-b778-3faf29d36b63)

As soon as you are done with SR settings press "**Finish**" button:

![Screenshot_20240419_043305](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/39ac4887-17b3-42dd-9595-4c20ca1baf56)

After that you will be redirected to SRs menu automatically.


### Step 4. Make required changes on SR disk and save them

As soon as SR booted one needs to log into it and perform required step on SR OS image (e.g. update installed packages).

To save changes made on persistent SR disk it's enough to shutdown the SR gracefully:

Screenshot_20240129_170219_SR_terminate_highlighted.png

Press "Accept" button on popped up message asking for your confirmation if you want proceed.

Wait till the SR reaches the status "DONE" and the image the status "READY".

 
Step 5. Make the image non-persistent

Go to "Storage" -> "Images" menu as during Step 2, select corresponding image just updated and click on "Non persistent" item in the drop-down menu:

Screenshot_20240129_171832_make_image_non-persistent_highlighted.png

Press "Accept" button on popped up message asking for your confirmation if you want proceed.

Now the SR template is based on updated image and can be used by users.
Solution 2: Updating SR template image by creating the new SR template and image

That solution applies for scenario when one needs to update the SR template image which is already in use, i.e. the image has status "USED".
Step 1: Create new SR template and corresponding im

age from the SR template whose image needs to be updated

For that purpose one needs to open FireEdge Sunstone menu and go to "Templates" -> "SR templates" as shown on the picture below (Alpine Linux 3.17 template downloaded from the OpenNebula Marketplace is used in that article as an example):

Screenshot_20240129_150057_vm_template.png

Click on required template within the list:

Screenshot_20240129_150535_select_vm_template.png

Instantiate new SR from the corresponding SR template as shown on the picture below:

Screenshot_20240129_163958_SR_Template_instantiate.png

Set values for instantiating SR according to your needs, switch on "Instantiate as persistent" option and press "Next" button:

Screenshot_20240129_164335_SR_instantiate_menu_instantiate-as-persistent_highlighted.png

As soon as you are done with SR settings press "Finish" button:

Screenshot_20240129_164847_SR_instantiate_menu_finish_highlighted.png

After that you will be redirected to SRs menu automatically.

 
Step 2. Make required changes on SR disk and save them


As soon as SR booted one needs to log into it and perform required step on SR OS image (e.g. update installed packages).

To save changes made on persistent SR disk it's enough to shutdown the SR gracefully:

Screenshot_20240129_170219_SR_terminate_highlighted.png

Press "Accept" button on popped up message asking for your confirmation if you want proceed.

Wait till the SR reaches the status "DONE" and the image the status "READY".

 
Step 3. Make the image non-persistent

Go to "Storage" -> "Images" menu as during Step 2, select corresponding image just updated and click on "Non persistent" item in the drop-down menu:

Screenshot_20240129_171832_make_image_non-persistent_highlighted.png

Press "Accept" button on popped up message asking for your confirmation if you want proceed.

One can go to "Templates" -> "SR Templates" menu and check if the new SR template was created.

Now users should use new SR template with updated OS image.