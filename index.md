---
title: Fire Mosaic 개인정보처리방침 · Privacy Policy
---

<a id="ko"></a>

# Fire Mosaic 개인정보처리방침

시행일: 2026년 12월 19일 · [English](#en)

Fire Mosaic(AI 개인정보 안심이, 이하 "앱")는 개인 개발자 code_and_question이 배포하는 Windows 프로그램입니다. 엑셀 자료를 AI에 올리기 전에 개인정보를 줄인 사본을 만듭니다. 이 방침은 Microsoft Store에서 받은 앱과, 같은 앱의 기본판 설치판·포터블판에 적용됩니다. 파일 이름에 `-AI`가 붙은 AI판은 이 방침의 대상이 아닙니다.

## 1. 개인정보를 수집하지 않습니다

- 앱에는 회원 가입과 로그인이 없습니다.
- 앱은 사용 통계, 오류 보고, 광고를 어디로도 보내지 않습니다.
- 앱은 사용자가 고른 파일을 이 PC 안에서만 읽고 처리합니다. 개발자는 사용자의 파일이나 처리 결과를 받지 않으며, 볼 수도 없습니다.

## 2. 앱이 사용자의 PC에 저장하는 것

앱이 저장하는 파일은 모두 사용자의 PC에 있으며, 사용자가 언제든 직접 지울 수 있습니다.

| 무엇 | 어디 |
| --- | --- |
| 화면 설정(테마, 색, 보기 방식), 고른 직군과 기관 정보 설정, 사용자가 저장한 기관 목록·직급·접미사 파일, 지울 말 사전 | `%APPDATA%\AI개인정보안심이` |
| 사용자가 직접 넣은 사용자 규칙 파일(`custom_rules.json`). 앱은 읽기만 합니다 | `%APPDATA%\AI개인정보안심이` 또는 사용자가 정한 곳 |
| 실행할 때 푸는 프로그램 파일과 화면 엔진의 임시 프로필. 앱을 닫을 때 지웁니다 | Windows 임시 폴더(`%TEMP%`) |
| 개인정보를 줄인 사본, 검토 목록, 엑셀 도구의 결과 | 사용자가 고른 곳 |
| 가명과 원래 값을 짝지은 대응표. 원래 값이 들어 있으며, 사용자가 저장을 요청할 때만 만듭니다 | 사용자가 고른 곳 |

- 앱은 원본 파일을 바꾸지 않습니다. 결과는 언제나 새 파일로 저장합니다.
- 앱을 제거해도 `%APPDATA%\AI개인정보안심이` 폴더는 남습니다. 필요 없으면 직접 지웁니다.
- Microsoft Store판과 설치판을 함께 설치하면 두 앱이 같은 설정 폴더를 씁니다.

## 3. 인터넷 연결

앱은 인터넷에 연결하지 않습니다.

- 앱에는 다른 프로그램이나 서버와 통신하는 코드가 없습니다.
- 앱의 화면은 앱에 들어 있는 파일만 불러오며, 바깥 주소로의 연결을 막아 둡니다.
- 앱에는 생성형 AI 기능이 없으며, AI 서비스에 연결하지 않습니다. 만든 사본을 AI에 올리는 일은 사용자가 앱 밖에서 합니다.
- 화면을 그리는 Microsoft Edge WebView2 런타임은 Windows 구성 요소입니다. 그 업데이트는 Windows가 관리합니다.

## 4. 앱이 쓰는 권한

- `runFullTrust`: Windows 데스크톱 프로그램으로 실행되어, 사용자가 Windows 파일 열기 창에서 고르거나 창에 끌어 놓은 파일을 읽고, 저장 창에서 고른 곳에 새 파일을 씁니다.
- `unvirtualizedResources`: 설정과 사용자가 직접 고치는 기관 목록·규칙 파일을 실제 `%APPDATA%\AI개인정보안심이` 폴더에 둡니다. 이 권한이 없으면 Windows가 그 파일을 앱 전용 폴더로 옮겨, 사용자가 사용 안내대로 파일을 찾거나 고칠 수 없습니다.
- 클립보드: 사용자가 [복사]를 누를 때만 AI에 붙여 넣을 안내문이나 되돌리기 화면의 비교표를 클립보드에 씁니다. 앱은 클립보드를 읽지 않습니다.

## 5. 방침의 변경

앱의 통신, 권한, 저장 위치가 바뀌면 이 방침을 고치고 시행일을 바꿉니다.

## 6. 문의

이 방침이나 앱에 관한 문의는 Microsoft Store의 Fire Mosaic 페이지에 있는 지원 이메일로 보내 주십시오.

오픈소스 고지: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)

---

<a id="en"></a>

# Fire Mosaic Privacy Policy

Effective: December 19, 2026 · [한국어](#ko)

Fire Mosaic (AI 개인정보 안심이, "the app") is a Windows program distributed by the individual developer code_and_question. It makes copies of spreadsheets with personal information reduced, before they are uploaded to an AI service. This policy applies to the app from the Microsoft Store and to the basic installer and portable versions of the same app. It does not cover the AI edition, whose file names contain `-AI`.

## 1. No personal information is collected

- The app has no sign-up or sign-in.
- The app sends no usage statistics, error reports or advertising anywhere.
- The app reads and processes the files the user picks only on this PC. The developer does not receive, and cannot see, the user's files or results.

## 2. What the app stores on your PC

Every file the app stores is on your PC, and you can delete it at any time.

| What | Where |
| --- | --- |
| Screen settings (theme, colour, view), the chosen occupation and organization settings, organization, rank and suffix lists the user saved, the list of words to remove | `%APPDATA%\AI개인정보안심이` |
| A rule file the user adds (`custom_rules.json`). The app only reads it | `%APPDATA%\AI개인정보안심이` or a place the user sets |
| Program files unpacked at start and the screen engine's temporary profile. Removed when the app closes | The Windows temporary folder (`%TEMP%`) |
| De-identified copies, review lists, results of the spreadsheet tools | Where the user chooses |
| The key table that pairs pseudonyms with the original values. It contains the original values, and is made only when the user asks to save it | Where the user chooses |

- The app never changes the original file. Results are always saved as new files.
- Uninstalling the app leaves the `%APPDATA%\AI개인정보안심이` folder in place. Delete it yourself if you no longer need it.
- If the Microsoft Store version and the installer version are both installed, they use the same settings folder.

## 3. Internet connections

The app does not connect to the internet.

- The app has no code that communicates with other programs or servers.
- The app's screen loads only files that ship inside the app, and connections to outside addresses are blocked.
- The app has no generative AI features and does not connect to any AI service. Uploading a copy to an AI service is something the user does outside the app.
- The Microsoft Edge WebView2 Runtime that draws the screen is a Windows component. Windows manages its updates.

## 4. Permissions the app uses

- `runFullTrust`: the app runs as a Windows desktop program. It reads the files the user picks in a Windows open dialog or drops on its window, and writes new files where the user chooses in a save dialog.
- `unvirtualizedResources`: settings, and the organization lists and rule files that users edit by hand, stay in the real `%APPDATA%\AI개인정보안심이` folder. Without it, Windows would move those files to a folder private to the app, and users could not find or edit them as the user guide describes.
- Clipboard: only when the user clicks [복사] (Copy), the app writes the instructions to paste into an AI, or the comparison table of the restore screen, to the clipboard. The app never reads the clipboard.

## 5. Changes to this policy

If the app's connections, permissions or storage locations change, this policy is updated and its effective date changed.

## 6. Contact

Send questions about this policy or the app to the support email on the Fire Mosaic page of the Microsoft Store.

Open-source notices: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)
