---
name: 홈택스-4대보험-로그인
description: Aside 브라우저에서 홈택스·건강보험 EDI·국민연금 EDI·고용산재 토탈서비스·4대보험 정보연계센터 로그인을 준비하고 확인한다. Claude 가 탭을 열고 로그인 상태를 점검한 뒤, 로그인이 필요한 사이트만 담은 Aside 로그인 명령을 Run 버튼 블록으로 내놓고(실행은 사용자가 함), 사용자가 끝났다고 하면 사이트별 로그인 상태를 확인해 표로 보고한다. "홈택스 4대보험 로그인", "aside 로 다 로그인", "EDI 로그인해줘", "토탈서비스 로그인", "로그인 상태 확인해줘", "신고 전에 로그인부터"가 나오면 쓴다.
---

# 홈택스·4대보험 로그인

## 역할 나눔

- Claude: 탭 열기, 로그인 상태 점검, 명령 블록 제시, 로그인 후 확인
- 사용자: 로그인 명령 실행(Run 버튼 한 번)
- Aside 에이전트: 사용자가 실행한 명령을 받아 `gijang-web-work` 로그인 스킬(hometax-login, comwel-total-login, nhis-edi-login, nps-edi-login, vault-click-login)로 Vault 비밀번호 입력

Claude 는 로그인 명령을 직접 실행하지 않는다. `aside exec`·`aside repl`·`aside session` 어느 경로로도 비밀번호 입력을 시키지 않는다. 비밀번호로 인증하는 행위는 사용자가 요청해도 Claude 가 할 수 없기 때문이다. 사용자가 "그냥 네가 돌려"라고 해도 3단계의 블록을 다시 내놓는다.

## 대상 사이트

| 이름 | 주소 | Aside 스킬 |
|---|---|---|
| 홈택스 | `https://hometax.go.kr/websquare/websquare.html?w2xPath=/ui/pp/index_pp.xml&menuCd=index3` | hometax-login |
| 건강보험 EDI | `https://edi.nhis.or.kr/` | nhis-edi-login |
| 국민연금 EDI | `https://edi.nps.or.kr/` | nps-edi-login |
| 고용·산재 토탈서비스 | `https://total.comwel.or.kr/` | comwel-total-login |
| 4대보험 정보연계센터 | `https://www.4insure.or.kr/` | 없음(사용자가 직접 로그인) |

사용자가 일부만 말하면(예: "홈택스만") 그 사이트만 다룬다.

## 절차

### 1. 열린 탭 확인

```bash
aside repl --agent claude-code --title "홈택스·4대보험 로그인" "console.log((await listBrowserTabs()).map(t=>t.targetId+' | '+t.title+' | '+t.url.split('?')[0]).join('\n'))"
```

- 대상 사이트 탭이 없으면 `aside --agent claude-code "<주소>"` 로 연다. 이 방식으로 연 탭은 남는다. `aside repl` 의 `openTab()` 으로 연 탭은 호출이 끝나면 닫히므로 쓰지 않는다
- 사용자의 다른 탭은 건드리지 않는다

### 2. 로그인 상태 점검

`aside repl` 에서 `attachBrowserTab(targetId)` 후 `snapshot(page, {interactive:true})` 를 통째로 출력해 판단한다.

- 로그인됨: 로그아웃 링크·버튼, 사용자명·사업장명 표시
- 안 됨: 로그인·공동인증서 로그인 링크만 있음
- 화면이 이 기준과 다르면 실제 화면 기준. 판단이 안 서면 "확인 못 함"으로 둔다
- 이미 로그인된 사이트는 3단계 명령에서 뺀다. 전부 로그인돼 있으면 5단계 표만 보고하고 끝낸다

### 3. 로그인 명령 제시

로그인이 필요한 사이트의 스킬 이름만 넣어 아래 블록을 한 줄 `powershell` 블록으로 내놓는다(Run 버튼이 붙는다).

```powershell
aside "hometax-login, comwel-total-login, nhis-edi-login, nps-edi-login 스킬로 이미 열려 있는 탭에서 한 사이트씩 순서대로 로그인해줘. 인증서 비밀번호 오류가 한 번이라도 나면 재시도하지 말고 멈춰. 로그인만 하고 신고·제출·전송은 하지 마."
```

- 문구의 세 가지 제한(한 사이트씩, 비밀번호 오류 1회에서 중단, 로그인만)은 빼지 않는다
- 4대보험 정보연계센터가 대상이면 "사업장 로그인은 직접 해 주세요"를 함께 적는다
- 블록을 내놓은 뒤 "끝나면 알려 달라"고 하고 턴을 마친다. 기다리며 반복 확인하지 않는다

### 4. 사용자가 끝났다고 하면 확인

2단계와 같은 방법으로 각 탭을 다시 본다. 비밀번호 칸의 값은 읽지 않는다.

- 인증서 창이 열린 채 멈춘 탭이 있으면 닫지 말고 그대로 보고한다(Escape 금지)
- 비밀번호 오류로 멈췄으면 다시 시도하라고 권하지 않는다. 인증서 잠김 위험을 알리고 사용자가 직접 입력하도록 안내한다

### 5. 보고

| 사이트 | 상태 | 비고 |
|---|---|---|
| (사이트명) | 로그인됨 / 안 됨 / 확인 못 함 | 로그인된 사업장명, 멈춘 단계 등 |

로그인된 사이트에서 이어서 할 조회·다운로드가 있으면 그 작업으로 넘어간다. 신고·제출·전송은 사용자가 명시한 경우에만 한다.
