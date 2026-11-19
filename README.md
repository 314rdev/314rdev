<div align="center">

# Hi, I'm Pierre 👋

**Mobile software specialist.** I build cross-platform apps with Flutter, mostly for Android, Linux and the web.

[![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)](https://ubuntu.com)

</div>

---

## About me

- 📱 I build **mobile-first** apps that also run on the **desktop and the web** from a single codebase.
- 🔐 I like **serverless** designs where the security rules do the work a backend would.
- 🧩 I write small, well-tested REST clients for platforms that the official SDKs don't cover.
- 🌱 Right now I'm working on **Android share targets** and **Ubuntu desktop integration**.

## Featured project

<table>
  <tr>
    <td width="96" valign="top">
      <img src="assets/burner-icon.png" alt="Burner icon" width="80">
    </td>
    <td valign="top">
      <h3><a href="https://github.com/314rdev/burner-opensrc">Burner</a></h3>
      <p><b>AirDrop-style file and text sharing for Ubuntu, the web and Android.</b></p>
      <p>
        Drop files or text in and get a short code (<code>ABC-234</code>), a link and a QR code,
        then pick everything up on another device. Drops expire after 10 minutes to 7 days and
        can burn after the first open. Public links work once in any browser, no sign-in needed.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white" alt="Flutter">
        <img src="https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
        <img src="https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu">
        <img src="https://img.shields.io/badge/Web-4285F4?logo=googlechrome&logoColor=white" alt="Web">
        <img src="https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white" alt="Android">
      </p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><img src="assets/burner-desktop.png" alt="Burner on the desktop: drop zone, code and QR" width="420"><br><sub>Desktop: drop files, get a code</sub></td>
    <td align="center"><img src="assets/burner-mobile.jpg" alt="Burner on Android: QR code to share a drop" width="170"><br><sub>Android: scan to receive</sub></td>
  </tr>
</table>

**Under the hood**

- **No backend at all.** Clients talk to Firebase directly, and every permission lives in Firestore and Storage security rules.
- **One code path on every platform.** FlutterFire doesn't support Linux, so I wrote small pure-Dart REST clients for Firebase Auth, Firestore and Cloud Storage.
- **Cleans up after itself.** Expired and burned drops are removed by the app, with a Firestore TTL policy and a bucket lifecycle rule as a backstop.
- **Responsive UI.** A navigation rail on wide windows, a bottom bar on phones.

➡️ [View the repository](https://github.com/314rdev/burner-opensrc)

## More coming soon

This is where the next projects will go. 🚧

<!--
Template for a new project. Copy it above this comment and fill it in.

<table>
  <tr>
    <td width="96" valign="top"><img src="assets/<project>-icon.png" alt="" width="80"></td>
    <td valign="top">
      <h3><a href="https://github.com/314rdev/<repo>">Project name</a></h3>
      <p><b>One-line pitch.</b></p>
      <p>Two or three sentences on what it does and what's interesting about it.</p>
    </td>
  </tr>
</table>
-->

## Tech I work with

| Area | Tools |
| --- | --- |
| Mobile and cross-platform | Flutter, Dart, Android, Kotlin |
| Cloud | Firebase Auth, Cloud Firestore, Cloud Storage, Firebase Hosting, Google Cloud |
| Desktop | Linux / Ubuntu (GTK), desktop integration |
| Tooling | Git, Firebase CLI, `gcloud`, Python scripting |

---

<div align="center">
<sub>Thanks for stopping by ⭐</sub>
</div>
