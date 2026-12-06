# python_practice

《Python 编程：从入门到实践（第 3 版）》的完整练习仓库：从基础语法一路做到 Pygame 2D 游戏、Django 全栈 Web 项目、Web API 数据抓取与可视化，共 **9 个独立可运行的项目**。

## 项目一览

| 目录 | 项目 | 技术栈 | 类型 |
| --- | --- | --- | --- |
| `alien_invasion/` | 飞机大战 | Pygame | 2D 游戏 |
| `blog/` | 个人博客系统 | Django + SQLite | Web 全栈 |
| `learning_log/` | 学习笔记系统 | Django + SQLite | Web 全栈 |
| `pizzeria_project/` | 披萨点单 | Django | Web 入门 |
| `meal_planner/` | 膳食计划 | Django | Web 入门 |
| `api_demo/` | GitHub / Hacker News 数据可视化 | requests + Plotly + pytest | 数据抓取 |
| `data_download/` | 地震与气象数据可视化 | Plotly + csv | 数据可视化 |
| `data_visualization/` | 随机漫步、掷骰子、立方数 | Matplotlib | 数据可视化 |
| `info/` | 语法与面向对象练习 | 纯 Python | 基础语法 |

## 重点项目

### 1. 飞机大战 `alien_invasion/`

用 Pygame 实现的完整 2D 射击游戏，按职责拆成 8 个模块，是仓库里代码量最大的项目。

- `alien_invasion.py`：游戏主循环，负责事件监听、画面刷新与时钟控制
- `settings.py`：难度参数集中管理，随等级动态调整飞船、子弹、外星人速度
- `ship.py` / `bullet.py` / `alien.py`：飞船、子弹、外星人精灵类
- `game_stats.py`：游戏状态（剩余飞船数、当前等级、是否激活）
- `scoreboard.py`：实时得分、最高分与等级显示
- `button.py`：开始按钮，实现"点击开局"交互

技术点：Sprite 与 Group 批量管理、`groupcollide` 碰撞检测、键盘长按持续射击、游戏状态机（未开始 / 进行中 / 暂停 / 结束）、面向对象分层设计。

```bash
cd alien_invasion
pip install pygame
python alien_invasion.py
```

### 2. 个人博客系统 `blog/`

Django 多应用结构的博客，`blogs` 管内容、`accounts` 管用户，是仓库里模板与业务最完整的 Web 项目。

- 数据模型：`Blog`（博客分类）1 : N `Blog_post`（博文），外键级联删除
- 功能：首页、博客列表、博客详情（展示其下全部博文）、新建博客、新建博文、编辑博文
- 表单：基于 `ModelForm` 封装 `BlogForm` / `Blog_postForm`，服务端校验
- 用户：注册、登录、注销（`registration/` 模板 + `accounts` 应用）
- 模板：`base.html` 继承，7 个页面模板复用统一布局

技术点：Django MTV 分层、URL 命名空间与反向解析、外键关系与反向查询 `blog_post_set`、`commit=False` 后补外键再保存。

```bash
cd blog
pip install django
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### 3. 学习笔记系统 `learning_log/`

主题式笔记应用：用户创建学习主题，在主题下记录条目，是仓库里权限控制做得最细的项目。

- 数据模型：`Topic` 1 : N `Entry`，`Topic.owner` 绑定用户
- 功能：主题列表、主题详情、新建主题、新建条目、编辑已有条目
- 权限：`@login_required` 保护全部业务视图，查询时按 `owner` 过滤，实现用户间数据隔离
- 模板：`base.html` + 7 个页面模板，含编辑表单回填

技术点：登录态与数据归属绑定、视图级权限控制、表单实例回填（`instance=`）。

```bash
cd learning_log
pip install django
python manage.py migrate
python manage.py runserver
```

### 4. 披萨点单 `pizzeria_project/`

Django 入门项目，练习"一对多"关系的经典模型：`Pizza` 1 : N `Topping`。

- 功能：首页、披萨列表、单张披萨的配料详情
- 模板：`base.html` 继承 + 列表页/详情页
- 已含 3 个迁移文件，体现模型演进过程

### 5. 膳食计划 `meal_planner/`

Django 项目骨架练习：`ll_project` 配置 + `meal_plans` 应用 + `Target` 模型 + 首页模板，重点在项目结构搭建与路由打通。

### 6. GitHub / Hacker News 数据可视化 `api_demo/`

调用真实 Web API 抓数据并出图：

- `c_repos.py`：请求 GitHub Search API（`language:c stars:>10000`），把仓库主页链接、Star 数、所有者与描述做成可悬停的 Plotly 柱状图
- `hn_submissions.py`：拉取 Hacker News 前 30 条热帖，逐条请求详情，按评论数排序后出图（含 `timeout` 与失败容忍）
- `test_c_repos.py`：用 pytest 对接口返回做校验

技术点：`requests` 会话与 Header 设置、JSON 解析、`sorted(key=itemgetter(...))` 排序、Plotly Express 交互式图表、pytest 断言。

### 7. 地震与气象数据可视化 `data_download/`

- `eq/eq_world_map.py`：读取 GeoJSON（约 11 万字节的地震数据），提取震级与经纬度，用 Plotly 画散点世界地图，点大小与颜色都由震级驱动，悬停显示地点
- `weather_visualization/sitka_prcp.py`：用 `csv` 模块读 Sitka / Death Valley 的逐日气候 CSV，画最高温、最低温与降水量折线

> 注意：`eq_world_map.py` 里写的是绝对路径，换机器后先改成相对路径再运行。

### 8. 随机漫步、掷骰子与立方数 `data_visualization/`

- `rw_visual.py` + `random_walk.py`：5000 步随机漫步，起点绿色、终点红色，隐藏坐标轴，支持连续生成
- `die_visual.py` + `die.py`：两枚六面骰投掷 1000 次，统计和的频次并画柱状图，验证概率分布
- `cube.py`：前 5000 个立方数的散点图，颜色映射随数值渐变

### 9. 语法练习 `info/`

按知识点分目录的基础练习：变量与字符串、列表、字典、类与继承、类方法与静态方法、模块导入、`random` 模块等，是后续所有项目的地基。

## 目录结构

```text
python_practice/
├── alien_invasion/        # Pygame 飞机大战
│   └── images/            # 飞船、外星人位图资源
├── blog/                  # Django 博客（accounts + blogs 两个应用）
├── learning_log/          # Django 学习笔记（accounts + learning_logs）
├── pizzeria_project/      # Django 披萨练习
├── meal_planner/          # Django 膳食计划骨架
├── api_demo/              # Web API 抓取 + Plotly + pytest
├── data_download/         # 地震 GeoJSON、气候 CSV 与本项目绘图脚本
├── data_visualization/    # Matplotlib 绘图练习
└── info/                  # 基础语法与面向对象练习
```

## 环境与依赖

Python 3.10+，按项目按需安装：

```bash
pip install pygame django requests plotly matplotlib pytest
```

## 说明

- `.gitignore` 已排除虚拟环境（`ll_env/`、`venv/`）、`__pycache__/` 与所有 `*.sqlite3`，因此克隆后 Django 项目需要先执行 `python manage.py migrate` 重建数据库。
- `meal_planner/`、`pizzeria_project/` 本地各有一份 `ll_env/` 虚拟环境，仅本地使用，不入库。

## 参考

- 《Python 编程：从入门到实践（第 3 版）》
- 在线电子书：https://dk-plus.com/assets/electronicBook/Python编程：从入门到实践（第3版）.pdf
- 菜鸟教程 Python3：https://www.runoob.com/python3/python3-basic-syntax.html