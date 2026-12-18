# 8 Chats

The Chats tab in AGL is a replication of the SOL chats. In addition, it has Pushover and Telegram rooms that send you messages about key events such as BBQs, missed marks and Wx arrival, and Telegram lets you answer from your phone. When AGL starts the chats for the first time, it will open with the Pushover and English chats set.

The Chats tab is for members only. It cannot be chosen until the chat room list has arrived from the server.

<img src="../img/screens/main.chats.png" alt="">

At the top of the tab is a strip of boat boxes laid out as on the DC Checker tab: **SOG**, **COG**, **TWA**, **PL**, **Position**, **DBL** and **Server Jump (s)**. They update when the DC Checker boxes do and cannot be edited, so you can watch your boat while you chat. Below it is the **Messaging** box, which holds the settings for the messages AGL sends you (see [8.1.4 In Each Race](#814-in-each-race)). Pushover, Telegram and the messages are set once in the hub, and every race uses them.

## 8.1 Managing Chats

To add another room, click on the **+** bar, and a new room will open. Select the desired room from the dropdown.

<img src="../img/manual/image175.png" alt="">

You can add up to 4 chats. The ◀ ▶ arrows at the top of the chat move the box left or right. The **X** closes the room.

### 8.1.1 Replying To Messages

Double clicking on a user will add to the message box **@&lt;user&gt;@HH:MM** ready to continue typing your message. e.g. **@Zembu@11:22**.

The message box will show how many characters have been used, and will automatically split your message into the 187 character SOL limit. It organises the message into reverse order so the message reads in the correct order when seen on the SOL chat page. Message parts are suffixed and prefixed with a `[p<n>]` where `<n>` is the number of the message part.

<img src="../img/manual/image181.png" alt="">

AGL will try to concatenate multi-part messages into one message if the **Join** checkbox is ticked. The two screenshots show the difference between raw (right) and **Join** (left).

<img src="../img/manual/image176.png" alt="" width="295"><img src="../img/manual/image177.png" alt="" width="240">

The message boxes can be resized by dragging the bar above the message box. The tooltip below is shown when the mouse is in the resize bar.

<img src="../img/manual/image182.png" alt="">

AGL shows text emoticons in the SOL chat rooms as emoji, so a message typed as `:)` reads as 🙂. Only the incoming messages you read are changed; what you send is sent exactly as you typed it, and the Pushover list is not changed.

An emoticon is only changed when it stands on its own: at the start of the message or after a space or an opening bracket, and followed by a space, the end of the message or punctuation. So "8) " in a numbered list, or "Re:Dave", are left alone. A repeated closing character counts as one, so `:)))` is one smile. Web addresses are never changed; they are shown as links, and a click opens them. The nose (the `-`) is optional in the ones that have it.

| Typed | Shown | Typed | Shown | Typed | Shown |
|---|---|---|---|---|---|
| :) :-) (: | 🙂 | :P :p :-P :-p | 😛 | &gt;:( &gt;:-( | 😠 |
| :( :-( | 🙁 | :O :o :-O :-o | 😮 | O:) O:-) | 😇 |
| :'( | 😢 | :/ :-/ | 😕 | 8-) B-) | 😎 |
| :D :-D | 😀 | :\| :-\| | 😐 | &lt;3 | ❤ |
| XD | 😆 | :\* :-\* | 😘 | (y) (Y) | 👍 |
| ;) ;-) | 😉 | :S :s :-S :-s | 😖 | (n) (N) | 👎 |

Right-click in the message list for **Reply to** *name* (first in the menu, for the message you clicked), **Copy** and **Select All**. **Select All** selects the message you clicked, not the whole room. The entry box has the full edit menu (Undo, Redo, Cut, Copy, Paste, Delete, Select All). Every text box in AGL has the same right-click menu; in boxes you cannot type in, only Copy and Select All are available.

### 8.1.2 Setting Up Pushover

1. At **pushover.net**, make an account and an application for AGL. Upload an icon for the application on the same page, so AGL's messages carry it on your phone: use `agl.png` from your Java25 install folder (it is 150 x 150 and can be uploaded as it is). The icon is set on the Pushover website, not in AGL. The application gives you an **API token**. Your **user key** is on the Pushover home page. Both are 30 letters and digits.

   <img src="../img/screens/po.application-api.png" alt="">

   <img src="../img/screens/po.application.png" alt="">

2. In the hub, open the **Messaging** menu. The window has four tabs: **Pushover**, **Telegram**, **Messages** and **Translate**. Start on the **Pushover** tab. The window can stay open while you work. Your changes are saved a moment after your last key and sent to every running race, so every race uses the same Pushover details.

   <img src="../img/screens/hub.menu-bar.png" alt="" width="600">

3. On the **Pushover** tab, enter the **Application API token** and your **User key**. If the key is a delivery group key, tick **Group**: AGL then puts the boat name in front of every message, so the people in the group know whose it is. Tick **Show the token and key** if you want to check what you typed.

   <img src="../img/screens/hub.hub-pushover-setup-tab.png" alt="" width="900">
   
4. Leave **Device name(s)** empty to send to all your devices, or enter one or more names separated by commas. It is not used with a group key.

5. **Message title** is the title above each message on the phone.

6. **Emergency messages** repeat every number of seconds you set, and give up after the number of minutes you set.

7. Press **Send test message**. The phone should show "TEST: Pushover is working".

   <img src="../img/screens/po.message.png" alt="" width="400">

### 8.1.3 Setting Up Telegram

You need a Telegram bot of your own. It takes a few minutes.

1. Download the Telegram app for your mobile device. [Telegram Messenger](https://telegram.org/) shows what devices are supported, and how to get their app.

2. In Telegram, search for **@BotFather** and open the chat. Check that it has the blue tick, which shows it is the official bot. Press **Start** if it asks.

   <img src="../img/screens/tg.botfather-find.png" alt="" width="500">

3. Send `/newbot`. BotFather asks for a name for your bot. Type a name, for example **AGL**. It is only the name shown in the chat.

   <img src="../img/screens/tg.botfather-newbot.png" alt="" width="500">

4. BotFather now asks for a username. A username must end in "bot". Use your **&lt;boat name&gt;bot**, e.g. **Kipper1258bot** for boat name **Kipper1258**. It must be unique across Telegram, so BotFather asks again if the name is taken.

   <img src="../img/screens/tg.user-name.png" alt="" width="500">

5. BotFather replies with a **token**. Copy it. The easiest way to get the token onto your PC is to open [Telegram Web](https://web.telegram.org/k/) in a browser, log in by scanning the QR code with the Telegram app on your phone (**Settings > Devices > Link Desktop Device**), open the BotFather chat there, and copy the token.

   <img src="../img/screens/tg.botfather-token.png" alt="" width="500">

6. In the hub, open the **Messaging** menu and click the **Telegram** tab.
   
7. Paste the token into **Bot token**, and tick **Activate Telegram**. The hub reads the bot only while this is ticked. The status should change to **running**.

8. In Telegram, open your new bot and press **Start**.

9. In the hub, press **Pair**. It shows a code. In Telegram, send your bot `/pair` and the code. **Paired chat** then shows your chat. From now on the hub obeys only that chat.

10. Press **Send test**. The phone should show the test message.

   <img src="../img/screens/hub.hub-telegram-tab.png" alt="" width="900">

11. Once the test is successful, you can set the bot picture to `agl.png` by clicking on **Set bot picture**. Messages from AGL will carry the AGL icon.

Also on this tab:

- **Delete old messages from the phone** keeps the Telegram thread short. The oldest messages, and your own commands, are deleted (Telegram only allows this for 48 hours).
- **Keep** *n* **suggestions and** *n* **other messages for each race**: the suggestions with buttons that are kept, and the messages of every other kind (alerts, replies and your commands). A new suggestion always replaces the one still open.
- **Unpair** stops AGL obeying the paired chat.

Things to know:

- **One bot serves all the races.** Start a command with the race number (for example `1 cc 140`), or send `GET` to see the races. You can also set the race first with `SET`.
- **Only one program can read a bot at a time.** Do not use the same bot with another hub.
- In each race, the **Telegram** tick in the Messaging box on the Chats tab switches Telegram on for that race. Telegram is used only for the races that are ticked.

### 8.1.4 In Each Race

The **Messaging** box on the Chats tab holds the message settings of the race. **Use Hub** is ticked for a new race: the race uses the settings made in the hub (the **Messaging** menu, **Messages** tab) for whether Pushover is active, the active times and every message, and they show greyed out here. Untick **Use Hub** to give this race settings of its own.

If a race already had settings of its own that differ from the hub's, AGL asks once, *Messaging settings differ from the hub*. **Use Hub** makes the race follow the hub. **Use Race** keeps the race's own settings (**Use Hub** is unticked) and AGL does not ask again. If the settings are the same, the race follows the hub without asking.

<img src="../img/screens/dlg.messaging-the-settings-differ-from-the-hub-use-hub-use-race.png" alt="" width="350">

Tick **Activate Pushover** to switch Pushover on for the race. **Active times** sets when Pushover and Telegram may send, in your computer's local time; a window that ends earlier than it starts runs over midnight, for example 22:00 to 06:00. While the race uses the hub, the button reads **Hub:** and the hub's times. In the picker, tick **Use the hub's active times** to follow the hub, or untick it to set times for this race. The times only hold back what AGL sends to you: commands you send from the phone are always accepted.

<img src="../img/screens/main.chats-active-times.png" alt="" width ="500"> 

**Message Config** shows the messages (the same table is on the **Messages** tab of the hub Messaging window, where it sets the messages for every race that uses the hub). For each one you can:

- tick **Pushover** and **Telegram** to choose where it goes,
- change the **text**. Leave it empty for the standard text. `<time left>` and `<time>` are filled in with how long it is to the event and when, and `<mark name>` with the mark,
- set the **priority**: Lowest sends no alert on the phone, Low is quiet, Normal, High ignores the phone's quiet hours, and Emergency repeats until you acknowledge it,
- set the **active times**: follow the active times above, any time, or only in windows you choose (a message's own times override the race and hub times),
- set the **lead**, in minutes, for the messages that have one,
- press the test button to send the message now, as a test.

The Pushover and Telegram rooms on the Chats tab show what has been sent, and what has not been sent and why. Type a text below the room and press **Send** to test that it works.

### 8.1.5 Answering from Your Phone

Telegram suggestions arrive with **Apply** and **Dismiss** buttons. A suggestion shows on the screen first. If you do not answer it, it goes to the phone as well.

<img src="../img/screens/tg.suggestion.png" alt="" width = "500">

On pressing **Apply**, the correction is applied and the message is update with the new boat information.

<img src="../img/screens/tg.apply.png" alt="" width = "500">

**DCs edited, not set** warns you when the DC area has been edited and not set for the number of minutes in its **lead** (15 by default; the message is off until you tick it). Pushover gets a notice. The message has three buttons, on Telegram and in the dialog on the screen: **Set Now** sets the DCs, **Refresh** reads the DC area from the server again and drops your edits, and **Leave** closes the message and keeps the DC area as it is, still edited (the X on the screen dialog does the same). On Telegram, **Refresh** is answered with "Refreshing the DCs", and typing `TG D` means Leave for this message. Each new edit restarts the time.

You can also send commands back to AGL to control your boat. Commands start with the race number, or you can `SET` the race first. They are for members only. `HELP` lists them; the main ones are:

| Command | What it does |
|---|---|
| `APPLY` *letter* | Answers the last suggestion, for example `APPLY E` |
| `CFG` | Shows the settings; `MSG` lists the messages, numbered |
| `BBQ`, `MARK` with `ON`, `OFF`, `LEAD n` or `WARN n` | Switches a check on or off, or sets how far ahead it looks and how much warning it gives |
| `FIX`, `PIC`, `TG`, `DRY`, `IC` with `ON` or `OFF` | Fix suggestions, pictures with a suggestion, Telegram, dry run, In Control |
| `EARLY n`, `HOLD n` | Early firing to ignore; minutes a suggestion waits on the screen before it goes to the phone |
| `MUTE n`, `UNMUTE` | Stops the alerts to the phone for *n* minutes |
| `CC` *degrees* | Steers a course |
| `TT` *degrees* | Steers a TWA |
| `CP` / `TP` *degrees* | As `CC` and `TT`, with performance loss |
| `STATUS` | The boat now |
| `HELP` | The list of commands |

Steering from the phone needs **In Control** to be ticked in AGL.

### 8.1.6 Testing Telegram

Before turning the live messaging on, it is advisable to use the [9 Simulator](0900-simulator.md#9-simulator) to test what is going to happen with each event, both on the console and with Telegram. We suggest you do the following tests on any race that has finished or is yet to start.

#### 8.1.6.1 BBQ Checking

1. [Start the Sim](0900-simulator.md#91-starting-and-stopping-the-simulator) in the graphics using the right click Sim <img src="../img/icons/sailboat.png" alt="" class="inline-icon" height="18"> option near a coast.
2. Enable **BBQ Checking** and set a lead time that is longer than it takes to get to the coast.
3. Start the boat on a collision course that hits the coast, something similar to what would happen in a real race.
4. Check what happens and respond.
5. Click on the Sim tab in AGL and enter [**sim last**](0900-simulator.md#95-the-commands) in the **Command** box to stop the boat and return it to your start position.
6. Type [**tg idle on**](0900-simulator.md#96-testing-telegram-and-pushover). This now simulates that you are away from your computer.
7. Make sure **About to run aground** is checked under **Message Config**.
8. Repeat steps 3 and 4, and respond on your phone to the prompts. The dialogs will also appear on your console, ignore them for now.
9. Stop the boat as in step 5.
10. Now create some DCs that cross a coast. Set the boat on a course that does not hit the coast. Create some waypoints and then use the Waypoint to DCs icon <img src="../img/icons/convert-vmg-waypoint-to-dc.png" alt="" class="inline-icon" height="18"> in the graphics.
11. Use BBQ Checker <img src="../img/icons/shipwreck_pl.png" alt="" class="inline-icon" height="18"> to make sure you have a collision. Ignore the corrections.
12. Now set your DCs. You will be warned that there are collisions, use **Set Anyway**
13. Provided your collision is within the **BBQ lookahead** time set on the **Parameters** tab, you should get a warning and fix both on the phone and the console. Use either.

When finished, type [**sim off**](0900-simulator.md#95-the-commands) in the **Command** box, and the boat will now respond to the server.

#### 8.1.6.2 Missed Sea Marks

With the sim started, you are able to [move the marks of the course](0900-simulator.md#94-marks-and-the-finish). If the race only has land marks, move one out to sea with the **Move Mark** <img src="../img/icons/mark.png" alt="" class="inline-icon" height="18"> from the right click menu. Now place the boat with **Sim** <img src="../img/icons/sailboat.png" alt="" class="inline-icon" height="18"> near the mark, checking that the boat is heading to the mark you moved. If not, type [**leg &lt;n&gt;**](0900-simulator.md#94-marks-and-the-finish) where &lt;n&gt; is the leg number going to that mark. Then:

1. Enable **Check mark roundings** and set a lead time that is longer than it takes to get to the mark.
2. Start the boat on a course to miss the mark, something similar to what would happen in a real race.
3. Check what happens and respond.
4. Click on the Sim tab in AGL and enter [**sim last**](0900-simulator.md#95-the-commands) in the **Command** box to stop the boat and return it to your start position.
5. Type [**tg idle on**](0900-simulator.md#96-testing-telegram-and-pushover). This now simulates that you are away from your computer.
6. Make sure **Going to miss mark** is checked under **Message Config**.
7. Repeat steps 2 and 3, and respond on your phone to the prompts. The dialogs will also appear on your console, ignore them for now.
8. Stop the boat as in step 4.
9. Now create some DCs that miss the mark. Set the boat on a course that does not miss the mark. Create some waypoints and then use the Waypoint to DCs icon <img src="../img/icons/convert-vmg-waypoint-to-dc.png" alt="" class="inline-icon" height="18"> in the graphics.
10. Use BBQ Checker <img src="../img/icons/shipwreck_pl.png" alt="" class="inline-icon" height="18"> to make sure you have a miss. Ignore the corrections.
11. Now set your DCs. You will be warned that you are going to miss the mark, use **Set Anyway**
12. Provided your miss is within the **Mark lookahead** time set on the **Parameters** tab, you should get a warning and fix both on the phone and the console. Use either.

When finished, type [**sim off**](0900-simulator.md#95-the-commands) in the **Command** box, and the boat will now respond to the server.

#### 8.1.6.3 Missing the Finish Line

Testing the finish line is similar to Missed Sea Marks. Set the boat on the leg to the finish, and repeat the Missed Sea Marks tests. You can also move the finish to suit your wind conditions.

### 8.1.7 Translating Chat Messages

Each SOL chat room has a **Translate** tick next to **Join** (the Pushover and Telegram rooms do not have it). Ticked, what you type in your own language is translated into the language of the room when you press **Send** the first time. The room's name decides the language (English, Nederlands, Italiano, Francais, Deutsch and so on). A room that is not a language (SailTalk) cannot be ticked, and the tick is greyed when translation has not been set up in the hub. Your own language is the one chosen in the **Language** menu.

- The translation appears in the entry box, so you can read it and change it. Press **Send** again to post it. Press **Esc** to bring your original text back.
- Messages written by others in the room are shown as before, with a green italic translation into your own language under them. The newest 20 messages are translated when the room is opened. In a room of your own language, a message that looks as if it is in another language (for example French written in an English room) is translated too. Short messages and web addresses are not sent for translation, and no line is shown when Azure finds that the message is already in your language.
- The tick is kept for each room, in the race's ini file.

**Setting up translation (the hub).** Translation is made by Microsoft Azure, so the chat text is sent to Azure. In a room of your own language only the messages that look foreign are sent, so ordinary messages do not use up the free allowance. In the hub **Messaging** window, open the **Translate** tab.
<img src="../img/screens/hub.hub-messaging-translate.png" alt="" width="600">


1. Make a free Azure Translator resource (the F0 tier gives 2 million characters a month). It must be a **Translator** resource: a Speech or Foundry resource gives error 401. You do this once, on the Azure website:

    **a.** Go to **portal.azure.com** and sign in with a Microsoft account. If you do not have an Azure account, make one first. A new account may ask for a payment card to confirm who you are. The F0 (free) tier does not charge, and it stops at its limit and does not bill you.

    **b.** Type **Translator** in the search box at the top of the portal and choose **Translator** from the list of services. <img src="../img/screens/azure-find-translator.png" alt="" width="700">

    **c.** Do not choose a Speech or a Foundry resource. Click **Create**. <img src="../img/screens/azure-select-translator.png" alt="" width="700">

    **d.** On the **Basics** tab of **Create Translator**, fill in:

    - **Subscription**: your Azure subscription.
    - **Resource group**: choose an existing group, or click **Create new** and give it a name.
    - **Region**: choose a region near you (the picture uses Australia East). Write it down. Azure shows it later in lower case without spaces, for example `australiaeast`, and AGL needs it in that form.
    - **Name**: any name that no one else has used, for example AGL.
    - **Pricing tier**: **Free F0 (Up to 2M characters translated per month)**.

    <img src="../img/screens/azure-create-translator.png" alt="" width="700">

    **e.** Click **Review + create**, check the summary, then click **Create**. Wait for **Your deployment is complete**, then click **Go to resource**.

    <img src="../img/screens/azure-created-translator.png" alt="" width="700">

    **f.** The resource opens on its **Overview** page. Check that **API Kind** says **TextTranslation** and **Pricing tier** says **Free**. Then click **Click here to manage keys**. (The same page is under **Resource Management > Keys and Endpoint** in the left list.)

    <img src="../img/screens/azure-get-keys-translator.png" alt="" width="700">

    **g.** On **Keys and Endpoint**, click **Show Keys**. Use the copy button beside **KEY 1** (or **KEY 2**; either works) to copy the key. Read the region from **Location/Region** on the same page. Keep the key private: do not post it or put it in a picture, and use **Regenerate Key1** or **Regenerate Key2** if it is ever shown.

    <img src="../img/screens/azure-save-keys-translator.png" alt="" width="700">

2. Paste its key (Key 1 or Key 2) and its region (for example australiaeast) into the tab.
3. Tick **Activate translation**.
4. Press **Test**. It translates a sample sentence into the language of the **Language** menu and says whether it worked.

The settings are kept by the hub (the key is encrypted on this computer) and go to every race.
