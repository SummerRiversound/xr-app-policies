---
---

# Deskloom

XR 글래스로 MacBook 화면의 왼쪽, 오른쪽, 위에 Mac의 다른 화면을 유리판처럼 펼쳐요.

Deskloom unfolds your Mac's other displays as glass screens around your MacBook, in Android XR glasses.

Deskloom은 두 부분이에요. 안경의 Deskloom은 Google Play에서, Mac의 Deskloom은 이 페이지에서 무료로 받아요. Mac 앱이 Mac의 화면을 같은 로컬 네트워크의 안경으로 바로 보내요. 계정도 중간 서버도 없고, 화면 영상은 늘 암호화돼요.

Deskloom has two parts: the app on your glasses, from Google Play, and the free Deskloom app for your Mac, from this page. The Mac app sends your Mac's screens straight to your glasses over your own local network. There is no account and no server in between, and the picture is always encrypted.

## 필요한 것 / What you need

- Google Play의 Deskloom이 설치된 Android XR 글래스 / Android XR glasses with Deskloom from Google Play
- Apple silicon(M1 이상) MacBook, macOS 26 이상 / A MacBook with Apple silicon (M1 or later) and macOS 26 or later
- 같은 로컬 네트워크(같은 Wi-Fi)에 있는 Mac과 안경 / The Mac and the glasses on the same local network (the same Wi-Fi)

## Mac 앱 받기 / Get the Mac app

**[Mac용 Deskloom 내려받기 (Apple silicon) / Download Deskloom for Mac (Apple silicon)](https://summerriversound.github.io/xr-app-policies/xr-virtual-desktop/download/Deskloom-0.1.0.zip)**

## 설치와 처음 실행 / Install and first run

1. 내려받은 zip을 풀고 `Deskloom`을 응용 프로그램(Applications) 폴더로 옮겨요. / Unzip the download and move `Deskloom` into Applications.
2. Deskloom을 열면 메뉴 막대에 아이콘이 생기고, 메뉴에 6자리 페어링 코드가 보여요. / Open Deskloom. It sits in the menu bar, and its menu shows a 6-digit pairing code.
3. macOS가 로컬 네트워크의 기기를 찾도록 허용할지, 키체인에 접근하도록 허용할지 물으면 허용해요. / If macOS asks to let Deskloom find devices on your local network, or to use the Keychain, allow it.
4. 시스템 설정 > 개인정보 보호 및 보안 > 화면 및 시스템 오디오 녹음에서 Deskloom을 켜요. macOS가 다시 열라고 하면 Deskloom을 종료하고 다시 열어요. 허용하기 전에는 안경에 테스트 화면이 보여요. / Turn on Deskloom in System Settings > Privacy & Security > Screen & System Audio Recording. If macOS asks you to reopen it, quit Deskloom and open it again. Until then your glasses get a test picture.
5. 안경에서 Deskloom을 열고 「내 Mac 찾기」에서 이 Mac을 고른 뒤(목록에 없으면 메뉴의 주소를 입력해요) Mac 메뉴에 보이는 코드를 입력해요. 다음부터는 코드 없이 연결돼요. / Open Deskloom on your glasses, choose this Mac under Find my Mac (or type the address the menu shows), and enter the code the Mac menu shows. After that the glasses connect without a code.

macOS의 디스플레이 배치에서 Mac의 왼쪽, 오른쪽, 위에 둔 화면이 안경에서 유리 화면으로 펼쳐져요(최대 3개). 외장 모니터가 없으면 메뉴의 「가상 화면」에서 1이나 2를 골라요(디스플레이가 하나뿐인 Mac에서는 처음부터 1이에요). 안경이 연결된 동안 Mac 옆에 안경에서만 보이는 화면이 생겨요. 입력은 평소처럼 Mac의 키보드와 마우스로 해요.

Displays that macOS arranges to the left, the right or above your Mac unfold in the glasses as glass screens (up to three). With no external monitor, choose 1 or 2 under Virtual Screens in the menu (a Mac with only one display starts at 1): while your glasses are connected, macOS gets screens beside your Mac that only the glasses show. Keep typing and pointing with the Mac's own keyboard and mouse.

메뉴의 「로그인 시 열기」를 켜면 Mac을 켤 때 Deskloom이 저절로 열려요. / Turn on Open at Login in the menu to start Deskloom with your Mac.

## 지우기 / Removing it

- 페어링한 안경 지우기: 메뉴의 「모든 안경 지우기…」 → 「지우기」 / Forget paired glasses: "Forget All Glasses…" in the menu, then "Forget".
- Mac에서 모두 지우기: 메뉴에서 종료하고, 키체인 접근(Keychain Access)에서 "Deskloom paired glasses" 항목을 삭제한 뒤 응용 프로그램 폴더의 Deskloom을 휴지통으로 옮겨요. / Remove everything from the Mac: quit Deskloom from its menu, delete the "Deskloom paired glasses" item in Keychain Access, then move Deskloom from Applications to the Trash.

## 개인정보 / Privacy

Deskloom은 개발자나 다른 누구에게도 정보를 보내지 않아요. / Deskloom sends nothing to the developer or anyone else. [개인정보처리방침 / Privacy policy](privacy/)

문의 / Contact: summer.riversound@gmail.com
