## FAQ
- Q: Why an EXE file? I don't like that!
- A: So that it's accessible for most ppl, even those without python knowledge.

&nbsp;

- Q: Why is the EXE so big? It looks suspicious!
- A: Because pyinstaller has to bundle all dependencies to the EXE file.

&nbsp;

- Q: Why does it require Admin rights? It looks even more suspicious!
- A: Because the LUA files saved in the default directory (`\Program Files\Ascension Launcher\`) can be updated only with admin rights. Without giving this app admin rights as well, we wouldn't be able to update the LUA files.

&nbsp;

- Q: Windows defender says it protected my PC / My Antivirus moved the file to quarantine! I knew it!
- A: Windows defender will flag all unsigned apps. To get the app signed requires a form of approval, which you have to request. It takes time and costs money (there is a free version but each code change would have to be approved again an again, and we would wait again and again). Antivirus software works similarly. Also, since we have a single EXE, the compiler has to include all the dependencies (ie modules / libraries like the re module used for regex) into the single file and WD / Antivirus don't like that because viruses / malware do the same. However, you can see 99% of the code here on GitHub so those who can read python can confirm there's nothing nefarious going on here. (The last 1% is explained in the point below)

To allow this file in Windows Defender, do this:<br>
![windows-defender_updated](https://github.com/user-attachments/assets/f8a023cd-5a8e-4202-9df8-b07889711eb6)

If an Antivirus blocks the file, put whitelist the folder you saved the EXE to, eg:<br>
![image](https://github.com/user-attachments/assets/17e55557-479a-4574-9664-de7ba3ab3f19)<br>
![image](https://github.com/user-attachments/assets/bcbf156d-8f6e-47ed-88d5-d60f20dcdbfc)


&nbsp;

- Q: The app works but I don't upload anything despite doing a scan and/or when it downloads the ingame TSM tooltip still shows the same old dates. What's going on?
- A: We encountered this exact thing where the user had two Ascension directories for some reason, each contained its own WTF folder. He selected the one which was not used. Make sure to select the correct WTF folder - to know which is correct, do a TSM scan, close Ascension, find 'TradeSkillMaster_AuctionDB.lua' in '.\WTF\Account\MORTIFICATOR\SavedVariables' folder and check when it was last modified - it should be the exact time you closed down Ascension. If it's not and the modified date is older / ancient, that WTF folder is not being used and you have to find the correct one. You can find the install location in the Ascension launcher - Settings (cogwheel in the top right) - Game Client Installation Directory.

&nbsp;

- Q: Can I run it using Python instead of the EXE?
- A: Unfortunately no. There are crucial files missing from the repo, like server endpoints, hash-salting mechanism, achievements etc.

&nbsp;

- Q: The code did not find the WTF folder, then asked me to find it myself.
- A: The code will look at the default install location as well as other frequently used. If you used another install loc, you have to find it and select the WTF folder like so:<br>
![folder_select](https://github.com/user-attachments/assets/de21a600-1f00-4c40-b91c-47f4f9e53a10)


&nbsp;

- Q: What data gets sent to the DB?
- A: Hashed account name and TSM scan (item) data. Nothing else.

&nbsp;

- Q: Are multiple accounts supported?
- A: Yes. The code will only upload the latest data per realm regardless of account.

&nbsp;

- Q: Why a scheduled task and not a shortcut in the Startup folder? That would be easier...
- A: We tried, however since the app has to run as admin, it will not be launched on startup via a shortcut, hence a scheduled task.

&nbsp;

- Q: What if I reinstal Ascension to other location, mess with Ascension folder structure, change my mind about running on startup etc?
- A: Just delete `update_times.json`. That will re-trigger the initial setup.

&nbsp;

- Q: What if I want delete the startup task manually without deleting `update_times.json`?
- A: Start - find Task Scheduler (or Win+R - taskschd.msc) - select "Ascension TSM Data Sharing App" and click Delete:<br>
![task_scheduler_delete](https://github.com/user-attachments/assets/808d2d56-e5b5-49a6-a800-2dd1123e6dbb)<br>
Or go to Discord, there's a pinned message with a BAT that will do this step automatically. (thx Entity)

&nbsp;

- Q: How do I know which version of the app I have?
- A: Hover over the exe. Or right click it and select Properties and then check the metadata in the Details tab. Or just check the log files - the naming convention is `ascension_tsm_data_sharing_app_v{VERSION}_{YEARMONTHDAY_HOURMINUTESECOND}.log`

&nbsp;

- Q: Why not put the version in the name of the exe?
- A: Due to the scheduled task. Once upgraded, the file name in the task scheduler would still point to the old file, so you would have to re-trigger the initial setup.

&nbsp;

- Q: How do I know there is a new release? Do I have to keep checking github?
- A: No you don't. There is an auto-updater now, so when a new version is released, the app will let you know directly in the console as well as with a windows' toast notification (make sure they are enabled: Start - Notifications & Actions - Notifications - Enable), you accept the update and it will update itself. Or if you prefer automatic updates, the app will update itself even without your input!<br>

&nbsp;

- Q: The app crashed on me / apparently doesn't work as intended. What should I do?
- A: Definitely report it. Create an issue here, if you have a github account, or alternatively you can try [SzylerAddons Discord](https://discord.gg/uTxuDvuHcn) --> Other DEVs Addons (N-Z) --> #tsm-data-sharing. Either way, describe the issue in detail and include logs. For questions head to Discord.

&nbsp;

- Q: How do I get my Discord User ID?
- A: First you need to enable developer mode (as per screenshots below - User Settings - Advanced - Developer Mode), then you right click on your name / avatar and click "Copy User ID".<br>
![discord_user_settings](https://github.com/user-attachments/assets/3411b1bc-dac7-4165-b4f1-3da530b2092b)
![discord_developer_mode](https://github.com/user-attachments/assets/61cfca4b-ceb6-482d-8e30-cdade377741e)
![discord_copy_user_id](https://github.com/user-attachments/assets/f3f1d500-9f76-4747-bcb0-59130284f69c)

&nbsp;

- Q: I gave my Discord User ID but the tags annoy me. How do i remove it?
- A: Open up discord_id_username.json and put null as your discord_user_id, eg:
```
FROM:
{
    "YOUR_ACCOUNT_NAME": {
        "discord_user_id": "123456789012345678",
        "nickname": "your_nick"
    }
}

TO:
{
    "YOUR_ACCOUNT_NAME": {
        "discord_user_id": null,
        "nickname": "your_nick"
    }
}
```

&nbsp;

- Q: When I upload, it says it updated only a handful of items, even though I scanned the whole AH, why?
- A: It usually happens when you take a long time between finishing the scan and /reloading. In the meanwhile someone updates before you, so once you get around to it, your data is mostly no longer up-to-date.

&nbsp;

- Q: Will this support Linux?
- A: Not sure. I'm losing interested in Ascension atm. If there's enough demand, I'll consider it.

&nbsp;

- Q: I want to add another WTF path for PTR. Is there a way to retrigger the folder selection?
- A: Not until I force myself to make a GUI. Until then, you can still do it manually. Find the PTR WTF folder and copy the path in update_times.json as such:
```
FROM:
{
    "wtf_path": [
        "C:/Program Files/Ascension Launcher/resources/client/WTF"
    ],
    ...
***

}

TO:
{
    "wtf_path": [
        "C:/Program Files/Ascension Launcher/resources/client/WTF",
        "C:/Program Files/Ascension Launcher/resources/ascension_ptr/WTF"
    ],
    ...
}
```
**Each path should be on its own row enclosed in double qoutes. Use comma to separate the paths. Make sure you use forward slashes: '/'.**