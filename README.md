# AMBIENTWS — Ambient Workstation

**Raspberry Pi Pico 2 で動く、鳴らしっぱなしのアンビエント・ワークステーション。**
3つの音源エンジンを16ステップのシーケンサーが自動で指揮し続けます。電源を入れて放っておくだけで、音が生まれ続けます。

![AMBIENTWS browser](docs/browser.png)

## 特長

- **CHRONOS** — グラニュラー。小さな音の粒を雲のように重ねます(低い地鳴りとコードトーン)
- **PHYSICS** — 物理モデル。弾弦・マリンバ・ベルなどを計算で鳴らします(メロディとアルペジオ)
- **PULSE** — クリック、ピン、ノイズ、低いパルスの4トラック。トラックごとに長さが違い、リズムがずれながら巡ります
- **Conductor** — KOSMOS2 由来の16ステップ・シーケンサー。リズム、アルペジオ、呼吸(無音)、自動キーチェンジを自動で行います
- **USB MIDI** — ノート出力(A/B/C/D/PULSE)、クロック出力、外部クロック追従、PadLink、8エンコーダー対応

## 動かす

| 版 | 入手先 |
| --- | --- |
| ブラウザ | <https://plantssystem.github.io/AMBIENTWS/AMBIENTWS.html> (Web Audio + Web MIDI) |
| Raspberry Pi Pico 2 | [AMBIENTWS.ino.uf2](https://github.com/plantssystem/AMBIENTWS/releases/download/v0.4.0/AMBIENTWS.ino.uf2)(書き込み方は下記) |
| Linux | AppImage → [Releases](https://github.com/plantssystem/AMBIENTWS/releases) |
| PS Vita | VPK → [Releases](https://github.com/plantssystem/AMBIENTWS/releases) |

### Pico 2 版

必要なもの:

- Raspberry Pi Pico 2
- Waveshare Pico-Audio(PCM5101A 搭載品で確認。CS4344 搭載の Rev2.1 はピン定義の調整が必要です)
- Waveshare Pico-LCD-1.3(240×240、十字キー、A/B/X/Y、ジョイスティック)

書き込み方(UF2):

1. Pico 2 の **BOOTSEL ボタンを押したまま** USB でパソコンにつなぎます。
2. `RP2350` というドライブが現れたら、ボタンを離します。
3. [AMBIENTWS.ino.uf2](https://github.com/plantssystem/AMBIENTWS/releases/download/v0.4.0/AMBIENTWS.ino.uf2) をそのドライブにドラッグ&ドロップします。
4. 自動で再起動し、スプラッシュ画面のあと音が鳴り始めます。

> Linux でドライブが自動でマウントされないときは、`lsblk` で Pico 2 のデバイス名(例: `sda1`)を確認してから手動でマウントしてください。
> 書き込み直すときも、同じように BOOTSEL を押したままつなぎます。

## 操作

| 操作 | できること |
| --- | --- |
| ジョイスティック押し込み | ページを次へ(KOSMOS2 → CHRONOS → PHYSICS → PULSE → MIDI) |
| 十字キー 上・下 | パラメータを選ぶ |
| 十字キー 左・右 | 値を変える(押している間は変わり続ける) |
| A / B / X / Y | ページごとの切り替え |

| ページ | A | B | X | Y |
| --- | --- | --- | --- | --- |
| KOSMOS2 | Run/Stop | Breath | Scale | Auto Key |
| CHRONOS | Freeze | AutoPan | Wave | Tone |
| PHYSICS | Pluck | Model | Body | Chord |
| PULSE | On/Off | New Pattern | Scale/Free | Link |
| MIDI | Note Out | Clock Out | Panic | Send Start |

<table>
<tr>
<td><img src="docs/lcd-kosmos2.png" width="240"><br>KOSMOS2</td>
<td><img src="docs/lcd-chronos.png" width="240"><br>CHRONOS</td>
<td><img src="docs/lcd-physics.png" width="240"><br>PHYSICS</td>
</tr>
<tr>
<td><img src="docs/lcd-pulse.png" width="240"><br>PULSE</td>
<td><img src="docs/lcd-midi.png" width="240"><br>MIDI</td>
<td></td>
</tr>
</table>

※ 画像はブラウザ版の LCD 再現表示です。

## MIDI

### 出力(初期チャンネル)

| パート | ch | 担当 |
| --- | --- | --- |
| A | 2 | メロディ(アルペジオ・手弾き込み) |
| B | 3 | 低い地鳴り |
| C | 4 | コードトーン |
| D | 5 | 控えめな16分の揺れ |
| PULSE | 10 | 4トラック(ノート 37 / 76 / 42 / 36) |

チャンネルは MIDI ページで変更できます(0 でオフ)。クロック(24ppqn)と Start/Stop は内部テンポで動いているときだけ送ります。

### 外部クロック

MIDI クロックと Start / Continue / Stop に追従します。クロックが約0.5秒途切れると内部テンポに戻ります。

### PadLink(RGB Keypad など / ch1)

| すること | 送るもの |
| --- | --- |
| PHYSICS を弾く | ノート 60–71 |
| Run/Stop、Freeze、PULSE を作り直す | ノート 80、81、82 |
| 音量、Density、Key(±12)、Tempo、Scale | CC 7、20、21、22、23 |
| ガチャ、初期化、Mute | CC 30、31、32 |

## ENCODER CONTROLLER

8個のロータリーエンコーダー(USB MIDI)で主要な値を直接回せます。相対 CC(64=0、65=+1、63=-1)、どのチャンネルでも受け付けます。

| 操作 | CC | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 回す | 70–77 | Tempo | Density | Wet | Glide | Grain | Physics | Pulse | Drift |
| 押しながら回す | 90–97 | Key | Scale | Feedback | Spread | Tone | Decay | P.Dens | Bright |
| 押して離す | 80–87 | Run | Breath | Mute | Freeze | Wave | Model | PULSE | Pattern |

Linux では、USB MIDI をつなぐだけでは Pico 2 に届きません。ALSA で接続します。

```sh
aconnect -l                # クライアント番号を確認
aconnect 24:0 20:0         # 例: エンコーダー → Pico 2
```

## トラブルシュート

- **しばらく鳴らない** — Breath が有効だと 5〜8 秒ほど意図的に無音になります
- **エンコーダーが反応しない(Linux)** — `aconnect -l` で接続を確認。抜き差しでクライアント番号が変わります
- **AppImage で MIDI が blocked** — 最新の AppImage(1.1 以降)を使ってください

## クレジット

created by plantssystem

- X: <https://x.com/plantssystem89>
- GitHub: <https://github.com/plantssystem>
