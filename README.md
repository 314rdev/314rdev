<div align="center">

# Hi, I'm Pierre 👋

**Mobile Software Engineer at Imply Tecnologia.** I build cross-platform apps with Flutter, mostly for Android, Linux and the web.

[![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)](https://ubuntu.com)

🇺🇸 English · [🇧🇷 Português](#-português)

</div>

---

## About me

- 💼 **Mobile Software Engineer** at **Imply Tecnologia** since **September 2021**.
- 📱 I build **mobile-first** apps that also run on the **desktop and the web** from a single codebase.
- 🔐 I like **serverless** designs where the security rules do the work a backend would.
- 🧩 I write small, well-tested REST clients for platforms that the official SDKs don't cover.
- 🌱 Right now I'm working on **Android share targets** and **Ubuntu desktop integration**.

## Experience

| Role | Company | Period |
| --- | --- | --- |
| Mobile Software Engineer | Imply Tecnologia | Sep 2021 – present |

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
Template for a new project. Copy it above this comment (and into the
Portuguese section below) and fill it in.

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

## 🇧🇷 Português

<details>
<summary><b>Clique para ler em português</b></summary>

<br>

### Sobre mim

- 💼 **Engenheiro de Software Mobile** na **Imply Tecnologia** desde **setembro de 2021**.
- 📱 Desenvolvo apps **mobile-first** que também rodam no **desktop e na web** a partir de um único código-fonte.
- 🔐 Gosto de arquiteturas **serverless**, em que as regras de segurança fazem o papel de um backend.
- 🧩 Escrevo clientes REST pequenos e bem testados para plataformas que os SDKs oficiais não cobrem.
- 🌱 No momento estou trabalhando em **compartilhamento pelo Android (share target)** e **integração com o desktop do Ubuntu**.

### Experiência

| Cargo | Empresa | Período |
| --- | --- | --- |
| Engenheiro de Software Mobile | Imply Tecnologia | set. 2021 – atual |

### Projeto em destaque: [Burner](https://github.com/314rdev/burner-opensrc)

**Compartilhamento de arquivos e textos no estilo AirDrop para Ubuntu, web e Android.**

Arraste arquivos ou cole um texto e receba um código curto (`ABC-234`), um link e um QR code; depois é só abrir tudo em outro dispositivo. Os envios expiram entre 10 minutos e 7 dias e podem ser apagados após a primeira abertura. Links públicos funcionam uma única vez em qualquer navegador, sem precisar de login.

**Por dentro**

- **Sem backend.** Os clientes falam direto com o Firebase, e todas as permissões ficam nas regras de segurança do Firestore e do Storage.
- **Um só código para todas as plataformas.** O FlutterFire não suporta Linux, então escrevi clientes REST em Dart puro para Firebase Auth, Firestore e Cloud Storage.
- **Limpeza automática.** O app remove envios expirados ou já abertos, com uma política de TTL no Firestore e uma regra de ciclo de vida no bucket como garantia.
- **Interface responsiva.** Menu lateral em telas largas, barra inferior no celular.

➡️ [Ver o repositório](https://github.com/314rdev/burner-opensrc)

### Em breve

Os próximos projetos vão aparecer aqui. 🚧

### Tecnologias

| Área | Ferramentas |
| --- | --- |
| Mobile e multiplataforma | Flutter, Dart, Android, Kotlin |
| Nuvem | Firebase Auth, Cloud Firestore, Cloud Storage, Firebase Hosting, Google Cloud |
| Desktop | Linux / Ubuntu (GTK), integração com o desktop |
| Ferramentas | Git, Firebase CLI, `gcloud`, scripts em Python |

</details>

---

<div align="center">
<sub>Thanks for stopping by · Obrigado pela visita ⭐</sub>
</div>
