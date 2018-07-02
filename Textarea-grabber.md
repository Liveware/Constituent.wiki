## Textarea grabber은 세로 resize를 해주는 단순한 버튼입니다.


1. 먼저 textarea를 만든뒤에 div로 감싸줍니다.

```
<div>
  <textarea></textarea>
</div>
```

2. 감싸준 div에 class 이름을 "grabber" 로 설정합니다.

```
<div class="grabber">
  <textarea></textarea>
<div>
```

3. 스타일을 원하는 데로 변경합니다.

- div의 width 사이즈를 기준으로 textarea의 사이즈가 반영됩니다.
- css 파일의 .grabber::after 의 line-height로 grabber의 세로사이즈 조절이 가능합니다.


