# Canvas

[English](README.md)

Canvas는 Jihoop GUI와 Jway의 Vulkan 컴포지터가 함께 쓰는 Vulkan 렌더러이자
Wayland 클라이언트입니다. 도형과 클리핑, 텍스처, 입력, 화면 출력을 제공하므로
작은 드로잉 프로그램은 이 패키지만으로 만들 수 있습니다. 글꼴과 위젯은 GUI,
디스플레이 서버는 Jway가 담당합니다.

## 실행

Linux에 Jihoop 0.26.0과 Vulkan 1.1 드라이버를 준비하세요. 대화형 예제에는
Wayland 세션도 필요합니다. 포인터나 방향키, Space로 강조한 타일을 옮기고
Escape로 종료합니다.

```sh
jihoop build
out/canvas --offscreen
out/canvas --snapshot out/tiles.bmp
out/canvas
```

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

## 그리기와 출력

- 0으로 초기화한 `Window`를 `open` 또는 `offscreen`으로 열고 `clear` 뒤에
  장면 전체를 기술한 다음 `present`로 출력합니다. `clip`과 `round_clip`은
  각각 `unclip`으로 닫습니다. `read_pixels`는 알파를 미리 곱한 BGRA8 데이터를
  행 간 패딩 없이 빌려줍니다. 다음 프레임, 크기 변경, `close` 전에 복사하세요.
- 좌표는 논리 픽셀이며 사각형은 오른쪽과 아래쪽 끝을 제외합니다. 배율 120이
  100%입니다. clear와 present 사이에서 `damage`로 바뀐 곳을 모두 표시합니다.
  이전 위치와 새 위치, 그림자와 배경 변화도 포함하세요. 생략하면 전체를
  다시 그리고 빈 사각형 하나만 넘기면 변화가 없다고 간주합니다. 허용 범위를
  벗어난 좌표는 거부합니다. 실제 픽셀로 바꿀 때 바깥쪽으로 반올림한 후
  화면 영역에 맞춰 자르고 필요하면 여러 영역을 합칩니다.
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
- 할당과 크기 변경에는 `upload_bgra`를 씁니다. 텍스처를 재사용할 때는 그리기 전에
  `upload_bgra_region`에 행 간 패딩 없는 전체 이미지와 **원본 픽셀** 단위 사각형을
  넘기세요. 사각형 부분만 전송합니다. 현재 프레임이 참조하는 텍스처는 갱신할 수
  없습니다. `free_image`로 해제합니다. 원본 변경 영역과 출력 변경 영역은 따로 지정합니다.
- 호환되는 선형 DMA-BUF를 우선 사용하며 실패하면 SHM으로 전환합니다.
  `JIHOOP_GUI_SHM=1`로 SHM을 요청할 수 있습니다. `export_dmabuf`와
  `present_dmabuf`를 쓰는 컴포지터는 반환을 확인한 버퍼만 재사용해야 합니다.
  내보낸 파일 디스크립터는 닫고 샘플링한 버퍼는 그리기가 끝날 때까지 유지하세요.

## 입력

`poll_with_fds`는 호출자 소유의 파일 디스크립터와 입력을 함께 기다립니다.
문자 입력에는 `enable_keyboard`(libxkbcommon)와 선택적으로 `enable_text_input`을
사용하세요. `Preedit`과 `Commit`은 따로 처리합니다. 물리 키를 전달할 때는
`enable_raw_keyboard`를 씁니다. `enable_dual_keyboard`를 쓰면 `Scan`에 이어
변환 가능한 키의 `Stroke`를 받습니다. 키 반복에는 `Stroke`만 옵니다. 한 앱에
두 이벤트를 모두 같은 입력으로 전달하지 마세요.

## 검사

```sh
jihoop test --list
jihoop test damage wayland/dual wayland/damage
jihoop test render/regions render/upload
```

마지막 명령은 Vulkan이 필요합니다. 선택 검사인 `abi/layout`은 C 컴파일러와
Vulkan 헤더를, `shaders`는 spirv-val을 사용합니다. 라이브러리 빌드에는 C가 필요 없습니다.

[Apache License 2.0](LICENSE)
