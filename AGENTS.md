# AI 에이전트를 위한 안내 (For AI agents)

> English: This repository is an Agent Skill that turns long texts (PDF with a text layer, UTF-8 .txt/.md) into chapter-by-chapter narrated MP3 audiobooks with a listening page. The skill lives in `audiobook-maker/`. Read `audiobook-maker/SKILL.md` and follow it. It needs a shell with Python 3, ffmpeg and (for PDFs) pdftotext, plus one-time downloads from huggingface.co and *.hf.co. All instructions are in Korean.

사용자가 이 저장소 주소를 주며 "설치해 줘", "이걸로 오디오북 만들어 줘"라고 했다면 이 순서로 하세요.

## 1. 내가 이 스킬을 돌릴 수 있는지 먼저 확인
이 스킬은 에이전트가 **직접 명령(셸)을 실행하는 작업 환경**에서만 돌아갑니다.
- 필요한 것: `python3`, `ffmpeg`, `ffprobe`, PDF라면 `pdftotext`(poppler-utils), 파이썬 패키지 `numpy`, `onnxruntime`(`audiobook-maker/requirements.txt`)
- 처음 한 번: `huggingface.co`, `*.hf.co`(예: `us.aws.cdn.hf.co`)에서 목소리 모델 약 380MB를 내려받습니다. 패키지는 PyPI에서 받습니다.
- 디스크: 모델 약 400MB와 낭독 결과(32kbps 기준 1시간에 약 14MB)
- 셸이 없거나 인터넷에서 파일을 받을 수 없으면 이 스킬을 돌릴 수 없습니다. 사용자에게 그렇다고 말하고, 코드를 돌릴 수 있는 다른 곳에서 만들어 결과(듣기 페이지나 MP3)만 받아 쓰도록 안내하세요.

## 2. 설치
1. 저장소를 받습니다: `git clone https://github.com/pblsketch/audiobook-maker` 또는 `https://github.com/pblsketch/audiobook-maker/archive/refs/heads/main.zip`을 받아 풉니다(zip은 `audiobook-maker-main/` 폴더 안에 `audiobook-maker/`가 있습니다).
2. `audiobook-maker/` 폴더를 내 환경에서 스킬이나 작업 지침을 두는 곳에 그대로 복사합니다. 폴더 이름과 `SKILL.md` 맨 위의 `name: audiobook-maker`는 바꾸지 않습니다.
   - 스킬 폴더를 따로 두는 에이전트라면 그 규칙을 따르세요. 스킬을 자동으로 불러오는 기능이 없어도 괜찮습니다. 사용자가 부탁할 때 `SKILL.md`를 읽고 따르면 됩니다.
   - 세션이 바뀌어도 남는 곳에 두세요. 어디에 두었는지 메모나 기억에 적어 두면 다음에 다시 받지 않아도 됩니다.
3. `python3 -m pip install -r audiobook-maker/requirements.txt` (이미 있으면 건너뜀)
4. `python3 audiobook-maker/scripts/nangdok.py check`로 빠진 것을 확인하고 사용자에게 알립니다.

설치나 내려받기에 사용자 승인이 필요한 환경이라면, 무엇을(어떤 패키지, 어느 주소에서 얼마나) 왜 받는지 말하고 승인을 받으세요. 접속이 막히면 막힌 주소를 그대로 알리고, 다른 사이트나 사본으로 돌아가지 마세요.

## 3. 쓰기
`audiobook-maker/SKILL.md`를 처음부터 끝까지 읽고 그대로 따르세요. 처음 쓸 때는 설정 인터뷰부터 합니다.

## 지킬 것 (SKILL.md에도 있음)
- 원고에 없는 내용을 지어내지 않습니다.
- 낭독 결과는 기본으로 사용자 혼자 듣는 용도입니다. 공개하거나 남에게 보내기 전에 `audiobook-maker/references/copyright.md`의 내용을 알리고 사용자가 정하게 하세요.
- 사용자의 이름·계정 같은 개인 정보를 설정 파일이나 결과 페이지에 넣지 않습니다.
