# Marva Desktop

Installers for **Marva Desktop**. Marva Desktop puts the Library of Congress's [Marva](https://github.com/lcnetdev/marva-quartz) BIBFRAME editor on your own computer. It adds three things to Marva:

- **One app.** LoC's Marva editor and its server ([marva-backend](https://github.com/lcnetdev/marva-backend)) are packaged together, so there is nothing else to install or run. Your records are saved on your computer.
- **ILS publishing support.** Send records to your library system from the desktop with your own API key. This release candidate supports one system, Alma. Publishing is optional, and off until you turn it on.
- **Light guidance, first tried in BF Vibe.** Problems found by the BIG validation rules are highlighted right in the form. The MARC preview sits beside the form so you can see how MARC and BIBFRAME correspond: click a MARC subfield to find the field it came from, or click a field to see the MARC it makes.

Marva Desktop is free and open-source software, maintained by James Hahn. It uses no AI services. It is not affiliated with or endorsed by the Library of Congress.

**Status: release candidate 1.0.0-rc.2, for testing.**

More about Marva Desktop, and BF Vibe, which drafts BIBFRAME with AI and can be used alongside it: [hahnmetadata.com/marva-desktop](https://hahnmetadata.com/marva-desktop).

## Download

Version 1.0.0-rc.2. Click the installer for your computer to download it:

| Computer | Installer |
|---|---|
| Mac with Apple silicon (M1 or later) | [Marva-Desktop-1.0.0-rc.2-arm64.dmg](https://github.com/jimfhahn/marva-desktop-releases/releases/download/v1.0.0-rc.2/Marva-Desktop-1.0.0-rc.2-arm64.dmg) |
| Windows 10 or 11 (64-bit) | [Marva-Desktop-Setup-1.0.0-rc.2.exe](https://github.com/jimfhahn/marva-desktop-releases/releases/download/v1.0.0-rc.2/Marva-Desktop-Setup-1.0.0-rc.2.exe) (updates itself) |
| Windows, deployed by IT for every user | [Marva-Desktop-1.0.0-rc.2.msi](https://github.com/jimfhahn/marva-desktop-releases/releases/download/v1.0.0-rc.2/Marva-Desktop-1.0.0-rc.2.msi) (update it with the next MSI) |
| Linux (64-bit) | [Marva-Desktop-1.0.0-rc.2-x86_64.AppImage](https://github.com/jimfhahn/marva-desktop-releases/releases/download/v1.0.0-rc.2/Marva-Desktop-1.0.0-rc.2-x86_64.AppImage) |

The other files on the [release page](https://github.com/jimfhahn/marva-desktop-releases/releases/tag/v1.0.0-rc.2) are for automatic updates and for checking downloads; you don't need them. All releases are on the [Releases](https://github.com/jimfhahn/marva-desktop-releases/releases) page.

The installers are signed (and notarized on macOS). Each release lists their checksums in `SHA256SUMS`. Installed copies update themselves from published releases. **Windows testers with 1.0.0-rc.1:** install 1.0.0-rc.2 yourself; rc.1 copies on Windows don't update themselves (fixed in rc.2).

The first time it opens, Marva Desktop shows its terms of use: it is provided as is, without warranty, and you choose **I agree** to continue. **Terms of Use** in the app's menu shows them again.

## Light guidance

**Validate** checks the record against the BIG rules on your computer. Fields that must be filled in are outlined in red and recommended ones in amber, each with a short note; the bar at the bottom counts them and steps from one to the next.

![The form after Validate: a required Instance title and Provision activity outlined in red, a recommended Edition statement in amber, and a bar counting 5 to fix and 9 recommended](images/validate.png)

The **MARC preview** sits beside the form and shows how MARC and BIBFRAME correspond. Click a MARC subfield to find the form field it came from; click a form field to see the MARC it makes.

![The MARC preview beside the form: 245 $a is selected, the preview says it comes from Work › Title information, and that field is highlighted in the form](images/marc-preview.png)

## Opening your own BIBFRAME files

Records you made elsewhere (in Marva online, BF Vibe or another tool) open in Marva Desktop. Under **New record**, choose **Open it from this computer…**, or choose **Files on this computer** under **Start from an existing record**: open a file, search a whole folder, or drop files there. Records are listed by title, creator, date and LCCN. Pick one and choose **Open as …** with the template its Work suggests, or another. Nothing is sent anywhere.

![Files on this computer: five records from a folder listed by title, author and date, with Middlemarch picked and an Open as Monograph button](images/local-files.png)

Marva fills the template you choose. Anything it has no field for is kept and saved with the record, but can't be edited in the form, so keep your original file. A record that is only a Work opens too; the MARC preview offers to add an Instance when you want its MARC.

**MARC** and **BIBFRAME** in the editor's menu save the record as a file, named by its title. Marva then says where it went, with a button that shows it in its folder.

## Problems and questions

- **Bugs and questions:** open an issue on the [Issues](https://github.com/jimfhahn/marva-desktop-releases/issues) page. Say which computer and which version (Marva Desktop → About Marva Desktop on a Mac; Help → About Marva Desktop on Windows and Linux) you're using.
- **Security problems:** please don't open a public issue. Use **Report a vulnerability** on the [Security](https://github.com/jimfhahn/marva-desktop-releases/security) tab instead.

When testing export to Alma, please use an Alma **Sandbox** key, not a production key.

## How it is put together

Marva Desktop packages the two halves of the Library of Congress's Marva, the editor that runs in the browser and the backend server it talks to, into one app. Everything runs on your own computer and listens only on `127.0.0.1`, so other computers can't reach it.

```mermaid
flowchart LR
  subgraph computer["Your computer: every part listens only on 127.0.0.1"]
    direction TB
    window["App window<br/><b>Marva editor</b><br/>(LoC marva-quartz)"]
    gateway["<b>Local gateway</b><br/>answers only the app window;<br/>checks records against the BIG rules"]
    backend["<b>Marva backend</b><br/>(LoC marva-backend)<br/>saves records as files; MARC preview"]
    updater["Updater"]
    subgraph export["Export to Alma: only when you turn it on"]
      direction TB
      key[("Your Alma API key,<br/>encrypted by the<br/>system keychain")]
      alma["<b>Alma connector</b>"]
      key -- "given to it privately" --> alma
    end
    window <--> gateway
    gateway <--> backend
    gateway <--> alma
  end
  subgraph outside["Outside your computer"]
    direction TB
    loc["id.loc.gov"]
    svc["validate.bibframe.app,<br/>ScriptShifter"]
    ils["Your Alma"]
    gh["GitHub releases"]
  end
  window -. "look-ups" .-> loc
  gateway -. "if chosen in Settings" .-> svc
  alma -. "HTTPS, records you post;<br/>the key goes only to Alma" .-> ils
  updater -. "new versions" .-> gh
```

- **Editor:** LoC's Marva editor, built once and shown in the app's window. It loads from the local gateway, not from loc.gov.
- **Backend:** LoC's marva-backend, run by the app as a separate process. Records are saved as files in your user folder; LoC's database server isn't needed. The backend's links to LoC's own systems (sign-on, publishing to LoC) are switched off.
- **Gateway:** a small local web server inside the app. It serves the editor, passes its requests to the backend, and refuses requests that don't come from the app's window.
- **Validation** runs on your computer by default, using the same BIG rules as validate.bibframe.app. Settings can switch it to the online service.
- **Alma connector** runs only if you turn on export to Alma in Settings. Your Alma API key is kept encrypted by your operating system's keychain, given to the connector privately when it starts, and sent only to Alma, over HTTPS. It never appears in the editor, in Settings, or in a log.
- **Updater** fetches new versions from this repository's releases and checks their signatures before installing them. You can turn updates off in Settings.

Dotted lines are the only connections that leave your computer.

## Credits and licences

Marva Desktop is free and open-source software, maintained by James Hahn. It is **not affiliated with or endorsed by the Library of Congress**, nor by Ex Libris or Clarivate (Alma is a trademark of Ex Libris Ltd.).

It is built on:

- [Marva](https://github.com/lcnetdev/marva-quartz), the Library of Congress's BIBFRAME editor (version 1.8.0, CC0 1.0), with its [profiles](https://github.com/lcnetdev/marva-profiles) (CC0 1.0).
- [marva-backend](https://github.com/lcnetdev/marva-backend), the Library of Congress's server for Marva (a US Government work, in the public domain).
- The BIG DCTAP rules and LoC's MARC-to-BIBFRAME crosswalk, as used by validate.bibframe.app (CC0 1.0).

What the desktop build adds or changes: running on your own computer with records saved locally; a Settings window (your organization, cataloger and library system); validation on your computer; optional export to Alma; Library of Congress search with results grouped under their Hubs; MARC and BIBFRAME downloads; and usability changes to the editor. LoC's code is changed as little as possible; most additions are separate modules.

Every part and open-source package the app includes is listed with its licence in the app: open **About Marva Desktop** and click **Licences**.

## Licence

CC0 1.0 Universal.
