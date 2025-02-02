Recently, we have had a few reports of users seeing the following message:

![](https://i.imgur.com/seoYVDs.png)

Here are some manual instructions to get the code running from GitHub:

## Note that Google has updated the Google Apps Script IDE! Here are the instructions for the new editor (Legacy editor instructions below):

1. Go to Google Drive
2. Click "New" > "More" > "Connect more apps"

![](https://i.imgur.com/SfsJFta.png)

3. Find and install "Google Apps Script"
4. Go back to Google Drive and click "New" > "More" > "Google Apps Script"
5. Now make sure you have the GitHub repo open in a separate window/tab
6. For each `.gs` file you'll want to do the following:
    1. Click the "+" button in the Files section. The select "Script"

    ![](https://i.imgur.com/YlSF7NK.png)
8. Add the needed services by clicking the "+" icon next to services (add "Google Calendar API" and "Tasks API" WITHOUT changing the Identifier box)

   ![](https://i.imgur.com/yoAvDr9.png)

9. You should be all set up! Open back up the `Code.gs` file and Click "Run" > "Run Function" > "Install"

   ![](https://i.imgur.com/7QktuS0.png)