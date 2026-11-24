>[!Important]
>The majority of the SpotPass data sent by Nintendo to consoles is now unavailable for download.
>However, consoles connected to the internet prior to April 9, 2024 may still have local copies of some data.
>Access to this data is _extremely_ beneficial to developers such as myself attempting to preserve this service.
>If your console was connected to the internet before April 9, please retrieve your console's `/storage_mlc/boss` folder and send me a copy via Discord (username techlover112, you can find me in the [Brewtendo](https://discord.gg/brewtendo) server).
>All of the received raw data will be published [here](../tree/main/Payloads) eventually, and major contributors will be listed in this wiki's Credits.
>The only sensitive info is in the .db files, I will redact these before publication but if you are concerned you can delete them before sending the folder.
>Thanks!

# About This Repo
When researching the ins and outs of SpotPass, I found a significant lack of information as to the workings of the service and how games use it. However, I was able to nonetheless gain an understanding of this topic through various AI chats (no, this wiki is NOT slop), proxy sessions, and dumped SpotPass payloads (the same kind as the ones requested above). I created this wiki to make everything I learned alongside the general community available to the public, and (hopefully) easy to understand at that.

## Contributing & Discussion
* If you have SpotPass payloads to contribute, please follow the directions at the top of this page.
* If you have information to contribute, please create an [issue](https://github.com/techlover112/SpotPassWiki/issues/new).
* If you have questions or just want to talk about the content, check out the [discussion forum](https://github.com/techlover112/SpotPassWiki/discussions).  
Remember to follow the [Github Community Guidelines](https://docs.github.com/en/site-policy/github-terms/github-community-guidelines).
## FAQ
**Why do all this just for one service?**  
Because it's not just one service: Hundreds of processes, games, and applets use SpotPass to streamline their operations and make them work in the background. These include the Notifications applets, Mario Kart 8, and the Wii U Quick Start menu. In fact, some services (e.g. Notifications) require SpotPass to function at all in the absence of Pushmore.

**What's Pushmore?**  
We really don't know. The Wii U Menu, ECO Process (Standby Mode), and Notifications applet attempt to poll it on every launch. The official Nintendo endpoint at `pushmore.wup.shop.nintendo.net` was taken down completely, and there are no backups. What we do know is that it was only used on Wii U, it was part of the eShop, and likely used for title updates, as well as possibly to prompt SpotPass downloads. I hope to do more digging in the future.

**How are the files encrypted?**  
Each payload is encrypted with a 16-bit AES key. Wii U payloads are also encrypted with a 64-bit HMAC key. All of these keys can be dumped from their respective consoles.

## AI Disclaimer
AI was heavily used in discovering the information found in this wiki. However, rest assured that everything has been manually confirmed to a reasonable extent prior to being published in this wiki. In addition, all pages were written manually (no AI copy-paste, with the partial exception of example payloads -- though those are also manually vetted).

[Next Page](./About-SpotPass)