## 毕设源码仓库目录

[更多毕设源码、论文，供学弟学妹们选择 ~~>](https://github.com/TensorCEO#-%E5%8E%9F%E5%88%9B%E6%BA%90%E7%A0%81)

---

<div align="center">
  <h1 align="center">基于图像场景识别的个性化音乐推荐系统</h1>
  <p align="center"><strong>Personalized Music Recommendation System Based on Image Scene Recognition</strong></p>

  <p align="center">
    <img src="https://img.shields.io/badge/Type-Graduation%20Project-1f6feb" >
    <img src="https://img.shields.io/badge/Stack-Python%20%2F%20Flask%20%2F%20SQLite-0ea5e9" >
    <img src="https://img.shields.io/badge/Status-Completed-16a34a">
  </p>

  <p align="center">QQ：604329062（获取完整毕设源码）</p>
  <p align="center">毕设之家QQ交流群：1095146693（进群获取毕设范文和免费资料）</p>
</div>

---

## 项目介绍

本项目围绕“场景理解 + 音乐推荐”展开，用户上传一张场景图片后，系统会使用 Places365 模型识别当前环境场景，再将场景标签映射到合适的音乐风格，并自动生成推荐歌单。项目既包含实验研究部分，也包含可直接演示的 Flask Web 系统，支持图片上传、场景识别、Grad-CAM 可视化、推荐结果展示、用户登录注册、收藏歌单、历史记录和模型性能页面，比较适合作为图像识别、推荐系统或深度学习类毕设项目参考。

| 项目维度 | 内容说明 |
| --- | --- |
| 项目类型 | 毕业设计 / 深度学习 / 推荐系统 / Web 演示系统 |
| 技术栈 | Python、Flask、SQLite、Pandas、TensorFlow、PyTorch、Matplotlib、Plotly |
| 核心功能 | 场景识别、音乐风格映射、推荐歌单、Grad-CAM 可视化、用户系统、收藏与历史记录、模型性能展示 |
| 包含内容 | 源码、项目说明书、测试图片、模型性能结果图、README 展示截图 |
| 适用场景 | 毕业设计、课程设计、二次开发、图像识别与推荐系统学习 |



---

## 技术架构

```text
前端层：HTML / CSS / JavaScript / Jinja2 模板
后端层：Flask
数据层：SQLite / CSV / 本地文件系统
算法层：TensorFlow / PyTorch / Places365 场景识别 / 基于规则的音乐推荐
部署方式：本地运行 / 开发环境演示 / 答辩展示环境
```

---

## 项目结构

```text
项目名称/
├─ code/                 # 核心源码、算法脚本、训练或推理逻辑
├─ app/                  # Web 入口、模板、静态资源、上传目录
├─ data/                 # 原始数据、测试数据、中间数据、数据库文件
├─ model/                # 模型权重、类别标签文件
├─ result/               # 实验输出、预测结果、图表与日志
├─ 项目资料/             # 项目说明书、补充文档、测试素材
├─ 素材/                 # README 展示截图、演示图片素材
└─ README.md             # 项目主页说明
```

---

## 资源说明

本项目包含以下内容：

- 完整原创源码
- 项目说明书与结构化文档
- 测试图片素材
- 模型性能统计图与训练曲线图
- Web 系统页面截图与README展示素材

---

## 演示视频

- Bilibili：[`Tensor正阳学长`](https://space.bilibili.com/696304153)

---

## 项目展示图

### 1. 首页展示

![首页（游客）](./首页_游客.png)

![首页（管理员登录后）](./首页_管理员.png)

### 2. 用户系统页面

![登录页](./登录页.png)

![注册页](./注册页.png)

![历史记录页](./历史记录页.png)

![我的收藏页](./我的收藏页.png)

### 3. 推荐结果页面

![推荐结果总览](./推荐结果总览.png)

![推荐歌单区域](./推荐歌单.png)

### 4. 模型性能页面

![模型性能总览](./模型性能总览.png)

![模型性能曲线与指标表](./模型性能曲线与指标表.png)
