---
name: 홈택스-4대보험-로그인
description: Aside 브라우저에서 홈택스·건강보험 EDI·국민연금 EDI·고용산재 토탈서비스·4대보험 정보연계센터에 로그인한다. Claude Code 가 탭을 열고 로그인 상태를 점검한 뒤, 로그인이 필요한 사이트마다 `aside exec` 로 Aside 의 로그인 스킬(hometax-login 등)을 직접 발동하고, 끝나면 사이트별 로그인 상태를 확인해 표로 보고한다. "홈택스 4대보험 로그인", "aside 로 다 로그인", "EDI 로그인해줘", "토탈서비스 로그인", "로그인 상태 확인해줘", "신고 전에 로그인부터"가 나오면 쓴다.
---

# 홈택스·4대보험 로그인

## 역할 나눔

- Claude Code: 탭 열기, 로그인 상태 점검, `aside exec` 실행, 로그인 후 확인, 보고
- Aside 에이전트: `aside exec` 로 받은 지시에 따라 `gijang-web-work` 로그인 스킬(hometax-login, comwel-total-login, nhis-edi-login, nps-edi-login, vault-click-login)로 Vault 비밀번호 입력
- 사용자: 4대보험 정보연계센터 로그인, 비밀번호 오류가 났을 때의 직접 입력

비밀번호는 Aside 의 Vault 에서 Aside 에이전트가 넣는다. Claude 는 비밀번호를 묻지도, 읽지도, 치지도 않는다. `aside repl` 로 비밀번호 칸을 채우거나 인증서 창의 버튼을 누르지 않는다. 로그인 동작은 `aside exec` 로 Aside 스킬에 맡기는 것 하나뿐이다.

## 대상 사이트

| 이름 | 주소 | Aside 스킬 |
|---|---|---|
| 홈택스 | `https://hometax.go.kr/websquare/websquare.html?w2xPath=/ui/pp/index_pp.xml&menuCd=index3` | hometax-login |
| 건강보험 EDI | `https://edi.nhis.or.kr/` | nhis-edi-login |
| 국민연금 EDI | `https://edi.nps.or.kr/` | nps-edi-login |
| 고용·산재 토탈서비스 | `https://total.comwel.or.kr/` | comwel-total-login |
| 4대보험 정보연계센터 | `https://www.4insure.or.kr/` | 없음(사용자가 직접 로그인) |

사용자가 일부만 말하면(예: "홈택스만") 그 사이트만 다룬다.

## 명령을 돌릴 때

- 모든 `aside` 명령 끝에 `</dev/null` 을 붙인다. 입력을 기다리며 멈추지 않게 한다
- `aside repl` 은 코드가 틀려도 종료 코드가 0 이다. 성공 여부는 출력의 `[ok` · `[error` 로 본다
- `--agent`, `--title` 옵션은 쓰지 않는다(Aside CLI 1.26 에 없는 옵션이라 오류가 난다)

## 절차

### 1. 열린 탭 확인

```bash
aside repl "console.log((await listBrowserTabs()).map(t=>t.targetId+' | '+t.title+' | '+t.url.split('?')[0]).join('\n'))" </dev/null
```

- 대상 사이트 탭이 없으면 `aside "<주소>" </dev/null` 로 연다. 이 방식으로 연 탭은 남는다. `aside repl` 의 `openTab()` 으로 연 탭은 호출이 끝나면 닫히므로 쓰지 않는다
- 사용자의 다른 탭은 건드리지 않는다

### 2. 로그인 상태 점검

```bash
aside repl "const page=await attachBrowserTab('<targetId>'); console.log(JSON.stringify(await snapshot(page,{interactive:true})))" </dev/null
```

- 로그인됨: 로그아웃 링크·버튼, 사용자명·사업장명 표시
- 안 됨: 로그인·공동인증서 로그인 링크만 있음
- 화면이 이 기준과 다르면 실제 화면 기준. 판단이 안 서면 "확인 못 함"으로 둔다
- 이미 로그인된 사이트는 3단계에서 뺀다. 전부 로그인돼 있으면 5단계 표만 보고하고 끝낸다
- 인증서 창이 이미 떠 있는 탭은 3단계에서 빼고 "확인 못 함"으로 보고한다

### 3. `aside exec` 로 로그인 스킬 발동

로그인이 필요한 사이트를 표의 순서대로, 한 번에 한 사이트씩 실행한다. Bash 제한 시간은 300000(5분)으로 둔다.

```bash
aside exec "hometax-login 스킬로 이미 열려 있는 홈택스 탭에서 로그인해줘. 새 탭은 열지 마. 인증서 비밀번호 오류가 한 번이라도 나면 재시도하지 말고 그대로 멈춘 뒤 '비밀번호 오류'라고 답해. 로그인만 하고 신고·제출·전송은 하지 마. 끝나면 '로그인됨' 또는 멈춘 단계를 한 줄로 답해." </dev/null
```

다른 사이트는 스킬 이름과 사이트 이름만 바꾼다(`nhis-edi-login` · 건강보험 EDI, `nps-edi-login` · 국민연금 EDI, `comwel-total-login` · 고용·산재 토탈서비스).

- 문구의 세 가지 제한(열린 탭에서만, 비밀번호 오류 1회에서 중단, 로그인만)은 빼지 않는다
- 한 사이트가 끝날 때마다 2단계 방법으로 그 탭을 확인하고 다음 사이트로 간다. exec 의 답이 아니라 화면이 기준이다
- 사이트 하나에 `aside exec` 는 한 번만 돌린다. 실패·시간 초과·애매한 결과여도 같은 사이트를 다시 돌리지 않는다
- 비밀번호 오류가 한 사이트에서라도 나면 남은 사이트도 실행하지 않는다. 같은 인증서를 쓰므로 계속하면 인증서가 잠길 수 있다
- 시간 초과로 끊겼으면 탭 화면을 확인해 그 상태대로 보고한다
- 4대보험 정보연계센터는 `aside exec` 를 돌리지 않는다. 탭만 열어 두고 "사업장 로그인은 직접 해 주세요"라고 알린다

### 4. 멈춘 경우

비밀번호 칸의 값은 읽지 않는다.

- 인증서 창이 열린 채 멈춘 탭은 닫지 말고 그대로 보고한다(Escape 금지)
- 비밀번호 오류로 멈췄으면 다시 시도하지도, 권하지도 않는다. 인증서 잠김 위험을 알리고 사용자가 직접 입력하도록 안내한다
- Aside 에이전트가 스킬을 못 찾았다고 답하면 그 사이트는 "안 됨 · Aside 에 스킬 없음"으로 보고한다. 로그인 절차를 대신 지어내 지시하지 않는다

### 5. 보고

| 사이트 | 상태 | 비고 |
|---|---|---|
| (사이트명) | 로그인됨 / 안 됨 / 확인 못 함 | 로그인된 사업장명, 멈춘 단계 등 |

로그인된 사이트에서 이어서 할 조회·다운로드가 있으면 그 작업으로 넘어간다. 신고·제출·전송은 사용자가 명시한 경우에만 한다.
