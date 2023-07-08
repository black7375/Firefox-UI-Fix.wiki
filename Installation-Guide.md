## 0. Choose Lepton's Distribution

- [Original Lepton](https://github.com/black7375/Firefox-UI-Fix): Take full advantage of Proton's strengths.
- [Lepton's Photon style](https://github.com/black7375/Firefox-UI-Fix/tree/photon-style): Preserve Photon-like tabs and panels.
- [Lepton's Proton style](https://github.com/black7375/Firefox-UI-Fix/tree/proton-style): Preserve Proton-like tabs.

<details><summary><b>Designs (Click)</b></summary>

![Original Lepton Design](https://user-images.githubusercontent.com/25581533/119774062-20942280-beb1-11eb-80aa-c18dd52f18d7.png)

(Lepton's design :arrow_up:)

![Lepton's photon styled](https://user-images.githubusercontent.com/25581533/120091976-41ea4e00-c0ff-11eb-88ca-a204cfcebe72.png)

(Lepton's Photon styled design :arrow_up:)

![Lepton's proton styled](https://user-images.githubusercontent.com/25581533/127980993-5c532856-0c1c-4548-b310-9495df246d16.png)

(Lepton's Proton styled design :arrow_up:)

</details>

<details><summary><b>Script install (Click)</b></summary>

Experimental, but you can install it by script.

Linux/Mac users:

```shell
bash -c "$(curl -fsSL https://raw.githubusercontent.com/black7375/Firefox-UI-Fix/master/install.sh)"
```

Windows users: Run with powershell ([Does not work at Win7?](https://github.com/black7375/Firefox-UI-Fix/wiki/Compatibility-Issues-Solution#windows-7-powershell-script-not-works))

```shell
Powershell -c "Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iwr https://raw.githubusercontent.com/black7375/Firefox-UI-Fix/master/install.ps1 -useb | iex"
```

If you're done installing, you can go straight to [step 4](#4-restart)

</details>

## 1. Find Profile Directory.

This is a manual method, not a script.

### 1.1 Go to `about:support`

![goto-about:support](https://user-images.githubusercontent.com/25581533/120419507-26c34c80-c352-11eb-9f7e-070e746ca2eb.png)

### 1.2 Open Profile Directory

Find the `Profile Directory(Linux)`/`Profile Folder(Windows)` entry.  
Then, click the `Open Directory(Linux)`/`Open Folder(Windows)` button.

![about:support-profile-directory](https://user-images.githubusercontent.com/25581533/120420140-4c9d2100-c353-11eb-8f7f-1d003c3166b5.png)

<br/>

### Step 1 DONE

![Profile Directory](https://user-images.githubusercontent.com/25581533/120421603-23ca5b00-c356-11eb-990f-8b076a337b55.png)

## 2. Download Files & Unzip

Currently, only GIT mode supports updates using scripts.

<details><summary><b>From Release (Click)</b></summary>

### 2.1 Download

- [Download Original Lepton](https://github.com/black7375/Firefox-UI-Fix/releases/latest/download/Lepton.zip)
- [Download Lepton's photon style](https://github.com/black7375/Firefox-UI-Fix/releases/latest/download/Lepton-Photon-Style.zip)
- [Download Lepton's proton style](https://github.com/black7375/Firefox-UI-Fix/releases/latest/download/Lepton-Proton-Style.zip)

### 2.2 Unzip as Directory

![unzip relase](https://user-images.githubusercontent.com/25581533/135463218-058434bd-c91a-42fd-9c4d-f896b0db29c0.png)

</details>

<details><summary><b>From Latest Code (Click)</b></summary>

### 2.1 Download

**Go to the repo**

- [Original Lepton](https://github.com/black7375/Firefox-UI-Fix)
- [Lepton's photon style](https://github.com/black7375/Firefox-UI-Fix/tree/photon-style)
- [Lepton's proton style](https://github.com/black7375/Firefox-UI-Fix/tree/proton-style)

**Download codes as zip**

- Click the Above right's ":arrow_down: Code" button
- Select ":package: Download Zip"

![Lepton-Download](https://user-images.githubusercontent.com/25581533/120428520-50d13a80-c363-11eb-9832-94df8e0bbc71.png)

### 2.2 Unzip as Directory

![lepton-install-unzip](https://user-images.githubusercontent.com/25581533/120433927-55015600-c36b-11eb-9ff0-9721acc1081d.png)
</details>

<details><summary><b>From Git (Click)</b></summary>

Clone at the profile directory

```sh
# Original Lepton
git clone https://github.com/black7375/Firefox-UI-Fix chrome

# Lepton's photon style
git clone https://github.com/black7375/Firefox-UI-Fix chrome -b photon-style

# Lepton's proton style
git clone https://github.com/black7375/Firefox-UI-Fix chrome -b proton-style

```

![profile-chrome](https://user-images.githubusercontent.com/25581533/120435262-0785e880-c36d-11eb-85bd-b68e9f5646dd.png)

</details>

## 3. Copy Files

<details><summary><b>From Release (Click)</b></summary>

Copy `chrome`, `user.js` to profile directory

![Unziped directory](https://user-images.githubusercontent.com/25581533/135463700-b7f0147c-4fc1-4595-b59b-4034f32bb80f.png)

![Profile directory](https://user-images.githubusercontent.com/25581533/135464133-0a820961-56a5-415f-a46e-39c293cb26c9.png)

</details>

<details><summary><b>From Latest Code (Click)</b></summary>

### 3.1 Copy `user.js` at profile directory

![lepton-userjs](https://user-images.githubusercontent.com/25581533/120434326-da850600-c36b-11eb-85a5-75b7726a4c53.png)
![lepton-userjs-coped](https://user-images.githubusercontent.com/25581533/120434332-dc4ec980-c36b-11eb-9ef2-3d40762e8576.png)

### 3.2 Rename unziped directory to `chrome`

![lepton-install-rename](https://user-images.githubusercontent.com/25581533/120434960-a1996100-c36c-11eb-88f0-0690823692c7.png)

### 3.3 Copy `chrome` to profile directory

![lepton-copy-chrome](https://user-images.githubusercontent.com/25581533/120435262-0785e880-c36d-11eb-85bd-b68e9f5646dd.png)
</details>

<details><summary><b>From Git (Click)</b></summary>

Copy `user.js` to profile directory

![chrome-userjs](https://user-images.githubusercontent.com/25581533/135002745-1ad6bfd7-8e2d-4b55-8ade-1fa3c51f43e0.png)
![lepton-userjs-coped](https://user-images.githubusercontent.com/25581533/120434332-dc4ec980-c36b-11eb-9ef2-3d40762e8576.png)
</details>

## 4. Restart
**Click the `Clear startup cache...` at the top of `about:support`**

![lepton-restart](https://user-images.githubusercontent.com/25581533/120435882-c80bcc00-c36d-11eb-8381-605b4ed8b06f.png)

## 5. Enjoy
![lepton](https://user-images.githubusercontent.com/25581533/120436196-2afd6300-c36e-11eb-800d-44cff2829dfc.png)
