# SNS Writer 콘텐츠 작업 공간

리서치 자료와 플랫폼별 SNS 원고, 이미지, 미리보기 및 검수 결과를 보관합니다. 콘텐츠 생성기는 이 저장소에 포함되어 있지 않으며 [connect-ai-writer](https://github.com/wonseokjung/connect-ai-writer)를 별도로 사용합니다.

## 구성

- `out/`: 리서치 결과와 채널별 콘텐츠 산출물
- `out/20261202_onbrid-ams-10series/`: 온브리드 자산관리 10회 시리즈(`index.html` 통합 목차 및 `20261202_ep01`~`20261202_ep10` 회차별 결과)
- 각 회차의 `source/`: 원본 자료, `<채널>/post.md`: 작성 원고
- 각 회차의 `index.html`, `sheet.jpg`: 통합 미리보기와 이미지 모음
- 각 회차의 `check.md`, `<채널>/check.json`: 저장된 검수 결과
- `.agents/skills/ego-browser/`, `skills-lock.json`: 브라우저 스킬과 잠금 정보. 생성기 자체는 포함하지 않습니다.

## 준비 및 설치

1. Git, Node.js 20.19 이상과 npm을 설치하고 이 저장소를 복제합니다.
2. 이미지 카드까지 생성하려면 Chrome을 설치합니다. 영상 프레임에는 FFmpeg가 필요하며, YouTube 링크를 읽을 때는 별도로 `yt-dlp`가 필요합니다.
3. 프로젝트에서 사용한 생성기는 **connect-ai-writer 0.3.1**입니다. 아래 명령은 기존 설치 설정에 기록된 GitHub 커밋을 고정합니다. 최초 실행에는 인터넷과 npm의 패키지 다운로드가 필요합니다. 이 외부 도구의 라이선스는 [원본 저장소](https://github.com/wonseokjung/connect-ai-writer)에서 확인하십시오.

```powershell
git clone https://github.com/onbrid/sns_writer.git
cd sns_writer
node --version
npx --yes "github:wonseokjung/connect-ai-writer#a5d767dc59830068056a418e3d01b03d830ee0ca" doctor
```

`doctor`에서 Node, `sharp`, Chrome 및 필요한 선택 도구의 상태를 확인합니다. 아래 예시는 Windows PowerShell 기준이며, `npx`가 이 커밋의 패키지를 실행합니다. npm 캐시가 제거되거나 처음 실행하는 환경에서는 다시 다운로드할 수 있습니다.

Codex 등에서 생성기 스킬을 함께 설치하려면 다음 명령을 실행한 뒤 새 대화를 시작합니다. 사용자 환경의 스킬과 생성기 설치 위치가 변경됩니다.

```powershell
npx --yes "github:wonseokjung/connect-ai-writer#a5d767dc59830068056a418e3d01b03d830ee0ca" install-skill
```

## 기존 원고로 결과물 재생성

`build`는 지정 폴더 안의 생성 결과를 갱신합니다. 기존 결과를 보존하려면 먼저 복사본에서 실행합니다. 예시는 저장소 루트의 PowerShell에서 실행합니다.

```powershell
$sourceRun = "out/20261202_onbrid-ams-10series/20261202_ep01"
$copyRun = Join-Path $env:TEMP "sns-writer-ep01-copy"
Copy-Item -LiteralPath $sourceRun -Destination $copyRun -Recurse
npx --yes "github:wonseokjung/connect-ai-writer#a5d767dc59830068056a418e3d01b03d830ee0ca" build $copyRun
```

복사 대상이 이미 있으면 다른 이름을 사용하십시오. 완료 후 복사본의 `index.html`, `sheet.jpg`와 `check.md`를 확인합니다. `build`는 `post.md`를 바탕으로 이미지, 검수 결과, 채널별 미리보기와 텍스트, 전달용 `handoff/`를 만듭니다. Chrome이 없거나 `--no-pictures`를 사용하면 그림을 생성하지 못할 수 있습니다.

검수만 실행하려면 `build $copyRun` 대신 `check $copyRun`을 지정합니다. 자동 검사는 숫자·인용·방향 등 일부 항목을 확인하므로 원본과 의미가 일치하는지, 이미지가 적절한지는 직접 확인해야 합니다. 경고가 남아도 빌드는 성공할 수 있습니다.

## 새 콘텐츠 만들기

```powershell
npx --yes "github:wonseokjung/connect-ai-writer#a5d767dc59830068056a418e3d01b03d830ee0ca" start "C:\경로\자료.md" --for threads,naver,x,linkedin,instagram --out out
```

출력된 새 작업 폴더의 `brief.md`와 `source/source.txt`를 읽고 편집 브리프와 채널별 `post.md`를 작성한 후 해당 폴더를 `build`합니다. `start`와 `build`만으로 본문이 자동 작성되지는 않습니다. 직접 작성하거나 설치된 작성 에이전트를 사용해야 합니다. 원본으로 텍스트·마크다운·자막·리서치 폴더 등을 사용할 수 있으며, 상세 옵션은 생성기의 `--help`를 참고하십시오.

## 확인된 범위 및 게시 현황

- Windows에서 Node.js 22.23.4, Chrome, FFmpeg와 설치된 생성기 0.3.1을 사용해 `out/20261202_onbrid-ams-10series/` 10회차 전체의 원고·카드 이미지·미리보기를 빌드했습니다(1회차 네이버 블로그 소제목 검색어 등 일부 `LOOK` 경고가 남아 있을 수 있으며, `build` 자체는 게시하지 않습니다).
- Ego Lite(`ego-browser`) 연동을 통해 **1회차(`20261202_ep01`)** 및 **2회차(`20261202_ep02`)**를 Threads, 네이버 블로그(`onbridsync`), Instagram(`jinkyuryu`), LinkedIn에 게시했습니다(X는 두 회차 모두 게시 버튼 클릭 후 `publish-not-confirmed` 상태). **3~10회차**는 아직 게시되지 않은 초안·패키지 상태입니다.
- 참고: X 다중 `fileInput`/`tweetButton` 클릭, Threads 스크린샷 타임아웃 방어, LinkedIn 게시 지원은 로컬 생성기 런타임(`~/.connect-ai/connect-ai-writer/0.3.1/lib/post.mjs`)에 보완 반영되어 있으며 저장소 내부 파일에는 포함되지 않습니다.
