# 科创中心 · 装修效果查看器

石光中学科创中心的交互式 3D 漫游页面。基于 three.js + WebGL，在浏览器里查看整层平面、逐个房间走查，并在「改前 / 改后」材质配色之间实时切换。

## 页面能做什么

- **总览**：整层俯视，左键拖动旋转、滚轮缩放、右键平移
- **进房间**：点击底部房间标签，镜头飞入房间；按住鼠标拖动环视，`W/A/S/D` 走动，`Shift` 加速，滚轮前后
- **改前 / 改后**：顶部一键切换材质配色，对比装修前后
- **实体 / 剖切**：剖切模式可看到房间内部布置
- **光影 / 平光**：切换是否启用实时光影
- **开关门**：点击玻璃门可开合
- 双击画面回到总览

## 本地运行

**不能双击 `index.html`**——浏览器会拦截 `file://` 下的资源加载（3 个 json 和 glb 都读不到）。需要起一个本地 HTTP 服务：

```bash
cd github-publish
python -m http.server 8000
```

然后打开 <http://localhost:8000>。需要 Python 3.7+；用 VS Code Live Server 等其他静态服务器效果一样。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 页面、界面、交互逻辑（three.js 场景、漫游控制、UI） |
| `scene.glb` | 3D 模型，38 张贴图已全部内嵌（约 26 MB） |
| `cams.json` | 各房间的相机视角 |
| `rooms.json` | 房间名称与位置 |
| `materials.json` | 材质参数，用于「改前 / 改后」切换 |

## 部署流程

整体链路：**GitHub（代码）→ Vercel（自动部署）→ 阿里云域名（访问入口）**。代码只维护 GitHub 一份，每次 push 后 Vercel 自动重新部署，域名里的网页自动更新——中间不用手动传文件、不用登录 Vercel 点按钮。

### 第一步：代码推到 GitHub

1. 在 GitHub 新建仓库（当前计划：Public），把本目录的 5 个文件 + `README.md` 上传到仓库根目录。
2. 以后每次改代码，直接 `git push`，Vercel 会自动重新部署。

### 第二步：Vercel 导入仓库

1. 登录 <https://vercel.com>，用 GitHub 账号授权，**Import** 刚才那个仓库。
2. 配置保持静态站点即可：Framework Preset 选 **Other**，Build Command 留空，Output Directory 填 `.`（项目根目录，因为 `index.html` 就在根目录），Install Command 留空。
3. 点 **Deploy**，完成后 Vercel 会给一个 `xxx.vercel.app` 的地址，先打开确认页面正常。

### 第三步：绑定阿里云域名的子域名

域名 `balikuan.bond` 已在阿里云且挂了其他项目，用子域名互不影响：

1. Vercel 项目 → **Settings → Domains** → Add，填 `kechuang.balikuan.bond`（名字可换，如 `3d`、`school`）。
2. Vercel 会显示一条**该项目专属的 CNAME 记录**，例如 `d1d4fc829fe7bc7c.vercel-dns-017.com`——**必须以面板显示的值为准**，不能照抄别的项目。
3. 到阿里云控制台 → 云解析 DNS → `balikuan.bond` → 添加记录：
   - 类型：`CNAME`
   - 主机记录：`kechuang`
   - 记录值：第 2 步 Vercel 给出的 CNAME 值
4. 等 DNS 生效后访问 `https://kechuang.balikuan.bond`。Vercel 会自动签发 SSL 证书。

> 站点在海外 Vercel 节点，不需要国内 ICP 备案；代价是国内访问速度比阿里云节点慢一些。

### 日常更新（设置一次之后）

1. 在本目录改文件（`index.html`、`cams.json`、`rooms.json`、`materials.json` 或 `scene.glb`）
2. `git add` → `git commit -m "说明改了什么"` → `git push`
3. 等一两分钟，Vercel 自动部署完成，打开 `https://kechuang.balikuan.bond` 就是新版

不用手动上传文件，不用登录 Vercel 点任何按钮。想确认部署状态，去 Vercel 项目的 Deployments 看，绿色勾表示成功。

## 依赖与注意

- three.js 0.169.0 从 jsdelivr CDN 加载，**访客需要联网**。若要纯离线运行，需把 three 模块下载进仓库，并修改 `index.html` 里的 importmap。
- 模型贴图已内嵌在 `scene.glb` 里，不需要额外的图片文件。
- 建议浏览器：Edge / Chrome 近两年版本。首次加载 26 MB 模型需要几秒。

## 改模型几何

在 Blender 中修改 `科创中心_装修.blend`，重新导出 `scene.glb` 覆盖本目录同名文件（导出时排除吊顶、灯盘、灯带），再按上面的流程 push。其余改动（界面、视角、房间、材质）直接改本目录文件即可。

本目录是唯一的工作目录；`3D漫游-v3/` 只是本地工作副本，不要再往那边改代码。
