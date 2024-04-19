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

and click on the image with corresponding ID value (it's "**58**" in our example):

![Screenshot_20240419_050347](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/b51911a0-1974-4e82-a18b-bf4921244924)

Scroll down the page and check the image persistence in the "**Info**" tab:

![Screenshot_20240419_050607](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/54bf133f-9de8-4863-97f2-777f009dfb92)

To make image persistent one needs to click on the blue button with 3 vertical dots and select "**Persistent**" item in the drop-down menu:

![Screenshot_20240419_050816](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/c23a5dea-a223-4772-8d6d-b0c43e1bd850)

Press "**Accept**" button on popped up message asking for your confirmation if you want proceed.


### Step 3. Instantiate new SR

Now one needs to instantiate new SR from the corresponding VM template as shown on the picture below:

![Screenshot_20240419_051159](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/3b4b2325-22be-44df-aaf9-e355d1ba6327)

Set values for instantiating SR according to your needs and press "**Next**" button:

![Screenshot_20240419_062334](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/a1ec2e55-bff9-42ec-9ccf-647cc80c1226)

As soon as you are done with SR settings press "**Finish**" button:

![Screenshot_20240419_051754](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/bc46fc83-dcf0-4df6-9e45-4f1d49057340)

After that you will be redirected to SRs menu automatically.


### Step 4. Make required changes on SR disk and save them

As soon as SR booted one needs to log into it and perform required step on SR OS image (e.g. update installed packages).

To save changes made on persistent SR disk it's enough to shutdown the SR gracefully:

![Screenshot_20240419_061321](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/b05522c8-91da-4b55-93e7-013363e09fab)

Press "**Accept**" button on popped up message asking for your confirmation if you want proceed.

Wait till the SR reaches the status "**DONE**" and the image the status "**READY**".


### Step 5. Make the image non-persistent

Go to "**Storage**" -> "**Images**" menu as during Step 2, select corresponding image just updated and click on "**Non-persistent**" item in the drop-down menu:

![Screenshot_20240419_053601](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/640bf083-83c6-48f1-bc45-4aa077743f2d)

Press "**Accept**" button on popped up message asking for your confirmation if you want proceed.

Now the SR template is based on updated image and can be used by users.


## Solution 2: Updating SR template image by creating the new SR template and image

That solution applies for scenario when one needs to update the SR template image which is already in use, i.e. the image has status "**USED**".

### Step 1: Create new SR template and corresponding image from the SR template whose image needs to be updated

For that purpose one needs to open FireEdge Sunstone menu and go to "**Templates**" -> "**SR templates**" as shown on the picture below (``test-sr-image-update`` template is used in that article as an example):

![Screenshot_20240415_160129](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/84ecd2f0-48fb-44f5-96fa-92e5098120c6)

Click on required template within the list:

![Screenshot_20240419_044749](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/6b468800-5382-4a10-a4bf-dccdddbbcf03)

Instantiate new SR from the corresponding SR template as shown on the picture below:

![Screenshot_20240419_051159](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/3b4b2325-22be-44df-aaf9-e355d1ba6327)

Set values for instantiating SR according to your needs, switch on "**Instantiate as persistent**" option and press "**Next**" button:

![Screenshot_20240419_055511](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/99e9f063-e77e-442a-8dca-0d3285ba01e4)

As soon as you are done with SR settings press "**Finish**" button:

![Screenshot_20240419_060006](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/b81394c9-e5ff-4350-a5cf-9a0e2090e296)

After that you will be redirected to SRs menu automatically.


### Step 2. Make required changes on SR disk and save them

As soon as SR booted one needs to log into it and perform required step on SR OS image (e.g. update installed packages).

To save changes made on persistent SR disk it's enough to shutdown the SR gracefully:

![Screenshot_20240419_061321](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/b05522c8-91da-4b55-93e7-013363e09fab)

Press "**Accept**" button on popped up message asking for your confirmation if you want proceed.

Wait till the SR reaches the status "**DONE**" and the image the status "**READY**".

 
### Step 3. Make the image non-persistent

Go to "**Storage**" -> "**Images**" menu as during Step 2, select corresponding image just updated and click on "**Non persistent**" item in the drop-down menu:

![Screenshot_20240419_053601](https://github.com/SovereignEdgeEU-COGNIT/serverless-runtime/assets/148052264/640bf083-83c6-48f1-bc45-4aa077743f2d)

Press "**Accept**" button on popped up message asking for your confirmation if you want proceed.

One can go to "**Templates**" -> "**VM Templates**" menu and check if the new SR template was created.

Now users should use new SR template with updated OS image.