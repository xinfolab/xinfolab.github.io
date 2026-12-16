---
layout: page
title: Saydraft 개인정보처리방침
description: Saydraft가 정보를 다루는 방법
---

# Saydraft 개인정보처리방침


[English](#saydraft-privacy-policy)

시행일: 2026년 12월 16일

Saydraft는 노트와 녹음을 사용자의 기기에 저장하는 노트 앱입니다. 개발자는 사용자의 노트, 녹음, 계정 정보를 수집하지 않으며, 이를 받는 서버도 운영하지 않습니다. 앱에는 광고, 사용 분석, 오류 수집 도구가 없습니다.

## 기기에 저장하는 정보

| 정보 | 용도 | 기기 밖으로 전송 |
|---|---|---|
| 노트와 이미지 | 노트 작성과 표시 | Drive 동기화를 켰을 때, Android 자동 백업을 쓸 때, 사용자가 내보내거나 백업할 때, 다른 앱에서 열 때 |
| 녹음, 입력 시점, 녹음 이름, 북마크 | 녹음 재생, 녹음 중에 입력한 글과 북마크한 위치 찾기 | 사용자가 내보내거나 백업에 넣을 때만 |
| 앱 설정 | 테마, 글자 크기 등의 설정 유지 | Android 자동 백업을 쓸 때 |
| 연결한 Google 계정의 이메일 주소 | 설정 화면에 연결한 계정 표시 | 전송하지 않음 |

## 권한

- **마이크**: 사용자가 녹음을 시작했을 때만 씁니다. 다른 앱으로 이동해도 녹음을 이어 가며, 녹음하는 동안 알림을 표시합니다.
- **알림**: 녹음 중이라는 것을 알릴 때 씁니다.
- **인터넷**: Google Drive와 동기화하고, 노트에 넣은 웹 이미지를 불러올 때 씁니다.

사진은 Android의 사진 선택기에서 고른 것만 가져오며, 카메라는 기기의 카메라 앱을 사용합니다. 사진첩 전체와 카메라에 접근하는 권한은 요청하지 않습니다.

## Google Drive 동기화

동기화는 사용자가 Drive에 연결했을 때만 동작합니다.

- 앱은 노트와 이미지를 사용자의 Google Drive와 직접 주고받습니다. 개발자의 서버를 거치지 않습니다.
- 앱은 `drive.file` 권한만 요청하므로 Drive에서 앱이 만든 파일과 폴더만 다룹니다. Drive의 다른 파일은 볼 수 없습니다.
- 녹음, 오디오와 영상 파일, 20MB가 넘는 파일은 올리지 않습니다.
- 연결한 계정을 표시하려고 Drive에서 이메일 주소를 읽어 기기에 저장하며, 연결을 해제하면 지웁니다.

앱은 Google API에서 받은 정보를 동기화에만 쓰며, 다른 곳에 전송하거나 광고에 쓰지 않습니다. Google API에서 받은 정보의 사용은 제한적 사용 요건을 포함한 [Google API 서비스 사용자 데이터 정책](https://developers.google.com/terms/api-services-user-data-policy)을 따릅니다.

## Android 자동 백업

기기에서 Google 백업을 켜 두었으면 Android가 노트, 이미지, 앱 설정을 사용자의 Google 계정에 백업합니다. 녹음, 휴지통, 동기화 계정 정보는 백업하지 않습니다. 백업은 기기의 설정에서 끌 수 있습니다.

## 다른 곳으로 전송하는 경우

- **내보내기**: 사용자가 고른 앱에 노트, 이미지, 녹음을 전달합니다. 전달한 뒤에는 그 앱의 방침을 따릅니다.
- **백업**: 설정의 백업은 전체 노트와 이미지를 zip 파일 하나로 만들어 사용자가 고른 곳에 저장합니다. 녹음은 사용자가 고른 경우에만 넣습니다. 저장한 파일은 암호화하지 않으며, 클라우드 앱을 고르면 그 서비스에 저장됩니다.
- **다른 앱의 노트 접근**: 사용자가 파일 앱이나 다른 앱의 파일 고르기 화면에서 Saydraft의 노트나 이미지, 폴더를 고르면 그 앱이 고른 항목을 읽고 고칠 수 있습니다. 녹음과 휴지통은 다른 앱에 보이지 않습니다.
- **웹 이미지**: 노트에 웹 이미지 주소가 있으면 노트를 열 때 그 주소에서 이미지를 불러옵니다. 이때 이미지를 제공하는 서버에 기기의 IP 주소가 전달됩니다.
- **링크**: 노트의 웹 링크를 누르면 브라우저에서 엽니다.

Drive 연결에는 Google Play 서비스를, 노트 표시에는 Android WebView를 사용합니다. Google이 이 구성 요소로 처리하는 정보에는 [Google 개인정보처리방침](https://policies.google.com/privacy)이 적용됩니다.

## 보관과 삭제

- 앱에서 삭제한 노트는 휴지통에 30일 동안 보관한 뒤 지웁니다. 휴지통을 비우면 바로 지웁니다.
- 앱을 제거하면 기기에 있는 노트, 녹음, 설정이 모두 지워집니다.
- Drive에 올린 파일은 앱을 제거하거나 연결을 해제해도 남습니다. Drive에서 직접 지울 수 있습니다.
- 앱의 Drive 접근 권한은 앱 설정의 `연결 해제`나 [Google 계정의 연결된 앱 관리](https://myaccount.google.com/connections)에서 취소할 수 있습니다.

## 방침 변경

방침이 바뀌면 이 페이지에 게시하고 시행일을 고칩니다.

## 문의

[xinfolab@gmail.com](mailto:xinfolab@gmail.com)

---

<div lang="en" markdown="1">

# Saydraft Privacy Policy

Effective date: December 16, 2026

Saydraft is a note-taking app that stores your notes and recordings on your device. The developer does not collect your notes, recordings, or account information, and does not run a server that receives them. The app contains no advertising, analytics, or crash-reporting tools.

## Information stored on your device

| Information | Purpose | Sent off your device |
|---|---|---|
| Notes and images | Writing and displaying notes | When Drive sync is on, when Android Auto Backup is in use, when you export or back them up, or when you open them in another app |
| Recordings, typing times, recording names, and bookmarks | Playing recordings and finding what you typed or bookmarked while recording | Only when you export them or include them in a backup |
| App settings | Keeping your theme, text size, and other settings | When Android Auto Backup is in use |
| Email address of the connected Google account | Showing the connected account in Settings | Never |

## Permissions

- **Microphone**: Used only when you start a recording. Recording continues if you switch to another app, and a notification is shown while it runs.
- **Notifications**: Used to show that a recording is in progress.
- **Internet**: Used to sync with Google Drive and to load web images you put in your notes.

The app receives only the photos you choose in the Android photo picker, and takes pictures through your device's camera app. It does not ask for access to your photo library or camera.

## Google Drive sync

Sync works only after you connect to Drive.

- The app exchanges notes and images directly with your Google Drive. They do not pass through a developer server.
- The app requests only the `drive.file` permission, so it works only with files and folders it created in your Drive. It cannot see your other files.
- Recordings, audio and video files, and files larger than 20 MB are not uploaded.
- To show which account is connected, the app reads your email address from Drive and stores it on your device. It is deleted when you disconnect.

The app uses information received from Google APIs only for sync. It does not transfer that information elsewhere or use it for advertising. Saydraft's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Android Auto Backup

If Google backup is turned on for your device, Android backs up your notes, images, and app settings to your Google account. Recordings, the trash, and sync account information are not backed up. You can turn backup off in your device settings.

## When information is sent elsewhere

- **Export**: Notes, images, and recordings are passed to the app you choose. After that, the other app's policy applies.
- **Backup**: Back up in Settings saves all notes and images as one zip file in the location you choose. Recordings are included only if you choose to include them. The file is not encrypted, and if you choose a cloud app, it is stored with that service.
- **Access from other apps**: If you pick a Saydraft note, image, or folder in a file manager or in another app's file picker, that app can read and change what you picked. Recordings and the trash are not visible to other apps.
- **Web images**: If a note contains a web image address, the app loads the image from that address when you open the note. The server hosting the image receives your device's IP address.
- **Links**: Web links in your notes open in a browser.

The app uses Google Play services to connect to Drive and Android WebView to display notes. The [Google Privacy Policy](https://policies.google.com/privacy) applies to information Google processes through these components.

## Retention and deletion

- Notes you delete stay in the app's trash for 30 days and are then erased. Emptying the trash erases them immediately.
- Uninstalling the app erases all notes, recordings, and settings on the device.
- Files uploaded to Drive remain after you uninstall the app or disconnect. You can delete them in Drive.
- You can revoke the app's access to Drive with Disconnect in the app's settings or in your [Google Account connections](https://myaccount.google.com/connections).

## Changes to this policy

Changes are posted on this page with a new effective date.

## Contact

[xinfolab@gmail.com](mailto:xinfolab@gmail.com)

</div>
