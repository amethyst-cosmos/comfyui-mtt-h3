# AutoDL S4000 第一次运行

## 1. 从镜像详情页创建实例

打开 **镜像详情 → v1 → AutoDL创建实例**。租用页会带入本工作台的社区镜像。 [AutoDL.Art 镜像详情](https://www.autodl.art/i/amethyst-cosmos/comfyui-mtt-h3/h3-s4000-audio-workbench)

![镜像详情的 v1 与创建实例入口](assets/autodl-s4000/01-create-from-image.jpg)

## 2. 选择一张 S4000 和 100 GB 数据盘

选择 **摩尔线程专区 → MTT S4000（48 GB）→ 1 张 GPU**。优先找驱动为 `5.2.0-server`、8 张卡里还有 4–5 张空闲的主机。留下库存余量，方便无卡下载结束后切回单卡。提交前复核所选 GPU 数量为 1。

![实测主机 8 卡空闲 5 卡](assets/autodl-s4000/02-choose-host.jpg)

核对数据盘共 **100 GB**。页面若提供 50 GB 免费额度，再扩容 50 GB。完整权重约 69 GB。对照页面确认单卡、数据盘、社区镜像 **v1** 和实时报价，再点「创建并开机」。付费扩容数据盘在关机期间也会结算。 [AutoDL 计费说明](https://api.autodl.com/docs/price/)

![单卡、100 GB 数据盘和 v1 社区镜像](assets/autodl-s4000/03-check-single-gpu-storage.jpg)

## 3. 等镜像初始化，切到无卡模式

到 **AutoDL 控制台 → 容器实例**，新实例先显示「创建中」。等它变为「运行中」，说明社区镜像已初始化。镜像包含 ComfyUI、MUSA 运行程序和 FFmpeg。模型文件放在数据盘，需要单独准备。

![正在初始化社区镜像](assets/autodl-s4000/04-image-initializing.jpg)

第一次下载模型前，点「关机」，等状态显示「已关机」，再点同一行的 **更多 → 无卡模式开机**。无卡模式提供 0.5 核 CPU、2 GB 内存，实测算力 ¥0.10/小时，具体费用以控制台为准。切换模式会保留已写入数据盘的文件。 [AutoDL 无卡模式](https://api.autodl.com/docs/save_money/)

![关机后从更多菜单选择无卡模式开机](assets/autodl-s4000/05-start-without-gpu.jpg)

## 4. 在无卡终端下载和校验权重

确认实例行显示「无卡模式」，打开「JupyterLab → 终端」。首次下载建议设置定时关机。下次在同一个模型库目录重跑下载命令，可以从已有的 `.part` 续传。

![无卡运行时的 JupyterLab 入口](assets/autodl-s4000/06-open-jupyter.jpg)

```bash
# 已有完整权重库时改成该目录，直接运行校验和接入命令。
model_library=/root/autodl-tmp/h3-s4000/model-library
bash /root/h3-s4000-app/fetch-public-weights.sh "$model_library"
python3 /root/h3-s4000-app/stage-weights.py \
  --repo /root/comfyui-mtt-h3 \
  --source "$model_library" \
  --destination /root/autodl-tmp/h3-s4000/models
```

![无卡终端显示已下载的底模与正在下载的权重](assets/autodl-s4000/07-download-weights.jpg)

默认从 ModelScope 下载。等下载命令完成，再跑第二条命令核对文件大小、指纹和校验值。看到各个权重都显示「就绪」后，关掉无卡实例。控制台显示「已关机」后，点普通「开机」，切回单张 S4000。

![仍在无卡模式，七个权重全部校验并接入工作台](assets/autodl-s4000/08-weights-verified.jpg)

![权重就绪后已切回单卡，并设置定时关机](assets/autodl-s4000/09-start-single-gpu.jpg)

## 5. 启动工作台并试跑一镜

```bash
H3_COMFY_PUBLIC_URL=http://127.0.0.1:6006 bash /root/start-s4000.sh
```

保留启动终端。在你自己电脑的终端运行下面的 SSH 命令，将 `YOUR_SSH_PORT` 和 `YOUR_SSH_HOST` 换为实例页面给出的 SSH 端口和主机。Windows 也可使用平台提供的图形隧道工具。 [AutoDL SSH 隧道说明](https://api.autodl.com/docs/ssh_proxy/)

```bash
ssh -N -o ExitOnForwardFailure=yes -p YOUR_SSH_PORT \
  -L 6008:127.0.0.1:6008 -L 6006:127.0.0.1:6006 root@YOUR_SSH_HOST
```

打开 `http://127.0.0.1:6008` 看启动诊断，再到 `http://127.0.0.1:6006` 打开 ComfyUI。找不到节点、设备或模型时，先处理诊断页提示的缺项。

![实测单卡的启动诊断全部通过](assets/autodl-s4000/10-preflight-passed.jpg)

在 **H3 短片 → 新建 H3 镜头** 选快速首帧档，选择已有首帧或用 H3 Image 生成，填镜头描述和可选对白。点「打开工作流」，确认画布上的输入后点「运行」。第一次试跑用一镜即可，输出默认保存在实例的 `/root/autodl-tmp/h3-s4000/output/`。从 JupyterLab 下载 PNG 和有声 MP4 后，可在控制台关机保存数据盘。盘费以控制台为准。

![首帧、镜头生成节点与右侧实际任务队列](assets/autodl-s4000/11-run-shot.jpg)

## 6. 预览并下载结果，完成后关机

展开右侧任务队列，切换到「已完成」，可以找到每镜预览。确认片段能播放，从 JupyterLab 下载输出文件。结果已回收后，在控制台点「关机」，等状态变为「已关机」。数据盘上的权重和输出可供下次开机继续使用。

![三条已完成的有声镜头可在队列预览](assets/autodl-s4000/12-preview-results.jpg)

![实卡运行并回收结果后实例显示已关机](assets/autodl-s4000/13-shutdown.jpg)

本次示例《雪落之前 · 十秒视频》由三镜组成，448×800 竖幅，24 fps，共 240 帧，保留男女主的 H3 原生对白。 [下载十秒示例](assets/autodl-s4000/snow-before-fall.mp4)

## 已有模型时复跑竖版镜头

1. 回到原来的 S4000 实例。已有完整权重库时，先在无卡模式核对文件与链接。七项就绪后切回单卡，保留原数据盘，并设置定时关机。
2. 打开 **H3 短片 → 新建 H3 镜头**。使用现成关键帧时，首尾都需要控制的镜头用 **576×1024 高清首尾帧档**。只指定开头、优先检查对白的镜头可用 **448×800 快速首帧档**。在画布上确认「加载图像」的输入顺序，再运行。
3. 对白随 H3 画面生成。先播放镜头原声，检查说话角色、字句、口型和脚步，再确定剪点。需要调整节奏时，让对应画面和声音一起移动。
4. 下载原声镜头后，在剪辑软件里统一为 **720×1280、24 fps**，按需要取用各镜头。十秒片对应 **240 帧**。720×1280 是交付尺寸，S4000 高清档原生生成尺寸是 **576×1024**。
