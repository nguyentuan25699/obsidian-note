---
date: 2026-06-16
type: note
tags:
  - backend
draft: false
related:
  - "[[Backend MOC]]"
---
Sử dụng Third-party sẽ giúp ta thêm các chức năng cho vào web app của mình mà không cần mất công triển khai. Ta sẽ cần cài đặt module thông qua **npm**, sau đó khai báo sử dụng trong đối tượng `app` nếu dùng ở **Application-level**, hoặc qua đối tượng `router` nếu dùng ở **Router-level**.
```bash
$ npm install cookie-parser
```

```js
const express = require('express')
const app = express()
const cookieParser = require('cookie-parser')

// load the cookie-parsing middleware
app.use(cookieParser())
```

## Liên quan
- [[Built-in middleware]] — middleware có sẵn trong Express
- [[CORS]] — gói cors là middleware bên thứ ba phổ biến

*Mục "Liên quan" do Claude thêm · 2026-11-30*
