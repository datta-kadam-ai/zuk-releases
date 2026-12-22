# Getting started with Hush

Hush types what you say into any Windows app. This page gets you set up and explains every part of it.

**On this page:** [Set up](#1-set-up) · [Dictate](#2-dictate) · [Change the hotkey](#3-change-the-hotkey) · [Casual or formal](#4-switch-between-casual-and-formal) · [Every page](#5-every-page-in-hush) · [Tray menu](#6-the-tray-menu) · [Problems](#7-if-something-goes-wrong)

## 1. Set up

1. Download the `.exe` file from the [latest release](https://github.com/datta-kadam-ai/hush-releases/releases/latest) and run it. If Windows shows a SmartScreen warning, choose **More info**, then **Run anyway**.
2. Sign in at [openrouter.ai](https://openrouter.ai/settings/credits) and add some credit. OpenRouter is the service that turns your speech into text, and you pay it for what you use.
3. [Create an API key](https://openrouter.ai/settings/keys) there and copy it. Treat it like a password.
4. Paste the key into Hush and click **Save key**.

<img src="images/add-key.png" width="700" alt="The box for the OpenRouter key at the top of the General page">

To replace the key later, open **Keys and models**.

## 2. Dictate

Click where you want the text, then use the hotkey. It's **Ctrl + Win** unless you change it.

| To do this | Press |
|---|---|
| Dictate | **Hold** the hotkey, speak, let go |
| Dictate hands-free | **Press it twice** quickly, speak, then **press once** to finish |
| Cancel | **Esc** |

A small bar at the bottom of the screen shows that Hush is listening. Your text appears a moment after you finish.

<img src="images/listening.png" width="340" alt="The bar while you hold the hotkey"> <img src="images/hands-free.png" width="340" alt="The bar in hands-free mode, saying Press again to finish">

- Whispering is fine.
- Punctuation is added for you, and words like "um" are taken out.
- For a list, say something like "We need three things. First, finish the slides. Second, book the room. Third, send the invites."
- One recording can be up to 10 minutes long.

## 3. Change the hotkey

1. Click the Hush icon near the clock and choose **Open Hush**. If you don't see the icon, click the **^** arrow first.
2. On the **General** page, open the list next to **Hotkey**.
3. Pick **Ctrl + Win**, **Ctrl + Alt**, **Right Ctrl**, **Right Alt**, **F8** or **F9**. It changes right away.

Try it in the practice box on the same page.

## 4. Switch between casual and formal

Open **Style** and choose a **Tone**, or pick one from the **Tone** list in the tray menu.

| Tone | What you get |
|---|---|
| **As I say it** | Your own words, tidied up |
| **Casual** | Relaxed, with everyday words and lighter punctuation |
| **Formal** | Complete, polite sentences without slang |

The tone stays until you change it. Casual and formal can take a little longer to appear.

<img src="images/style.png" width="700" alt="The Style page, with the Tone list and a box for your own rules">

Under **Your own rules**, you can also write instructions in plain words, such as "Use Canadian spelling."

## 5. Every page in Hush

### General

<img src="images/general.png" width="700" alt="The General page">

- **Microphone:** "System default" follows the one Windows is using.
- **Language:** choose the one you speak, or **Detect automatically**.
- **Boost quiet speech:** helps with whispering. Leave it on.
- **Show a tiny bar while Hush is running:** a small line at the bottom of the screen.
- **Update automatically:** looks for a new version once a day and installs it when you aren't using Hush. **Check for updates** looks right away.
- **Start when I sign in:** opens Hush with Windows.

### Dictionary

<img src="images/dictionary.png" width="700" alt="The Dictionary page">

Add names and terms Hush should spell your way. If it keeps hearing one wrong, put the wrong version under **Misheard as**.

- **Learn from my edits:** when you fix a misheard word within a minute, Hush adds it here for you. This works in many apps, but not all.
- **Save recordings of my corrections:** off unless you turn it on. It sends the recording and text of dictations you fix to your own private GitHub storage. Don't use it for anything confidential.

### Insights

<img src="images/insights.png" width="700" alt="The Insights page with words per day and speaking speed">

Shows how many words you dictate and how fast you speak, for any dates you choose.

Connecting GitHub is optional. It backs up your numbers, dictionary and style rules, and shares them between your computers:

1. On GitHub, [create a **private** repository](https://github.com/new?name=hush-data&visibility=private) called `hush-data`.
2. [Create a token](https://github.com/settings/personal-access-tokens/new?name=hush-data&contents=write). Under **Repository access**, select only `hush-data`, and check that **Contents** says **Read and write**.
3. Paste the token under **Storage** on the Insights page and click **Connect GitHub**.

### History

<img src="images/history.png" width="700" alt="The History page">

Your last 100 dictations, each with a **Copy** button. They're stored only on your computer. You can clear them or turn this off.

### Keys and models

<img src="images/services.png" width="700" alt="The Keys and models page">

This is where you replace your OpenRouter key. The other settings already work, so you can leave them alone.

- **Tidy up what I say:** removes filler words and fixes punctuation.
- **Skip it when it isn't needed:** types short, clear sentences faster.
- **Service** and **Model:** for trying a different AI model.

### Help

<img src="images/help.png" width="700" alt="The Help page with a question and the assistant's answer">

Opens this guide and shows what's new in the latest version. Click **More** for the notes of earlier versions. You can also ask the assistant how to do something, and it answers from this guide. It uses your OpenRouter credit, and it can't see your dictations or change your settings.

## 6. The tray menu

Click the Hush icon near the clock:

| Choose | To |
|---|---|
| **Update to … now** | Install a new version. It's only there when there is one. |
| **Open Hush** | Open the settings |
| **Copy last dictation** | Paste it somewhere else |
| **Transcribe last recording again** | Retry if something went wrong |
| **Microphone** | Switch microphones |
| **Tone** | Switch between as you say it, casual and formal |
| **Quit** | Close Hush. Closing the window leaves it running. |

When Hush finds a new version, you also get a Windows notification and this message in Hush:

<img src="images/update.png" width="700" alt="A message saying a new version is available, with an Update now button">

After an update, Hush shows what's new. Click **OK** to close the window.

<img src="images/whats-new.png" width="480" alt="The window that says which version Hush was updated to and what's new">

## 7. If something goes wrong

| Problem | Try this |
|---|---|
| Nothing happens when you press the hotkey | Check that the Hush icon is near the clock. If it is, try another hotkey, because another app may be using yours. |
| "Didn't hear anything" | Choose the right microphone on the **General** page or in the tray menu. |
| A message about your key or credit | Check your [OpenRouter credit](https://openrouter.ai/settings/credits), or paste your key again under **Keys and models**. |
| The text didn't appear | Choose **Copy last dictation** in the tray menu and paste it. Hush can't type into apps that run as administrator. |
| A name is always wrong | Add it to the **Dictionary**. |

## What leaves your computer

Your recording goes to the speech service. The text, your dictionary and your style rules go to the service that tidies it up. Questions you ask on the **Help** page go to that service too. Your keys are kept in Windows Credential Manager, and your history stays on your computer.
