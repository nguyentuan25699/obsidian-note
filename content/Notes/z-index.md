---
date: 2026-05-18
type: note
tags:
  - frontend
draft: false
related:
  - "[[Frontend MOC]]"
---
## 1. z-index là gì?
`z-index` quyết định **thứ tự chồng lớp** trên trục Z, tức là element nào nằm trên element nào, số lớn hơn thường nằm trên.
```css
.modal {
  position: fixed;
  z-index: 1000;
}
```

Thường `z-index` cần element có `position` khác `static`.

Vì sao z-index: 9999 vẫn không nổi lên?
Vì có khái niệm stacking context.

Hiểu đơn giản:
Stacking context là một “thế giới xếp lớp riêng”.
Con bên trong không thể vượt ra ngoài thứ tự của parent context.

## Liên quan
- [[position]] — z-index cần phần tử có position khác static

*Mục "Liên quan" do Claude thêm · 2026-11-30*
