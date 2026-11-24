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
Once the console knows which tasks to check, it fetches the **task sheet** for each task. This task sheet lists the available files for download. Here is what one looks like:
```xml

```