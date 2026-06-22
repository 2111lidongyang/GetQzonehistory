# GetQzonehistory 项目文档

## 1. 项目概述

**项目名称**: GetQzonehistory (获取QQ发布的历史说说)

**项目简介**: 这是一个Python爬虫工具，通过模拟登录QQ空间来获取用户发布的所有说说数据（消息列表中的说说），并支持导出为Excel表格和HTML网页版。

**主要功能**:
- QQ空间二维码扫码登录
- 获取历史消息列表
- 获取未删除的说说列表
- 导出说说为Excel格式（含图片链接、评论等）
- 生成可浏览的HTML网页版说说

**免责声明**: 本工具仅供学习和技术研究使用，不得用于任何商业或非法行为。

---

## 2. 项目架构

```
project/
├── resource/                    # 资源目录
│   ├── config/
│   │   └── config.ini          # 配置文件
│   ├── result/                 # 导出结果目录
│   ├── temp/                   # 缓存目录
│   └── user/                   # 用户信息目录
├── util/                       # 工具模块目录
│   ├── ConfigUtil.py           # 配置管理
│   ├── GetAllMomentsUtil.py    # 获取未删除说说
│   ├── LoginUtil.py            # 登录相关
│   ├── RequestUtil.py          # HTTP请求封装
│   └── ToolsUtil.py            # 工具函数集合
├── main.py                     # 主程序入口
├── fetch_all_message.py        # 独立脚本入口
├── requirements.txt            # 依赖项列表
├── README.md                   # 项目说明
└── LICENSE                     # 许可证
```

---

## 3. 模块职责

### 3.1 主入口模块

| 文件 | 职责 |
|------|------|
| [main.py](file:///workspace/main.py) | 主程序入口，协调各模块完成数据采集、解析、导出 |
| [fetch_all_message.py](file:///workspace/fetch_all_message.py) | 独立脚本，用于获取所有可见的未删除说说 |

### 3.2 工具模块 (util/)

| 模块 | 职责 |
|------|------|
| [ConfigUtil.py](file:///workspace/util/ConfigUtil.py) | 配置文件的读取与写入，管理temp/user/result目录 |
| [LoginUtil.py](file:///workspace/util/LoginUtil.py) | QQ空间二维码扫码登录，获取和管理Cookies |
| [RequestUtil.py](file:///workspace/util/RequestUtil.py) | HTTP请求封装，提供登录用户信息、历史消息获取 |
| [ToolsUtil.py](file:///workspace/util/ToolsUtil.py) | 工具函数集合，HTML处理、文本处理、模板渲染 |
| [GetAllMomentsUtil.py](file:///workspace/util/GetAllMomentsUtil.py) | 获取QQ空间未删除的说说列表 |

---

## 4. 核心类与函数说明

### 4.1 main.py

#### 全局变量
```python
texts = list()           # 所有消息列表
all_friends = list()     # 好友列表
other_message = list()  # 其他消息（留言等）
user_message = list()   # 用户自己的说说
leave_message = list()  # 留言列表
forward_message = list()# 转发列表
```

#### 核心函数

| 函数 | 签名 | 说明 |
|------|------|------|
| signal_handler | `(signal, frame) -> None` | 信号处理函数，程序被手动结束时保存已有数据 |
| safe_strptime | `(date_str) -> datetime` | 安全解析日期字符串，支持带秒/不带秒两种格式 |
| render_html | `(shuoshuo_path, zhuanfa_path) -> None` | 将Excel数据渲染为HTML网页 |
| save_data | `() -> None` | 保存数据到Excel，下载图片，分类消息 |
| open_file | `(file_path) -> None` | 根据操作系统打开文件或文件夹 |

#### 主流程
1. 获取登录用户信息
2. 获取消息总数
3. 批量获取消息列表（每批10条，间隔3秒）
4. 解析HTML数据，提取说说内容
5. 获取未删除的说说列表
6. 合并去重并保存数据

---

### 4.2 fetch_all_message.py

#### 全局变量
```python
WORKDIR = "./resource/fetch-all/"       # 工作目录
MESSAGE_SAMPLE = 'msg-one.json'          # 样本缓存文件名
MESSAGE_ALL = 'msg-all.json'            # 全部消息缓存文件名
cookies = None                          # 全局Cookies
```

#### 核心函数

| 函数 | 签名 | 说明 |
|------|------|------|
| get_visible_msg_list | `() -> None` | 获取所有可见的未删除说说主入口 |
| get_msg_list | `(pageSize, offset=0) -> str` | 获取指定页的说说列表 |
| write_txt_file | `(file_name, data) -> None` | 写入文本文件 |
| read_txt_file | `(file_name) -> str` | 读取文本文件 |
| format_timestamp | `(timestamp) -> str` | 时间戳转格式化字符串 |
| get_image | `(url, img_name) -> None` | 下载图片到本地 |

---

### 4.3 ConfigUtil.py

```python
# 配置读取
config = configparser.ConfigParser()
config.read('./resource/config/config.ini')

# 路径配置
temp_path    # ./resource/temp/
user_path    # ./resource/user/
result_path  # ./resource/result/
```

#### 核心函数

| 函数 | 签名 | 说明 |
|------|------|------|
| save_user | `(cookies) -> None` | 保存用户Cookies到文件 |
| init_flooder | `() -> None` | 初始化temp/user/result目录 |
| read_files_in_folder | `() -> str or None` | 列出已登录用户并选择 |

---

### 4.4 LoginUtil.py

#### 核心函数

| 函数 | 签名 | 说明 |
|------|------|------|
| bkn | `(pSkey) -> int` | 计算g_tk参数，用于请求签名 |
| ptqrToken | `(qrsig) -> int` | 计算ptqrtoken，用于二维码验证 |
| QR | `() -> str` | 获取并显示QQ空间登录二维码 |
| cookie | `() -> dict` | 获取QQ空间Cookies，支持扫码登录 |

#### 登录流程
1. 检查是否存在已保存的用户Cookies
2. 如无，显示二维码供扫描
3. 轮询检查二维码扫描状态
4. 登录成功后保存Cookies并返回

---

### 4.5 RequestUtil.py

#### 全局变量
```python
cookies = Login.cookie()  # 登录后的Cookies
g_tk = Login.bkn(...)     # 计算g_tk
uin = re.sub(...)         # 当前登录的QQ号
headers = {...}           # 全局HTTP请求头
```

#### 核心函数

| 函数 | 签名 | 说明 |
|------|------|------|
| get_message | `(start, count) -> Response` | 获取历史消息列表 |
| get_login_user_info | `() -> dict` | 获取登录用户信息（昵称等） |
| get_message_count | `() -> int` | 二分查找获取消息总数 |

---

### 4.6 ToolsUtil.py

#### 核心函数

| 函数 | 签名 | 说明 |
|------|------|------|
| extract_string_between | `(source, start, end) -> str` | 提取两个字符串之间的内容 |
| replace_multiple_spaces | `(string) -> str` | 去除多余空格 |
| process_old_html | `(message) -> str` | 处理HTML中的十六进制编码 |
| show_author_info | `() -> None` | 显示作者信息ASCII艺术 |
| get_html_template | `() -> tuple` | 返回HTML渲染模板 |
| format_timestamp | `(timestamp) -> str` | 时间戳转格式化字符串 |
| is_valid_json | `(json_data) -> bool` | 验证JSON是否合法 |
| write_txt_file | `(workdir, name, data) -> None` | 写入文件 |
| read_txt_file | `(workdir, name) -> str` | 读取文件 |
| replace_em_to_img | `(match) -> str` | QQ表情[em]xxx[/em]替换为img标签 |
| get_content_from_split | `(content) -> str` | 分割内容并获取正文 |
| is_any_mutual_exist | `(str1, str2) -> bool` | 判断两条消息内容是否相同 |

---

### 4.7 GetAllMomentsUtil.py

#### 全局变量
```python
QQ_NUMBER = Request.uin
WORKDIR = f"./resource/fetch-all/{QQ_NUMBER}"
USER_QZONE_INFO = 'user_qzone_info.json'
QZONE_MOMENTS_ALL = 'qzone_moments_all.json'
```

#### 核心函数

| 函数 | 签名 | 说明 |
|------|------|------|
| get_visible_moments_list | `() -> list` | 获取所有可见未删除说说主入口 |
| get_user_qzone_info | `(page_size, offset=0) -> str` | 获取指定页的QQ空间说说数据 |

---

## 5. 数据结构

### 5.1 消息数据格式
```python
# 单条消息列表格式
[时间, 内容, 图片链接, 评论]

# 内容格式: "昵称：说说内容"
# 图片链接: 多个图片用逗号分隔
# 评论格式: [[时间, 内容, 昵称, QQ号], ...]
```

### 5.2 好友数据格式
```python
[昵称, QQ号, 空间主页链接]
```

### 5.3 导出文件

| 文件 | 内容 |
|------|------|
| `{QQ号}_全部列表.xlsx` | 所有消息 |
| `{QQ号}_说说列表.xlsx` | 用户发布的原创说说 |
| `{QQ号}_转发列表.xlsx` | 用户转发的说说 |
| `{QQ号}_留言列表.xlsx` | 用户收到的留言 |
| `{QQ号}_其他列表.xlsx` | 其他类型消息 |
| `{QQ号}_好友列表.xlsx` | 好友列表 |
| `{QQ号}_说说网页版.html` | HTML可视化版本 |
| `pic/` | 下载的图片文件夹 |

---

## 6. 依赖关系

```
main.py
├── util.RequestUtil
│   └── util.LoginUtil
├── util.ToolsUtil
├── util.ConfigUtil
├── util.GetAllMomentsUtil
│   ├── util.RequestUtil
│   ├── util.LoginUtil
│   └── util.ToolsUtil
└── pandas (第三方)
    └── openpyxl (第三方)

fetch_all_message.py
├── util.LoginUtil
└── requests (第三方)
```

---

## 7. 运行方式

### 7.1 环境要求
- Python 3.x
- 依赖包: 见requirements.txt

### 7.2 安装步骤
```bash
# 克隆仓库
git clone https://github.com/LibraHp/GetQzonehistory.git
cd GetQzonehistory

# 创建虚拟环境 (推荐)
python -m venv myenv
source myenv/bin/activate  # Linux/Mac
# 或 myenv\Scripts\activate  # Windows

# 安装依赖
pip install -i https://mirrors.aliyun.com/pypi/simple/ -r requirements.txt
```

### 7.3 运行主程序
```bash
python main.py
```

### 7.4 运行独立脚本（仅获取未删除说说）
```bash
python fetch_all_message.py
```

### 7.5 第三方库依赖
```
beautifulsoup4==4.12.3   # HTML解析
pandas==2.2.3            # 数据处理与Excel导出
tqdm==4.67.0             # 进度条
requests==2.32.3         # HTTP请求
Pillow==11.0.0           # 图片处理
pyarrow==18.0.0          # pandas依赖
openpyxl==3.1.5          # Excel读写
pyzbar==0.1.9            # 二维码解码
qrcode==7.4.2            # 二维码生成
fake-useragent==1.5.1    # 随机User-Agent
chardet==5.2.0           # 字符编码检测
```

---

## 8. 注意事项

1. **登录方式**: 仅支持二维码扫码登录，需要手机QQ配合
2. **数据限制**: 只能获取消息列表中存在的说说，仅自己可见的说说无法获取
3. **频率控制**: 请求间隔3秒，避免触发QQ空间反爬机制
4. **图片下载**: 图片会转换为高清版本后下载
5. **文件命名**: 文件名会去除非法字符和Emoji表情
6. **平台兼容**: 支持Windows/macOS/Linux系统

---

## 9. 参考来源

- 登录方法参考: [python-QQ空间扫码登录](https://blog.csdn.net/m0_50153253/article/details/113780595)
