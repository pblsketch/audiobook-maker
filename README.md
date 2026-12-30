# 오디오북 만들기 스킬 (audiobook-maker)

![오디오북 만들기 스킬: 읽지 못하고 쌓아두던 글, 오디오북으로 듣습니다](docs/thumbnail.png)

> 이름이 바뀌었어요: 2026년 12월 28일까지 "논문 낭독 스킬(paper-narration)"이던 스킬입니다. 논문뿐 아니라 보고서·책·직접 쓴 글까지 읽으니 이름을 넓혔어요. 옛 이름으로 설치했다면 `paper-narration` 폴더(또는 올린 스킬)를 지우고 새 `audiobook-maker` 폴더로 다시 설치하세요. 작업폴더(`nangdok-work`, `낭독설정.json`)는 그대로 쓸 수 있어요. 플레이어 제목을 따로 정하지 않았다면 기본 제목이 바뀌어 이어 듣기 기록이 새로 시작되니, 이어 가려면 설정의 `player.title`을 "논문 낭독 플레이어"로 두세요.

논문·보고서·책·직접 쓴 글 같은 긴 글(텍스트가 들어 있는 PDF, 텍스트 파일 .txt·.md)을 **장별 낭독 MP3**로 만들고, 장마다 **사전 질문·핵심 요약·떠올려 보기 퀴즈**(학습 장치)와 **문장 자막**이 붙은 **듣기 페이지**로 묶어 주는 에이전트 스킬입니다. 처음 쓸 때 인터뷰로 낭독 모델·목소리·속도·빼고 읽을 내용·학습 장치·배경음·결과 받는 방법을 맞춥니다.

![듣기 페이지 화면: 읽는 글과 재생 창, 학습 장치 퀴즈, 목차, 멈춤 예약, 밤 기록](docs/screenshots/overview.png)

<sub>화면은 이 스킬을 시험하려고 새로 쓴 예시 글 두 편으로 만든 플레이어입니다(실제 연구나 책이 아님). 왼쪽부터 읽는 글과 재생 창, 퀴즈 정답이 소리로 나오기 전까지 가려진 모습, 목차, 멈춤 예약, 밤 기록.</sub>

## 듣기 페이지에서 할 수 있는 것
- **읽는 글과 재생 창이 한 화면에**: 지금 읽는 문장만 또렷하게 보이고, 문장을 누르면 그 자리부터 들려요. 아래 단추 넷(목차, 멈춤 예약, 속도, 더보기)이 아래에서 올라오는 창을 엽니다. 넓은 화면에서는 목차가 옆 칸에 붙어요.
- **끊김 없이 이어 듣기**: 장과 장, 글과 글을 미리 이어 붙여 재생해서, 페이지의 스크립트가 잠시 멈춰도 다음 장으로 이어지게 만들었어요. 컴퓨터의 시험용 브라우저에서 스크립트를 12초 멈춰도 장 끝을 넘어 계속 재생되는 것을 확인했어요. 휴대폰에서 화면을 끈 채로는 아직 확인하지 못했어요. 50분이 넘는 긴 장도 이어집니다.
- **이어 듣기**: 마지막으로 들은 곳을 기억해요. Claude 페이지로 올리면 같은 계정의 휴대폰과 컴퓨터 사이에서도 이어집니다.
- **멈춤 예약**: 들을 시간(15~90분, 직접 입력)이나 들을 장의 구간을 정하면 거기서 소리가 서서히 작아지며 멈춰요.
- **밤 기록과 잠든 곳 찾기**: 언제 무엇을 들었는지 보고 시각을 눌러 돌아가거나, 기억나는 문장에 "네/아니요"로 몇 번 답해 잠든 자리를 찾아요.
- **학습 장치**: 장 앞 "미리 생각해 볼 질문", 장 뒤 "이 장의 핵심"과 "떠올려 보기" 퀴즈(질문 → 멈춤 → 정답). 퀴즈마다 원문 근거를 검사해요.
- **배경음**: 실제로 녹음한 빗소리, 장작불, 시냇물, 새소리, 카페 웅성임(모두 CC0). 배속, 15초 이동, 잠금 화면 조작, 전체화면, 재생 창 접기도 돼요.

<details><summary>화면 더 보기</summary>

| 읽는 글 | 책 고르기 | 더보기 | 지난번 들은 곳 |
|---|---|---|---|
| ![](docs/screenshots/reading.png) | ![](docs/screenshots/books.png) | ![](docs/screenshots/more.png) | ![](docs/screenshots/resume.png) |

넓은 화면:

![넓은 화면](docs/screenshots/wide.png)
</details>

## 낭독 모델
| 모델 | 한국어 목소리 | 라이선스 | 이 스킬을 만든 4코어 CPU에서 |
|---|---|---|---|
| Supertonic 3 (기본) | 여성 5, 남성 5 | OpenRAIL-M | 낭독 1분에 약 6초 (4개 프로세스 동시 낭독) |
| Supertonic 2 | 여성 5, 남성 5 | OpenRAIL-M | 한 프로세스로 낭독 1분에 약 7초 |
| NeuTTS Mini 1 | minji·junho(한국어) 등 20개 | NeuTTS Open License 1.1 (연 매출 100만 달러 미만 상용 무료) | 낭독 1분에 약 10~15초 |
| Qwen3-TTS CustomVoice | sohee(한국어 모국어) 등 9개 | Apache-2.0 | 낭독 1분에 3분 넘게 (GPU 권장) |

처음 쓸 때 모델마다 모든 목소리로 같은 문장을 읽은 맛보기 페이지를 만들어 들어 보고 고릅니다. 조사한 다른 모델과 넣지 않은 이유: [`audiobook-maker/references/models.md`](audiobook-maker/references/models.md)

**낭독 대본**: 숫자·영문 약어·기호가 든 문장은 목소리에만 소리 나는 한글로 푼 대본을 줍니다("15명" → "열다섯 명", "AI" → "에이아이"). 화면 자막은 원문 표기 그대로예요. 규칙과 검사기는 [ko9ma7/korean-tts-skill](https://github.com/ko9ma7/korean-tts-skill)(MIT)에서 가져왔습니다. [`audiobook-maker/references/reading-script.md`](audiobook-maker/references/reading-script.md)

## 설치

### 어떤 에이전트에서 쓸 수 있나요
이 스킬은 에이전트가 **직접 명령(셸)을 실행하는 작업 환경**에서 돌아갑니다. 파이썬 3, ffmpeg(PDF라면 pdftotext)가 있고, 처음 한 번 Hugging Face(`huggingface.co`, `*.hf.co`)에서 목소리 모델 약 380MB를 받을 수 있어야 해요. 그런 환경이 있는 에이전트라면 아래 부탁 문구로 설치를 맡길 수 있습니다.

| 에이전트 | 코드 실행 환경 | 이 스킬로 확인한 것 |
|---|---|---|
| Claude (claude.ai, Claude 앱, Claude Duet) | 코드 실행을 켜면 있음 [공식] | Claude Duet의 클라우드 작업 환경에서 스크립트를 처음부터 끝까지 시험함. claude.ai에 zip으로 올려 써 보지는 않음 |
| Claude Code | 있음 | 스크립트는 같은 리눅스 환경에서 시험함. Claude Code의 스킬 폴더에 설치해 써 보지는 않음 |
| OpenAI dots | dot마다 자기 클라우드 컴퓨터가 있음 [공식] | 직접 돌려 보지 못함 |
| Meta Muse | Muse마다 자기 클라우드 가상 컴퓨터가 있음 [공식] | 직접 돌려 보지 못함. 개인 스킬을 설치하는 방법은 공식 문서에 없음 |
| Pickle | 공식 소개에는 브라우저 조작, 전화, 앱 연결만 나옴 | Pickle에서도 된다는 이야기가 있음. 직접 돌려 보지는 못함 |

조사 날짜와 출처, 에이전트별 자세한 내용: [`audiobook-maker/references/agents.md`](audiobook-maker/references/agents.md)

### 아무 에이전트에게나: 이렇게 부탁하세요
코드를 돌릴 수 있는 에이전트에게 아래 문구를 그대로 붙여 넣으세요. 에이전트가 읽을 안내는 저장소의 [`AGENTS.md`](AGENTS.md)에 있습니다.

```
이 GitHub 저장소의 오디오북 만들기 스킬을 설치해 줘: https://github.com/pblsketch/audiobook-maker
1. 저장소의 AGENTS.md를 먼저 읽고 그 순서대로 해 줘.
2. audiobook-maker 폴더를 네가 스킬이나 작업 지침을 두는 곳(세션이 바뀌어도 남는 곳)에 복사하고, 어디에 두었는지 기억해 줘.
3. 필요한 프로그램과 모델을 확인해서(check 명령) 빠진 것과 내려받을 것을 알려 줘. 설치나 내려받기에 내 승인이 필요하면 무엇을 왜 받는지 말하고 물어봐 줘.
4. 다 되면 audiobook-maker/SKILL.md대로 설정 인터뷰부터 시작해 줘.
```

설치가 끝나면 "이 PDF 오디오북으로 만들어 줘"처럼 부탁하면 됩니다. 코드를 돌릴 수 없는 에이전트라면, 코드를 돌릴 수 있는 곳에서 만들어 듣기 페이지 링크나 MP3만 받아 쓰세요.

### 에이전트별로 직접 설치하기
- **Claude(claude.ai, Claude 앱)**: `audiobook-maker` 폴더를 zip으로 묶어(zip 안 맨 위 폴더 이름이 `audiobook-maker`이어야 함) 사이드바 Plugins → Add → Upload plugin으로 올립니다. GitHub의 Code → Download ZIP은 폴더가 한 겹 더 감싸져 있으니 풀어서 `audiobook-maker` 폴더만 다시 묶으세요. 설정에서 코드 실행("Code execution and file creation")이 켜져 있어야 합니다. Claude Duet은 Claude 계정에 올린 스킬을 쓴다고 알려져 있어요.
- **Claude Code**: `audiobook-maker/` 폴더를 `~/.claude/skills/`에 둡니다.
- **OpenAI dots, Meta Muse**: 위의 부탁 문구를 쓰세요. 두 에이전트 모두 이 스킬을 직접 돌려 보지는 못했습니다. Muse는 사용자들이 작업 공간의 `~/workspace/custom-skills/` 폴더에 스킬을 넣어 쓴다는 글이 GitHub에 여럿 있지만 Meta 공식 문서로는 확인하지 못했어요. 모델이나 패키지를 내려받을 때 에이전트가 승인을 물을 수 있어요.
- **Pickle**: 위의 부탁 문구로 설치를 맡겨 보세요. Pickle에서도 된다는 이야기가 있지만, 이 저장소에서 직접 돌려 보지는 못했어요. 코드 실행이나 모델 내려받기에서 막히면, 코드를 돌릴 수 있는 다른 곳에서 만들어 결과만 Pickle에게 건네세요.

자세한 사용 안내: [`audiobook-maker/README.md`](audiobook-maker/README.md)

## 저작권: 꼭 읽어 주세요
> 법률 자문이 아닙니다. 아래는 2026년 12월 28일에 국가법령정보센터의 저작권법과 공식 자료에서 직접 확인한 내용입니다. 조문 원문과 출처는 [`audiobook-maker/references/copyright.md`](audiobook-maker/references/copyright.md)에 있습니다.

- **혼자 듣기는 대체로 괜찮습니다.** 저작권법은 녹음을 "복제"로 정의하고(제2조 제22호), 공표된 저작물을 영리 목적 없이 개인적으로 또는 가정 같은 한정된 범위에서 쓰려고 복제하는 것을 허용합니다(제30조 사적이용을 위한 복제).
- **링크로 남에게 들려주면 다릅니다.** 공중이 원하는 때 들을 수 있게 하는 것은 "전송(공중송신)"이고(제2조 제7호·제10호, 제18조), 제30조는 복제만 허용합니다. 한국저작권보호원 상담 사례집도 책을 읽어 주는 콘텐츠를 "저작물을 음성 형태로 복제·전송하는 것"으로 보고, "몇 페이지까지는 이용이 가능하다는 등의 일괄적인 기준이 존재하지 않"는다며 저작권자와 미리 협의하라고 권합니다. 듣기 페이지를 공개하거나 동료에게 나누려면 저작권자의 허락이나 다른 근거(CC 라이선스, 보호기간 만료, 수업 목적 이용 등)가 필요합니다.
- **번역해서 읽은 것**은 2차적저작물이라(제5조, 제22조) 나눌 때 번역 허락도 필요합니다.
- **수업에 쓸 때**는 제25조(학교교육 목적 등에의 이용)의 범위(원칙적으로 일부분, 공중송신 시 복제방지조치 등)를 확인하세요.
- **받은 곳의 조건**도 지켜야 합니다. 학술지와 데이터베이스마다 저작권 정책이 다를 수 있어요. 오픈액세스 논문은 CC 라이선스 조건을 확인하세요.
- **AI 음성임을 밝히세요.** Supertonic 모델 라이선스(OpenRAIL-M)는 기계가 만든 것임을 밝히지 않고 내용을 퍼뜨리는 것과 동의 없이 남을 흉내 내는 것을 금지합니다. 플레이어의 "안내와 출처"에 낭독 모델 이름이 들어가니 공유할 때 지우지 마세요.

에이전트도 이 원칙을 따르도록 SKILL.md에 적어 두었습니다. 듣기 페이지는 본인만 보는 상태로 만들고, 공유는 사용자가 정합니다.

## 출처와 감사
이 스킬은 성균관대학교 국어국문학과 노대원 교수님이 만든 **글숨**(학술 논문 특화 무료 음성 리더, 안드로이드 앱과 웹)을 참고해 만들었습니다. 논문을 소리 내어 읽어 주는 방식, 한자 병기·본문 인용·각주를 걸러 읽는 방식, 0.8~2.5배 속도 범위를 글숨에서 착안했습니다. 이 스킬의 코드는 새로 작성했으며 글숨의 코드는 들어 있지 않습니다.
- 글숨 소개: https://daewonnoh.github.io/geulsum/
- 글숨 Web: https://daewonnoh.github.io/geulsum/web/
- 글숨 저장소: https://github.com/daewonnoh/geulsum

## 라이선스와 포함하지 않은 것
- **이 스킬의 코드와 문서는 MIT 라이선스입니다**(`LICENSE`, zip으로 받는 사람도 볼 수 있게 `audiobook-maker/LICENSE`에도 같은 파일). 저작권 표시와 라이선스 문구만 남기면 누구나 고쳐 쓰고 나눌 수 있어요. 아래처럼 따로 라이선스가 있는 것은 MIT가 아니라 각자의 조건을 따릅니다.
- **낭독 모델**은 저장소에 넣지 않았습니다. 처음 쓸 때 `setup-model` 명령이 Hugging Face 공식 저장소(Supertone/supertonic-3, supertonic-2, neuphonic/neutts-mini-1, Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice)에서 내려받습니다. Supertonic은 BigScience Open RAIL-M(이용 제한 목록 있음, 상업적 이용 금지 조항은 없음), NeuTTS는 NeuTTS Open License 1.1(연 매출 100만 달러 미만 상용 무료, 모델은 약관 동의가 필요한 gated 저장소), Qwen3-TTS는 Apache-2.0입니다.
- `audiobook-maker/scripts/supertonic_helper.py`: Supertone 공식 예제 코드, MIT (`audiobook-maker/scripts/LICENSE-supertonic-code-MIT.txt`).
- `audiobook-maker/references/korean-tts-script/`: ko9ma7/korean-tts-skill(커밋 8d29fda)의 읽기 규칙과 검사기, MIT. 원래 저작권 표시와 라이선스 전문(`LICENSE`)을 함께 둡니다.
- **배경음** `audiobook-maker/assets/bg-*.mp3`: Freesound에 CC0 1.0으로 올라온 실제 녹음을 60초 반복용으로 잘라 이은 것입니다(FSD50K 데이터셋의 라이선스 기록으로 CC0 확인). 빗소리 davenatale [328995](https://freesound.org/s/328995/), 장작불 jmehlferber [370938](https://freesound.org/s/370938/), 시냇물 MarcMatthewsMusic [420557](https://freesound.org/s/420557/), 새소리 Anthousai [398736](https://freesound.org/s/398736/), 카페 SpliceSound [260123](https://freesound.org/s/260123/).
- 알림음 `chime.mp3`는 코드로 만든 소리입니다.
- 플레이어 글꼴(Gowun Batang, IBM Plex Sans KR)은 저장소에 넣지 않고 페이지를 열 때 Google Fonts에서 불러옵니다.
- 화면 캡처(`docs/screenshots/`)는 이 스킬을 시험하려고 새로 쓴 예시 글로 만든 플레이어입니다.
