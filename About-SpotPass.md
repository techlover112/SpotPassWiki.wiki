## Nintendo's Version
SpotPass was a service that allowed 3DS and Wii U consoles to exchange data with Nintendo in the background. It could also do this in Sleep Mode (on 3DS) or Standby Mode (on Wii U). Data transmission was automatic, and user input was only needed to set display preferences and select which services would use SpotPass (though some could never be fully disabled by the user). Examples include HOME Menu Notifications, Nintendo eShop background music updates, and various game-specific services, like Splatoon tournament updates. Additionally, any optional "gameplay and usage data" that users consented to giving Nintendo was uploaded via SpotPas. As far as they were concerned, the information you were allowed to know ended here. Here's how it actually worked (at least the downloads, upload mechanics are still unknown to me).

## Step 1: The Policy List (NPPL)
Consoles automatically attempt a routine SpotPass connection whenever the HOME Menu is booted, and about every hour in Standby/Sleep mode. Their first stop is always the configured **NPPL** domain, which responds with the latest SpotPass **policy list**. The policy list is a complete list of **tasks** (e.g. the Wii U eShop's `woodBGM` and `wood1` tasks) that are available for the console to interact with. Here's Project Rosé's policy list.
```xml
<PolicyList>
  <MajorVersion>1</MajorVersion>
  <MinorVersion>0</MinorVersion>
  <ListId>1</ListId>
  <DefaultStop>false</DefaultStop>
  <ForceVersionUp>false</ForceVersionUp>
  <UpdateTime>2026-08-08T21:47:05+0000</UpdateTime>
  <Priority>
    <TitleId>0005003010016000</TitleId>
    <TaskId>olvinfo</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>0005003010016100</TitleId>
    <TaskId>olvinfo</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>0005003010016200</TitleId>
    <TaskId>olvinfo</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>000500301001600a</TitleId>
    <TaskId>olv1</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>000500301001610a</TitleId>
    <TaskId>olv1</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>000500301001620a</TitleId>
    <TaskId>olv1</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>0005001010040000</TitleId>
    <TaskId>oltopic</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>0005001010040100</TitleId>
    <TaskId>oltopic</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>0005001010040200</TitleId>
    <TaskId>oltopic</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>000500101005a000</TitleId>
    <TaskId>Chat</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>000500101005a100</TitleId>
    <TaskId>Chat</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>000500101005a200</TitleId>
    <TaskId>Chat</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>000500101004c100</TitleId>
    <TaskId>plog</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>000500101004d100</TitleId>
    <TaskId>sysmsg1</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
  <Priority>
    <TitleId>000500101004d100</TitleId>
    <TaskId>sysmsg2</TaskId>
    <Level>EXPEDITE</Level>
  </Priority>
</PolicyList>
```
You can see various tasks for titles like Wii U Chat and Miiverse. The task name (e.g. `olvinfo`) is chosen by the game developer and identifies the task. The **Title ID** (TID) identifies the application that the task is for. A list of TIDs can be found along the [App IDs](./App IDs). Speaking of which, the **App ID** (AID) is basically just a different TID for use with SpotPass. Finally, the **priority** tells the console how often to check the task for new information.
> Note that the following information is believed to be correct, however, it has not yet been fully verified:  
> The console will probe tasks with the `EXPEDITE` priority both when fully booted and in Standby/Sleep Mode. Tasks with the `NORMAL` priority are only pulled when the console is on, and tasks with the `STOPPED` priority are never pulled, unless an app does so directly without checking the NPPL policy list.

## Step 2: The Task Sheet (NPTS)
Once the console knows which tasks to check, it fetches the **task sheet** for each task. This task sheet lists the available files for download. Here is what [Nintendo's wood1 task sheet](https://npts.app.nintendo.net/p01/tasksheet/1/07E3nY6lAwlwrQRo/woodBGM?c=US&l=en) looks like:
```xml
<TaskSheet>
  <TitleId>000500301001410a</TitleId>
  <TaskId>wood1</TaskId>
  <ServiceStatus>open</ServiceStatus>
  <Files>
    <File>
      <Filename>00009867</Filename>
      <DataId>39015</DataId>
      <Type>Message</Type>
      <Url>
        https://npdi.cdn.nintendo.net/p01/data/1/07E3nY6lAwlwrQRo/39015fc64b04bbe8e7ff26f9584d0a94ff8e8
      </Url>
      <Size>115249</Size>
      <Notify>
        <New>app,account</New>
        <LED>false</LED>
      </Notify>
    </File>
    <File>
      <Filename>00009137</Filename>
      <DataId>37175</DataId>
      <Type>Message</Type>
      <Url>
        https://npdi.cdn.nintendo.net/p01/data/1/07E3nY6lAwlwrQRo/37175/94dfde804fd5453d4bb4ddc732f5a226
      </Url>
      <Size>73522</Size>
      <Notify>
        <New>app,account</New>
        <LED>false</LED>
      </Notify>
    </File>
  </Files>
</TaskSheet>
```
You can see two files (Notifications, actually) available for download for the `wood1` task. They each have self-explanatory `Filename`, `URL`, and `Size` components. In addition, the task sheet lists its `TitleID`, `TaskID`, and `ServiceStatus`. Now for some of the more obscure components: The `DataId` is used by a console to identify a file. It can be any integer of a reasonable size, as long as it doesn't match another file. The major revival services, as well as Nintendo itself, use consecutive integers starting from 0 (in the case of Nintendo) or 50000 (Pretendo Network). The `Type` shows the available payload types. The two valid types are `Message` (for Notifications) and `AppData` (for everything else). Finally, the `Notify` block informs the console what to do when the payload is received. Specifically, the `LED` tag indicates whether the console's blue LED will turn on, and the `Notify` tag details which internal processes should be notified of the payloads. The valid options are `app`, `account`, and `app,account` (though Pretendo's BOSS server doesn't yet support that last one). Additionally, the `<New>` tag can be omitted entirely, leaving only `</New>` before the `LED` tag.

## Step 3: The Download (NPDI)
With the file listings from the task sheet, the console finally downloads each file from its link in the task sheet. It then decrypts the files and sends them to their target apps on the console. For us, decryption is handled automatically by the console, and encryption by the [BOSS server](https://github.com/techlover112/BOSS/tree/dev).

Now that you know how SpotPass works, we can finally move on to discussing [said server](https://github.com/techlover112/BOSS/tree/dev).