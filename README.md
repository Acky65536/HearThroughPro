# Hear Through Pro

A custom GarageBand project that enables external sound pass-through (ambient sound) even on earphones and headphones that do not natively support features like Live Listen.
Unlike conventional methods, this system uses GarageBand's real-time monitoring along with Apple's built-in plug-ins to tune the incoming audio. If the default tuning doesn't suit you, you can freely customize it to your liking.

## Key Features

* **100% Free & Ad-free:**
  Contains no advertisements or in-app purchases—enjoy external sound pass-through completely free of charge.

* **Works with all earphones & headphones:**
  Brings ambient sound pass-through to devices without built-in transparency features (such as Live Listen).

* **Play games or listen to music simultaneously:**
  Runs in the background so you can hear your surroundings (voices, doorbells, etc.) while gaming, watching videos, or listening to music.

* **Fully customizable audio:**
  Adjust the background noise reduction and sound profile to match your environment and preferences.

* **Author's listening impression:**
  Because it uses `AUSoundIsolation` (AI) to reduce ambient noise, there may be a slight delay, but the sound quality is natural with minimal discomfort.

## Signal Chain & Customization Guide

`Monitoring` > `Compressor (Distance/Dynamics)` > `AUSoundIsolation (Noise Reduction)` > `Equalizer` > `PeakLimiter (Used as Gain)`

You can customize each effect from GarageBand's plug-in settings.

<img width="325" height="150" alt="Plugin Setting" src="https://github.com/user-attachments/assets/0bf44c83-2d77-462a-aa29-0d318821fd06" />

**How to open plug-in settings:**

`Mixer Button` > `Plug-ins & EQ`

<img width="325" height="150" alt="Comp" src="https://github.com/user-attachments/assets/943273c4-7435-4341-b7b6-41b171730c89" />

* **Compressor (Distance/Dynamics):**
  Makes quiet sounds easier to hear while suppressing sudden loud noises (like a slamming door) to protect your ears.
  
  * Default ratio is set to `2.5:1`.
  * Lowering the ratio makes quiet sounds quieter and loud sounds louder.
  * Raising the ratio makes quiet sounds easier to hear and suppresses loud sounds.

  <img width="325" height="150" alt="AUSoundIsolation" src="https://github.com/user-attachments/assets/a8045109-0123-4ed1-a42a-8e4ce02d169b" />

* **AUSoundIsolation (Noise Reduction):**
  Apple's built-in noise isolation feature. Adjust how much background noise (such as air conditioners or street noise) is reduced.

  <img width="325" height="150" alt="EQ" src="https://github.com/user-attachments/assets/bc0c60c6-22dd-4760-ad2f-756a3c160a11" />

* **Visual EQ (Equalizer / Tone Adjustment):**
  Adjusts the balance of bass, mids, and treble. You can boost the mids to hear voices more clearly or cut the lows to reduce low-frequency rumble.

  <img width="325" height="150" alt="PeakLimitter" src="https://github.com/user-attachments/assets/2ff87458-a122-42da-a448-9aab7c223260" />

* **PeakLimiter (Used as Gain):**
  Set to `+30dB` by default to boost the overall output volume.

## Requirements

* **Devices:** iPhone, iPad, Mac
* **OS:** iOS 18 / iPadOS 18 / macOS Sequoia or later recommended *(Created on OS 17.7.10)*
* **App:** GarageBand
* **Recommended Gear:** Earphones or headphones *(Wired strongly recommended to minimize latency)*

## Initial Setup (iOS / iPadOS)

<img width="600" height="649" alt="Settings" src="https://github.com/user-attachments/assets/3949ddbd-63bb-47af-8161-def6adff1012" />

1. Go to `Settings` > `Apps` > `GarageBand`.

<img width="150" height="325" alt="Background App Reflesh" src="https://github.com/user-attachments/assets/60e48841-9288-4865-8cb3-ec060bb9ebf4" />

2. Enable `Background App Refresh`.

<img width="150" height="325" alt="Enable AU Extentions" src="https://github.com/user-attachments/assets/48410786-1a50-464f-9dca-e43f902439f3" />

3. Enable `Enable Apple Audio Unit Extensions`.

4. Download `Hear Through Pro.band.zip`.

<img width="150" height="325" alt="IMG_5155" src="https://github.com/user-attachments/assets/0958bdf5-1156-4f78-a77f-a1dc07cdcede" />
<img width="150" height="325" alt="Uncompress" src="https://github.com/user-attachments/assets/060bcecd-1038-41dc-8082-7a750e853b4a" />

5. Open the **Files** app and unzip `Hear Through Pro.band.zip`.

<img width="325" height="150" alt="Hear Through Pro" src="https://github.com/user-attachments/assets/34a3de47-dca3-42cb-8d6a-0a7b02a593c5" />

6. Open the unzipped `Hear Through Pro.band` in GarageBand.

<img width="649" height="600" alt="Advanced Settings" src="https://github.com/user-attachments/assets/67cdd137-5808-4928-bff0-d4b48b6a394e" />

7. Inside `Hear Through Pro.band`, go to `Settings` > `Advanced`.

<img width="325" height="150" alt="Settings on GarageBand" src="https://github.com/user-attachments/assets/3aba05e4-ccda-4f2e-92ca-a7afce51d038" />

8. Enable `Run in Background`.
   
9. Enable `Multitrack Recording`.

## How to Use

1. Connect your earphones or headphones to your device.

<img width="325" height="150" alt="Hear Through Pro" src="https://github.com/user-attachments/assets/c78e5b9e-a78a-45da-ab50-67edf33801cb" />

2. Open `Hear Through Pro.band` in GarageBand.

<img width="325" height="150" alt="Volume Zero" src="https://github.com/user-attachments/assets/cc8828fd-7128-442b-8a56-6bb5f6d8a0ca" />

3. To protect your ears and gear, make sure the **Hear Through** track volume is set to `0`.

<img width="325" height="150" alt="Monitoring On" src="https://github.com/user-attachments/assets/f34f9a85-8f4b-4454-8642-b5a56135f576" />

4. Turn **Monitoring** ON (the monitoring icon will turn orange).

<img width="325" height="150" alt="Change Volume" src="https://github.com/user-attachments/assets/c898889d-3e54-4550-97a5-82d3a3167c8d" />

5. Adjust the **Hear Through** track volume to a comfortable level.

6. You can now switch to a game or music app, and ambient sound pass-through will continue in the background.

## Q&A

**Q. Is it safe to unplug my earphones/headphones while ambient sound pass-through is active?**

It depends on your setup, but by design, GarageBand does not output monitoring audio through the device's built-in speakers, so feedback (howling) will not occur when switching to the device's own speakers.
However, **if your device is connected to external speakers**, feedback may occur. Please turn off Monitoring before unplugging your earphones/headphones.

**Q. Does using this affect any device behaviors?**

Because this feature uses the device's microphone continuously, device vibration (haptics) will be disabled while it is active. Also, although this rarely happens, some apps may not be able to use the microphone or may not play sound properly while it is running.

## About This Project
This project file contains no copyrighted materials, external audio assets, or third-party plug-ins.


# 日本語 (Japanese)

外部音取り込み機能（ライブリスニングなど）が利用できないイヤホンやヘッドフォンでも外部音を取り込めるようにしました。
しかし、従来の方法とは異なりGarageBandのモニタリング機能を活用して周囲の音を取り込みます。
ただ取り込むだけではなく、Apple純正のプラグインを使ってチューニングいたしました。
また、そのチューニングが自分に合わなかった場合でも、自分の好みに合わせてチューニングが可能です。

## 動作環境

* **対応デバイス:** iPhone, iPad, Mac　<br>
（MacBook や iMac では本体内蔵マイクをそのまま利用できます。Mac mini や Mac Studio など、マイクが内蔵されていないデスクトップ型のMacの場合は、お手数をおかけしますが、マイク付きイヤホンや外付けマイクを接続して入力デバイスを選択してください。）
* **推奨OS:** iOS 18 / iPadOS 18 / macOS Sequoia 以降推奨（※OS 17.7.10で作成）
* **必要アプリ:** GarageBand
* **推奨機器:** イヤホン・ヘッドホン（※遅延防止のため有線を強く推奨）

## 主な特徴

* **完全無料・広告なし:**
  広告や課金要素などは一切含まれておらず、完全無料で外部音取り込みをお楽しみいただけます。
* **全てのイヤホン・ヘッドホンで利用可能:**
  外部音取り込み機能（ライブリスニングなど）が利用できないイヤホン・ヘッドホンで外音を取り込めます。
* **ゲームや音楽を聴きながら使える:**
  バックグラウンドで動作するため、ゲームや動画・音楽を楽しみながら周囲の音（呼びかけやインターホンなど）を同時に聞くことができます。
* **自分好みに音響をカスタマイズ可能:**
  雑音のカット具合や音の聴こえ方を、自分の環境や好みに合わせて自由に調整できます。
* **私の聴感:**
  環境ノイズを減らすAUSoundIsolation(人工知能)を使用しているため、若干遅れて聞こえる場合があります。音質は違和感の少ない自然な聴こえ方です。

## iPhone・iPadで使う場合

### 初回のセットアップ

<img width="554" height="600" alt="Settings" src="https://github.com/user-attachments/assets/3949ddbd-63bb-47af-8161-def6adff1012" />

1. `設定` > `アプリ` > `GarageBand` に移動します。

<img width="277" height="600" alt="Background App Reflesh" src="https://github.com/user-attachments/assets/60e48841-9288-4865-8cb3-ec060bb9ebf4" />

2. `アプリのバックグラウンド更新` を有効にします。

<img width="277" height="600" alt="Enable AU Extentions" src="https://github.com/user-attachments/assets/48410786-1a50-464f-9dca-e43f902439f3" />

3. `Apple製Audio Unit拡張機能を有効にする` を有効にします。

4. `Hear Through Pro.band.zip` をダウンロードします。
   
<img width="277" height="600" alt="IMG_5155" src="https://github.com/user-attachments/assets/0958bdf5-1156-4f78-a77f-a1dc07cdcede" />
<img width="277" height="600" alt="Uncompress" src="https://github.com/user-attachments/assets/060bcecd-1038-41dc-8082-7a750e853b4a" />

5. ファイルアプリを開き、ダウンロードした `Hear Through Pro.band.zip` を解凍します。

<img width="600" height="277" alt="Hear Through Pro" src="https://github.com/user-attachments/assets/34a3de47-dca3-42cb-8d6a-0a7b02a593c5" />

6. 解凍した `Hear Through Pro.band` をGarageBandで開きます。

<img width="600" height="554" alt="Advanced Settings" src="https://github.com/user-attachments/assets/67cdd137-5808-4928-bff0-d4b48b6a394e" />

7. `Hear Through Pro.band` にて、`設定` > `詳細` に移動します。

<img width="600" height="277" alt="Settings on GarageBand" src="https://github.com/user-attachments/assets/3aba05e4-ccda-4f2e-92ca-a7afce51d038" />

8. `バックグラウンドで実行` を有効にします。
   
9. `マルチトラック録音` を有効にします。

### 使い方

1. イヤホン・ヘッドホンを端末に接続します。

<img width="600" height="277" alt="Hear Through Pro" src="https://github.com/user-attachments/assets/c78e5b9e-a78a-45da-ab50-67edf33801cb" />

2. `Hear Through Pro.band` をGarageBandで開きます。

<img width="600" height="277" alt="Volume Zero" src="https://github.com/user-attachments/assets/cc8828fd-7128-442b-8a56-6bb5f6d8a0ca" />

3. 耳や機材へのダメージを防ぐため、Hear Through トラックのボリュームが `0` になっていることを確認してください。

<img width="600" height="277" alt="Monitoring On" src="https://github.com/user-attachments/assets/f34f9a85-8f4b-4454-8642-b5a56135f576" />

4. モニタリングをオンにします（モニタリングのボタンが橙色になります）。

<img width="600" height="277" alt="Change Volume" src="https://github.com/user-attachments/assets/c898889d-3e54-4550-97a5-82d3a3167c8d" />

5. Hear Through トラックのボリュームを調整します。

6. そのままゲームや音楽アプリを開いても、バックグラウンドで外音取り込みが継続します。

### 信号の流れ（シグナルチェーン）とカスタマイズ方法

`モニタリング` > `Multiband Compressor（音の遠近補正）` > `AUSoundIsolation（環境ノイズ除去）` > `Equalizer（補正用）` > `PeakLimiter（ゲインとして使用）` > `Equalizer（Visual EQ）`

GarageBandのプラグイン設定画面から、各エフェクトを自由にカスタマイズできます。

<img width="600" height="277" alt="Plugin Setting" src="https://github.com/user-attachments/assets/0bf44c83-2d77-462a-aa29-0d318821fd06" />

**プラグイン設定画面を開く方法**

`ミキサーボタン` > `プラグインとEQ`

<img width="600" height="277" alt="Comp" src="https://github.com/user-attachments/assets/943273c4-7435-4341-b7b6-41b171730c89" />

* **Compressor（音の遠近補正）:**
  小さな音を聞き取りやすくしつつ、ドアが閉まる音などの「突然の大きな音」を抑えて耳を守る役割をします。
  
  * デフォルトでは `2.5:1` に設定されています。
  * 比率を下げるほど、小さな音が聞こえにくく、大きな音が大きく聞こえます。
  * 比率を上げるほど、小さな音を聞こえやすくし、大きな音を抑えます。
  
<img width="600" height="277" alt="AUSoundIsolation" src="https://github.com/user-attachments/assets/a8045109-0123-4ed1-a42a-8e4ce02d169b" />

* **AUSoundIsolation（環境ノイズ除去）:**
  Apple純正のノイズ分離機能です。エアコンの音や街の騒音などの「環境ノイズ」をどれくらい減らすかを調整できます。

<img width="600" height="277" alt="PeakLimitter" src="https://github.com/user-attachments/assets/2ff87458-a122-42da-a448-9aab7c223260" />

* **PeakLimiter（ゲインとして使用）:**
  デフォルトでは +30dB に設定してあります。

<img width="600" height="277" alt="EQ" src="https://github.com/user-attachments/assets/bc0c60c6-22dd-4760-ad2f-756a3c160a11" />

* **Visual EQ（イコライザー / 音質調整）:**
  低音・中音・高音のバランスを調整できます。「人の声をもっとハッキリさせたい（中音域アップ）」「ゴーッという低い雑音を減らしたい（低音域カット）」といった調整が可能です。

## Macで使う場合

### 初回のセットアップ

1. `Hear Through Pro.band.zip` をダウンロードします。

<img width="600" height="574" alt="Uncompress (macOS)" src="https://github.com/user-attachments/assets/1d513776-ee39-42fa-baa0-f1aad373c3a2" />

2. Finderやデスクトップを開き、ダウンロードした `Hear Through Pro.band.zip` を解凍します。

<img width="600" height="708" alt="Hear Through Pro (macOS)" src="https://github.com/user-attachments/assets/14d154a1-15a1-43cc-8bb1-9be4660ab848" />

3. 解凍した `Hear Through Pro.band` をGarageBandで開きます。

4. `command + ,` でGarageBandの設定を開きます。

<img width="600" height="519" alt="Settings (macOS)" src="https://github.com/user-attachments/assets/bc142335-a36c-4dfb-9f31-8b877bd555a5" />

5. `Apple製Audio Unit拡張機能を有効にする` を有効にします。

<img width="600" height="519" alt="Settings 2 (macOS)" src="https://github.com/user-attachments/assets/5961ab44-d713-4471-b61d-b314c4aabc35" />

6. 入力デバイスが `本体のマイク`、 出力デバイスが `外部ヘッドホン` になっていることをご確認ください。

7. 設定を閉じます。

<img width="350" height="228" alt="Track Setting (macOS)" src="https://github.com/user-attachments/assets/bcb9ccc5-1386-4194-a071-2676c063dc30" />

8. エディター上で `option + t` でトラックヘッダの設定を開きます。

<img width="600" height="319" alt="Track Setting 2 (macOS)" src="https://github.com/user-attachments/assets/c1c0e708-8afd-4f47-a193-f43aa17fbceb" />

9. `Mute`、 `Solo`、 `Record Enable`、 `Input Monitoring` が有効になっていることをご確認ください。

### 使い方

1. イヤホン・ヘッドホンを端末に接続します。

<img width="600" height="708" alt="Hear Through Pro (macOS)" src="https://github.com/user-attachments/assets/5bba438d-2105-4f22-a566-56f89324162c" />

2. `Hear Through Pro.band` をGarageBandで開きます。

<img width="600" height="519" alt="Settings 2 (macOS)" src="https://github.com/user-attachments/assets/213b6917-12b5-4c23-9281-1fb680ceb16d" />

3. `command + ,` でGarageBandの設定を開き、入力デバイスが `本体のマイク`、 出力デバイスが `外部ヘッドホン` になっていることをご確認ください。

<img width="600" height="458" alt="Volume Zero (macOS)" src="https://github.com/user-attachments/assets/fcdc331c-7573-49f6-b3bd-c028e0ca0dc1" />

4. 耳や機材へのダメージを防ぐため、Hear Through トラックのボリュームが `0` になっていることを確認してください。

<img width="600" height="475" alt="Monitoring On (macOS)" src="https://github.com/user-attachments/assets/d59396f8-0546-45bf-8923-c9b09ef9e3a0" />

5. モニタリングをオンにします（モニタリングのボタンが橙色になります）。

<img width="600" height="526" alt="Change Volume (macOS)" src="https://github.com/user-attachments/assets/e9909af6-acf2-4f8c-bd3e-41b57dbb11fd" />

6. Hear Through トラックのボリュームを調整します。

7. そのままゲームや音楽アプリを開いても、バックグラウンドで外音取り込みが継続します。

### 信号の流れ（シグナルチェーン）とカスタマイズ方法

`モニタリング` > `Multiband Compressor（音の遠近補正）` > `AUSoundIsolation（環境ノイズ除去）` > `Equalizer（補正用）` > `PeakLimiter（ゲインとして使用）` > `Equalizer（Visual EQ）`

GarageBandのプラグイン設定画面から、各エフェクトを自由にカスタマイズできます。

<img width="350" height="228" alt="Plugin Setting (macOS)" src="https://github.com/user-attachments/assets/c9fd306b-5c3b-4f5a-a07f-ada523551f28" />

**プラグイン設定画面を開く方法**

`ミキサーボタン` > `プラグインとEQ`

<img width="600" height="897.6" alt="Comp (macOS)" src="https://github.com/user-attachments/assets/ab6ecf68-1f95-46b2-8a97-3558357ee176" />
<img width="700" height="155" alt="Comp 2 (macOS)" src="https://github.com/user-attachments/assets/41f42619-58c7-4eaa-989a-e6229226c7d3" />

* **Multiband Compressor（音の遠近補正）:**
  小さな音を聞き取りやすくしつつ、ドアが閉まる音などの「突然の大きな音」を抑えて耳を守る役割をします。
  
  * デフォルトでは `2.5:1` に設定されています。
  * 比率を下げるほど、小さな音が聞こえにくく、大きな音が大きく聞こえます。
  * 比率を上げるほど、小さな音を聞こえやすくし、大きな音を抑えます。
  * 耳や機材へのダメージを防ぐため、高音になるほど、大きな音を抑えています。

<img width="600" height="216" alt="AUSoundIsolation (macOS)" src="https://github.com/user-attachments/assets/1f58a7ad-2a8a-48fc-b143-3be215e3fd90" />

* **AUSoundIsolation（環境ノイズ除去）:**
  Apple純正のノイズ分離機能です。エアコンの音や街の騒音などの「環境ノイズ」をどれくらい減らすかを調整できます。

* **PeakLimiter（ゲインとして使用）:**
  デフォルトでは +30dB に設定してあります。

<img width="350" height="228" alt="EQ (macOS)" src="https://github.com/user-attachments/assets/347ff438-057c-4daf-a12d-a5b48f69a691" />

* **Visual EQ（イコライザー / 音質調整）:**
  低音・中音・高音のバランスを調整できます。「人の声をもっとハッキリさせたい（中音域アップ）」「ゴーッという低い雑音を減らしたい（低音域カット）」といった調整が可能です。

## Q&A

**Q. 外音取り込みをした状態でイヤホン・ヘッドホンを抜いても大丈夫ですか？**

場合によって異なりますが、GarageBandのシステム上、デバイス本体のスピーカーからはモニタリングしないためハウリングもしません。外部ヘッドホン・イヤホンから本体のスピーカーに切り替わる場合なら大丈夫です。
ただし、**外部スピーカーに接続している場合**はハウリングする可能性がございますので、モニタリングをオフにしてからイヤホン・ヘッドホンをお抜きください。

**Q. 外部音取り込みによって挙動が変わったりしませんか？**

外部音取り込みは本体のマイクを使うため、デバイスの振動が機能しなくなります。
また、このようなことはほとんどございませんが、アプリによってはマイクが利用できなかったり音が鳴らない場合もございます。

**Q. ノイズキャンセリングはできますか？**

AirPodsなどのような「周囲の音を打ち消す機能（アクティブノイズキャンセリング）」は備わっていないため、できません。
GarageBandには逆位相に変換するプラグインがデフォルトで組み込まれていないことと、環境ノイズを減らす `AUSoundIsolation` で遅延が発生するため、理論上不可能です。

## 本プロジェクトについて

本プロジェクトには著作物、オーディオ素材、プラグインなどは含まれておりません。
