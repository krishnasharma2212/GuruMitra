<img src=".github/assets/banner.jpg" alt="Guru Mitra written in chalk, in Hindi and English, on the blackboard of an empty village classroom in morning light. Ask out loud, between two bells. Get an activity you can run right now." width="100%">

<h1 align="center">Guru Mitra</h1>

<p align="center">
A voice-first helper for primary-school teachers. Say what's going wrong in class,<br>and get back a short activity and the words to say, while the lesson is still on.
</p>

<p align="center">
  <a href="https://github.com/krishnasharma2212/GuruMitra/releases/latest"><img alt="Download the Android app" src="https://img.shields.io/badge/Android_app-Download_APK-2f5a45?style=for-the-badge&logo=android&logoColor=f6e3a1"></a>
</p>

<p align="center">
  <img alt="WhatsApp bot" src="https://img.shields.io/badge/works_on-WhatsApp-2f5a45?style=flat-square&logo=whatsapp&logoColor=white">
  <img alt="Flutter app" src="https://img.shields.io/badge/app-Flutter-2f5a45?style=flat-square&logo=flutter&logoColor=white">
  <img alt="Gemini" src="https://img.shields.io/badge/AI-Gemini-2f5a45?style=flat-square&logo=googlegemini&logoColor=white">
</p>

<p align="center">
  <a href="#watch-it">Watch it</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#install-the-app">Install</a> ·
  <a href="#team">Team</a>
</p>

---

## The problem

Thirty children, two grades in one room, and half of them have stopped listening. The teacher doesn't have time to
search, type or read a long article. They have about a minute, and a phone.

Guru Mitra is built for that minute: **speak, listen, teach.**

<table>
<tr>
<td align="center" width="25%"><img src="assets/media/appPhoto1.jpg" width="190" alt="App home screen: Tap Coach, speak your classroom problem"></td>
<td align="center" width="25%"><img src="assets/media/appPhoto2.jpg" width="190" alt="The app listening to the teacher"></td>
<td align="center" width="25%"><img src="assets/media/appPhoto3.jpg" width="190" alt="An activity card with four steps and a teacher script to play aloud"></td>
<td align="center" width="25%"><img src="assets/media/whatsappPhoto.jpg" width="190" alt="The same help on WhatsApp: a voice note in, a voice note back"></td>
</tr>
<tr>
<td align="center"><b>1. Tap</b></td>
<td align="center"><b>2. Say the problem</b></td>
<td align="center"><b>3. Run the activity</b></td>
<td align="center"><b>Or just use WhatsApp</b></td>
</tr>
</table>

## What comes back

- **A short activity**, broken into steps you can follow while standing in front of the class.
- **A teacher script** of 15 to 30 seconds. Read it out, or play it.
- **A quick management tip** for the situation.

It answers in local languages, by voice, and is designed for slow connections and multi-grade classrooms.

## Watch it

<table>
<tr>
<td align="center"><a href="https://youtube.com/shorts/tGdm1xshlYg"><img src="assets/media/appvideo.png" height="300" alt="Play the mobile app demo on YouTube"></a></td>
<td align="center"><a href="https://youtube.com/shorts/Q1oHeMXDU1Q"><img src="assets/media/whastsappVideo.png" height="300" alt="Play the WhatsApp bot demo on YouTube"></a></td>
</tr>
<tr>
<td align="center"><a href="https://youtube.com/shorts/tGdm1xshlYg">The app</a></td>
<td align="center"><a href="https://youtube.com/shorts/Q1oHeMXDU1Q">The WhatsApp bot</a></td>
</tr>
</table>

## How it works

```mermaid
flowchart LR
    T(["Teacher speaks"]) --> A["Android app"]
    T --> W["WhatsApp voice note"]
    A --> N["Node.js service<br/>audio handled with FFmpeg"]
    W --> N
    N --> G["Gemini<br/>activity, script, tip"]
    G --> V["Translated and<br/>read aloud"]
    V --> C(["Used in class"])
```

## Install the app

1. Download `app-release.apk` from the [latest release](https://github.com/krishnasharma2212/GuruMitra/releases/latest) (a universal APK, about 48 MB).
2. Open it, and allow installs from your browser if Android asks.
3. Tap **Coach** and speak.

> [!NOTE]
> This is the demo repository: the app, screenshots and videos. The source code is not included.

## Team

- **Krishna Sharma**: [krishnasharma.active@gmail.com](mailto:krishnasharma.active@gmail.com)
- **Mukul Sharma**: [mukulpanditkana@gmail.com](mailto:mukulpanditkana@gmail.com)

## License

[MIT](LICENSE)

<sub>Banner photo generated with Google Flow (Nano Banana 3). The lettering is set in HTML. App and WhatsApp screenshots are real.</sub>
