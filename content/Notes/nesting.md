---
date: 2026-05-18
type: note
tags:
  - frontend
draft: false
related:
  - "[[Frontend MOC]]"
---
## Nesting trong SCSS

Nesting cho phép viết CSS lồng nhau theo cấu trúc component.
```scss
.card {
  padding: 16px;

  .title {
    font-size: 20px;
  }

  .description {
    color: gray;
  }
}
```

### Dùng &
& đại diện cho selector cha.

```scss
.button {
  background: blue;

  &:hover {
    background: darkblue;
  }

  &.disabled {
    opacity: 0.5;
  }
}
```

## Liên quan
- [[Sass - SCSS]] — tổng quan Sass
- [[mixin]] — tính năng khác của Sass

*Mục "Liên quan" do Claude thêm · 2026-11-30*
