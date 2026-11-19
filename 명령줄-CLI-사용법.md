# 명령줄(CLI) 사용법

터미널 도구 `x9z`의 사용법입니다. 모든 명령의 자세한 옵션은 `x9z <명령> --help`로 볼 수 있습니다.

## 설치한 앱에서 x9z 쓰기

설치 프로그램에 `x9z`가 함께 들어 있습니다.

| 설치 방식 | 쓰는 방법 |
|---|---|
| Windows 설치 프로그램 | 설치 때 PATH에 들어갑니다. 설치 뒤 **새로 연** 터미널에서 `x9z` |
| macOS `.app` | 앱 설정 → "터미널 명령 (x9z)" → **터미널에서 x9z 쓰기** (`~/.local/bin/x9z` 링크를 만듦) |
| Linux deb / rpm | `/usr/bin/x9z`, 바로 사용 |
| Linux AppImage | 앱 설정의 같은 버튼, 또는 `XEL9-Z.AppImage --x9z list a.zip`처럼 직접 |

## 명령 한눈에 보기

| 명령 | 하는 일 |
|---|---|
| `pack` | 파일·폴더를 보관함(`.x9z`)으로 압축·암호화 |
| `sfx` | 이미 있는 보관함을 자동 풀림 실행 파일(Windows `.exe`)로 만듦 |
| `unpack` | 보관함을 풀거나, 일반 압축 파일(zip/7z/rar/alz/iso/cab/deb/rpm/tar…)을 안전하게 풂 |
| `list` | 보관함·압축 파일의 내용 보기 |
| `add` | 보관함에 파일 추가 (전체를 다시 압축하지 않음, 키 슬롯 유지) |
| `sync` | 보관함을 디스크의 폴더와 맞춤 (바뀐 것만) |
| `remove` | 보관함에서 항목 삭제 |
| `compact` | 지운·교체된 데이터가 차지한 공간 회수 |
| `compress` | 다른 프로그램용 일반 압축 파일 만들기 (zip, 7z, tar, tar.gz/bz2/xz/zst) |
| `encrypt` / `decrypt` | 파일 하나를 암호화 / 복호화 |
| `verify` | 끝까지 읽어 검증 (보관함은 바이트 단위 인증, 일반 압축 파일은 CRC·AES 태그·다이제스트) |
| `hash` | BLAKE3(기본) 또는 SHA-256 해시 |
| `info` | 보관함 헤더 보기 (비밀번호 필요 없음) |
| `repair` | 손상된 보관함을 복구 정보로 되살림 (비밀번호 필요 없음) |
| `recovery` | 보관함에 복구 정보 붙이기·떼기·새로 만들기 (비밀번호 필요 없음) |
| `wipe` | 파일·폴더 안전 삭제 (최선) |
| `keygen` | 신원 만들기 (`이름.x9id` 비밀 키 + `이름.x9pub` 공개 키) |
| `passwd` | 비밀번호 바꾸기 (데이터는 다시 암호화하지 않음) |
| `rekey` | 비밀번호·키 파일·수신자 추가/삭제 |
| `trust` | 신뢰하는 서명자 관리 |
| `config` | 설정 보기·바꾸기 (cpu, background, memory, sync, breach-list, recovery) |
| `version` | 버전 출력 |

모든 명령에 쓸 수 있는 옵션:
- `--cpu <all|N%|N>`: 이번 작업에 쓸 CPU (모든 코어, 코어의 N%, 스레드 수)
- `--background`: 낮은 우선순위로 실행
- `--allow-weak-password`: 강도 검사에서 거부된 비밀번호를 그대로 사용 (권장하지 않음)

## 보관함 만들고 풀기

```bash
x9z pack ./docs -o docs.x9z          # 비밀번호를 물어봄 (입력이 화면에 보이지 않음)
x9z info docs.x9z                    # 비밀번호 없이 헤더 확인
x9z list docs.x9z
x9z unpack docs.x9z -d ./restored
x9z unpack docs.x9z -d ./one --only docs/report.pdf   # 파일 하나만 (필요한 블록만 해제)
x9z encrypt secret.pdf               # 파일 하나 → secret.pdf.x9z
x9z pack ./photos -o p.x9z -k ~/usb/recovery.key     # 비밀번호 + 키 파일
x9z pack ./photos -o p.x9z -l 0      # 수준 0 = 자동
x9z pack ./photos -o photos.x9z --split 4g           # photos.x9z.001, .002 … (FAT32 USB용)
```

## 복구 정보 (손상 대비)

보관함 뒤에 Reed-Solomon 패리티를 붙여 두면, 디스크 배드 섹터 등으로 일부가 망가져도 되살립니다. 복구 정보가 있는 보관함은 아주 오래된 XEL9-Z에서는 열리지 않습니다(떼면 다시 열림).

```bash
x9z pack ./photos -o p.x9z --recovery 5%       # 이어진 손상은 약 5%까지 복구
x9z repair p.x9z                               # → p.repaired.x9z (--in-place로 원본 교체)
x9z recovery add docs.x9z --percent 3%         # 나중에 붙이기
x9z recovery remove docs.x9z                   # 떼기 (원래 보관함과 바이트 단위로 같아짐)
x9z config set recovery 5%                     # 새 보관함의 기본값
```

`x9z info`와 `x9z verify`가 복구 정보 상태를 보여 주고, 손상된 보관함을 열다 실패하면 `x9z repair`를 안내합니다.

## 자동 풀림 실행 파일

XEL9-Z가 설치되지 않은 Windows PC에서 더블클릭으로 풀 수 있는 `.exe`를 만듭니다(Windows x64, 비밀번호 보관함만).

```bash
x9z pack ./photos -o photos.x9z --sfx          # → photos.exe
x9z sfx docs.x9z                               # 이미 있는 보관함 → docs.exe
```

받은 쪽에서 무인 실행: `photos.exe -o D:\out -p -y` (`-p`는 비밀번호를 표준 입력으로, `--list`, `--verify`도 됨).
`x9z`와 앱은 이 `.exe`를 보관함처럼 열고 풉니다.

## 보관함 내용 바꾸기

기존 데이터는 다시 압축하지 않고 중복을 제거합니다. 비밀번호·키 파일·수신자 슬롯은 모두 그대로입니다.

```bash
x9z add docs.x9z ./new-files         # 추가 (이미 있으면 --replace)
x9z remove docs.x9z docs/old.pdf     # 삭제
x9z compact docs.x9z                 # 삭제·교체된 데이터 공간 회수
x9z sync docs.x9z ./docs             # 백업처럼 맞추기: 새 파일 추가, 바뀐 파일 갱신, 지운 파일 제거
x9z sync docs.x9z ./docs --dry-run   # 바뀔 것만 보기 (+ 추가, ~ 갱신, - 삭제), 보관함은 그대로
x9z sync docs.x9z ./docs --keep-removed   # 폴더에서 지운 파일도 보관함에는 남기기
```

## 비밀번호와 키 관리

데이터는 다시 암호화하지 않고 헤더만 바꿉니다.

```bash
x9z passwd docs.x9z
x9z rekey docs.x9z --to carol.x9pub              # 수신자 추가
x9z rekey docs.x9z --add-keyfile usb/recovery.key
x9z rekey docs.x9z --remove 1                    # 슬롯 번호는 x9z info로 확인
```

비밀번호 검사:
- 새 비밀번호마다 보관함의 실제 Argon2 비용을 기준으로 해독 시간을 계산합니다.
- 유출된 비밀번호나 하루 안에 풀리는 비밀번호는 거부합니다.
- 약한 비밀번호에는 경고만 합니다.

유출 목록(Have I Been Pwned, 오프라인 파일)을 연결하려면:

```bash
x9z config set breach-list ~/pwned-passwords-sha1-ordered-by-hash.txt
```

## 서명과 공개키 전달

```bash
x9z keygen -o alice                               # alice.x9id(비밀) + alice.x9pub(공유용)
x9z pack ./report -o r.x9z --sign alice.x9id
x9z verify r.x9z --signature-only --signer alice.x9pub
x9z unpack r.x9z -d ./out --signer alice.x9pub    # alice 서명이 아니면 거부

x9z trust add alice.x9pub --name "Alice"          # 신뢰 목록에 등록
x9z unpack r.x9z -d ./out --require-trusted       # 신뢰 목록에 없는 서명자는 거부
x9z trust revoke x9:3ce4-e1ca-be89-c72c --name "노트북 분실"   # 폐기된 키는 항상 거부

# 비밀번호를 공유하지 않고 특정 사람에게
x9z pack ./contract -o c.x9z --to bob.x9pub --no-password --sign alice.x9id
x9z unpack c.x9z -d ./out -i bob.x9id --signer alice.x9pub
```

## 일반 압축 파일

### 만들기

```bash
x9z compress ./site -o site.zip
x9z compress ./logs -o logs.tar.zst -l 9
x9z compress ./data -o data.7z --password        # 7z AES-256 (보관함보다 약함)
x9z compress ./iso -o iso.7z --split 700m        # iso.7z.001 … (7-Zip·반디집에서도 열림)
x9z compress ./src -o src.zip --zip-method zstd  # 더 작고 빠름 (7-Zip 24+·bsdtar·Python 3.14+ 필요)
```

### 안전하게 풀기

일반 압축 파일도 보관함과 같은 안전 규칙으로 풉니다.

```bash
x9z list   download.zip
x9z unpack download.tar.gz -d ./out
x9z unpack shared.rar -d ./out                   # 암호가 걸려 있으면 그때만 물어봄
x9z unpack movie.z02 -d ./out                    # 분할 압축은 아무 조각이나 지정
x9z unpack untrusted.zip -d ./out --skip-unsafe  # "../" 같은 위험 항목만 건너뛰고 보고
x9z unpack archive.zip -d . --smart              # 최상위 항목이 하나면 그대로, 여럿이면 폴더를 만들어 풂
x9z verify download.zip                          # 끝까지 읽어 검사 (풀 수 없는 파일이 있으면 실패)
x9z hash big.iso                                 # BLAKE3 (-a sha256: SHA-256)
```

## 성능 설정

앱의 설정 화면과 같은 파일을 씁니다.

```bash
x9z config set cpu 50%            # 코어의 50%만 사용 (all | N% | 스레드 수)
x9z config set background on      # 낮은 우선순위
x9z pack ./big -o big.x9z --cpu all   # 이번 작업만 모든 코어
```

## 종료 코드

| 코드 | 뜻 |
|---|---|
| 0 | 성공 |
| 1 | 잘못된 인자·사용법 |
| 2 | 입출력 오류 |
| 3 | 암호 오류 |
| 4 | 비밀번호·키가 틀렸거나 데이터가 변조됨 |
| 5 | 지원하지 않는 형식 |
| 6 | 손상된 데이터 |
| 7 | 위험한 경로 |
| 8 | 안전 한도 초과 |
| 9 | 취소됨 |
| 10 | 구현되지 않음 |
| 11 | 백엔드를 쓸 수 없음 |
| 12 | 메모리 부족 |
