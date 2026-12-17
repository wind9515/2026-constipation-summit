# 2026 便秘多学科整合医学大会 · H5 站点

> 会议专题静态站点：首页、会议通知、报名申请、日程、资料下载、酒店导航、新闻动态与联系方式。

## 一、页面清单

| 文件 | 页面标题 | 说明 |
| --- | --- | --- |
| `index.html` | 2026便秘多学科整合医学大会 | 首页（倒计时、功能宫格、主办承办信息） |
| `notice.html` | 会议通知 | 会议通知页 |
| `apply.html` | （全国）便秘专科联盟成员申请 | 申请入口 |
| `apply-form.html` | （全国）便秘专科联盟成员申请 | 申请表填写与 PDF 上传 |
| `schedule.html` | 会议查询 | 会议日程 |
| `downloada.html` | 申请报名入口 | 会议资料下载 |
| `entries.html` | 申请报名入口 | 报名入口 |
| `news.html` | 申请报名入口 | 新闻动态（含公众号外链） |
| `map.html` | 酒店导航 | 地址导航 / 酒店信息 |
| `contact.html` | 联系我们 | 联系方式与咨询电话 |

## 二、目录结构

```
2026bm_1012/
├── index.html            # 首页
├── *.html                # 其余专题页面
├── css/
│   └── style.css         # 全站样式
├── img/                  # 页面图片（banner、图标、底图、酒店图）
├── down/                 # 会议资料（通知 PNG / PDF / DOCX）
├── server.js             # 本地预览与申请表后端服务（Node.js，无需 npm install）
└── README.md
```

## 三、本地预览

环境要求：Node.js（无第三方依赖，纯内置模块）。

```bash
node server.js
```

访问地址：

- 首页：http://localhost:8765/index.html
- 申请页：http://localhost:8765/apply.html

## 四、线上部署（GitHub Pages）

- 仓库分支：`main`，站点根目录直接发布；
- 页面展示、图片加载、资料下载、页面间导航均为静态资源，可在 Pages 正常运行；
- 申请表的**在线上传与提交**依赖 `server.js` 提供的后端接口（`/api/upload`、`/api/submit`、`/api/upload` DELETE），纯静态托管（GitHub Pages）下该接口不可用，需由独立后端服务承接。

## 五、后端接口说明（server.js）

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| POST | `/api/upload` | 申请表 PDF 上传（仅 PDF，≤20MB，校验文件头魔数） |
| DELETE | `/api/upload?id=` | 删除已上传文件 |
| POST | `/api/submit` | 申请表 AJAX 提交，写入 `data/submissions.jsonl` |

接口返回结构：成功 `{ code:0, msg:'ok', data:{...} }`，失败 `{ code:1, msg:'错误信息' }`。
后续若切换为 ThinkPHP 等后端，保持同名接口与相同 JSON 结构即可。

## 六、素材与合规备注

- `down/` 内为会议通知与资料文件，对外提供下载；
- 医疗会议内容对外发布前，请按《医疗广告管理办法》完成合规审查；
- 联系方式、报名邮箱与电话以页面公示信息为准。
