---
---

# Deskloom 개인정보처리방침 / Privacy Policy

시행일 / Effective: 2026-12-02

## 한국어

Deskloom은 Android XR 글래스에서 Mac의 화면을 보여 주는 앱입니다. 안경의 Deskloom 앱과 Mac의 Deskloom 앱, 두 부분으로 이루어지며, SummerRiversound(이하 "개발자")가 만들고 Google Play에 게시합니다. 이 방침은 두 앱 모두에 적용됩니다.

**요약: Deskloom에는 서버도 계정도 없습니다. 주고받는 정보는 사용자의 로컬 네트워크 안에서 사용자의 안경과 사용자의 Mac 사이에서만 오가며, 개발자는 아무것도 받지 않습니다.**

- **Mac 화면을 안경으로 보냅니다.** 안경이 연결되어 있는 동안, Mac 앱은 Mac의 디스플레이에 보이는 내용(창, 문서, 알림 등 화면에 떠 있는 모든 것)을 영상으로 만들어 로컬 네트워크로 안경에 보냅니다. 영상은 늘 암호화되며(DTLS-SRTP), 그 Mac과 그 안경만 풀 수 있습니다. 어느 쪽에서도 녹화하거나 저장하지 않습니다. 소리는 보내지 않습니다.
- **가상 화면.** Mac 메뉴에서 가상 화면을 켜면(디스플레이가 하나뿐인 Mac에서는 처음부터 1개가 켜져 있습니다), 안경이 연결되어 있는 동안 Mac에 안경에서만 보이는 디스플레이가 1개나 2개 더해집니다. 이 화면에 옮긴 내용도 다른 화면처럼 안경으로 보냅니다. 가상 화면은 연결이 끝나면 없어집니다. Mac은 고른 개수와 macOS가 가상 화면을 놓은 자리를 Mac 앱의 설정에 기억합니다.
- **로컬 네트워크 안에서만.** 두 앱은 사설·로컬 네트워크 주소끼리만 연결하고, 중계 서버나 인터넷 서버(STUN, TURN)를 쓰지 않습니다. Mac 앱은 같은 네트워크의 안경이 찾을 수 있도록 Mac의 이름을 로컬 네트워크에 알립니다.
- **두 기기가 주고받는 다른 정보.** 안경은 처음 쓸 때 만든 무작위 ID와 안경의 기기 모델 이름을, Mac은 Mac의 ID와 Mac의 이름(컴퓨터 이름), 디스플레이 배치, 그리고 Mac이 잠들었는지, Mac 앱이 닫혔는지, 화면 기록 권한이 꺼져 있는지 같은 상태를 보냅니다. 연결을 위해 두 기기의 로컬 네트워크 주소, 페어링 메시지, 화면 크기 요청, 연결 확인 신호도 오갑니다. 이 메시지는 영상과 달리 암호화되지 않아 같은 로컬 네트워크의 다른 기기가 읽을 수 있습니다. 다만 페어링은 6자리 코드를 보내지 않고 키를 만드는 방식(J-PAKE)이라 이 메시지를 읽어도 코드나 키를 알 수 없고, 연결을 시작할 때마다 페어링 키로 서로를 확인하므로 다른 기기가 사용자의 Mac이나 안경인 척할 수 없습니다.
- **저장하는 것.**
  - 안경: 앱 전용 저장공간에 다음을 저장합니다. 이 정보는 클라우드 백업이나 새 기기로의 이전에 포함되지 않습니다.
    - 안경의 무작위 ID.
    - 페어링한 Mac마다 그 Mac의 ID, 이름, 마지막으로 연결한 로컬 네트워크 주소, 페어링 키. 페어링 키는 기기의 Android Keystore에 있는 키로 암호화합니다.
    - Mac마다 고른 화면 크기(작게·보통·크게)와 그 Mac의 ID. 최대 16개입니다.
    - 네트워크에서 찾은 Mac의 이름과 주소는 목록이 떠 있는 동안만 메모리에 두고 저장하지 않습니다.
  - Mac: 로그인 키체인의 "Deskloom paired glasses" 항목 하나에 Mac의 ID와, 페어링한 안경마다 그 ID·이름·페어링 키를 저장합니다. 가상 화면 설정은 Mac 앱의 설정에 저장합니다.
  - 화면 영상은 어느 기기에도 저장하지 않습니다.
- **지우는 방법.**
  - 안경: Deskloom을 삭제하거나, 시스템 설정에서 Deskloom의 저장공간을 지웁니다. 페어링한 Mac 기록과 화면 크기가 모두 지워집니다.
  - Mac: 메뉴 막대의 Deskloom 메뉴에서 「모든 안경 지우기…」를 누르고 「지우기」로 확인하면 페어링한 안경이 모두 지워집니다(다시 쓰려면 코드로 다시 페어링합니다). Mac의 ID까지 모두 지우려면 키체인 접근(Keychain Access)에서 "Deskloom paired glasses" 항목을 삭제한 뒤 Deskloom 앱을 삭제합니다.
  - 개발자는 이 정보를 받지 않으므로 개발자 쪽에서 지울 정보는 없습니다.
- **쓰지 않는 것.** 안경 앱은 카메라, 마이크, 위치, 연락처, 파일을 쓰지 않고, 안경에서 Mac으로 키보드나 마우스 입력을 보내지 않습니다. 광고, 분석, 오류 보고 도구가 없습니다. 안경 앱은 Unity 엔진으로 만들었고, Unity의 분석·성능 보고·오류 보고 기능은 모두 꺼져 있습니다.
- **Mac의 권한.** Mac 앱은 화면을 보내기 위해 화면 기록 권한을, 안경과 연결하기 위해 로컬 네트워크 권한을, 페어링 기록을 위해 키체인 접근을 macOS에 요청합니다.
- **구매.** 안경 앱은 Google Play에서 유료로 판매되며 결제는 Google Play가 처리합니다. 개발자는 결제 정보를 받지 않습니다. 앱 안에는 결제가 없습니다.
- **제3자 제공 없음.** 개발자가 받는 정보가 없으므로 제3자에게 제공하거나 판매하는 정보도 없습니다.
- **아동.** Deskloom은 아동을 대상으로 하지 않습니다.
- **변경.** 이 방침이 바뀌면 이 페이지에 새 시행일과 함께 게시합니다.
- **문의.** SummerRiversound, summer.riversound@gmail.com

## English

Deskloom shows a Mac's screens in Android XR glasses. It has two parts, the Deskloom app on the glasses and the Deskloom app on the Mac, and is made and published on Google Play by SummerRiversound ("the developer"). This policy covers both.

**In short: Deskloom has no servers and no accounts. What it sends goes only between your glasses and your own Mac on your local network. The developer receives nothing.**

- **Your Mac's screens are sent to your glasses.** While your glasses are connected, the Mac app turns what its displays show (windows, documents, notifications: everything on screen) into video and sends it to the glasses over your local network. The video is always encrypted (DTLS-SRTP) and only that Mac and those glasses can decrypt it. Neither side records or stores it. No sound is sent.
- **Virtual Screens.** When you turn on Virtual Screens in the Mac menu (on a Mac with only one display, one is on from the start), macOS gets one or two extra displays that only your glasses show, for as long as the glasses are connected. What you move onto them is sent like any other screen. They are removed when the connection ends. The Mac app remembers how many you chose and where macOS placed them, in its own settings.
- **Local network only.** Both apps connect only between private and local network addresses and use no relay or internet server (no STUN or TURN). The Mac app announces the Mac's name on your local network so your glasses can find it.
- **Other information the two devices exchange.** The glasses send a random ID made when the app is first used and the glasses' model name; the Mac sends its ID, its name (the Computer Name), its display arrangement, and its state, such as whether it is going to sleep, the Mac app is quitting or Screen Recording is off. To set up the connection they also exchange both devices' local network addresses, pairing messages, picture-size requests and keep-alive messages. Unlike the video, these messages are not encrypted, so another device on the same local network could read them. Pairing makes a key without ever sending the 6-digit code (J-PAKE), so reading the messages reveals neither the code nor the key, and every connection is checked with the pairing key, so no other device can pose as your Mac or your glasses.
- **What is stored.**
  - Glasses: the following, in the app's private storage. None of it is included in cloud backup or in transfer to a new device.
    - The random ID.
    - For each paired Mac, its ID, name, the local network address it was last reached at, and the pairing key, encrypted with a key held in the device's Android Keystore.
    - The screen size you chose for each Mac (Small, Medium or Large) with that Mac's ID, for up to 16 Macs.
    - The names and addresses of Macs found on the network are kept in memory only while the list is shown, never stored.
  - Mac: one item in your login Keychain, "Deskloom paired glasses", holding the Mac's ID and, for each paired pair of glasses, its ID, name and pairing key. The Virtual Screens settings are kept in the Mac app's settings.
  - Screen video is not stored on either device.
- **Deleting it.**
  - Glasses: uninstall Deskloom, or clear its storage in system settings. This removes every paired Mac and every screen size.
  - Mac: in the Deskloom menu in the menu bar, choose "Forget All Glasses…" and confirm with "Forget"; every paired pair of glasses is removed and needs a code to pair again. To remove the Mac's ID as well, delete the "Deskloom paired glasses" item in Keychain Access, then delete the Deskloom app.
  - The developer never receives this information, so the developer holds nothing to delete.
- **Not used.** The glasses app does not use the camera, microphone, location, contacts or files, and sends no keyboard or mouse input to the Mac. There are no ads, analytics or crash reporting. The glasses app is made with the Unity engine; Unity's analytics, performance reporting and crash reporting are all switched off.
- **Permissions on the Mac.** The Mac app asks macOS for Screen Recording to send your screens, for local network access to reach your glasses, and for Keychain access to keep the pairing records.
- **Purchase.** The glasses app is sold on Google Play, which handles the payment; the developer receives no payment details. There are no purchases inside the app.
- **No sharing.** The developer receives no data, so none is shared with or sold to third parties.
- **Children.** Deskloom is not directed at children.
- **Changes.** Any change to this policy will be posted on this page with a new effective date.
- **Contact.** SummerRiversound, summer.riversound@gmail.com
