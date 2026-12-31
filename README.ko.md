# Canvas

[English](README.md)

CPU 이미지나 Jihoox 창, Linux의 Wayland 창에 그림을 그립니다.
Canvas는 도형 그리기와 클리핑, 이미지 합성, 변경 영역 관리, 입력을
담당합니다. 글자는 Jihoop GUI로 그릴 수 있습니다. Linux에서는 GUI와
Jway가 Canvas의 Vulkan 렌더러로 화면을 그려 내보냅니다.

## 실행

Linux에 Jihoop 0.30.0과 Vulkan 1.1 드라이버를 준비하세요. 대화형 예제에는
Wayland 세션도 필요합니다. 포인터나 방향키, Space로 강조한 타일을 옮기세요.
F11로 전체 화면을 전환합니다. Escape를 누르면 전체 화면에서 창으로 돌아오고
창에서 누르면 종료합니다.

```sh
jihoop build
out/canvas --offscreen
out/canvas --snapshot out/tiles.bmp
out/canvas
```

## CPU로 그리기

화면 없이 이미지를 만들거나 편집기 버퍼, 컴포지터를 구현할 때는
[`canvas.cpu`](cpu.jhp)를 사용하세요. 좌표 단위는 실제 픽셀입니다.
Jihoop 0.30.0과 Canvas만 있으면 아래 예제를 실행할 수 있습니다.

```jihoop
import canvas.cpu as c

fn main() -> i64 {
    var s = zeroed(c.Surface)
    if !c.offscreen(&s, 320, 180) { return 1 }
    defer c.release(&s)
    let box = c.rect(24, 24, 272, 132)
    if !c.clear(&s, 0x101e2a) ||
        !c.gradient(&s, box, 18, 0x365866, 0x172f3e) ||
        !c.line(&s, 68, 108, 243, 68, 4, 0x91d4cd) { return 2 }
    println(s.width, s.height, s.stride)
    0
}
```

- `init(&s, words, width, height, stride)`는 쓸 수 있는 `[var]u32`를
  빌립니다. `release`할 때까지 버퍼를 유지하세요. 한 행에서 다음 행까지의
  간격은 워드 단위입니다. 위에서 아래로 그리며 행 끝의 여백은 건드리지
  않습니다. 너비와 높이는 각각 1~8192픽셀입니다.
- 워드에는 알파를 미리 곱한 `0xAARRGGBB`를 저장합니다. 그리기 함수의
  색상은 `0xRRGGBB`입니다. `clear_alpha`와 `overlay`는 불투명도를
  0~255로 받습니다.
- `clip`이나 `round_clip`이 성공할 때마다 `unclip`으로 한 단계씩
  되돌리세요. 둥근 경계 하나를 포함해 31단계까지 겹칠 수 있습니다.
  `fill`, `rounded`, `gradient`, `stroke`, `line`과 이미지 합성에 적용됩니다.
- `blit`은 불투명한 RGB를 복사하고 `composite`는 알파를 미리 곱한
  픽셀을 합성합니다. `mask`는 원본 알파에 색을 입힙니다. 원본 사각형의
  왼쪽 위가 목적지 좌표에 놓입니다. 원본과 목적지 버퍼를 분리하세요.
  같은 프레임 안에서 영역이 겹칠 수 있다면 `move_pixels`를 사용하세요.
- 컴포지터는 별도의 `POINTER_AREA`워드 버퍼로 `pointer(&s, x, y, tile)`을
  호출할 수 있습니다. 행 간격을 `POINTER_WIDTH`로 지정해 보이는 부분만
  전송하세요. 프레임 원본은 그대로 유지됩니다.

## Jihoox에서 나침반 실행하기

[`canvas.jihoox`](jihoox.jhp)는 CPU 그리기 API에 창과 입력을 더합니다.
같은 상위 디렉터리에 [Jihoox](https://github.com/jihoop-lang/jihoox)를
준비하세요. 창 SDK에 `window.direct`가 포함된 버전이 필요합니다.

```sh
jihoop test --offline cpu
jihoop -C ../jihoox build sdk --offline
JIHOOP_LIB="$PWD/../jihoox/out/sdk/lib" jihoop build compass --offline -O3
```

게스트 이미지에 `out/compass`를 `/bin/compass`로 넣고 `jihoox>` 프롬프트에서
`jihoox.run("/bin/compass")`를 입력하세요. 마우스나 방향키로 나침반을 옮기고
Esc로 닫습니다. [같은 프로그램](examples/jihoox.jhp)을 JWC 창에서도
실행할 수 있습니다. Vulkan 로더, Wayland 소켓, 글꼴은 필요 없습니다.

1. `Window`를 0으로 초기화하고 `open(&w, name)`이 성공하면
   `defer close(&w)`를 등록하세요. `&w.surface`에 그린 뒤 `present(&w)`로
   내보냅니다. 화면을 직접 쓸 때는 Canvas가, JWC 안에서는 컴포지터가
   포인터를 그립니다.
2. 매 프레임 `clear`나 `clear_alpha`로 시작해 장면 전체를 그리세요.
   전송량을 줄이려면 이동한 물체의 이전 영역과 새 영역을 모두 `damage`에
   넘깁니다. 생략하면 프레임 전체를, 빈 영역 하나만 지정하면 아무것도
   전송하지 않습니다. 첫 프레임과 크기가 바뀐 직후에는 항상 전체를 보냅니다.
3. `next(&w, &event, timeout_ms)`는 이벤트가 오면 1, 시간이 지나면 0,
   오류가 나면 음수를 반환합니다. −1은 계속 기다리고 0은 즉시 확인합니다.
   양수는 시계 서비스가 필요합니다. `KEY`는 단축키용 키 코드와 조합 키,
   유니코드 스칼라 값을 구분합니다. `POINTER`는 좌표, 버튼, 휠을 담습니다.
4. `RESIZE`를 받으면 저장한 픽셀 슬라이스를 버리고 갱신된 크기를 쓰세요.
   `FOCUS`의 `event.key`는 활성 상태를 나타냅니다. `CLOSE`는 닫기
   요청이므로 작업을 저장한 뒤 종료할 수 있습니다.

## RGBA8 픽셀 올리기

`image_rgba`는 GUI의 글리프 합성기와 [같은 픽셀 연산](pixels.jihoop)을
사용합니다. 텍스처 필터를 적용하기 전에 알파를 곱하지 않은 RGBA8을 알파를
곱한 BGRA8로 바꿉니다. 예를 들어 채널 값이 255이고 알파가 128이면 결과는
128입니다. 이미 알파를 곱한 BGRA8은 `upload_bgra`로 바로 올리세요.

`jihoop test --offline package/pixels`는 색상 채널과 알파의 65,536가지
조합을 모두 정수 나눗셈과 비교합니다. Vulkan 장치가 있으면 `render/pixels`로
정렬되지 않은 주소에서 같은 범위의 값을 올리고 실제로 그린 결과를 확인할 수
있습니다. 반올림 나눗셈, 곱셈식의 동치, 채널 상한과 합성 경곗값을 다룬
[네 가지 증명](tests/pixels.jihoop)은 독립 검증기로 확인하세요.

```sh
jihoop test --offline render/pixels
jihoop check --offline --cubical-proof out/pixels.jcube tests/pixels.jihoop
jihoop check --offline --cubical-goals out/pixels.jgoals tests/pixels.jihoop
jproof out/pixels.jcube out/pixels.jgoals
```

### CPU 변환 시간 재기

`jihoop run --offline -O3 testing/scalar.jhp`로 정수 나눗셈을,
`jihoop run --offline -O3 testing/channels.jhp`로
[검증한 채널 함수](pixels.jihoop)를 측정합니다. 첫 파일은 Jihoop 0.29.0에서도
실행할 수 있습니다. 한 번 측정할 때 정렬되지 않은 주소에서 1920 × 1080
프레임 10개를 변환합니다. 시간을 잰 뒤 출력의 모든 바이트를 대조합니다.

공유 x86-64 리눅스 환경에서 11회 측정한 중앙값은 Jihoop 0.29.0의 정수
나눗셈이 112.6 ms였습니다. Jihoop 0.30.0에서는 정수 나눗셈이 128.6 ms,
검증한 곱셈식이 104.3 ms였습니다. CPU 연산만 측정한 결과이며 GPU 전송과
화면 표시에 걸리는 시간은 별도입니다.

## 프레임 저장

`out/canvas --snapshot out/tiles.bmp`를 실행하면 창을 열지 않고 타일 예제의
두 번째 프레임을 저장합니다. 타일 두 개만 바뀌어도 780 × 540 화면 전체가
파일에 담깁니다.

![짙은 파란색 격자의 다섯 번째 줄에서 주황색으로 강조한 타일](examples/tiles.png)

`import canvas as c`로 불러와 프레임을 그리고 클리핑을 모두 해제한 뒤
`c.capture(&w, "frame.bmp")`를
호출하세요. 파일 확장자와 관계없이 BMP 형식으로 저장합니다. Canvas는
화면 전체를 한 번 더 복사하지 않고 실제 해상도의 BGRA8 픽셀을 위에서
아래로 씁니다. 일부 BMP 뷰어는 이 32비트 형식에서 알파 채널을 무시합니다.

프레임을 읽지 못하거나 저장에 실패하면 `false`를 반환합니다. 같은 디렉터리에
비공개 임시 파일을 쓰고 닫기까지 성공하면 대상 파일을 교체합니다. 다른 형식의
인코더에서도 `import canvas.snapshot`으로 가져온 뒤 `snapshot.publish(path, emit)`를
쓸 수 있습니다. 콜백은 빌린 파일 디스크립터에 이미지를 끝까지 썼을 때
`true`를 반환합니다. 파일은 `publish`가 닫습니다.

`jihoop test snapshots/pixels snapshots/tiles`로 저장된 픽셀을 확인할 수 있습니다.

## 두 스냅샷 비교하기

Jihoop 0.30.0에서는 [changes](examples/changes.jihoop)로 저장한 두 프레임을
비교할 수 있습니다. Vulkan이나 디스플레이가 필요 없습니다.

```sh
jihoop build changes --offline -O3
out/changes before.bmp after.bmp
jihoop test --offline -O3 checked
```

출력하는 다섯 수는 순서대로 바뀐 픽셀 수와, 변경 영역의 왼쪽 및 위쪽
좌표와 너비, 높이입니다. 모두 물리 픽셀 단위입니다. 예를 들어
`2 1 0 2 2`이면 (1, 0)에서 시작하는 2 × 2 영역 안에서 두 픽셀이
바뀌었습니다. 알파 값만 바뀐 픽셀도 셉니다. 일치하면 `0 0 0 0 0`을
출력합니다. 비교 성공 시 종료 코드는 0, 잘못된 인자에는 1, 읽을 수 없거나
호환되지 않는 파일에는 2입니다. 두 파일은 같은 크기의 Canvas 상단 우선
BGRA8 이미지여야 하며 파일 읽기 제한인 각각 16 MiB 이내여야 합니다.

[라이브러리](changes.jihoop)는 헤더를 검사하고 두 이미지의 픽셀 영역을
빌려서 비교합니다. `changes` 함수에는 `State` 효과만 필요합니다.
`coversPixel`은 각 축의 경계를 갱신할 때 기존 구간을 유지하면서 새 픽셀도
포함한다는 것을 증명합니다. 명령을 빌드한 뒤 증명을 독립적으로 확인하세요.

```sh
jihoop check --offline --cubical-proof out/changes.jcube changes.jihoop
jihoop check --offline --cubical-goals out/changes.jgoals changes.jihoop
jproof out/changes.jcube out/changes.jgoals
```

Vulkan을 쓸 수 있다면 `jihoop test --offline snapshots/changes`로 200%
배율에서 그린 두 프레임의 차이가 보고된 변경 영역과 일치하는지 확인하세요.

## 프로젝트에 Canvas 추가하기

라이브러리로 쓸 때는 `project.jhp`의 `dependencies()`에 아래 항목을 넣고
`jihoop fetch`를 실행합니다. 전체 동작은 [타일 예제](examples/regions.jhp)에 있습니다.

```jihoop
git("canvas", "https://github.com/jihoop-lang/canvas.git", branch("main")),
```

```jihoop
import canvas as c

fn frame(w: *c.Window, old: c.Rect, current: c.Rect) -> bool {
    c.clear(w, 0x121824) &&
    c.rounded(w, current, 8, 0xffaa55) &&
    c.damage(w, old) && c.damage(w, current) &&
    c.present(w)
}
```

## 앱 ID와 창 제목

`open`으로 창을 연 뒤 첫 `present` 전에 `c.set_app_id(w, "org.example.Editor")`를
호출하세요. 컴포지터가 창을 처음 표시할 때부터 같은 앱의 창을 묶고 배치 규칙을
적용할 수 있습니다. 데스크톱 항목의 파일 이름에서 `.desktop`을 뺀 값을 쓰세요.
기본값은 `io.github.jihoop-lang.gui`입니다.

`c.set_title(w, "메모 — 초안.txt")`를 호출하면 다시 그리지 않고 창 제목을
바꿉니다. 두 함수는 `str`을 받아 즉시 전송합니다. 닫힌 창이나 오프스크린
창에서는 false를 반환합니다. 올바른 UTF-8이 아니거나 NUL이 들어 있거나
4,000바이트를 초과해도 false를 반환합니다. 창 제목은 비울 수 있지만 앱 ID는
비울 수 없습니다.

## 그리기와 출력

Wayland에서 열린 창에 `set_fullscreen(w, on)`, `set_maximized(w, on)`,
`request_minimize(w)`를 호출할 수 있습니다. true를 반환하면 요청을 보낸
것입니다. 적용 여부는 컴포지터가 결정합니다. 닫힌 창과 오프스크린 창에서는
false를 반환합니다.

`open` 직후와 `Redraw`를 받을 때 `w.fullscreen`과 `w.maximized`를 확인하세요.
두 값은 컴포지터가 마지막으로 확정한 상태이며 동시에 true일 수 있습니다.
창 크기가 그대로여도 두 값 중 하나가 바뀌면 `Redraw`가 발생합니다. 창을
복원할 때 컴포지터가 너비나 높이를 지정하지 않으면 해당 방향의 이전 크기를
사용합니다. Wayland는 창의 최소화 여부를 알려 주지 않습니다.

- 0으로 초기화한 `Window`를 `open` 또는 `offscreen`으로 열고 `clear` 뒤에
  장면 전체를 기술한 다음 `present`로 출력합니다. `clip`과 `round_clip`은
  각각 `unclip`으로 닫습니다. `read_pixels`는 알파를 미리 곱한 BGRA8 데이터를
  행 간 패딩 없이 빌려줍니다. 읽기 전용으로 사용하고 다음 프레임, 크기 변경,
  `close` 전에 복사하세요. Wayland SHM에서는 `present` 다음에 `read_pixels`를
  호출하면 다시 그리거나 별도 버퍼를 할당하지 않고 방금 제출한 전체 프레임을
  읽습니다. 그리는 도중에 호출하면 별도로 화면을 캡처합니다.
- 좌표는 논리 픽셀이며 사각형은 오른쪽과 아래쪽 끝을 제외합니다. 배율 120이
  100%입니다. clear와 present 사이에서 `damage`로 바뀐 곳을 모두 표시합니다.
  이전 위치와 새 위치, 그림자와 배경 변화도 포함하세요. Canvas는 서로 겹치지
  않는 사각형을 최대 16개까지 유지합니다. 가느다란 두 띠가 교차하면 사각형을
  나눠 빈 모서리를 건너뛰고, 목록이 차면 가까운 영역끼리 합칠 수 있습니다.
  통계에는 합치면서 추가된 픽셀도 포함됩니다. 호출을 생략하면 전체를
  다시 그리고 빈 사각형 하나만 넘기면 변화가 없다고 간주합니다. 허용 범위를
  벗어난 좌표는 거부합니다. 실제 픽셀로 바꿀 때 바깥쪽으로 반올림한 후
  화면 영역에 맞춰 자르고 필요하면 여러 영역을 합칩니다.
- Wayland에서 권장하는 배율을 적용했을 때 버퍼의 한 변이 8,192픽셀을 넘으면
  창의 논리 크기를 유지하면서 `Window.scale`을 낮춥니다. 뷰포트가 없으면
  100% 단위로 조절합니다. 창이 작아져 권장 배율을 쓸 수 있게 되면 바로
  복원합니다. `resize_offscreen`으로 한도를 넘는 크기를 지정하면 변경 없이
  실패합니다.
- 긴 스크롤 영역처럼 창보다 큰 사각형으로도 클리핑할 수 있습니다. 배율에 관계없이
  시작 좌표는 −1,048,576부터 1,048,576까지, 너비와 높이는 각각 최대
  1,048,576 **논리 픽셀**까지 허용합니다. `round_clip`은 스크롤해도 원래
  사각형의 모서리를 기준으로 둥글게 자릅니다.
- 각 출력 버퍼는 다른 버퍼를 쓰는 동안 놓친 영역을 기억합니다. 새 버퍼를 쓰거나
  크기가 바뀌거나 직전 제출에 실패하면 전체를 그립니다. 컴포지터에는 직전 화면과
  다른 영역만 보냅니다. `stats(w)`로 마지막 성공 프레임의 `damage_pixels`와
  `render_pixels`, `full`을 확인하세요. `copy_bytes`에는 출력 전송과 Wayland
  공유 메모리 복사량인 `shm_bytes`가 들어갑니다. `upload_bytes`는 clear 이후
  올린 사용자 텍스처 바이트 수이며 글자 마스크는 제외합니다. `frame_ns`는
  버퍼 대기를 포함해 clear부터 제출 완료까지 걸린 나노초입니다.
  `visible_damage(w)`와 `buffer_repair(w)`로 해당 프레임의 변경 영역과 버퍼 복구
  영역을 각각 복사해 받습니다. `var region = c.visible_damage(w)`로 받은 뒤
  `for box in c.rectangles(&region)`으로 물리 픽셀 단위의 사각형만 순회하세요.
  슬라이스가 영역을 빌려 쓰므로 순회가 끝날 때까지 영역을 유지하세요.
- 선이 화면 밖까지 이어지더라도 `line`에 양 끝점을 그대로 넘기세요. Canvas는 긴
  선분을 그리기 전에 잘라 냅니다. 직사각형 클리핑 영역을 선 두께의 절반과
  안티앨리어싱 여백만큼 넓혀도 닿지 않는 선분은 건너뜁니다.
- 커다란 그라데이션이나 확대된 이미지를 이동할 때는 원래 대상 사각형을
  그대로 넘기세요. Canvas가 화면에 맞게 잘라 그릴 때도 원래의 색과 이미지
  좌표를 유지합니다.
- 할당과 크기 변경에는 `upload_bgra`를 씁니다. 텍스처를 재사용할 때는 그리기 전에
  `upload_bgra_region`에 행 간 패딩 없는 전체 이미지와 **원본 픽셀** 단위 사각형을
  넘기세요. 사각형 부분만 전송합니다. 현재 프레임이 참조하는 텍스처는 갱신할 수
  없습니다. `free_image`로 해제합니다. 원본 변경 영역과 출력 변경 영역은 따로 지정합니다.
- 투명한 바탕으로 시작하려면 `clear_alpha(w, 0, 0.0)`를 호출하세요. 반투명한
  바탕에는 일반 RGB 색과 0부터 1 사이의 불투명도를 따로 넘깁니다. 예를 들어
  `clear_alpha(w, 0x800000, 0.5)`의 픽셀은 알파를 미리 곱한 BGRA8 바이트
  `00 00 40 80`입니다. 불투명도가 잘못되면 현재 프레임을 그대로 둡니다.
  `clear(w, rgb)`와 `clear_alpha(w, rgb, 1.0)`의 결과는 같습니다.
- Wayland에서는 반투명한 프레임에 ARGB8888, 불투명한 프레임에 XRGB8888을
  사용합니다. 형식이 바뀌면 전체를 다시 그립니다. 반투명 창은 선형 AR24
  DMA-BUF를 지원하면 이 형식을 쓰고 지원하지 않으면 SHM을 사용합니다.
  오프스크린에서 내보낸 평면의 알파 채널까지 읽으려면 가져올 때 `alpha`를
  true로 설정하세요. `render/alpha`에서 픽셀 읽기와 다른 캔버스에 합성하는
  과정을 확인할 수 있습니다.
- 호환되는 선형 DMA-BUF를 우선 사용하며 실패하면 SHM으로 전환합니다.
  `JIHOOP_GUI_SHM=1`로 SHM을 요청할 수 있습니다. `export_dmabuf`와
  `present_dmabuf`를 쓰는 컴포지터는 반환을 확인한 버퍼만 재사용해야 합니다.
  내보낸 파일 디스크립터는 닫고 샘플링한 버퍼는 그리기가 끝날 때까지 유지하세요.

## 클립보드

Wayland에서 키나 마우스 버튼 입력을 받았을 때 `copy_text(w, data, bytes)`를
호출하세요. Canvas는 함수가 반환되기 전에 UTF-8 텍스트를 최대
`CLIPBOARD_LIMIT`바이트(256 KiB)까지 복사합니다. 컴포지터가 이미 요청한
붙여넣기는 앱이 요청을 처리하기 전에 다른 내용을 복사해도 원래 내용을 받습니다.

`request_paste(w)`가 참을 반환하면 계속 이벤트를 읽어 `Clipboard(data, bytes)`를
받으세요. 창마다 한 번에 하나의 붙여넣기만 요청할 수 있습니다. 결과를 보관하려면
다음 붙여넣기를 요청하기 전에 지정된 바이트 수만큼 복사하세요.

## 입력

`poll_with_fds`는 호출자 소유의 파일 디스크립터와 입력을 함께 기다립니다.
문자 입력에는 `enable_keyboard`(libxkbcommon)와 선택적으로 `enable_text_input`을
사용하세요. `Preedit`과 `Commit`은 따로 처리합니다. 물리 키를 전달할 때는
`enable_raw_keyboard`를 씁니다.

Compose 표가 있으면 Canvas는 `LC_ALL`, `LC_CTYPE`, `LANG` 순서로 로캘을
확인합니다. 미국 국제 키보드 배열에서 작은따옴표 키를 누른 다음 `e`를 누르면
**é**에 해당하는 `Stroke`가 한 번 옵니다. 유니코드 코드 포인트가 여러 개인
결과는 `Commit` 하나로 전달됩니다. 조합 도중 Esc나 Backspace를 누르거나
클릭하거나 키보드 포커스를 잃으면 조합이 취소됩니다.

`enable_dual_keyboard`를 쓰면 물리 키의 `Scan`에 이어 변환된 코드 포인트마다
`Stroke`가 하나씩 옵니다. 이때 Compose 결과와 입력기의 `Commit`은 구분됩니다.
키 반복에는 `Stroke`만 옵니다. 한 앱에 두 이벤트를 모두 같은 입력으로 전달하지 마세요.

입력 이벤트를 처리할 때 `modifiers(w)`로 그 시점의 `SHIFT`, `CTRL`, `ALT`,
`SUPER` 상태를 확인하세요. 예를 들어 Shift를 누른 채 클릭하고 Canvas가
출력 버퍼를 기다리는 동안 키를 떼더라도 해당 클릭에는 `SHIFT`가 남습니다.
키보드 포커스를 잃으면 이 상태를 지우고 키 반복을 멈춥니다. 기본 `Key`/`Scan`
모드에서는 포커스를 받을 때 이미 누르고 있던 Shift 키도 Shift+Tab에 반영합니다.
계속 누르고 있던 키의 입력 이벤트를 다시 보내지는 않습니다.

## 검사

```sh
jihoop test --list
jihoop test damage wayland/dual wayland/damage wayland/scale_limit wayland/integer_scale
jihoop test render/regions render/scaled_clips render/scale_limit render/upload
```

마지막 명령은 Vulkan이 필요합니다. 선택 검사인 `abi/layout`은 C 컴파일러와
Vulkan 헤더를, `shaders`는 spirv-val을 사용합니다. 라이브러리 빌드에는 C가 필요 없습니다.

[Apache License 2.0](LICENSE)
