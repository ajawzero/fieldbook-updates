# Fieldbook

Fieldbook records and transcribes meetings on your computer, with no bot joining the call, then writes notes with the AI you choose. Built by a sales engineer for SEs and AEs. [Learn more at get-fieldbook.com](https://get-fieldbook.com).

## Why Fieldbook

- **Made for selling:** opportunities, MEDDPICC, Discovery, issues, and pre-call briefs for SEs and AEs. Zscaler and Microsoft are ready to choose, or add your own company.
- **No bot on your call:** recording and transcription happen on your computer, offline, even on a locked-down company laptop behind SSL inspection. On Mac, a live transcript follows the call, and Help Me Answer suggests what to say to the question just asked.
- **In your customer's language:** 38 languages plus 63 more in testing, or detect speech automatically. Write notes and follow-up email in your chosen language, translate a transcript, and read right-to-left text.
- **Your AI, even your company's:** OpenAI, Claude (Anthropic), Azure OpenAI, or an OpenAI-compatible gateway such as LiteLLM; GitHub Copilot on Windows. Use local models you run (Ollama, LM Studio), a model Fieldbook downloads and runs, or Apple's on-device model (Mac, macOS 26). Updates send only what's new, so a cloud model costs less.
- **Every statement cited:** the AI reads the whole account (customer, internal, and partner calls; emails, files, opportunities, and issues), and every statement links to the line, email, or file behind it.
- **Nothing falls through:** to-dos with reminders, follow-up email drafts, next steps for your CRM, and Meeting Time for meetings and hours by customer.
- **Private by design, and free:** no subscription, no sign-in, account, Fieldbook server, or telemetry. The AI key stays in macOS Keychain or Windows Credential Manager; only the text a task needs goes to the AI you set up, such as a deal's amount only for Year in Review and customer status reports.
- **Fits your day:** calendar names and files recordings. Use Apple silicon Macs or Windows PCs on x64 or Arm (Snapdragon) from the Microsoft Store; iPhone, iPad, and Android companions; or share one library between two Macs.
- **Not in sales? General mode:** choose General, and the sales parts step aside: customers become folders, notes focus on decisions, plans, owners, and open questions, and each folder gets its own summary. Private and offline, just the same.

![Fieldbook's main window: customers in the sidebar, the meeting list, and a call's transcript with its speakers named and their talk time (made-up names)](images/fieldbook-main.png)

## Get it

- **Mac:** Apple silicon, macOS 15 or later. Download the DMG from the [latest release](https://github.com/ajawzero/fieldbook-updates/releases/latest); it is signed and notarized, and Fieldbook updates itself.
- **Windows:** Windows 11 24H2 or later, x64 or Arm. Install from the [Microsoft Store](https://apps.microsoft.com/detail/9NMZCPW9JS77); the Store updates it.
- **iPhone and iPad:** coming soon to the App Store, free, as a companion to the Mac (record the room or a broadcast, take notes, and read the Mac's meetings).
- **Android:** beta on Google Play testing. Phones record the room, not their own calls.

## Privacy

- Recording, transcription, speakers, search, and the library work offline.
- With on-device or local AI, nothing leaves your computer. With a cloud AI service, only the text needed for that task goes to the service you set up, never audio or voices.
- No sign-in, account, telemetry, or analytics. On a Mac, the update check (every 4 hours) sends only the app's version, and you can turn it off; on Windows, the Microsoft Store handles updates.
- Privacy policies for Mac, Windows, iPhone and iPad, and Android: [get-fieldbook.com/privacy](https://get-fieldbook.com/privacy).

## Help and contact

Join [Fieldbook's Discord](https://discord.gg/NDuUvFahpy), or email [support@get-fieldbook.com](mailto:support@get-fieldbook.com) (on a Mac, **Help › Send Feedback…**). Fieldbook is free; if it helps you, you can [buy me a coffee](https://buymeacoffee.com/ajawzero). Please don't send diagnostic reports anywhere public: their meeting titles can name customers.

## What's in this repository

- `appcast.xml`, served at https://ajawzero.github.io/fieldbook-updates/appcast.xml: the signed list of versions that Fieldbook 1.8 and newer checks for updates.
- Releases: each version's DMG and its delta updates. Each update is signed with Fieldbook's update key and with Developer ID, and Fieldbook checks both before installing.
- The local AI models Fieldbook downloads when you click **Download** in **Settings › AI**: `models-v1` for the Mac (MLX) and `models-gguf-v1` for Windows (GGUF), split into parts that Fieldbook checks against the SHA-256 built into the app. Their licenses are listed in each release.
- `privacy.html`: the iPhone and iPad app's privacy notice.
